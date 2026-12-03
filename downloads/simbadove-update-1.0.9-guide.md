# SIMBA DOVE update 1.0.9

For existing 1.0.7 or 1.0.8 installations. This cumulative update includes 1.0.8's latest-event pulse and 12-character tracking numbers. No SQL or configuration changes.

## Bulk status creation

Open Admin > Shipment statuses. Under Add statuses, enter names separated by commas, for example:

Picked up, In transit, Arrived at hub, Out for delivery

Choose Category, Display order and Availability, then click Add statuses. These settings apply to every new status in the batch. Add up to 50 names, each up to 100 characters. Commas separate names; do not use commas inside a new batch name. Blank fragments are ignored. Duplicate names are skipped using the database's existing name comparison, including case-insensitive matches. Existing statuses retain their settings. Confirmation reports added and skipped counts.

All names/category are validated before writing; a failed write rolls back the batch. Editing an existing status remains single-record. The initial Shipment Created status remains protected. Adding status options does not append tracking events to shipments.

## Namecheap installation

1. Save a files/database backup.
2. Upload simbadove-update-1.0.9.zip to /home/simbwdyc in cPanel File Manager.
3. Extract into /home/simbwdyc, allowing replacement. The included simbadove-global and public_html folders merge into the existing folders.
4. Refresh the browser with Ctrl+F5, open Admin > Shipment statuses, and add your desired names as a comma-separated list.
5. Check the added/skipped confirmation and status list, then save a fresh backup.

Includes controllers/views for status entry, the preceding 1.0.8 tracking changes, asset manifest/matching CSS in both asset folders, and documentation. No config.php, index.php, .htaccess, SQL, credentials or private storage are included. No installer or database import is needed.

Existing tracking numbers/links/QR codes remain valid; new automatically generated numbers have 12 uppercase letters/digits. The newest public event dot pulses unless reduced-motion preferences are enabled.

Rollback: restore replaced files and matching assets/manifest together from your backup. Added status rows remain in the database and are compatible with earlier versions.

## Verification

PHP 8.4 syntax checks passed. Focused controller tests with simulated database functions covered multi/single entry, shared settings, duplicate feedback, blank fragments, limits, invalid categories, rollback on failure, authorization, protected initial status, existing-record edits and view rendering. Chromium checked the rendered batch form at 1365/390/320px with no horizontal overflow. Full MariaDB integration suites were not rerun; no production changes were made.
