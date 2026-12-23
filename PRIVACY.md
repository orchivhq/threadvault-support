# ThreadVault Privacy Policy

**Last updated:** December 23, 2026  
**Extension:** ThreadVault: Export Chats & Messages to PDF for Facebook™  
**Developer:** ThreadVault (`https://orchivhq.github.io/threadvault/`)  
**Canonical Policy Page:** `https://orchivhq.github.io/threadvault/privacy/`

## 1. Summary

ThreadVault is designed to run **100% locally inside your browser**. We do **not** collect, store on external servers, sell, rent, or transmit your Facebook™ Messenger conversations, attachments, credentials, or browsing history.

## 2. Data Processed Locally in Your Browser

When you explicitly use ThreadVault, the extension processes the following data **strictly on your own device**:

- **Live Chat Capture (`facebook.com/messages/*`):** Reads visible message bubbles in the active conversation tab you ask to capture and generates your PDF, HTML, CSV, JSON, or ZIP file locally.
- **Chat Media (`*.fbcdn.net/*`, `*.fbsbx.com/*`):** When you enable photo/file embedding, the extension fetches displayed media from Facebook's CDN inside your browser solely to embed it directly into your local export file so links do not expire.
- **Imported Meta Backups (ZIP / JSON / HTML):** Files you drop into ThreadVault Studio are parsed in browser memory and never uploaded anywhere.
- **Local Vault (`IndexedDB` & `chrome.storage.local`):** Captured and imported conversations, per-thread curation preferences (stars, redactions, hidden messages, aliases, exhibit labels), temporary print views, active tab state, and extension preferences are stored locally in your Chrome profile so you can resume reviewing or exporting later. You can delete individual chats or wipe everything anytime using **Clear Vault** inside ThreadVault Studio (or by uninstalling the extension).

## 3. Data We Do Not Collect

ThreadVault does not require an account, run analytics or tracking scripts, connect to ad networks or data brokers, upload message text or media to external servers, or access browser tabs outside `facebook.com/messages/*`.

## 4. Permissions & Why They Are Required

ThreadVault requests **zero mandatory website permissions at install time**:

- **`activeTab`:** Grants temporary access to the active `facebook.com/messages` tab strictly when you click the ThreadVault toolbar icon.
- **`scripting`:** Injects the local capture script on demand into that active `facebook.com/messages` tab when you inspect or click **Capture This Chat**.
- **`storage`:** Stores local preferences, active workspace thread ID, and optional local Pro license activation state.
- **`optional_host_permissions` (`https://*.fbcdn.net/*`, `https://*.fbsbx.com/*`, `https://www.facebook.com/messages/*`, `https://web.facebook.com/messages/*`, `https://m.facebook.com/messages/*`):** Requested only at runtime if you choose to save chat photos and files locally during live capture so links do not expire inside offline PDF, HTML, or ZIP exports. Users converting offline Meta backup ZIPs never need to grant website permissions.

## 5. User-Initiated Diagnostics & Bug Reports

If you click **Report Issue** or **Save layout debug**, ThreadVault generates a **zero-PII diagnostic summary** containing only total counts, extension version, browser summary, issue codes, and anonymized structural layout metadata (personal text, names, filenames, vanity profile/thread URL slugs, numeric chat IDs, inline styles, and images are scrubbed). Nothing is sent automatically. You choose whether to copy, download, or submit the report on GitHub.

## 6. Optional Pro Licensing

Free previews (full Studio preview plus up to 50 messages per export) make zero external payment or license-server requests. If you purchase an optional ThreadVault Pro license key via Gumroad (`https://threadvault.gumroad.com/l/License`) and enter it inside the extension, ThreadVault sends **only the license key and product identifier** to Gumroad's public verification endpoint (`https://api.gumroad.com/v2/licenses/verify`) to confirm that the key is valid and not refunded or disputed. Your activation status is stored locally in `chrome.storage.local`. When you are online, Studio may silently re-verify an online-activated key with Gumroad (`increment_uses_count=false`); if you are offline, your activated license continues working uninterrupted. Zero conversation text, participant names, attachments, or account details are ever sent to Gumroad or any other server.

## 7. Contact

For privacy questions or support, please open an issue at:  
https://github.com/orchivhq/threadvault-support/issues

*Not affiliated with, endorsed by, or sponsored by Meta Platforms, Inc. Facebook™ and Messenger™ are trademarks of Meta Platforms, Inc.*
