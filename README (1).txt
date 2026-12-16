GURBANI BOUTIQUE BILLING V3

New feature:
- Shop Settings > UPI QR Code: upload, preview, replace, and remove a QR image.
- QR is stored locally in this browser on this device.
- Backup export/import includes the saved QR image.
- Service worker cache version updated to v3.

To update the existing GitHub Pages app:
1. Export a backup from the app first.
2. In the same repository, replace index.html and sw.js with these V3 files.
3. Keep the existing manifest.json; it does not need replacement.
4. Commit changes and refresh the same app URL.

IMPORTANT:
This is a static QR display feature only. It does not detect incoming payments and does not automatically mark bills PAID. Verified automatic payment updates require a merchant payment provider and secure backend/webhook. A QR scan or screenshot is not proof of payment.
