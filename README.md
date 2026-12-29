# Looker Data App Copilot (LookML Extension Project)

This repository hosts the production Looker Extension bundle (`bundle.js`) and LookML manifest (`manifest.lkml`) for **Data App Copilot**.

## Files
- `manifest.lkml` — Declares the `data_app_copilot` Looker Extension (`file: "bundle.js"`) and entitlements.
- `looker_data_app_copilot.model.lkml` — Lightweight LookML model file required for Looker Extension activation & access control.
- `bundle.js` — Compiled ES2020 browser bundle built from `data-app-copilot/extension-build/`.

## Updating the Extension
From your workspace root, run:
```bash
bash data-app-copilot/sync-extension-repo.sh
cd data-app-copilot/looker-extension && git add -A && git commit -m "Update Data App Copilot bundle" && git push
```
Then click **Pull Remote Changes → Deploy to Production** inside Looker (**Develop → looker_data_app_copilot**).
