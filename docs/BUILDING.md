# Build from source

## What you need

- Git, Python 3, and SCons 4 (`python -m pip install scons`)
- A C++ compiler
- Steamworks SDK 1.65 from [Valve's partner site](https://partner.steamgames.com/doc/sdk)

## Get the source

```bash
git clone --recurse-submodules https://github.com/thomasmathis42/redot-steam.git
cd redot-steam
```

In the commands below, replace `<SDK>` with your Steamworks SDK folder. It's the one that contains `public` and
`redistributable_bin`.

The build uses the Redot 26.2 API files in `redot-api/26.2` for both 26.2 and 26.3. Don't replace them with files
from 26.3, because the C++ bindings don't support 26.3's new `Struct` type.

## Windows

```powershell
./scripts/build_windows.ps1 -Target template_debug -SdkPath <SDK>
./scripts/build_windows.ps1 -Target template_release -SdkPath <SDK>
```

The editor uses `template_debug`, and exported games use `template_release`. The addon is saved in
`bin/addons/godotsteam`.

To copy `steam_api64.dll` into it for testing, add `-IncludeSteamRuntime`. Don't share a build made this way
without checking Valve's terms.

## Linux

```bash
STEAMWORKS_SDK_PATH=<SDK> ARCH=x86_64 TARGET=template_debug ./scripts/build_linux.sh
STEAMWORKS_SDK_PATH=<SDK> ARCH=x86_64 TARGET=template_release ./scripts/build_linux.sh
```

For ARM, use `ARCH=arm64`.

You can also build the ARM version with Docker on another system. Put the SDK in `godotsteam/sdk`, then run:

```bash
docker build -f scripts/Dockerfile.linux-cross-arm64 -t redotsteam-linux-cross-arm64:26.2 .
docker run --rm -v "$PWD:/src" -w /src redotsteam-linux-cross-arm64:26.2 bash -lc \
  'STEAMWORKS_SDK_PATH=godotsteam/sdk TARGET=template_release JOBS=8 bash scripts/build_linux_arm64_cross.sh'
```

## Test

These checks don't need the Steamworks SDK. The ones in `tests/native` need a C++ compiler.

```bash
python scripts/generate_parity_inventory.py --check
python scripts/verify_port.py
python -m unittest discover -s tests/scripts
python tests/test_signal_contracts.py
python tests/native/run_tests.py
python tests/native/test_lane_bounds.py
python tests/native/test_core_wrappers.py
python tests/native/test_core_buffers.py
python tests/native/test_ugc_user.py
python tests/native/test_lifecycle.py
```

To test a finished build in Redot, see [tests/editor_import/README.md](../tests/editor_import/README.md).

## Make the ZIP

```powershell
./scripts/package_addon.ps1 -Version <version>
```

The ZIP is saved in `artifacts/packages`. Valve's files are left out. To check a ZIP that only has the Windows
files:

```bash
python scripts/verify_package.py <ZIP> --targets windows-x86_64
```
