# RedotSteam

Steam features for Redot 26.2 and 26.3, ported from GodotSteam 4.21.

## Finish setting up

1. Get Steamworks SDK 1.65 from [Valve's partner site](https://partner.steamgames.com/doc/sdk).
2. Copy `redistributable_bin/win64/steam_api64.dll` from the SDK into `addons/godotsteam/win64`.
3. Open the project, turn on **RedotSteam** under **Project > Project Settings > Plugins**, then restart the
   editor.

You can also copy the file with the included script. Run this from your project's folder:

```powershell
powershell -ExecutionPolicy Bypass -File addons/godotsteam/tools/provision_steam_runtime.ps1 -SdkPath <SDK folder> -AddonPath addons/godotsteam
```

If you built the addon for Linux, add `-Target linux-x86_64` or `-Target linux-arm64`.

Instructions, source code, and updates: <https://github.com/thomasmathis42/redot-steam>

RedotSteam uses the MIT license in `LICENSE.txt`. The Steamworks SDK belongs to Valve and isn't included.
