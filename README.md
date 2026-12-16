# Nema Desktop

**Nema Desktop Environment – Complete Desktop Installation**

Nema Desktop is a lightweight desktop environment built around IceWM and a collection of dedicated Nema applications.

The `nema-desktop` package is a meta-package designed to simplify installation by installing the core desktop components and their required dependencies through a single package.

## Features

- **IceWM:** Lightweight window manager.
- **Picom:** Window compositing.
- **Dunst:** Desktop notifications.
- **NetworkManager Applet:** Network connection management.
- **Nema Panel:** Native desktop panel.
- **Nema Start:** Nema application menu and start interface.
- **Nema Wallpaper:** Desktop wallpaper management.

## Installation

Make sure the Helwan Linux repository is enabled and synchronized.

Install the complete Nema Desktop environment:

```bash
sudo pacman -Syu nema-desktop
```

Pacman automatically installs all packages listed as dependencies.

## Package Structure

The meta-package does not contain the desktop applications themselves. Instead, it declares dependencies on the individual packages required to install Nema Desktop.

This approach makes installation, upgrades, and package management easier through the native Arch Linux package manager.

## Design Philosophy

Nema aims to provide a lightweight, practical, and integrated desktop experience.

It combines the stability and simplicity of established Linux components with dedicated Nema applications.

## Project

- GitHub: https://github.com/nema-desktop/nema-desktop
- Maintainer: Saeed Badreldin

## License

GPL-3.0-or-later
