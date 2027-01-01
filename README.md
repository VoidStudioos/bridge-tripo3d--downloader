# Bridge 3D Studio (`bridge-tripo3d--downloader`)

[نسخه فارسی (Persian README)](README.fa.md)

Chrome Manifest V3 extension manifest scaffold for **Bridge 3D Studio**, intended for discovering permitted 3D assets and inspecting, converting, and exporting local meshes.

## Current Status

This repository currently contains only the Manifest V3 declaration (`manifest.json`, version `2.0.0`) and license. The extension entry files referenced in `manifest.json` (`popup.html`, `worker.js`, and `studio.html`) are not yet committed to this repository, so it cannot be loaded as a working extension until those files are added.

## Implemented Files

- `manifest.json`: Chrome Manifest V3 configuration declaring `activeTab`, `scripting`, and `downloads` permissions, action popup (`popup.html`), background service worker (`worker.js`), and options page (`studio.html`).
- `LICENSE`: Project license.

## Install and Run

Once the extension source files are added, or when a packaged build is published on [GitHub Releases](https://github.com/VoidStudioos/bridge-tripo3d--downloader/releases):

1. Download and extract the release archive.
2. Open `chrome://extensions`, enable **Developer mode**, and click **Load unpacked**.
3. Select the extracted folder containing `manifest.json`.

## Usage

No runtime UI or mesh conversion logic is implemented in this repository yet. See `manifest.json` for the planned extension structure.

## Contributing

1. Fork the repository and create a branch for your implementation (`popup.html`, `worker.js`, `studio.html`, and mesh tools).
2. Test loading the unpacked extension in Chrome.
3. Open a pull request describing your changes.

## License

See [LICENSE](LICENSE).
