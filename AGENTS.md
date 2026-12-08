# MageSuite_FileAttachments

## Overview

- Module: `MageSuite_FileAttachments`
- Namespace: `MageSuite\FileAttachments`
- Package: `creativestyle/magesuite-file-attachments`
- GitLab repo: `magesuite/file-attachments`
- Project: reusable MageSuite module (first built for iPet, IPET-866; extended for EMT, KRA and MPC projects)
- Depends on:
  - `Magento_Catalog`: product link table, product edit form, PDP `product.info.details` (the only declared sequence entry)
  - `Magento_Customer`: customer group visibility, customer session in the repository and download controller (not declared)
  - `Magento_Store`, `Magento_Cms` (virtualType `...\Ui\Component\Listing\Column\Attachment\Store` extends `Magento\Cms\Ui\Component\Listing\Column\Cms\Options`), `Magento_MediaStorage`, `Magento_Ui`, `Magento_Backend` (not declared)
  - `MageSuite_ThemeHelpers` (not declared): `\MageSuite\ThemeHelpers\Block\Icon` in the PDP template; theme-creativeshop provides `images/icons/attachment.svg`
  - PHP `ext-imagick` (+ Ghostscript for PDF thumbnails), not declared in `composer.json`
- Admin config: MageSuite tab, section `file_attachments` (default scope only)
- ACL: `MageSuite_FileAttachments::attachment` (admin controllers), `::attachment_view` / `::attachment_save` / `::attachment_delete` (REST only), `::config_attachment` (config)
- Config reader: `Helper/Configuration.php`

## Summary

Lets admins upload file attachments (PDF and images) in a dedicated Catalog grid, assign them to products, store views and customer groups, and shows them as a downloadable list with JPG thumbnails in the product page details tabs. Files are stored outside the web root and served only through a controller that checks a filename hash and the visitor's customer group. The admin grid has mass delete and mass store-view assignment, and a REST API (`/V1/file-attachments`, `/V1/products/:sku/file-attachments`) creates, updates, deletes and lists attachments with base64 file upload and manages product links.

## Features

### 1. Attachment storage and admin CRUD (IPET-866)

- Why: per-product PDF downloads (user manuals) on the PDP
- Entry: menu `Catalog > Inventory > File Attachments` (`etc/adminhtml/menu.xml`), route `fileattachments` (`etc/adminhtml/routes.xml`), `Controller/Adminhtml/Attachment/*`, UI components `fileattachments_attachment_listing` / `fileattachments_attachment_form`, form data `Ui/DataProvider/AttachmentDataProvider.php`, upload `Controller/Adminhtml/Attachment/File/Upload.php` -> `Model/FileUploader.php`
- DB: `file_attachments` (name, description, filename, sort_order), `file_attachments_store`, `file_attachments_customer_group`, `file_attachments_product` (all FK cascade)
- Logic:
  - upload goes to `var/global/file_attachments/tmp/attachment`, `Save` moves it to `var/global/file_attachments/attachment` (paths are `FileUploader` di.xml arguments)
  - allowed extensions/MIME types: jpg, jpeg, gif, png, pdf (`etc/di.xml`)
  - store and customer group links are written in `ResourceModel/Attachment::_afterSave()` from `store_ids` / `customer_group_ids` (diff: delete removed, insert new); `Model/Attachment::afterDelete()` removes the file and thumbnail
- Gotchas:
  - all admin controllers use `::attachment`; the `view/save/delete` sub-resources are only checked by REST; the menu item uses `Magento_Backend::content`
  - files live in `var/`, so `Attachment::getFileUrl()` (media URL + `global/file_attachments/attachment/...`) points to nothing; it is still used by the admin form preview and the product tab grid "View" link
  - the form's uploader allows `doc txt`, the backend rejects them
  - `FileUploader::moveFileFromTmp()` renames on conflict (`name_1.pdf`) but returns the original name, which `Save` stores: a new upload with an existing filename points to the older file
  - the edit form's Delete button (`Block/Adminhtml/Attachment/Edit/DeleteButton.php`) calls `deleteConfirm()` without post data, i.e. a GET, while `Delete` is POST-only; the grid row action posts correctly

### 2. Thumbnails (IPET-866)

- Entry: `Model/Attachment/GenerateThumbnail.php`, called from admin `Save` and API `SaveAttachment` after save
- Config: `file_attachments/general/thumbnail_width`, default `110`
- Logic:
  - Imagick renders the first PDF page (`[0]`) or the image, flattens, removes alpha (black background fix), writes JPG
  - written to `pub/media/file_attachments/attachment/thumbnail/<sha256("<id>-<filename>")>.jpg`
- Gotchas:
  - the thumbnail name depends on the ID, so it can only be generated after the first save
  - an Imagick failure in admin `Save` happens after the record is saved: the user sees an error, the record stays without thumbnail

### 3. Product assignment in admin (IPET-866)

