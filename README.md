Xero Replacement - program-only updates

Windows desktop accounting app. This repo holds PROGRAM-ONLY update
packages: no books data, no journals, no contacts, no financial data.
Your data stays on your PC in %APPDATA%\XeroReplacement\data.json and
is kept when updating.

Update flow: the app's Update button reads update-manifest.json in this
repo, downloads the release installer, verifies SHA-256, installs over
the old version and restarts.

Fresh install from an update package starts with an empty company -
use Sync/Import with a full-export file to load books. Never upload a
seeded Setup installer or a full-export file here: those contain books.
Unsigned installer: SmartScreen "More info" -> "Run anyway".
