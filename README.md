# IRA Elite Services Duty Slip Manager PWA (v1.0.2)

Internal-first Progressive Web App for **IRA Elite Services** (Pune) to prepare pre-trip duty slips, print the official A4 duty slip with post-trip fields left blank, record post-trip completion details, and maintain local duty records.

## Key Features
- **Automatic Duty ID & Booking ID Display**: Generates a unique `IES-YYYY-00001` sequence ID automatically on save, displays it read-only in the form, and prints it in the **Booking ID** cell on both initial prints and reprints.
- **Official A4 Duty Slip Print Layout**: Uses the official IRA Elite Services logo (`assets/ira-logo.jpg`), `#1f1f1f` title bar, `#d9d9d9` section headings, and `#f2f2f2` subheaders/field labels. Pre-trip prints leave post-trip fields blank; post-trip edits populate them on reprint.
- **Clean Create Duty Navigation**: Clicking **＋ Create Duty** in the top navigation bar invokes `newDuty()` so it always opens a fresh, blank form even after viewing or editing another duty.
- **Edit Without Changing ID**: Editing an existing duty preserves its original Duty ID and saved data.
- **Manual Trip & Charge Entry**: Supports manual entry of start/end time & km, total/extra time & km, toll/parking charges, total charges, customer feedback, operational notes, and physical signature space.
- **Local-First Storage & Exports**: Stores records in browser `localStorage` with JSON backup/restore (backward-compatible with v1.0 and v1.0.1 records) and CSV register export.
- **Offline PWA Support**: Installable on Android and desktop browsers with offline app-shell caching (`ira-duty-slip-v1.0.2`).

## Deploy to GitHub Pages
All asset, manifest, and service worker paths are relative (`./`), so the app works at both a custom domain root and a GitHub Pages project subpath (`https://<username>.github.io/<repository-name>/`).

1. Create a GitHub repository (for example, `ira-elite-duty-slip`).
2. Extract `ira-elite-duty-slip-pwa-v1.0.2.zip` and place the contents (`index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`, and `assets/`) in the repository root.
3. Commit and push to `main`:
   ```bash
   git init
   git add .
   git commit -m "Deploy IRA Elite Services Duty Slip Manager PWA v1.0.2"
   git branch -M main
   git remote add origin https://github.com/<YOUR-USERNAME>/<YOUR-REPO>.git
   git push -u origin main
   ```
4. In GitHub, open **Settings → Pages → Build and deployment**:
   - **Source**: Deploy from a branch
   - **Branch**: `main` / `/(root)` → **Save**
5. Open `https://<YOUR-USERNAME>.github.io/<YOUR-REPO>/`. If upgrading from an earlier version, reload once while online so the `ira-duty-slip-v1.0.2` service worker replaces older cached files.

## Installing the PWA

### Android (Chrome)
1. Open the deployed GitHub Pages URL in **Google Chrome**.
2. Tap the **⋮** menu (top right) and select **Install app** or **Add to Home screen**.
3. Confirm **Install** to launch **IRA Duty Slip** as a standalone app from your home screen.

### Desktop (Chrome / Microsoft Edge)
1. Open the deployed GitHub Pages URL in **Chrome** or **Edge**.
2. Click the **Install** icon in the right side of the address bar (or open **⋮ → Cast, save, and share → Install page as app** in Chrome / **⋯ → Apps → Install this site as an app** in Edge).
3. Confirm **Install** to open the app in its own standalone window.

## Data Storage, JSON Backup & Restore
- **Important**: All duty records are saved locally in `localStorage` on the specific browser and device where they are entered. Data is **not** automatically synced across devices or browsers, and clearing browser site data will remove local records.
- **Export JSON Backup**: Open **Backup & Settings → Download JSON Backup** to save a `.json` file (`ira-elite-duty-backup-YYYY-MM-DD.json`) containing all records and the Duty ID sequence counter. Export backups regularly.
- **Restore JSON Backup**: Open **Backup & Settings → Restore JSON Backup** and select a saved `.json` backup file. Existing records with matching internal IDs are updated, other existing records are preserved, and the Duty ID sequence automatically syncs past the highest restored ID so new duties remain unique.
- **Export CSV**: Open **Backup & Settings → Export Duty Register CSV** to download `ira-elite-duty-register.csv` for spreadsheet reporting.
