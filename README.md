# Looker Data App Copilot — LookML Extension Repo

This lightweight LookML repository contains **only the production files Looker needs** to mount and serve **Data App Copilot** inside Looker (**Applications → Data App Copilot**).

## Looking for the Unbundled Source Code?

`bundle.js` in this repository is the minified build output required by Looker's Extension Framework. To read every unbundled frontend module (`entry.js`, `sdk-bridge.js`, `copilot-app.js`, `canvas-overlay.js`), the Python Cloud Run backend (`server.py`, `agent_engine.py`, `app_ops.py`, `looker_oauth.py`), and the complete deployment guide, see the full source repository:

* **Full Unbundled Source & Setup Guide:** https://github.com/chrissieacodes/looker-data-app-WYSIWYG

## Files in This Repo
* `manifest.lkml` — Declares the `data_app_copilot` Looker Extension (`file: "bundle.js"`), Looker Core API entitlements, external URL allowlists, and scoped User Attributes.
* `looker_data_app_copilot.model.lkml` — Minimal LookML model required to activate and permission the extension in Looker.
* `bundle.js` — Compiled ES2020 browser bundle built from `extension-build/entry.js` in the source repo.

## Quick Install on Your Own Looker Instance
1. Deploy the backend to Cloud Run and configure Google IAP + Looker OAuth (see Steps 1–4 in the [full source README](https://github.com/chrissieacodes/looker-data-app-WYSIWYG#install--deploy-on-your-own-looker-instance)).
2. Fork/clone this repo and update `manifest.lkml` (`new_window_external_urls` and `external_api_urls`) with your own Looker host and Cloud Run URL.
3. In Looker (**Develop → Projects → New LookML Project**), create `looker_data_app_copilot`, connect your Git repo, configure a valid connection for the model, and **Deploy to Production**.
4. In Looker (**Admin → Users → User Attributes**), create these scoped User Attributes (User Access = **View**):
   * `looker_data_app_copilot_data_app_copilot_copilot_backend_url` → `https://<YOUR_CLOUD_RUN_URL>`
   * `looker_data_app_copilot_data_app_copilot_copilot_google_oauth_client_id` → `<YOUR_GOOGLE_OAUTH_WEB_CLIENT_ID>`
   * `looker_data_app_copilot_data_app_copilot_copilot_save_template` → `true` *(or per-group)*

## Rebuilding & Updating `bundle.js`
From the source repository:
```bash
bash sync-extension-repo.sh
cd looker-extension && git add manifest.lkml bundle.js && git commit -m "Update Data App Copilot bundle" && git push
```
Then pull remote changes and **Deploy to Production** inside Looker (**Develop → looker_data_app_copilot**).
