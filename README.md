# MTM-WHV Portal — GitHub Pages + Apps Script

This package separates the user interface from the existing Google Apps Script backend.

## 1. Configure the Apps Script project

1. Open the Google Apps Script project associated with the existing spreadsheet.
2. Replace the contents of its `Code.gs` with the supplied `code.gs`.
3. Confirm the existing `CFG.SPREADSHEET_ID`, `CFG.DRIVE_FOLDER_ID`, and `CFG.ADMIN_EMAIL` values are correct for your Google account and intended production environment. Do not publish these IDs in a public repository if your repository is public.
4. Run `setupASHA()` once from the Apps Script editor if the sheets/folder have not already been initialized. Review the returned one-time administrator password securely; do not commit or share it.
5. Run `testStaffOtpMailPermission()` once and approve the requested Mail permission.
6. Deploy > New deployment > Web app. Execute as **Me**. Set access to **Anyone** only if public registration and public application tracking are intended; otherwise choose the narrowest supported access setting for your users. Copy the deployed URL ending in `/exec`.
7. Whenever backend code changes, deploy a new version of the Web App.

## 2. Configure GitHub Pages frontend

1. Open `index.html` and find `const API_URL = 'PASTE_YOUR_APPS_SCRIPT_WEB_APP_EXEC_URL_HERE';`.
2. Replace the placeholder with your deployed Apps Script `/exec` URL, keeping the quotes.
3. Commit `index.html` to your GitHub repository (root is simplest) and enable GitHub Pages for the branch/folder containing it.
4. Open the GitHub Pages URL and check that the environment badge shows `TNHSP Live`, not `Standalone Preview Mode`.

## 3. Important security notes

- The frontend-to-backend bridge uses a hidden form/iframe POST and `postMessage`; it does not put document contents or session tokens into query-string URLs.
- The backend exposes only the frontend's explicit API allowlist. Existing server-side session, role, district, and document checks remain in place.
- The public dashboard endpoints are aggregate-only in the supplied backend. Public registration and application tracking remain public workflows; review these carefully before production.
- Beneficiary records may contain Aadhaar, mobile, ration-card and family information. Keep the GitHub repository free of real records, credentials, OTPs, exported Sheets, or Drive documents. Prefer a private repository if organizational policy requires it, and restrict the Google Sheet and Drive folder to authorized accounts.
- Drive file links must not be made public just to make the portal work. Keep access controlled by the existing backend sharing logic.
- This package does not deploy to your Google or GitHub accounts automatically. You must perform the deployment steps above and provide the `/exec` URL in the frontend configuration.

## 4. Quick checks

- Open the Apps Script `/exec` URL directly: it should return a small JSON health response.
- Test public form master-data loading on GitHub Pages.
- Test OTP with an active staff account, then test role-specific list/update/verification functions.
- Test a small document upload and verify it appears in the intended Drive folder and the corresponding sheet row.
- Test public tracking with a known test record and confirm Aadhaar is masked.
- Use test data first. Do not validate with live Aadhaar data until access controls and organizational approvals are confirmed.

## Architecture

`GitHub Pages (index.html) → Apps Script Web App (code.gs) → Google Sheets + Google Drive`
