# NeriWeb

Mobile-first white-background web builder and publishing studio with owner passcode authentication, visitor view, freeform drag positioning, 8-point resizing, easy alignment/size controls, and local media storage.

## Storing the Owner Passcode in GitHub Secrets

1. Open your GitHub repository and go to **Settings → Secrets and variables → Actions**.
2. Click **New repository secret**.
3. Name the secret `NERIWEB_OWNER_PASS` and set its value to your desired passcode (for example `steve123` while testing, then rotate it to a stronger secret).
4. The included workflow at `.github/workflows/deploy.yml` injects `NERIWEB_OWNER_PASS` into `index.html` at build/deploy time so the passcode is stored in GitHub Secrets rather than hardcoded in plain text in the repository.

## Making "Save" Persist for Everyone Across All Devices

Because `index.html` is a static front-end file, you have two ways to share your saved layout with everyone on any device:

1. **Baked-in JSON in `index.html`**: After designing and tapping **Save**, open the **☰** menu and tap **Copy Layout JSON**. Paste that JSON inside `<script id="neriweb-default-layout" type="application/json">` in `index.html` and push to GitHub so every visitor loads it immediately.
2. **Shared Cloud Endpoint**: Set `"endpoint"` (and optional `"apiKey"`) inside `<script id="neriweb-cloud-config" type="application/json">` to a JSON endpoint supporting `GET` and `PUT` so tapping **Save** pushes the published layout for all visitors automatically.