- Entry: `view/adminhtml/ui_component/product_form.xml` fieldset `file_attachments` -> `Block/Adminhtml/Attachment/AssignFileAttachments.php` (legacy `Widget\Grid\Extended` `Block/Adminhtml/Attachment/Tab/Attachment.php`, ajax reload via `Controller/Adminhtml/Attachment/Grid.php`), JS `view/adminhtml/web/catalog/product/assign-file-attachments.js`
- Entry: observer `Observer/SaveProductAttachments.php` on `controller_action_catalog_product_save_entity_after` (`etc/adminhtml/events.xml`)
- Logic:
  - JS keeps selected IDs as JSON object keys in hidden input `file_attachments` (`data-form-part="product_form"`); the observer replaces all links of the product with those keys
  - no `file_attachments` POST value = links untouched; invalid JSON = all links removed

### 4. Storefront list and download (IPET-866, IPET-1488, EMT-108, EMT-195)

- Entry: `view/frontend/layout/catalog_product_view.xml` block `product.info.attachments` (tab in `product.info.details`, sort order 20) with `ViewModel/Product/Attachment.php`; download `Controller/Attachment/Download.php` (`file_attachments/attachment/download/file/<hash>/id/<id>`)
- Logic:
  - `AttachmentRepository::getList()` filters by store `[0, current]` and current session customer group (inner joins), sorted by `sort_order`
  - download checks `sha256(filename)` against `file` param, then `Service/CustomerGroupValidator.php`, then streams from `var/` with `Cache-Control: no-cache`; every failure redirects to the referer with a message
- Gotchas:
  - attachments without any `file_attachments_customer_group` row are invisible and not downloadable on the storefront, while the REST collection reports them as "all groups" (`Collection::addCustomerGroupIdsToResults()`)
  - the download does not check store assignment; the hash is an unkeyed sha256 of the filename, so anyone who knows the filename and ID can build the URL; the customer group check is the only real guard
  - the template's placeholder-icon branch never runs: `getThumbnailUrl()` always returns a URL, also when no thumbnail file exists
  - the PDP block exposes no attachment cache tags; admin edits of an attachment do not purge product pages (API link changes clean the product tag)

### 5. Grid mass actions (KRA-2518)

- Entry: listing massactions `massDelete` (`Model/Attachment/DeleteMultiple.php`) and `massAssignStores` -> form `fileattachments_attachment_assign_stores_form` -> `MassAssignStoresSave` (`Model/Attachment/AssignStores.php`)
- Logic:
  - mode `add` / `replace` (`Model/Attachment/StoreAssignmentMode.php` enum); writes in one transaction with `INSERT ... SELECT` cross join on `store`, batched to 50 000 rows, `INSERT_ON_DUPLICATE`
  - single store mode with no selection assigns store `0`
  - selected IDs pass from `MassAssignStores` to the form through registry key `fileattachments_selected_attachment_ids`
  - `Model/ResourceModel/Attachment/Grid/Collection.php` filters by `store_id` via join and shows only `0` when an attachment has "All Store Views"
- Gotchas:
  - uses `INSERT_ON_DUPLICATE`, which the coding standard forbids; `attachment_id` is always given explicitly, but all three link tables declare it `identity="true"` (auto-increment)

### 6. REST API (MPC-25)

- Entry: `etc/webapi.xml`; `Model/Api/AttachmentManagement.php` (`SaveAttachment`, `GetAttachmentList`), `Model/Api/ProductAttachmentLinkManagement.php`; docs in `REST-API.md`
- Logic:
  - create requires `name`, `file_content` (base64 + name) and `customer_group_ids` or `all_customer_groups: true` (not both); new attachments default to store `[0]`, sort order `0`
  - update changes only non-null fields; a new file replaces the old one and its thumbnail; a failed save deletes the uploaded file
  - upload via `Model/Api/FileContentUploader.php` (sys tmp -> `var/global/file_attachments/attachment`, extension + detected MIME checked, renamed on conflict)
  - list supports virtual filters `store_id` (always adds `0`), `customer_group_id` (no group rows = matches), `product_sku`, only `eq` / `in`
  - product link changes clean the product cache tag (`clean_cache_by_tags`)
- Gotchas:
  - `etc/webapi_rest/di.xml` hides `getFilePath`, `getThumbnailPath`, `getFileUrl`, `getAllowedCustomerGroupIds` from the REST output; new getters on `AttachmentInterface` become public output unless excluded there

## Known inaccuracies

- `etc/db_schema_whitelist.json` lacks `file_attachments_customer_group` and the current FK names
- `etc/changelog.xml` ends at 1.0.6 (2022); EMT-108, KRA-2518 and MPC-25 are not listed
- commit `849369f` cites KRA-2503 (document import language mapping) for a test fixture rollback fix
- `README.md` only links to Confluence

## Tests

- `Test/Integration/`: download controller (hash, customer group), repository visibility by group, thumbnail generation, data provider, view model, REST management and output masking, product link management, mass delete, mass store assignment, grid collection store filter
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-file-attachments/Test/Integration/` (run as in `mgs-cli`)
- Not covered: admin `Save` controller, product save observer, product tab grid JS
