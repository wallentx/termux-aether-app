# AVF lifecycle, hibernation, and display experiments - October 19, 2026

This note records three related Android Virtualization Framework (AVF)
investigations performed on October 19. It is a retained summary of the captured
evidence, not a current feature description or a promise of supported restore.

## Outcome

The normal Aether lifecycle benchmark completed three paired cold-start and
suspend/resume SQLite workloads. The median time until the verified workload
result was available was 11.688 seconds cold and 3.102 seconds after a
10-second suspend: a 3.77x ratio, or 8.586 seconds saved at that endpoint.

Separately, a deliberately small, isolated guest completed one Linux disk
hibernation cycle. A new crosvm process restored the old guest's RAM state and
verified it. That proves feasibility for this configuration only. It does not
make hibernation an Aether feature, establish a speedup, or demonstrate reliable
restore for the normal VM.

Native crosvm snapshot/restore remains blocked for the installed Android API and
for the normal configuration's upstream device support. Guest hibernation is a
different mechanism with different constraints.

## Environment and scope

The phone reported Android 17, SDK 37, fingerprint
`google/kodiak_beta/kodiak:17/DP11.260918.005/16443917:user/release-keys`.
The installed Aether API version was `0.53.0+28da462`.

| Experiment | VM shape | Result | What it establishes |
| --- | --- | --- | --- |
| Lifecycle benchmark | Normal primary VM: systemd, gfxstream, 8 GiB ceiling | Three 10-second pairs and one 60-second resume passed | Resume can return a verified SQLite workload faster than a new boot in these trials |
| Snapshot investigation | Read-only platform and source inspection | Blocked | No usable Android API launcher surface for crosvm snapshot/restore |
| Guest hibernation proof | Disposable clone: Bash PID 1, 1 GiB, 1 vCPU, no GPU or shared folder | One save/poweroff/restore cycle passed | A new crosvm can resume a saved Linux guest with a paired root and swap image |

The first and third rows are not comparable performance measurements. The
primary VM uses systemd, gfxstream, an 8 GiB guest-memory ceiling, shared
storage, and the normal userspace network path. The prototype uses Bash as PID
1, one vCPU, a 1 GiB ceiling, no graphics, and no shared folder.

No APK, source, persistent Aether configuration, or screen-lock setting changed.
The normal production VM was cleanly stopped before and after the isolated
prototype; it had zero sessions and zero SSH connections. No Termux process was
stopped or restarted. Future work that could kill or restart Termux requires
confirmation first.

## Normal lifecycle benchmark

Each trial created a fresh private SQLite database, inserted 1,000,000 orders
and 10,000 customers, built two indexes, committed with `synchronous=FULL` and
`journal_mode=DELETE`, ran an indexed join/aggregation report, and ran
`quick_check`. Each database was 43,843,584 bytes. Row counts and sums were
checked against independent Python expectations.

The result endpoint is `BENCH_DONE`: the verified database result is available.
It deliberately excludes launcher shutdown and suspend-cleanup time. Therefore
the `DONE` timings must not be read as complete VM-lifecycle timings.

| Pair | Cold result, s | Resumed result, s | Suspend interval |
| ---: | ---: | ---: | ---: |
| 1 | 11.688 | 4.394 | 10 s |
| 2 | 11.724 | 2.050 | 10 s |
| 3 | 9.855 | 3.102 | 10 s |
| Median | 11.688 | 3.102 | 10 s |

The independent median start-to-work measurements were 10.423 seconds cold and
2.014 seconds resumed. Independent median guest-work measurements were 1.300
and 1.090 seconds. Do not add independently calculated medians into an exact
timeline.

One additional 60-second idle test passed and produced a resumed result in
3.224 seconds. Within every pair, the boot ID and CID were preserved across
suspend/resume; new cold trials had new boot IDs.

Available suspended-VM memory samples included the main crosvm process:
809,188 KiB (790.2 MiB) in a primary suspended sample and 783,212 KiB
(764.9 MiB) during the 60-second idle test. RSS is neither total nor unique host
memory, and unmatched process samples are unavailable, not zero. The 8 GiB value
is a configured ceiling, not a measured allocation.

### Reliability limit

An earlier preflight resume failed with an SSH connection reset. The guest log
contained an RCU stall at guest uptime 86.071302 and scheduler DL replenish lag
at 99.895026; the guest subsequently shut down cleanly. The failure layer and
root cause remain unresolved. Later short and 60-second resumes passed, but
this is not evidence that all idle durations or device loads resume reliably.

Cold runs also preceded resumed runs in each pair, Android storage caches were
not made cold, CPU/thermal/system load was uncontrolled, applications started
freshly for each workload, and no GPU workload or disk-backed snapshot restore
was exercised.

## Why native crosvm snapshots are not available

The installed AVF API exposes VM suspend, resume, and ballooning, but not
snapshot, restore, or swap. `vm help` and `vm run --help` similarly provided no
snapshot or restore operation. The AVF manager owns the private crosvm control
socket; adding an Aether-side method cannot expose an absent platform operation.

