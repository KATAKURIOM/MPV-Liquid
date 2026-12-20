# MPV Liquid

<p align="center"><img src="image_847bdac3-Photoroom.png" alt="MPV Liquid logo" width="220"></p>

A Windows installer for MPV Liquid. The release archive contains the installer and bundled player files.

## Download

Download **MPV-Liquid.zip** from the [latest release](https://github.com/KATAKURIOM/MPV-Liquid/releases/latest). Extract the ZIP before running the installer.

## Features

- Guided setup with a selectable installation folder.
- Optional desktop shortcut.
- Optional registration for supported audio and video file extensions. Windows opens Default Apps so you can choose associations yourself.
- Option to launch MPV Liquid when setup finishes.
- Uninstall from Windows **Settings > Apps > Installed apps** or the Start menu.
- Keeps the `portable_config` folder when uninstalling unless you explicitly choose to remove it.

## Installation

1. Download `MPV-Liquid.zip` from [Releases](https://github.com/KATAKURIOM/MPV-Liquid/releases/latest).
2. Extract the ZIP to a folder.
3. Open the extracted `MPV Liquid` folder and run `Setup.exe`.
4. Choose the installation folder and configure the optional shortcut and media-registration settings.
5. If you enabled media registration, Windows Default Apps will open. Select MPV Liquid for the formats you want; Windows requires you to make this choice manually.
6. Choose whether to launch MPV Liquid from the setup completion page.

## Uninstalling

Use **Settings > Apps > Installed apps** in Windows, or the MPV Liquid uninstall shortcut in the Start menu. Your `portable_config` folder is preserved unless you explicitly choose to remove it.

## Build notes

This release ZIP is intended for installing MPV Liquid. Although it includes installer source and a build script, it does not include all the player payload and supporting files required to rebuild the installer. `Build-Installer.ps1` expects those files in a surrounding project folder.
