# OpenFlux VIA / Vial Keyboard Extension

OpenFlux SDK v1 device extension for QMK / VIA / Vial custom keyboards over WebHID Raw HID (0xFF60:0x0061).

## Extension Metadata (OpenFlux SDK v1)

- **Repository**: `OpenFlux-Hub/ext-via-keyboard`
- **Extension ID**: `via-keyboard`
- **Type**: `device`
- **Version**: `0.4.0`
- **SDK API Version**: `1`
- **Entry**: `./src/index.js`
- **Permissions**: `webhid`, `storage`, `notify`
- **Provides**: `cap:rgb.live-frame@1`

## Self-Contained Architecture

This repository is a standalone Git repository with zero parent-directory (`../../`) imports.
Shared host dependencies (`react`, `lucide-react`, and `@openflux/ui-kit`) are externalized by
`build-afext.mjs` and resolved at runtime via `globalThis.__ASTRAFLUX_HOST_SHARED__`.

## Build & Verify (Local)

From an OpenFlux-HUB workspace:

```bash
node source/tools/build-afext.mjs ../ext-repos/ext-via-keyboard
```

This compiles `src/index.js` into a single-file ESM `entry.mjs`, runs all 6 `verify-ext.mjs`
compliance gates, and packs a signed or unsigned `.afext` archive.
