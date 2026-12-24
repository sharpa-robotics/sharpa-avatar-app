# Sharpa Avatar App

Sharpa Avatar App is the desktop application for configuring and monitoring the Sharpa AvatarExo Glove, visualizing its data, and using it to teleoperate Sharpa Wave.

## 📥 Download

Download the current [amd64 installer](https://github.com/sharpa-robotics/sharpa-avatar-app/releases/download/v1.3.1/sharpa-avatar_1.3.1_amd64.deb) from [App v1.3.1](https://github.com/sharpa-robotics/sharpa-avatar-app/releases/tag/v1.3.1):

```text
sharpa-avatar_1.3.1_amd64.deb
```

The App installer includes `avatar-sdk 2.0.1-5` for a new installation without an existing SDK. You do not need to download the SDK separately.

## 🚀 Install on Ubuntu

Install the downloaded App package with APT:

```bash
sudo apt install ./sharpa-avatar_1.3.1_amd64.deb
```

The App installs under `/opt/sharpa-avatar/`. If no SDK is installed, its installer installs the included SDK package under `/opt/avatar-sdk/`.

The SDK installation runs in the background and may finish after the APT command returns. Check that it completed before using the App:

```bash
cat /var/lib/sharpa-avatar/sdk-install.success
```

If installation is still in progress, `/var/lib/sharpa-avatar/sdk-install.pending` will be present. If it fails, check:

```bash
cat /var/lib/sharpa-avatar/sdk-install.failed
cat /var/log/sharpa-avatar-bundled-sdk.log
```

Reconnect the glove after installation if it is not detected.

## ▶️ Run

Launch **Sharpa Avatar** from the application menu, or run:

```bash
/opt/sharpa-avatar/sharpa-avatar
```

## 📦 Features

- **Wave02 support.** Select the left or right Wave02 hand in the live Dashboard, or open a Wave02 recording to replay the motion on the corresponding hand model. Wave01 is also available in both views.
- View left and right IMU metrics in curves and data tables, and select them in the chart editor.
- Use skeleton visualization and data collection features in the same App package.
- Visualize glove data and use supported Sharpa Wave teleoperation features.

## 🔗 Compatibility

| Avatar App | Included Avatar SDK | Bundled firmware image | Notes |
|---|---|---|---|
| 1.3.1 | 2.0.1-5 | 2.1.0 (.pkg) | Current public release (Ubuntu 22.04 / 24.04 / 26.04) |
| 1.3.0 | 2.0.0-8 | 2.1.0 (.pkg) | Previous release |
| 1.2.3 | 1.8.1-2 | 2.0.8 | Earlier release |

App users do not need a separate SDK download. An installation without an existing SDK uses the included package.

The table identifies the firmware image supplied with the SDK, not a stated minimum device firmware version. Installing the App or SDK does not update the firmware on a connected glove. Use the App's firmware upgrade feature if you need to install a firmware image on the device.

## 🔄 Update

Open **Settings → Version → Check for Updates** in the App.

For a manual upgrade, download the newer App `.deb` from [Releases](https://github.com/sharpa-robotics/sharpa-avatar-app/releases), then run `sudo apt install` with the path to that file.

The installer checks the SDK version in the background. Check `/var/lib/sharpa-avatar/sdk-install.success` to confirm that SDK installation finished.

The App remains under `/opt/sharpa-avatar/`. Package upgrades retain the desktop shortcut and user configuration.

## ❌ Uninstall

Remove the App:

```bash
sudo apt remove sharpa-avatar
```

The SDK is a separate Debian package and is not removed automatically with the App. To remove it as well:

```bash
sudo apt remove avatar-sdk
```

## ⚠️ Requirements

- Ubuntu 22.04, 24.04, or 26.04 on amd64 for the v1.3.1 App installer.
- Administrator privileges to install packages and configure device access.
- Network access for online updates and any missing system dependencies.
- A supported Sharpa AvatarExo Glove.

## 🔗 Related downloads

- [Sharpa Avatar SDK](https://github.com/sharpa-robotics/sharpa-avatar-sdk)
- [Sharpa Avatar Firmware](https://github.com/sharpa-robotics/sharpa-avatar-ae01-firmware)

## 📞 Support

For product support, contact [support@sharpa.com](mailto:support@sharpa.com).
