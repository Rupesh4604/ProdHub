# Publishing the extension to the Chrome Web Store

Follow these steps to publish your own instance of the extension:

## Step 1 — Prepare & Build

```sh
npm run build:extension
```

Then create a ZIP of the `build/` folder contents (**not** the folder itself — the `manifest.json` must be at the root of the ZIP):

```sh
# PowerShell (Windows)
Compress-Archive -Path .\build\* -DestinationPath prodhub-extension.zip
```

```sh
# macOS / Linux
cd build && zip -r ../prodhub-extension.zip . && cd ..
```

> [!IMPORTANT]
> Verify that `manifest.json` is at the **root** of the ZIP (not inside a subfolder). Chrome will reject the package otherwise.

## Step 2 — Create a Developer Account

- Go to the [Chrome Developer Dashboard](https://chrome.google.com/webstore/devconsole/)
- Sign in with your Google account
- Pay the one-time **$5 developer registration fee** if this is your first extension

## Step 3 — Upload the Extension

1. Click **"New Item"** in the dashboard
2. Drag and drop `prodhub-extension.zip` into the upload area
3. Wait for it to process — you will be taken to the listing editor

## Step 4 — Complete the Store Listing

Fill in the following required fields:

| Field | Suggested Value |
|---|---|
| **Name** | ProdHub – Productivity Side Panel |
| **Short description** | All-in-one productivity: tasks, habits, goals & AI planner in your Chrome side panel. |
| **Category** | Productivity |
| **Language** | English |
| **Screenshots** | At least 1 screenshot (1280×800 or 640×400 px) |
| **Privacy Policy URL** | Link to your privacy policy (required if you handle user data) |

> [!NOTE]
> ProdHub uses Firebase Authentication and Firestore. In the **Privacy Practices** tab you must declare that your extension collects user authentication data (email, name) stored in Firebase.

## Step 5 — Submit for Review

- Set visibility to **Public** (or **Unlisted** for testing)
- Click **"Submit for Review"**
- Review typically takes **a few hours to a few days**
