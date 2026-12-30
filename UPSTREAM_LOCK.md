# Versions used

| Component | Version |
| --- | --- |
| [GodotSteam](https://codeberg.org/godotsteam/godotsteam) | 4.21, `gdextension` branch, commit `8e0b976d0ae02a23c35daecf32c6b7bfeba0da08` |
| [redot-cpp](https://github.com/thomasmathis42/redot-cpp) | `ec9ba8da3870ce786aa9e536f40aa93fbaaae362`, in the `godot-cpp` folder |
| Steamworks SDK | 1.65, supplied by you |
| Redot 26.2 | `26.2.stable.official.4f5b14aba` |
| Redot 26.3 | `26.3.stable.official.85e520394` |

## Redot API files

The build uses these files from Redot 26.2 for both 26.2 and 26.3:

| File | SHA-256 |
| --- | --- |
| `redot-api/26.2/extension_api.json` | `177E7796166929B2193C9CCE2FD32F59601A0147D0D1E7FE904B94E8F69F6577` |
| `redot-api/26.2/gdextension_interface.h` | `4CD695E86B92E2BF4E60BBE19CE137FAF41205DA1CF94F29E069AFEC0F7BF320` |

Checksums for the Steamworks SDK folders are in [scripts/sdk-input-lock.json](scripts/sdk-input-lock.json).
