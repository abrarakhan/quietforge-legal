# Privacy and data handling

Effective December 7, 2026 · PDF Edit 0.4

PDF viewing, scanning, image processing, OCR recognition, editing, signatures, encryption, compression and exports run on the device. PDF Edit does not operate an account service, analytics pipeline or advertising system. Optional user-configured sync and document AI send content to the chosen services only after an explicit destination confirmation. Their privacy terms and charges apply.

## Local storage

Unsaved documents and kept scan pages are retained for recovery. Saved scans remain in the local library with PDF bytes, searchable text, metadata and compressed original captures with adjustment history. Library revisions are committed through an index so a failed write does not replace the prior saved revision. Web storage uses IndexedDB; native apps use private application files. Preferences, connection addresses, usernames, model names and sync history use local preferences. Recovery and library files are not separately encrypted by the app. Decrypted PDFs can be present in local recovery/library storage; use a trusted device with suitable disk protection.

Discarding a draft removes that draft. Deleting a library entry removes its current local entry, retained captures and published Files copy. Exported copies, Photos originals, shared copies, cloud history and backups are separate and must be removed from their destinations when required. Original captures can contain content subsequently removed from the exported PDF. Library originals are editing history, not sanitized redaction exports.

Passwords, private signing keys and certificate files are not included in recovery drafts. Cloud passwords and AI API keys remain in memory for the app session and are not saved in preferences. Native bridge logging is disabled.

## Device permissions and sharing

Camera access is requested when opening Scan on a supported mobile or desktop device. Video is processed locally, with the camera stream stopped on capture or leaving the scanner. Automatic capture and continuous mode run only while the scanner is open. Flash and zoom depend on the device camera.

File pickers and PDF/image opening provide access to selected files. Android exposes saved PDFs through a read-only document provider; iOS publishes copies under the app's Files folder and indexes saved scan titles in Spotlight. Native sharing grants the receiving app access to the selected exported copies. Temporary share files can remain in the app cache until cleanup or app removal. Contact extraction creates a reviewed vCard; it does not write contacts without using the device's contact importer.

Saving to Photos is optional and uses platform permissions where required. Saved Photos copies remain in that library independently of PDF Edit's scan library. Android direct gallery saving requires Android 10 or later; file export is available on older versions.

## OCR downloads

Tesseract downloads recognition language data on first use. The recognition itself runs on the device; OCR does not upload PDF pages. Models may need network access before offline use. Noto fonts for supported searchable text are bundled with the app.

## Optional cloud sync

The user configures an existing HTTPS WebDAV folder. Starting Sync displays the destination and asks for confirmation before uploading saved PDFs, searchable text, metadata and retained captures. Remote copies are versioned. Conflicting edits are preserved as separate copies. Local deletion does not delete remote history. Remove remote copies using the storage service when needed.

The app does not supply cloud hosting or user accounts. Optional subscription billing is described below; public links use the user-configured provider. Browser connections require the service to permit requests from the app's origin. Native adapters use HTTPS and reject redirects so credentials are not forwarded to another destination.

## Optional document assistant

The user configures an HTTPS JSON chat-completions service, model and session API key. Each request asks for confirmation before sending the question and up to 60,000 characters of extracted PDF text. No request is made until the user initiates it. The configured service controls its own processing, retention and billing.

Returned quotation citations are checked against the supplied text and can navigate to PDF pages. This checks the quotations' presence, not the correctness of the generated answer. Unsupported responses or missing verifiable citations are reported as errors.

## Verification and scope

Local scanning and editing can be used without cloud or AI connections. Network inspection can distinguish first-use OCR downloads from user-initiated connection requests. No legal, healthcare, accessibility or marketplace compliance certification is asserted by this policy. Deployment owners must complete the disclosures appropriate to their enabled services and distribution channels.

## Optional image cleanup and public links (0.4)

Local healing and text-line straightening do not upload images. AI cleanup requires a separately configured image-edit endpoint and session key. After destination confirmation, the complete scan image and its selection mask are sent to that service. Only the selected region of the returned image is applied locally, after a before/after review. The original capture remains available. Generated pixels may be inaccurate, particularly where original content was obscured.

Public links use the user's configured Nextcloud server. Creating a link uploads only the chosen PDF copy, not retained originals, with optional link password and expiry. The resulting URL grants read access according to that provider's settings. Revoking a link does not delete its uploaded PDF; remove that copy through the provider when needed. Link metadata is retained locally so links can be revoked. The iOS Share extension copies selected images/PDFs into the app group for import; the File Provider extension exposes locally published PDF copies read-only. Both require correctly provisioned app-group entitlements on physical devices.

### Android document saving

PDF Edit retains access to files explicitly chosen through Android's document
picker, where the provider grants persistent access. Save writes to that chosen
source (including a provider-managed cloud file if the user chose one). Save As
requires a new explicit destination. Read-only documents are not overwritten.
Temporary export payloads and completion receipts are kept in app-private storage;
temporary export payloads are removed on completion/cancellation. Abandoned
payloads older than seven days are removed when another payload is staged. In-place saves first retain a private backup
and attempt restoration if a provider write fails. These operations do not send
files to an AI endpoint or WebDAV server.


## First-use access and optional subscriptions

Testing builds do not start a trial, query store purchases, or take payments.
In an explicitly configured live mobile build, native app storage records the
first-use date and a one-calendar-month access period. There is no automatic
charge at the end. Existing PDFs remain readable and work can still be saved.
New scanning, editing and conversion require an active subscription afterward.
Trial dates survive ordinary updates; uninstalling or clearing app data may
reset them. This is a device-local trial, not an account-wide eligibility system.

A subscription is purchased only after the user confirms the platform store
checkout, showing its localized price and renewal period. Apple purchases use
StoreKit's verified transactions. Google Play purchase tokens are transmitted
over HTTPS to the publisher's configured verification service and Google Play;
PDFs, scans and document text are never included. Service-account credentials
remain on the publisher's server. The provided service does not retain tokens
or request bodies; deployment proxy logging must follow that policy too.

The device caches verified Google subscription access for at most 24 hours and
never past its paid expiry. Store cancellation stops renewal; paid access remains
until expiry. Refunds and revocation are applied when verified status updates.
Restore Purchases uses the current store account. Purchases are not automatically
shared between Apple and Google accounts. A live publisher must provide its
identity, support contact, privacy policy, retention information and store privacy
declarations before publishing.
