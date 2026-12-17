# oneios-a56-ikernel

OneiOS iKernel runtime for the Galaxy A56 (iPhone14,7 profile, iOS 27.2.1 / build 24B156), plus the OneOS Android app that carries the A56 profile.

## Downloads

Get everything from the [v0.1.0-a56 release](https://github.com/joyusufx/oneios-a56-ikernel/releases/tag/v0.1.0-a56):

| File | Size | SHA-256 |
|---|---|---|
| `a56-ikernel-runtime-27.2.1.tar.zst` | 110 MB | `8af84e878a15bd70dfe332a5733834bc1ada1de73c1502ce3b488fe865a85aeb` |
| `OneOS-oneios-a56-full-debug.apk` | 84 MB | `ad2c3affa34fc755d2cadbacfa0ff1896ffd37c13facc8ba27f1d592716df59d` |

`.sha256` files are attached to the release as well.

## Usage

1. Install `OneOS-oneios-a56-full-debug.apk` on the A56.
2. Unpack the runtime package: `tar --zstd -xf a56-ikernel-runtime-27.2.1.tar.zst` (or let the app unpack it from its assets).
3. Follow the in-app A56 profile flow — device `a56x`, prepared root under `/data/local/tmp/oneios/ikernel/root`, launch via `scripts/oneios_switch.sh`.

Verify a download before flashing: `sha256sum -c a56-ikernel-runtime-27.2.1.tar.zst.sha256`.
