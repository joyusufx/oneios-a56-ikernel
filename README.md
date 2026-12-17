# oneios-a56-ikernel

OneiOS iKernel runtime for the Galaxy A56 (iPhone14,7 profile, iOS 27.2.1 / build 24B156), plus the OneOS Android app that carries the A56 profile.

## Downloads

Get the latest app from the [v0.2.2-a56 release](https://github.com/joyusufx/oneios-a56-ikernel/releases/tag/v0.2.2-a56):

| File | Size | SHA-256 |
|---|---|---|
| `OneOS-oneios-a56-full-debug.apk` | 90 MB | `aa1c8159ce76186f5bddbfc3bfee9762a72e243cc9003958286847861464a1d0` |

The runtime package is on the [v0.2.0-a56 release](https://github.com/joyusufx/oneios-a56-ikernel/releases/tag/v0.2.0-a56):

| File | Size | SHA-256 |
|---|---|---|
| `a56-ikernel-runtime-27.2.1.tar.zst` | 110 MB | `73672780057625bb88189c62afff18301281361d8cf8b09dadcbafced5ca72f4` |

`.sha256` files are attached to the releases as well.

## What changed

- v0.2.2: Make iOS image on the A56 fetches Apple's pinned iPhone18,2 24B156 kernelcache first and passes it to `make-image`, fixing the kernelcache hash mismatch with the iPhone14,7 27.2.1 profile (the runtime's 24B156 pairing set is prelinked with the iPhone18,2 kernelcache).
- v0.2.1: The app bundles the Galaxy A56 iPhone14,7 iOS 27.2.1 (24B156) profile and stages its own copy before `make-image`, so the profile is found even when the staged OneiOS runtime (0.1.93 upstream) predates it. The old iOS 16.5 profile is no longer offered on the A56. Make iOS image has a "Use an IPSW on this phone" option that passes a local IPSW as `source`.

## Usage

1. Install `OneOS-oneios-a56-full-debug.apk` on the A56.
2. Unpack the runtime package: `tar --zstd -xf a56-ikernel-runtime-27.2.1.tar.zst` (or let the app unpack it from its assets).
3. Follow the in-app A56 profile flow — device `a56x`, prepared root under `/data/local/tmp/oneios/ikernel/root`, launch via `scripts/oneios_switch.sh`.

Verify a download before flashing: `sha256sum -c OneOS-oneios-a56-full-debug.apk.sha256`.
