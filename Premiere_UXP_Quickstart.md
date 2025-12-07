# Premiere Pro UXP Quickstart (Adobe official docs: https://developer.adobe.com/premiere-pro/uxp/)

This short guide distills the essentials from Adobe's official UXP documentation for Premiere Pro so you can stand up a modern panel quickly. It assumes you want something FireCut-like (automation-heavy, UI-driven) built with the UXP runtime.

## 1) Install the tools
- **Premiere Pro UXP Developer Tools**: Download and install from Adobe's dev site: https://developer.adobe.com/premiere/uxp/devtools/download/.
- **Premiere Pro**: Use a current release; UXP support improves in recent versions.
- Optional: **Node.js** for any local services you might call from the panel (UXP itself is sandboxed and does not expose Node APIs).

## 2) Project scaffold
- Create a folder with at least:
  - `manifest.json` — declares the UXP entry points and required host/version.
  - `index.html` and `index.js` — your panel UI and logic.
- Use **UXP DevTools** to generate a starter panel or load an existing folder.

### Minimal `manifest.json`
```json
{
  "name": "MyPremiereUXPPanel",
  "id": "com.example.mypremiereuxppanel",
  "version": "1.0.0",
  "minHostVersion": "24.0",
  "requiredPermissions": {
    "network": "true"
  },
  "entrypoints": [
    {
      "type": "panel",
      "id": "com.example.mypremiereuxppanel.panel",
      "label": "My UXP Panel",
      "main": "index.html"
    }
  ]
}
```

## 3) Load and debug in Premiere
1. Open **UXP Developer Tools** and add your project folder.
2. Click **Load** to start the panel in Premiere Pro. The panel appears under **Window → Extensions (UXP)**.
3. Use the DevTools console and inspector for logs, network calls, and DOM inspection.

## 4) Core Premiere APIs to try first
- **Sequences & timeline**: Query the active sequence, tracks, and clips; create markers; manipulate in/out points.
- **Project items & bins**: List media, create bins, and import assets programmatically.
- **Captions**: Insert and edit caption items and tracks for transcript-style workflows.
- **Exports**: Trigger exports or send jobs to Adobe Media Encoder when supported by the host version.

## 5) Architecture tips for FireCut-style features
- **Keep heavy AI out of UXP**: Run transcription or cut-detection in a companion service (local HTTP/WS or cloud API) and call it from the panel.
- **Progress UX**: Surface status updates and offer a "review markers before applying" step to keep edits reversible.
- **Undo/rollback**: Batch timeline edits so the user can undo easily if the results need tweaking.

## 6) Packaging
- When ready to share, package with **UXP DevTools** to create a distributable plugin. Follow Adobe's signing guidance if you plan to publish through Exchange.

### Helpful links (all official)
- Premiere UXP docs hub: https://developer.adobe.com/premiere-pro/uxp/
- UXP DevTools docs and download: https://developer.adobe.com/premiere/uxp/devtools/
- Sample Premiere UXP panels: https://developer.adobe.com/premiere/uxp/samples/