The inspected framework artifacts were:

| Artifact | SHA-256 |
| --- | --- |
| `framework-virtualization.jar` | `9757d535867a2ebd7fd8b59e2923cc899e9b8252fa177068b0d0426a921d8806` |
| `service-virtualization.jar` | `2b3916f9514120eab285d02152461b1f068b5cf45019f8b955eb53ea019d347c` |

Upstream crosvm source at `e1f86d3c8e3dc8b9861c9fc943b6a046f9e67127` has
some ARM64 vCPU and VGICv3 state support, but rejects VGIC ITS. Its virtio-fs
snapshot/restore path explicitly reports not implemented. GPU save/restore fully
supports only the 2D backend; 3D/gfxstream is still incomplete. Async
virtio-blk flushes queues but does not version or copy the backing disk, and
vsock restore resets transport, so existing connections are not preserved.
Guest memory is restored eagerly rather than through lazy demand loading.

Those constraints independently rule out treating native snapshot/restore as a
solution for the current gfxstream plus virtio-fs primary VM, even apart from
the absent Android API surface.

Relevant source references inspected during the investigation:

- [AVF VM interface](https://android.googlesource.com/platform/packages/modules/Virtualization/+/refs/heads/main/android/virtualizationservice/aidl/android/system/virtualizationservice/IVirtualMachine.aidl).
- [Manager-owned crosvm control socket](https://android.googlesource.com/platform/packages/modules/Virtualization/+/13a956abf89b8e7856eff3dc114805e20e993a4d/virtualizationservice/src/crosvm.rs).
- [Snapshot support status](https://github.com/google/crosvm/blob/e1f86d3c8e3dc8b9861c9fc943b6a046f9e67127/docs/book/src/architecture/snapshotting.md).
- [Virtio-fs snapshot implementation](https://github.com/google/crosvm/blob/e1f86d3c8e3dc8b9861c9fc943b6a046f9e67127/devices/device_virtio_fs/src/vhost_user.rs).
- [GPU support limits](https://github.com/google/crosvm/blob/e1f86d3c8e3dc8b9861c9fc943b6a046f9e67127/devices/src/virtio/gpu/virtio_gpu.rs) and [guest-memory serialization](https://github.com/google/crosvm/blob/e1f86d3c8e3dc8b9861c9fc943b6a046f9e67127/vm_memory/src/guest_memory.rs).

## Isolated Linux guest-hibernation proof

The prototype used the same configuration for its cold and restore boots:

```text
kernel version: 6.18.52-droiddeck-avf
kernel SHA-256: 2d919d0a0b072813dac85debd009f346db8500ec76038ee3bf1e27b342c8a71c
params: console=hvc0 root=/dev/vda rw rootwait resume=/dev/vdc resumewait init=/bin/bash panic=-1
raw launch: vm run --console-in /proc/self/fd/0 --name aether-hib-probe vm.json
console_input_device: hvc0
memory_mib: 1024
cpu_topology: one_cpu
protected: false
platform_version: ~1.0
```

The disk mapping was fixed: `/dev/vda` was the writable disposable root clone,
`/dev/vdb` a read-only 4,096-byte key seed, and `/dev/vdc` a writable 2 GiB swap
and resume image. The root and swap image were treated as a single generation:
neither guest disk was modified between hibernation and restore. AVF's default
virtio-vsock device remained present, but the proof did not use it; it used the
`hvc0` console only. The restored VM received a new CID, which is expected.

The first crosvm had PID 18442 and CID 2088. It requested Linux disk hibernation,
wrote an `S1SUSPEND` signature to the dedicated swap image, and exited cleanly.
The second crosvm had PID 18656 and CID 2089. It returned from the original
hibernation system call, rather than re-running probe preparation.

Continuity required all of the following:

- The original RAM-only nonce, boot ID, Bash PID 1 identity, and 64 MiB tmpfs
  payload SHA-256 were unchanged.
- SQLite retained 1,000,000 rows with sum 500000500000 and `quick_check=ok`.
- A new durable row committed after restore, yielding 1,000,001 rows and sum
  500001500001 with `quick_check=ok` again.
- No nonce, payload, or initialization step was injected on the restore boot.

The host verified the same nonce, guest boot ID, shell PID, and payload hash
before and after restoration. The 64 MiB payload had SHA-256
`2de2cd246cd6409635102ce61db9c30a52e7db238608d9c6aeb44638509006d2`.

| Timing boundary | Seconds |
| --- | ---: |
| Raw VM launch to empty cold Bash console | 1.835 |
| Raw VM launch to prepared state | 2.954 |
| Hibernation request to original VM exit | 1.226 |
| New VM launch to original shell return | 2.049 |
| New VM launch to all restore checks passing | 3.108 |

These are one-trial host timings. Cold preparation and restored verification do
different work, so they do not establish hibernation as faster. The kernel
reported a compressed hibernation image of 112,481 KiB (109.845 MiB) and
uncompressed image data of 186,916 KiB (182.535 MiB). These are image payload
sizes, not a measurement of RAM reclaimed; host disk cache can remain after the
original VM exits.

The guest cleanup path swapped off only the probe-created `/dev/vdc` swap and
executed a copied shutdown helper from tmpfs. Both crosvm launches exited zero;
the disposable bulk root, swap, kernel, and key copies were deleted after
evidence capture. The harness saved raw console logs, scripts, metadata, and
reports in a temporary directory. The consumed hibernation image is not a
reusable checkpoint because verification wrote to the restored database.

### Prototype limits

This single CPU-only cycle leaves full systemd, gfxstream, shared folders, and
live network sessions untested. It also does not integrate a hibernation option
into Aether. A future experiment must retain each saved root and resume image as
a pair and restore it before mounting saved filesystems; restoring RAM after
independently changing its root disk is invalid.

The harness used explicit child return-code markers around `rish` commands. Its
output is a reproduction caveat: launcher success must be determined from the
child command's recorded return code, not inferred from wrapper output alone.

## Evidence location and retention

The original artifacts are temporary local paths, not portable repository
links. This document retains the material values above so it remains useful when
the temporary files expire.

```text
/data/data/com.termux/files/usr/tmp/avf-meaningful-bench-xoc4s_98/
  REPORT.txt, results.json, long-idle/results.json, preflight-notes.json
/data/data/com.termux/files/usr/tmp/avf-snapshot-investigation-06clisty/
  FINDINGS.txt
/data/data/com.termux/files/usr/tmp/avf-hibernate-prototype-idc_r4ut/
  REPORT.txt, results.json, vm.json, cleanup.json, final-verification.json,
  guest-probe.sh, run_probe.py, cold.console.log, restore.console.log
```

The retained prototype metadata hashes are:

| File | SHA-256 |
| --- | --- |
| `run_probe.py` | `6e36ff88eaa59daf9d934830189c35c4e0cd3c1538900f4588d563f487021d92` |
| `guest-probe.sh` | `aefb99692dd218018eb90934335820609bbc2cc619cfb9d7dac43e8fa94525a6` |
| `vm.json` | `b9ff0411b93ac0110d46d9827308fff95d62d63de6e9f529786efc275ea55301` |

## Native display access and shared-framebuffer follow-up

The installed Android 17 display implementation has a CID-bound internal broker,
unlike the older AOSP example with one global display service. Its installed
SELinux policy nevertheless restricts broker lookup to virtualization system
domains and the privileged `vmlauncher_app` domain. Shell lookup is explicitly
excluded; both shell VM permissions being granted did not change that result.
The public VM-creation interface retained by Aether is a different Binder
interface and has no Surface attachment method. Internal display transactions
must not be sent to that public interface.

A Display button was prepared locally, but no viewer backend or replacement
APK was installed. A shared-buffer experiment then tested whether a framebuffer
could use the public raw configuration's `customMemoryBackingFiles` instead.
It used another disposable root clone, one CPU, 512 MiB configured RAM, no GPU,
and no shared folder. The actual device tree and `/proc/iomem` were checked first:
an initial candidate overlapped reserved RAM and was rejected. The selected
4 MiB window was `0x9c000000..0x9c3fffff`; `mem=448M` kept Linux System RAM below
it. These addresses are specific to the measured configuration.

| Probe | Observed result |
| --- | --- |
| Raw baseline and Java control without a custom mapping | Both booted and shut down cleanly |
| Android `SharedMemory` / memfd custom mapping | `createVm` lost its service connection with `DeadObjectException`, before any VM/CID or guest boot |
| Ordinary writable-file mapping, diagnostic only | Created CID 2092, then crosvm failed guest-memory `mmap` with `Permission denied (os error 13)` |

The no-mapping Java control allocated and duplicated the same SharedMemory
object, so it isolates the failure from basic launch, allocation, disk, kernel,
console, and memory-limit setup. The reason for the memfd connection loss is
unresolved. The file-backed denial is consistent with inspected policy, but no
matching AVC established the precise policy decision. Ordinary files are outside
the AIDL's documented memfd contract and were only an isolation experiment.

**No guest frame was produced.** The two-frame guest program compiled but never
executed because both mapping attempts failed before guest boot. Neither result
rules out every Android buffer mechanism: an `AHardwareBuffer` path and an actual
installed-app allocation context remain untested. The app-UID descriptor-label
probe ran in `runas_app`, not Termux's real application domain. No zero-copy,
display latency, or frame-rate claim follows from these results.

All test VMs exited, the original disk metadata remained unchanged, and the
large disposable disk/kernel/frame-file copies were removed. No Termux process
was stopped, no APK was installed, and no SELinux policy was changed. Temporary
evidence is under `avf-shared-frame-9vamrlld/` in the Termux temporary directory:
`REPORT.txt`, `results.json`, `baseline-layout.json`, `baseline.dtb`, the four
phase console logs, `SharedMemoryVmProbe.java`, `frame-probe.c`, and `cleanup.json`.
