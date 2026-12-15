# Steam games: DXVK failure notes

Recorded 2026-10-27 from device tests on October 26–27.

## State during the October tests

Native ARM64 Steam runs in Deck/Big Picture mode in the standalone **Aether
Steam 0.2.4** app. The guest has ARM64 Proton 11, ARM64 Proton Experimental,
Steam Linux Runtime 4, and FEX installed. A working Steam UI and Vulkan cube do
not establish Windows game compatibility.

| Game | Steam app ID | Observed result |
| --- | --- | --- |
| Tiny Combat Arena | 1347550 | Starts ARM64 Proton/ARM64EC/FEX and Unity 2023.2.22f1 after launcher repairs. Fails during Direct3D 11 initialization. The isolated WSI bridge exposes the next blocker: DXVK rejects missing BC texture compression. |
| The Block | 1995590 | Originally exited 127 through the broken launch path. Successful rendering after the common launcher repairs has not been verified. |

## Launch problems already repaired

1. Steam expected `steamrtarm64/steam-launch-wrapper`, but Valve supplied the
   native helper in `linuxarm64/steam-launch-wrapper`. A missing relative link
   is now created; the helper passes an `/usr/bin/true` smoke test.
2. `~/.steam/sdkarm64` pointed to the desktop client directory,
   `~/.local/share/Steam/steamrtarm64`. Its `steamclient.so` fails to load inside
   Steam Linux Runtime 4 because `libnm.so.0` is absent there. The link now targets
   Valve's portable SDK in `~/.local/share/Steam/linuxarm64`, whose DSO loads
   successfully in the same runtime. This resolves the observed Wine Steamworks
   assertion. The launcher migrates only the known old Aether link.

These repairs remove early launcher/SDK failures, but do not solve the graphics
compatibility failures below.

## Graphics failure 1: missing Xlib WSI

The guest's Mesa/Gfxstream 26.2.5 exposes `VK_KHR_xcb_surface` and
`VK_KHR_wayland_surface`, but not `VK_KHR_xlib_surface`, which the bundled Wine
X11 driver needs. Initial DXVK logs report:

```text
DxvkInstance::createInstance: Failed to create Vulkan instance
Failed to initialize DXVK.
```

Tiny Combat Arena's Unity log reports `d3d11: failed to create factory
(80004005)` and a subsequent crash in DXGI.

A nested Weston/pixman test did not supply an alternative game path: neither
installed ARM64 Proton variant contains a Wine Wayland driver. The compositor
started, but Wine reported that no graphics driver could be loaded.

## Graphics failure 2: missing BC texture compression

An experimental ICD adapter implements Xlib surface creation/presentation by
translating to the existing XCB WSI operations on the same native X connection.
It leaves device features and rendering commands unchanged. A native Xlib
`vkcube` selected the Gfxstream GPU and remained running for 18 seconds.

With this adapter enabled only for a bounded Proton probe, DXVK gets past
instance creation and reports the decisive rejection:

```text
DXVK: v2.7.1-498-ga6764047e587178
Build: aarch64 clang 22.1.8
Found device: Virtio-GPU GFXStream (PowerVR C-Series CXTP-48-1536 MC1) (gfxstream 26.2.5)
Skipping: Device does not support required feature 'textureCompressionBC'
DXVK: No adapters found.
Failed to initialize DXVK.
```

The unmodified driver's `vulkaninfo` independently confirms:

```text
apiVersion = 1.4.0
driverName = gfxstream
textureCompressionBC = false
```

**Vulkan 1.4 advertisement alone does not satisfy DXVK's feature requirements.**
The WSI bridge does not implement BC texture decoding. It remains experimental,
is disabled in the installed app, and does not replace the system ICD.

## Next investigation

Establish real BC texture support or decoding/emulation in the graphics path,
alongside working Xlib WSI. Recheck the actual Vulkan features and DXVK adapter
selection before retrying gameplay. BC support may expose further requirements;
it is not yet proof that either game will run.

## Evidence and implementation locations

- Standalone app checkout: `~/src/termux-aether-display`.
- Device results in that checkout are in `docs/results/2026-10-26-steam-display-games.md`.
- The experimental adapter is in `experiments/xlib_xcb_bridge.c` in the same checkout.
- Guest probe logs: `~/.cache/aether-display/runtime-probes/`, especially
  `xlib-bridge/Arena_dxgi.log`; original game logs are under
  `~/.local/share/Steam/logs/` and the game's Proton prefix.

Termux and Shizuku were kept running throughout the investigation. No Vulkan
feature override was applied.
