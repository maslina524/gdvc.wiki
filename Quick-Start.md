# Quick Start
## 1. Install Gdvc

Download the installer and run it as administrator (sudo).
The installer will automatically find the latest release, install it, and add the directory to the Path.

**PowerShell**
```bash
irm https://raw.githubusercontent.com/maslina524/gdvc/main/install.ps1 | iex
```

**Python (MacOs)**
```bash
curl -fsSL https://raw.githubusercontent.com/maslina524/gdvc/main/install.py | sudo python3
```

After installation, restart the terminal and check if Gdvc has been installed:
```bash
gdvc --version
```

## 2. Install WSLiveEditor

Gdvc uses the [WSLiveEditor](https://geode-sdk.org/mods/iandyhd3.wsliveeditor) mod for convenient interaction with the game editor. Install [Geode Mod Loader](https://geode-sdk.org/), then install [WSLiveEditor](https://geode-sdk.org/mods/iandyhd3.wsliveeditor) inside it, and restart Geometry Dash.

Each subcommand of Gdvc requires WSLiveEditor and an open level editor in which the changes will take place.

## 3. Getting started

Create or open an existing level and initialize it for Gdvc
```bash
gdvc init
```

---

If you have done everything correctly and encountered no errors, you can proceed to fully use Gdvc. To do so, read the documentation for all subcommands; only a basic understanding of what each one does is sufficient.

If you need help or documentation while using it, you can use:
```bash
gdvc help [subcommand]
```