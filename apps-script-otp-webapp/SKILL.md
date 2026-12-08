---
name: apps-script-otp-webapp
description: Build a Google Apps Script web app with OTP login (<your-otp-api-domain>), a session token in PropertiesService, Google Sheets storage, and a Tailwind CSS and Alpine.js frontend. Use when the user asks for an Apps Script web app with OTP authentication and Sheets storage.
---

# Apps Script OTP Web App

## Inputs
- App details: the user's "INSERT YOUR APP DETAILS HERE" answers (purpose, form fields, sheet name). If missing, ask for them before writing code.
- OTP API domain: the user's real domain to replace `<your-otp-api-domain>`. If it is missing or still the placeholder, ask for it before writing code.

## Steps
1. Read the API guide at https://<your-otp-api-domain>/otp/dev_guide to confirm the validate response format before coding.
2. Create the file structure:
   - `Auth.gs`: OTP validation and session token handling.
   - `Database.gs`: read and append rows to the active Google Sheet.
   - `Router.gs`: `doGet` routing and page serving.
   - `Include.gs`: `include(filename)` helper using `HtmlService`.
   - `index.html`: base layout that calls `<?!= include('LoginForm') ?>` and `<?!= include('Questionnaire') ?>`.
   - `LoginForm.html`, `Questionnaire.html`: reusable components.
3. Login flow:
   - Show a form with Username and OTP PIN.
   - Server calls `GET https://<your-otp-api-domain>/otp/api/validate?u={username}&p={pin}` with `UrlFetchApp.fetch`.
   - If `valid: true`, create a token with `Utilities.getUuid()`. Store `{username, expires}` as JSON under the key `session_<token>` in `PropertiesService.getScriptProperties()`. Return the token to the client.
4. Submission flow:
   - The client sends the token with the form data. Do NOT call the OTP API again.
   - The server checks that the token exists and has not expired, then appends `[timestamp, username, ...fields]` to the active sheet via `SpreadsheetApp.getActiveSpreadsheet()`.
5. Frontend:
   - Load Tailwind CSS and Alpine.js from CDN.
   - Use one Alpine `x-data` state (`screen: 'login' | 'form' | 'done'`) to switch screens.
   - Call the server with `google.script.run`.

## Rules
- Never re-validate the PIN on submission. PINs expire.
- Never store the PIN.
- Validate the token and its expiry on every server call.
- Escape user input before writing to the sheet or rendering it.
- Keep each file separate and complete. Do not use placeholders in the code.

## Output Format
1. File tree
2. One code block per file, with the filename as a heading
3. Deployment steps: Deploy > New deployment > Web app, Execute as: Me, set access level
4. Short notes on any open questions about the app details
