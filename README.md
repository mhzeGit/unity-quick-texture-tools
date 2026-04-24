# Unity Quick Texture Tools

Unity Quick Texture Tools is a lightweight editor package for common texture-processing workflows.

## Features

- Invert RGB channels for one or more textures
- Build a Unity mask map from metallic/AO/detail/roughness inputs
- Flip normal-map green (Y) channel
- Whiten RGB while preserving alpha
- Process textures from a dedicated window or right-click context menu

## Installation

### Local package

1. Place `unity-quick-texture-tools` inside your Unity project's `Packages` folder.
2. Open Unity. The package is discovered automatically.

### Git URL package

1. Open `Window > Package Manager`.
2. Click `+ > Add package from git URL...`.
3. Enter your repository URL that contains this package.

## Usage

- Open from `Tools/Unity Quick Texture Tools`
- Or right-click textures in the Project window and use `Unity Quick Texture Tools`

## Notes

- Source textures may be made readable temporarily while processing.
- Outputs are written as new PNG files and never overwrite the original texture.
