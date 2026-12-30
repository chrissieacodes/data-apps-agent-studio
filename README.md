# Looker Data App Copilot LookML extension repo

This repository holds only the production files Looker needs to mount and serve Data App Copilot under Applications > Data App Copilot.

## Reading the unbundled source code

`bundle.js` in this repository is the compiled output required by Looker's Extension Framework. Every unbundled frontend module (`entry.js`, `sdk-bridge.js`, `copilot-app.js`, `canvas-overlay.js`), the Python backend (`server.py`, `agent_engine.py`, `app_ops.py`, `looker_oauth.py`), and the full setup guide live in the source repository:

https://github.com/chrissieacodes/looker-data-app-WYSIWYG

## Files in this repo
* `manifest.lkml` declares the `data_app_copilot` Looker Extension, Looker Core API entitlements, allowed URLs, and scoped User Attributes.
* `looker_data_app_copilot.model.lkml` is the minimal LookML model needed to activate and permission the extension in Looker.
* `bundle.js` is the compiled ES2020 browser bundle built from `extension-build/entry.js` in the source repository.

## Quick install on your own Looker instance
1. Deploy the backend to Cloud Run and configure Google IAP and Looker OAuth using Steps 1 to 4 of the [source repository README](https://github.com/chrissieacodes/looker-data-app-WYSIWYG#install-and-deploy-on-your-own-looker-instance).
2. Fork or clone this repository and update `manifest.lkml` (`new_window_external_urls` and `external_api_urls`) with your Looker host and Cloud Run URL.
3. In Looker under Develop > Projects > New LookML Project, create `looker_data_app_copilot`, connect your Git repo, configure a valid database connection for the model, and deploy to Production.
4. In Looker under Admin > Users > User Attributes, create these three User Attributes with User Access set to View:
   * `looker_data_app_copilot_data_app_copilot_copilot_backend_url` set to `https://<YOUR_CLOUD_RUN_URL>`
   * `looker_data_app_copilot_data_app_copilot_copilot_google_oauth_client_id` set to `<YOUR_GOOGLE_OAUTH_WEB_CLIENT_ID>`
   * `looker_data_app_copilot_data_app_copilot_copilot_save_template` set to `true` (or per group)

## Rebuilding and updating `bundle.js`
From the source repository:
```bash
bash sync-extension-repo.sh
cd looker-extension && git add manifest.lkml bundle.js && git commit -m "Update Data App Copilot bundle" && git push
```
Then pull remote changes and deploy to Production inside Looker under Develop > `looker_data_app_copilot`.
