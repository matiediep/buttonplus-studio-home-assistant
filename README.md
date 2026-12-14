# Button+ Studio for Home Assistant

Button+ Studio lets you design screens for a Button+ panel and connect them to Home Assistant entities and actions. This repository distributes the native integration for the Home Assistant Marketplace.

## Install and update

### Install from Home Assistant Marketplace

Use these steps on Home Assistant 2026.11 or later.

1. Open **Settings → Marketplace** and select **Add from link**.
2. Paste the following repository URL into **GitHub link**.

   ```text
   https://github.com/matiediep/buttonplus-studio-home-assistant
   ```

3. Select **Add**. Connect your GitHub account if prompted, then retry. If Marketplace asks for a type, choose **Integration**.
4. Open **Button+ Studio** in Marketplace and select **Install**. For a first installation, follow the setup prompt.

If you already use Button+ Studio, your existing configuration can be used after installing through Marketplace.

### Updates and manual installation

Stable releases appear under **Settings → Updates**. To try a beta, enable the **Pre-release** entity on the Button+ Studio Marketplace device page and turn on the switch. Apply the offered update from **Settings → Updates**, then restart Home Assistant. For manual installation, download `ButtonPlus-Studio-Home-Assistant.zip` from the [GitHub releases](https://github.com/matiediep/buttonplus-studio-home-assistant/releases). Starting with 0.1.275, extract it directly into `custom_components/buttonplus_studio` so that `manifest.json` and the `www` folder are immediately inside it. In older archives, copy the contents of the bundled `custom_components/buttonplus_studio` directory.

Once installed, open **Button+ Studio** in the Home Assistant sidebar. Use **Configuration → Firmware → Firmware updates** to check for signed network updates for a paired panel. Button+ Studio Desktop provides USB installation and recovery.

- [Button+ Studio and Quick Start](https://github.com/matiediep/buttonplus-studio)
- [Current Button+ Studio release for Homey (Test)](https://homey.app/nl-nl/app/nl.tielemanbeheer.buttonplus.studio/test/)
- [Report an issue with Button+ Studio](https://github.com/matiediep/buttonplus-studio/issues)
