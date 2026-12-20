# Better Unlock Info (Geode v6.1.0 Fork)

> **Unofficial fork** updated for **Geode v6.1.0** and **Geometry Dash 2.2091** by **[waolth](https://github.com/waolth)**.
>
> All credit for the original mod goes to **Rynat** ([Rynat86/Better-Unlock-Info](https://github.com/Rynat86/Better-Unlock-Info)).

Shows detailed unlock requirements and progress for icons, colors, and items in the garage and shops.

## What's Changed in This Fork

- Updated for **Geometry Dash 2.2091** and **Geode v6.1.0**.
- Migrated JSON resource loading to `file::readJson` (`asp::fs::Path`), updated `WebRequest::timeout` to `asp::Duration`, and added 2.2091 `ProfilePage` safety guards.
- Built as a single multi-platform `.geode` package.

## Compatibility

- **Geometry Dash**: `2.2091`
- **Geode**: `v6.1.0`
- **Supported Platforms**: Windows, macOS (Apple Silicon & Intel), Android (32-bit & 64-bit) *(iOS unavailable: `GJStoreItem::create` is missing from Geode 6.1.0 iOS bindings)*

## Dependencies

Make sure these mods are installed from the Geode Index:
- `geode.node-ids` (`>=1.25.1` on the Geode Index)

## Installation (All Platforms)

The single `waolth.better_unlock_info.geode` file in [Releases](https://github.com/waolth/Better-Unlock-Info-2.2091/releases/latest) contains binaries for all supported platforms.

Before installing on any platform:
1. Make sure you have **Geometry Dash 2.2091** and **Geode v6.1.0+** installed.
2. Download `waolth.better_unlock_info.geode` from the [Releases](https://github.com/waolth/Better-Unlock-Info-2.2091/releases/latest) page.
3. Remove any older `rynat.better_unlock_info.geode` from your Geode `mods` folder to avoid duplicate hooks or conflicts.

### Windows
1. Copy `waolth.better_unlock_info.geode` into your Geode mods folder:
   ```text
   C:\Program Files (x86)\Steam\steamapps\common\Geometry Dash\geode\mods\
   ```
2. Launch (or restart) Geometry Dash.

### macOS (Apple Silicon & Intel)
1. Open Geode in-game and click **Open Mods Folder** (or open `~/Library/Application Support/Steam/steamapps/common/Geometry Dash/Geometry Dash.app/Contents/geode/mods/`).
2. Drop `waolth.better_unlock_info.geode` into that folder and restart Geometry Dash.

### Android (32-bit & 64-bit)
1. Open the Geode Launcher, go to **Installed -> Install from File**, and select `waolth.better_unlock_info.geode` (or copy it into `Android/media/com.geode.launcher/game/geode/mods/`).
2. Restart Geometry Dash.

## Building from Source

Make sure you have the [Geode CLI](https://docs.geode-sdk.org/getting-started/geode-cli/) and **Geode SDK v6.1.0** installed, then run:

```bash
geode build
```

## Issues

For bugs related to this fork, please open an issue on [waolth/Better-Unlock-Info-2.2091/issues](https://github.com/waolth/Better-Unlock-Info-2.2091/issues).

## Credits

- **Original Author**: **Rynat** - [Rynat86/Better-Unlock-Info](https://github.com/Rynat86/Better-Unlock-Info)
- **Geode v6.1.0 / GD 2.2091 Fork Maintainer**: **[waolth](https://github.com/waolth)**
- Built with the [Geode SDK](https://geode-sdk.org/)
