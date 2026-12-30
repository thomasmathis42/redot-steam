# RedotSteam

**Add Steam features to your Redot game: achievements, friends, lobbies, multiplayer, cloud saves, and more.**

RedotSteam is a port of [GodotSteam](https://codeberg.org/godotsteam/godotsteam) 4.21 by GP Garcia and
contributors. It works with Redot 26.2 and 26.3 on Windows, and keeps the original's class, method, and signal
names.

The current version is `4.21-redot26.2.1-alpha.1`. This is an early version, so try it in a test project first.

## Features

- **Steam features from GDScript:** achievements, stats, friends, lobbies, leaderboards, Workshop, Steam Input,
  and the rest of the GodotSteam API.
- **Multiplayer over Steam:** use `SteamMultiplayerPeer` with Redot's built-in multiplayer.
- **Help in the editor:** every class is documented in Redot's built-in help.

The [GodotSteam documentation](https://godotsteam.com/) covers how to use all of these. It's written for Godot,
so follow the steps below for setup.

## Install on Windows

You need 64-bit Windows, the Steam app, and Steamworks SDK 1.65. The SDK is free from
[Valve's partner site](https://partner.steamgames.com/doc/sdk), but you need a Steamworks account. It isn't
included here because Valve has its own terms for it.

1. Close Redot.
2. Get the ZIP from the [Releases page](https://github.com/thomasmathis42/redot-steam/releases).
3. Extract it into your project's folder, so you end up with `addons/godotsteam`.
4. From the Steamworks SDK, copy `redistributable_bin/win64/steam_api64.dll` into `addons/godotsteam/win64`.
5. Open the project, turn on **RedotSteam** under **Project > Project Settings > Plugins**, then restart the
   editor.

If Redot says it can't load the addon, check that `steam_api64.dll` is in the right folder.

## Connect to Steam

Open Steam and sign in, then add this script to a node in your first scene:

```gdscript
extends Node


func _ready() -> void:
    var result: Dictionary = Steam.steamInitEx(480, true)
    if result["status"] != Steam.STEAM_API_INIT_RESULT_OK:
        push_error("Steam didn't start: %s" % result["verbal"])
        return

    print("Signed in as ", Steam.getPersonaName())
```

`480` is Valve's test app, Spacewar, so Steam shows you as playing that. Replace it with your own App ID when you
have one. The `true` tells RedotSteam to handle Steam's messages for you, so you don't need to call
`Steam.run_callbacks()` yourself.

## Linux and other systems

There's no ready-made download for Linux yet, but you can [build it yourself](docs/BUILDING.md) for 64-bit PCs or
ARM. macOS and Android haven't been tested.

## What's tested

On Windows, the automated tests start the addon in Redot 26.2 and 26.3, connect to Steam with the test app, and
shut down again. Other tests check the multiplayer code without connecting to Steam, and compare the API with
GodotSteam's.

Not tested yet:

- Multiplayer between two Steam accounts
- Features that need your own Steam app, such as achievements and cloud saves
- Exported games
- Linux with Redot 26.3

Redot 26.3 can report errors or crash as it closes after importing a project from the command line. This also
happens without RedotSteam.

## Differences from GodotSteam

The multiplayer code has extra limits to protect players from bad or oversized messages. See
[docs/DIFFERENCES.md](docs/DIFFERENCES.md) for the full list and the settings that go with them.

## Credits and licenses

GodotSteam was created by GP Garcia, Chris Ridenour, and
[contributors](https://godotsteam.com/contribute/contributors/). This port isn't affiliated with or endorsed by
them, Valve, or Redot Engine.

RedotSteam uses the [MIT license](license.md), the same as GodotSteam. The Steamworks SDK belongs to Valve. See
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for details, [UPSTREAM_README.md](UPSTREAM_README.md) for
GodotSteam's own README, and [UPSTREAM_LOCK.md](UPSTREAM_LOCK.md) for the exact versions used.
