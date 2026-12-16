# ShizukuPlus compatibility and capability audit

This audit covers the October 31, 2026 device tests and the source revisions
listed below. For current launcher setup, see [ShizukuPlus and manager selection](RISH.md#shizukuplus-and-manager-selection).

## Confirmed installation issue

The tested drop-in APK was validly signed, package `moe.shizuku.privileged.api`, version
`Shizuku+ 13.7.0.r3157` / code 3157. Its SHA-256 is
`024e8ecab7251ffbd62fc439109e95e5dcc855a89ad5f1dca8307a5597da13a7`.

Stock Shizuku `13.6.0.r1086.2650830c` remained installed in a different Android
profile after removal from the primary profile. Android checks signing
compatibility across profiles. The two APKs had different certificates.

| Package/build | Certificate SHA-256 |
| --- | --- |
| Retained stock Shizuku | `268b5590e868fb08bae7e0ac413564cd1ff88f5ccff74af9dbd0dc918e30db30` |
| Supplied drop-in and installed normal Plus | `317c5ecad91285fc0f3cfd2c91775825d57541a6db253e94b15413264d055b80` |

This signing conflict prevents the drop-in from replacing the retained stock
package, including when installing for the primary profile. The APK verifier also reports no
signing-certificate rotation lineage. The original installer error was
not retained in logcat; this diagnosis comes from package/user/signature evidence.
No uninstall or replacement was attempted. Removing stock from another profile
would affect its data and grants there; native Plus support avoids needing that
migration for Aether.

The normal Plus package `af.shizuku.plus.api` (r3157) worked alongside the
retained stock package. Its server reported UID 2000, `u:r:shell:s0`, API version 13.

## Compatibility changes in source

Termux and API retain stock Shizuku SDK 13.1.5 and recognize both manager package
IDs through explicit package visibility. Cold Binder requests target supported
current-user managers and authenticate each callback against that manager's
resolved UID. An idle manager's null reply cannot cancel another live manager;
duplicate, stale and timed-out responses are ignored. Normal SDK attachment and
permission checks still apply.

API's Request flow can discover Plus after a cold start; permission dialogs wait
until the Activity is resumed. Status reports include installed manager packages
and, when authorized, server version, service UID and SELinux context.

The standalone Steam/probe app has the same manager discovery and package
visibility support. Steam launch/Retry and probe Connect attach through the
existing SDK; Activity destruction cancels discovery and permission continuation
waits for the foreground. Its session service, audio and display transport are
unchanged. Its missing-Binder recovery view can open either installed manager.

The bundled launcher retains the original stock DEX and adds the unmodified
Plus DEX from the supplied APK. Its SHA-256 is
`912a45605c8a6cce5f177a274fe5ef7563338a97585509ee551cfa55f4724a4d`.
It matched the separately tested Plus loader. See the [bundled loader notice](../app/src/main/assets/rish/NOTICE).

Startup preserves a manager selected by a verified discovery response while it
remains installed. Without a retained choice, discovery prefers Plus. The
manager's application class distinguishes the Plus drop-in from vanilla stock.
An explicit `RISH_BACKEND=stock` or `RISH_BACKEND=plus` overrides loader selection.
User commands are never retried with another backend after failure. The upstream
Plus loader itself prefers installed `af.shizuku.plus.api`; arbitrary switching
between simultaneously installed Plus flavors has not been device-validated.

## Useful integration candidates

| Candidate | Value and limit |
| --- | --- |
| Provider/capability diagnostics | Most useful first: real UID/context, manager identity, feature-disabled and unavailable outcomes. An enabled setting is not proof of a working backend. |
| Binary-safe storage proxy | PFD-based transfers for shell-readable files, APKs, and debuggable Aether artifacts. Validate paths, ownership and requested access mode. |
| Server/client/lifecycle statistics | Useful for connection diagnosis without changing privileges or global device settings. |
| Detached background processes | Explicitly bounded jobs can outlive their initiating client, with retained stop handles. This does not automatically change Aether's UserService ownership. |
| Optional UI/window controls | Structured automation and targeted desktop integration where the platform actually supports the operation. |

## Authority, lifetime and startup

| Feature | Reviewed behavior |
| --- | --- |
| Stock API / rish / UserServices | Core compatibility works with the current shell server. Native package discovery and cold reconnection were the immediate Aether gaps. |
| Dhizuku | Shares Device Owner management permissions with authorized apps. Requires appropriate provisioning/relay behavior; sharing a raw Device Policy Binder does not itself make another UID the owner. Activation has account/provisioning constraints and was not attempted. |
| SU bridge / root compatibility | Some operations map to real shell/framework calls; others use synthetic success, simulated Magisk identity, mocked policy injection or shadow files. These do not create root authority. SU bridge was disabled in the device check. |
| Detached processes | `SHIZUKU_DETACHED=1`, `SHIZUKU_DETACH=1`, or leading `nohup`/`setsid` omit the client-death token in `newProcessInternal`. This affects remote processes, not UserService lifetime automatically. |
| Local ADB proxy | Loopback port 15555 implements an ADB subset (CNXN/AUTH/key consent and `OPEN shell:`), not full ADB transport/flow control. It requires an already-running Shizuku server, so it cannot bootstrap a stopped server. |

Sources: [Dhizuku](https://github.com/iamr0s/Dhizuku#activation-tutorial),
[Plus Dhizuku provider](https://github.com/thejaustin/ShizukuPlus/blob/82706fab604de910454b66d8dca524ea1b0106ab/manager/src/main/java/af/shizuku/manager/DhizukuProvider.kt),
[server command handling](https://github.com/thejaustin/ShizukuPlus/blob/82706fab604de910454b66d8dca524ea1b0106ab/server/src/main/java/rikka/shizuku/server/ShizukuService.java),
[detached-process implementation](https://github.com/thejaustin/ShizukuPlus-API/blob/e7d1773f8800daf1f39193965d26944cf31f3e98/server-shared/src/main/java/rikka/shizuku/server/Service.java#L407),
[ADB subset handler](https://github.com/thejaustin/ShizukuPlus/blob/82706fab604de910454b66d8dca524ea1b0106ab/manager/src/main/java/af/shizuku/manager/adb/FakeAdbClientHandler.kt).

## VM, storage and intelligence

| Feature | Reviewed behavior |
| --- | --- |
| AVF VM manager | Incomplete. `list()` returns its in-memory `vmCache`, or empty on unavailable backend. It looks for service `virtualmachine` and `VirtualMachineManager$Stub`; `buildVmConfig()` returns null. The device's `virtualmachine` service lookup failed. This is not an inventory of Aether/Android Linux Terminal VMs. |
| Storage proxy | Real file/PFD operations constrained by server DAC/SELinux. `/data/app` metadata was readable in the device test. Private app data can fall back to `run-as` only for debuggable apps. Its private-path open fallback is a read pipe even when write mode was requested. |
| UI automation / AICore bridge | Input, hierarchy, pixel and capture calls use a registered manager bridge or shell/reflection fallbacks. Platform/feature-gated. Some text fallback paths report true without checking the subprocess exit code. |
| NPU / intelligence | `scheduleNPULoad()` explicitly returns `success=false`, `reason=not_supported`. `getSystemContext()` hardcodes `npu_available=true`, so that flag is not capability detection. Memory/client/uptime statistics are concrete. |

Sources: [VM manager](https://github.com/thejaustin/ShizukuPlus/blob/82706fab604de910454b66d8dca524ea1b0106ab/server/src/main/java/rikka/shizuku/server/VirtualMachineManagerImpl.kt#L261),
[storage proxy](https://github.com/thejaustin/ShizukuPlus/blob/82706fab604de910454b66d8dca524ea1b0106ab/server/src/main/java/rikka/shizuku/server/StorageProxyImpl.kt),
[AICore implementation](https://github.com/thejaustin/ShizukuPlus/blob/82706fab604de910454b66d8dca524ea1b0106ab/server/src/main/java/rikka/shizuku/server/AICorePlusImpl.kt#L62).
The real Android Linux Terminal app is in
[AOSP TerminalApp](https://android.googlesource.com/platform/packages/modules/Virtualization/+/refs/heads/main/android/TerminalApp/).

## Window, process, package and network controls

| Feature | Reviewed behavior |
| --- | --- |
| Window Manager Plus | Hidden APIs and setting fallbacks for resizing, bubbles and always-on-top. `pinToRegion` can fall back to `am task lock` (task pinning, not resize); a bubble fallback only logs. |
| Display tuner | Host display size/density and Binder controls. This does not add guest GPU features or acceleration. |
| Process/activity manager | Force-stop, standby buckets, disable/suspend-based freezing, limits, and cache/data clearing use existing shell/framework authority. |
| Package governor / AppOps | Real package and permission operations; `elevateApp()` limits the target to the caller and attempts development permissions/AppOps. Several fallback commands hardcode user 0. |
| Network / DNS governor | Private DNS uses global settings. On SDK >=29 its blocking method uses policy 4, incorrectly labelled reject-all; AOSP defines 4 as `POLICY_ALLOW_METERED_BACKGROUND`. Its nonzero-policy readback can then falsely report a block. No network settings were changed. |

Sources: [window controls](https://github.com/thejaustin/ShizukuPlus/blob/82706fab604de910454b66d8dca524ea1b0106ab/server/src/main/java/rikka/shizuku/server/WindowManagerPlusImpl.kt),
[network mapping](https://github.com/thejaustin/ShizukuPlus/blob/82706fab604de910454b66d8dca524ea1b0106ab/server/src/main/java/rikka/shizuku/server/NetworkGovernorPlusImpl.kt#L62),
[AOSP policy constants](https://github.com/aosp-mirror/platform_frameworks_base/blob/master/core/java/android/net/NetworkPolicyManager.java#L85).

## Other interfaces and manager features

| Feature | Reviewed behavior |
| --- | --- |
| Overlays/theming | Some real overlay/fabrication operations. `prepareShadowMount()` reports mock success without creating OverlayFS; a Samsung-specific theme path is a no-op success on other vendors. |
| Device / status-bar controls | Settings, `svc`, `cmd statusbar`, audio and Binder wrappers, including reboot/radios/rotation/timeout/tiles. No additional Unix authority. |
| Inspector / privileged data source | Potentially useful Aether-scoped logs, dumpsys, proc/FD and provider diagnostics within shell/platform limits. Sensitive-data and keyguard endpoints were not exercised. |
| Backup / restore / APK patcher | APK/external-data/settings workflows exist, but private app-data backup/restore explicitly return null/false on SDK >=32. APK patching can re-sign and uninstall/reinstall apps, so it was not used on live shared-UID Aether components. |
| Continuity / manager UI | Handoff reflects methods on a raw Binder and can fall back to a setting-based device list; `handoff` service was absent here. Themes, gestures, bulk management, guides, logs, profiles, Tasker/Locale hooks, watchdog/doctor and tiles improve operation rather than privileges. |

Sources: [overlay implementation](https://github.com/thejaustin/ShizukuPlus/blob/82706fab604de910454b66d8dca524ea1b0106ab/server/src/main/java/rikka/shizuku/server/OverlayManagerPlusImpl.kt#L483),
[backup guards](https://github.com/thejaustin/ShizukuPlus/blob/82706fab604de910454b66d8dca524ea1b0106ab/server/src/main/java/rikka/shizuku/server/BackupRestorePlusImpl.kt#L248),
[continuity implementation](https://github.com/thejaustin/ShizukuPlus/blob/82706fab604de910454b66d8dca524ea1b0106ab/server/src/main/java/rikka/shizuku/server/ContinuityBridgeImpl.kt).

## Verification and deployment boundary

The review used ShizukuPlus revision
`82706fab604de910454b66d8dca524ea1b0106ab` and its API revision
`e7d1773f8800daf1f39193965d26944cf31f3e98`. Source findings are distinguished above
from the explicitly described read-only device checks. No demonstrated feature
raises this server above UID 2000 or resolves the GPU BC-texture limitation.

| Validation | Result |
| --- | --- |
| Bundled launcher dispatch | 7 tests passed; stock/Plus, quoting, override, writable/missing DEX and no command retry. |
| API production discovery helper | 98 JVM boundary checks passed, including disabled-manager presence and an empty Parcel. |
| API Activity lifecycle | 22 controlled-boundary checks passed, including pending requests across recreation and deferred consent. |
| Root production discovery logic | 55 JVM boundary checks passed, including an empty Parcel followed by a valid reply. |
| Real installer backend/file policy | 16 checks passed. |
| Java SDK compilation | Changed root/API classes compile against actual Android 37.2 and stock Shizuku 13.1.5; app-owned process/AIDL/logging boundaries were stubbed where necessary. All standalone-app Java/resources also pass its native `--check-java` build, with original host assets unchanged. |

The existing full Robolectric/native Gradle path was not completed on Termux:
after selecting installed Build Tools 37/native aapt2/NDK 30 and disabling the
unrelated runtime packaging task for unit tests, SDK `aidl` is still an x86-64
host executable. Logs and reproducible focused validation artifacts are under
`build/shizukuplus-audit/` and the API repository's
`build/shizukuplus-validation/`.

GitHub CI subsequently passed the app's full test and build jobs and the API's
unit-test/build job for [app PR #23](https://github.com/wallentx/termux-aether-app/pull/23)
and [API PR #6](https://github.com/wallentx/termux-aether-api/pull/6). The
standalone Steam/probe helper passed 92 controlled-boundary checks and its Java
and resources compiled against Android 37.2; its newer Activity changes have not
been device-tested.

The audit involved no APK installations, profile removals, or restarts of the
running server or shared-UID Aether apps.
