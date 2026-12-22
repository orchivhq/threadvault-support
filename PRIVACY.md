# Privacy Policy — ThreadVault

**Last updated:** December 22, 2026  
**Extension:** ThreadVault — Export Messages to PDF for Facebook™  
**Developer:** ThreadVault (`https://github.com/orchivhq/threadvault-support`)

## 1. Summary

ThreadVault is designed to run **100% locally inside your browser**. We do **not** collect, store on external servers, sell, rent, or transmit your Facebook™ Messenger conversations, attachments, credentials, or browsing history.

## 2. Data Processed Locally in Your Browser

When you explicitly use ThreadVault, the extension processes the following data **strictly on your own device**:

- **Live Chat Capture (`facebook.com/messages/*`):** Reads visible message bubbles in the active conversation tab you ask to capture and generates your PDF, HTML, CSV, JSON, or ZIP file locally.
- **Chat Media (`*.fbcdn.net/*`, `*.fbsbx.com/*`):** When you enable photo/file embedding, the extension fetches displayed media from Facebook's CDN inside your browser solely to embed it directly into your local export file so links do not expire.
- **Imported Meta Backups (ZIP / JSON / HTML):** Files you drop into ThreadVault Studio are parsed in browser memory and never uploaded anywhere.
- **Local Vault (`IndexedDB` & `chrome.storage.local`):** Captured and imported conversations, active tab state, and extension preferences are stored locally in your Chrome profile so you can resume reviewing or exporting later. You can delete individual chats or wipe everything anytime using **Clear Vault** inside ThreadVault Studio (or by uninstalling the extension).

## 3. Data We Do NOT Collect

- No account creation or login
- No analytics, telemetry, cookies, or tracking scripts
- No ad networks or data brokers
- No server uploads of message text, sender names, photos, videos, audio, or PDFs
- No access to tabs outside `facebook.com/messages/*`

## 4. Permissions & Why They Are Required

- **`activeTab`:** Checks whether the active tab is an open `facebook.com/messages` conversation when you click the toolbar icon.
- **`scripting`:** Injects the local capture script into an already-open `facebook.com/messages` tab when you click **Capture**, so you do not have to refresh the page after installing.
- **`storage`:** Stores local preferences, active workspace thread ID, and (when paid tiers are enabled in a future release) local license activation state.
- **`host_permissions` (`https://www.facebook.com/messages/*`, `https://web.facebook.com/messages/*`, `https://m.facebook.com/messages/*`, `https://*.fbcdn.net/*`, `https://*.fbsbx.com/*`):** Reads visible message DOM rows on your open chat only when initiated by you and fetches displayed media into local base64 bytes for offline exports.

## 5. User-Initiated Diagnostics & Bug Reports

If you click **Report Issue** or **Save DOM structure**, ThreadVault generates a **zero-PII diagnostic summary** containing only aggregate counts, extension version, browser summary, issue codes, and anonymized structural layout metadata (personal text, names, filenames, numeric chat IDs, and images are scrubbed). Nothing is sent automatically — you choose whether to copy, download, or submit it on GitHub.

## 6. Future Optional Paid Licensing

ThreadVault v1.1.0 is launched **100% free with zero external payment or license-server calls**. If a future optional Pro tier is introduced (e.g., via Dodo Payments or Gumroad), this policy will remain true for all chat data: only a user-entered license key would ever be sent to the payment provider's validation endpoint to verify activation.

## 7. Contact

For privacy questions or support, please open an issue at:  
https://github.com/orchivhq/threadvault-support/issues

*Not affiliated with, endorsed by, or sponsored by Meta Platforms, Inc. Facebook™ and Messenger™ are trademarks of Meta Platforms, Inc.*
