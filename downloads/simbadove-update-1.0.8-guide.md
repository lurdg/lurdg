# SIMBA DOVE update 1.0.8

Requires the existing 1.0.7 installation. No SQL, credentials or configuration changes.

## Changes

- The newest public tracking-history event has a red center with a continuously pulsing halo. Older event dots are steady. Visitors using reduced-motion preferences see a steady red dot.
- Newly created shipments receive 12 uppercase alphanumeric characters, with no hyphen or fixed prefix, for example K7P2M9X4Q6AB. Random generation uses PHP's cryptographic random_int; collisions are checked and retried, with the existing database unique constraint protecting concurrent creation.
- Existing tracking numbers, shared URLs, QR codes and imported legacy references stay valid. Existing references are not shortened or renumbered. Public search continues accepting these older references.

## Namecheap installation

1. Back up the current website files and database.
2. Upload simbadove-update-1.0.8.zip to /home/simbwdyc in cPanel File Manager.
3. Extract into /home/simbwdyc, allowing replacement. The included simbadove-global and public_html folders merge into your existing folders.
4. Refresh a public tracking page with Ctrl+F5. Its newest event should pulse. The pulse is intentionally disabled when your device/browser requests reduced motion.
5. Create your next real shipment normally and confirm its tracking number has exactly 12 letters/digits. Existing shipments retain their numbers.
6. Save a fresh backup after confirming the update.

The patch includes app/Services/Shipments.php, resources/views/track.php, app/asset-manifest.php and matching CSS in both public asset directories, plus documentation. Deploy the asset manifest and CSS together.

It excludes config.php, index.php, .htaccess, SQL, passwords and private storage. No database import or installer is needed. Do not upload the full fresh-install package over production configuration.

Rollback: restore the replaced files and matching asset manifest/assets together from your file backup. Newly created 12-character references remain readable by 1.0.7.

## Verification

PHP 8.4 syntax checks passed. Isolated service tests generated 100,000 references, checked format/duplicate samples, collision precheck/racing-insert retry paths, preservation of manual legacy imports, and propagation of unrelated database errors. These service tests simulate database functions; they do not replace a full MariaDB integration run. Chromium checked latest-only infinite pulse at 1365/390/320px, changing halo, empty history, reduced-motion behavior and no horizontal overflow. No production data was modified.
