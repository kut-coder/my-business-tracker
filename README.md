# Personal tracker 4.0

This is the public application shell only. Do not upload personal project JSON files or backup files to GitHub. All project data is imported locally in the browser. No backend or analytics.

## GitHub Pages
Upload the contents of this folder (not the ZIP) to the root of a repository. In Settings → Pages select Deploy from a branch → main → / (root). Open the resulting HTTPS URL on Android using Chrome. Use Chrome's install/add to home screen menu. On first launch select your private project JSON from the device. A fresh installation can also import an encrypted v4 backup using the password.

Local browser storage is not encrypted. Do not use a shared device or origin with untrusted web apps. Export encrypted backups regularly; the password cannot be recovered. Do not upload private files to the repository. Clearing site data removes local progress. Use the same HTTPS origin and path for upgrades; when updating the service worker cache, change its cache version. The app does not sync across devices.

Backups: AES-GCM 256, PBKDF2 SHA-256 with 600000 iterations, random salt and IV. Use a long unique passphrase. Browser support and install/offline behavior must be checked on the actual device after deployment.
