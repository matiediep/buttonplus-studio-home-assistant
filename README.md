# Button+ Studio for Home Assistant

Button+ Studio lets you design screens for a Button+ panel and connect them to Home Assistant entities and actions. This repository distributes the native integration for the Home Assistant Marketplace.

## Install and update

In Home Assistant 2026.11 or later, open **Settings → Marketplace**, choose **Add from link** and enter `https://github.com/matiediep/buttonplus-studio-home-assistant`. Connect GitHub if prompted. Open Button+ Studio and choose **Install**. Existing Button+ Studio configurations use the same integration domain and can keep their existing setup.

Stable releases appear under **Settings → Updates**. To try a beta, enable the **Pre-release** entity on the Button+ Studio Marketplace device page and turn on the switch. Apply the offered update from **Settings → Updates**, then restart Home Assistant. For manual installation, download `ButtonPlus-Studio-Home-Assistant.zip` from the [GitHub releases](https://github.com/matiediep/buttonplus-studio-home-assistant/releases). Starting with 0.1.275, extract it directly into `custom_components/buttonplus_studio` so that `manifest.json` and the `www` folder are immediately inside it. In older archives, copy the contents of the bundled `custom_components/buttonplus_studio` directory.

Once installed, open **Button+ Studio** in the Home Assistant sidebar. Use **Configuration → Firmware → Firmware updates** to check for signed network updates for a paired panel. Button+ Studio Desktop provides USB installation and recovery.

- [Button+ Studio and Quick Start](https://github.com/matiediep/buttonplus-studio)
- [Current Button+ Studio release for Homey (Test)](https://homey.app/nl-nl/app/nl.tielemanbeheer.buttonplus.studio/test/)
- [Report an issue with Button+ Studio](https://github.com/matiediep/buttonplus-studio/issues)
