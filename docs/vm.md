# VMs

Every container runs in its own lightweight VM on Virtualization.framework, through
[apple/containerization](https://github.com/apple/containerization). Nothing runs when no
container does.

```
pratico-daemon ── Docker API, images, networks, volumes, scans
      │  one per container
pratico-shim ──── owns one VM
      │  vsock
vminitd ───────── guest init and agent: processes, exec, cp, stats, healthchecks
```

## What a VM is made of

- **Kernel**: Linux 6.18.67 (the latest LTS) for arm64 (and x86_64 for Linux hosts), built by pratico; see
  [Kernel](#kernel). It ships inside the app, so the first `docker run` works offline.
- **Init**: `vminitd`, built by pratico from apple/containerization's source; see
  [Init](#init). It is PID 1 and serves a gRPC agent
  over vsock: create and signal processes, ptys, interface and address setup, DNS,
  filesystem operations, statistics.
- **Devices**: the container's root filesystem as a block device (see
  [storage](storage.md)), virtiofs shares for volumes and bind mounts, one network card
  (see [networking](network.md)), and vsock.

## Kernel

pratico builds its guest kernel from kernel.org's source, unmodified, with
apple/containerization's configuration for Virtualization.framework
(`Vendor/containerization/kernel/config-arm64`) and pratico's additions
([`vm/kernel/config-pratico`](../vm/kernel/config-pratico)):

- BPF compiled only (no interpreter) and never for unprivileged users, with the
  kernel's types (BTF, `/sys/kernel/btf/vmlinux`), and tracepoints, uprobes, and perf
  events to attach to. Not kprobes, fentry, or the BPF LSM: on arm64 they cost 63 to 140
  ms on every boot, and nothing in pratico uses them yet.
- Landlock, for programs that sandbox themselves.
- 1000 Hz, as virtio's device reset waits out whole timer ticks (8 ms per device at
  250 Hz), and no EFI or ACPI: the boot loader starts the kernel with a device tree.

The kernel reaches init in about 70 ms.

`scripts/build-kernel.sh` runs the build in a pratico VM from pinned inputs: the tarball
by SHA-256, the Debian build image by digest, its packages from a fixed
snapshot.debian.org date, and a fixed build timestamp, user, and host. Two builds give
the same bytes, and the result must match [`vm/kernel/vmlinux.sha256`](../vm/kernel/vmlinux.sha256),
so anyone can check that the kernel in the app is the one these files make. The
configuration it was built with ships in the app as
`Contents/Resources/runtime/kernel-config`.

## Init

`vminitd` and `vmexec` are built from apple/containerization's source, vendored in
[`Vendor/containerization`](../Vendor/README.md) at the release pratico builds with, by
`scripts/build-init.sh`: Swift 6.3.3 and its static Linux SDK, pinned by digest and
SHA-256, in a pratico VM. The image is tagged by its content and pinned in
[`vm/init/vminit.sha256`](../vm/init/vminit.sha256); when a new pratico brings a new one,
the daemon rebuilds its init disk on start, and VMs already running keep the one they
booted.

The scripts and code behind both builds, and the seccomp compiler: [tooling](tooling.md).

## Flight recorder

Every container's VM records what runs in it: each program started (`exec`, with its
path and arguments), each process that ends (its exit code, or the signal that killed
it), each outgoing TCP connection with the process that opened it (address, port,
source port, and whether it connected), and each UDP destination a process sends to (the
first datagram per source port and destination, DNS queries included). `docker exec` sessions
and healthchecks are recorded too; pratico's own processes in the VM are not.

```sh
curl -s --unix-socket ~/.pratico/docker.sock http://d/pratico/containers/web/activity
```

Each connection, TCP or UDP, carries what the Mac's [egress](egress.md) record knows of it: `Name`
(from DNS, TLS SNI, or HTTP Host), `Blocked`, and `Reason`, matched by address, port, and
source port. A connection refused before it opened has no source port in the guest, so
it is matched by address and port, nearest in time. The egress record is the daemon's
(the last 2,000 flows per container since it started), so after a daemon restart older
connections have the guest's fields only.

Each exec also says whether the file it ran came with the image: `FromImage` is `false`
for a binary the container downloaded, built, or changed, and for one run from a volume
or a bind mount. The probe notes, at exec, the loaded file's inode number and change
time and whether it is on the container's root file system; the daemon checks them
against the image's files. A container's root file system is a clone of its image's, so
an untouched file keeps the image's inode and change time, and the guest kernel sets a
new change time on any write, rename, or metadata change, which nothing in the guest can
set back: putting a file back afterwards does not change what an exec ran. A script run
by its `#!` line has no `FromImage`: the kernel has let go of the script by the time it
loads the interpreter, so only the interpreter is known (its own exec is not a separate
event). Builds run
what they just wrote, so this is a mark to read, not an alert. Events from containers
started before pratico 0.2.25 have no `FromImage`.

The events are kept in the container's directory, up to 16 MiB (about 50,000 events;
older ones roll off), so they can be read after the container stops, and are removed
with it. PIDs are as the container sees them. `?limit=` returns only the newest (up to
10,000, the most one call returns). A container that exits at once still has all its
events: the shim waits for its process's exit record (at most a second) before it stops
the VM.

How: four small BPF programs on the kernel's own tracepoints (exec, exit, TCP state,
and IPv4 route lookups, which a UDP send makes; no kprobes, no tracing filesystem), loaded by `vminitd` at boot (about 1 ms) and built by pratico against the
types of the kernel it ships, so they need no relocation and no libbpf in the guest. The
VM's kernel buffers events in 1 MiB while the shim reads them over vsock; if a burst
outruns it, the events that did not fit are dropped and a `dropped` event says how many.

What it does not see, or show:

- ICMP (ping) has no process; the Mac records its flows ([egress](egress.md)). IPv6
  never leaves a VM (pratico-net is IPv4 only).
- UDP to loopback, and a process's later datagrams from the same source port to the same
  destination (the first is recorded).
- Arguments past the first 192 bytes, and paths past 128 bytes, are cut.
- A container with `--privileged` (or `CAP_SYS_ADMIN` or `CAP_BPF`) can remove the
  probes in its own VM, since it controls that kernel; others cannot use BPF at all
  (`kernel.unprivileged_bpf_disabled` is 2).
- Containers started by pratico 0.2.17 or earlier have no recorder until restarted.

Agents read the same events through the MCP server's `activity` tool, and `run` returns
them with its result ([agents](agents.md)). The menubar's **Connections** window shows the
process beside each connection ([egress](egress.md)).

## Lifecycle

- **create** clones the root filesystem and records the container. No VM yet.
- **start** spawns a shim, which boots the VM and reports `created`. The daemon then
  attaches networks, publishes ports, and records the container as running, and only
  then tells the shim to start the process, so a process that asks the daemon about
  itself at once sees itself running.
- **stop** sends the stop signal (`--stop-signal`, image `STOPSIGNAL`, else SIGTERM),
  waits `--stop-timeout` (else 10 s), then SIGKILL. **kill** sends the signal asked.
- **restart policies** start a container again when it exits; see
  [run options](run-options.md#restart-policies).
- **pause** pauses the whole VM: its vCPUs stop, not just a cgroup.
- **top** runs the image's `ps` in the container (a VM has no host `ps` to look in
  from), so an image without `ps` cannot answer it.
- **update** changes the restart policy at once, and the limits of a running container
  inside its VM, up to the vCPUs and memory it booted with; see
  [run options](run-options.md#docker-update).
- **exec**, **cp**, **stats**, and healthchecks go through the agent; images need no
  shell or tools for them. An exec has the container's capabilities and limits.
- **logs** keep timestamps per line: `--since`, `--until`, `--tail`, and `-f` (which
  ends at `--until`).

Shims outlive the daemon. A daemon restart, upgrade, or crash reconnects to every
running shim; output goes to files the shim writes, and exit codes are kept in
`exit.json`, so nothing is lost while the daemon is away.

Root filesystems and disk volumes are journaled ext4: a VM killed mid-run (a crash,
power loss, `kill -9`) leaves a filesystem the guest kernel recovers by replaying its
journal at the next start. Containers made before 0.2.8 have unjournaled root
filesystems; pratico checks their clean flag before each start and, when it is not set,
rebuilds the image from its own files first (the daemon log says so).

## Memory

`--memory` (default `default_memory`, 1024 MiB) sets the guest's RAM, plus 128 MiB for
the guest kernel and init, and the container's `memory.max`. It is a ceiling: the Mac
backs only the pages the guest touches. `--memory-reservation`, `--memory-swap`, and
`--pids-limit` are the cgroup's `memory.low`, `memory.swap.max`, and `pids.max`. Memory
the guest touched stays the Mac's to back until the container stops, even after the
guest frees it: 16 idle containers that each wrote and read 512 MiB held 13 GiB instead
of 4.7 GiB. Virtualization.framework's memory balloon, its only way to take memory back,
was tried and returned none of it (the guest's 4 KiB pages within the Mac's 16 KiB ones),
so pratico has none. Zeroing freed guest memory (`init_on_free=1`), so macOS would store
it for almost nothing, was measured too and made things worse: the guest zeroes all of its
memory as it boots, and an app on the Mac that filled 8 GiB beside 16 such containers took
4.8 s instead of 4.0 s. Under memory pressure macOS compresses and swaps what idle
containers hold, and a program on the Mac stays close to its speed without them (4.0 s
against 3.3 s). Stopping or restarting a container gives its memory back.

## Resource use

Measured on an Apple silicon Mac with idle `alpine` containers. `make bench` checks the
latency and daemon bounds on every run.

| | |
|---|---|
| `docker run --rm alpine true` | median 237 ms, P99 243 ms over 50 runs, VM boot included |
| Memory per running container | ≈ 320 MB physical footprint (VM process ≈ 300 MB, shim ≈ 20 MB) |
| No containers running | no VMs |
| Daemon | ≈ 31 MB physical footprint with 16 containers running |
| Daemon CPU, 16 idle containers | 0.3% of a core |
| `/_ping`, `/version`, `ps -a` with 100 containers | P99 ≤ 3 ms |

Most of a start is the VM itself. Profiled with `PRATICO_TRACE=1` (step timings in the
daemon log and `shim.log`, the guest console in `boot.log`): about 75 ms is
Virtualization.framework starting the VM, whatever the kernel or memory size; the kernel
reaches init in about 70 ms; vminitd serves its agent about 15 ms later; the agent's
setup (rootfs, interface, DNS) takes about 15 ms; the process start about 50 ms, 30 of
them `vmexec` loading. The Docker CLI adds about 80 ms of its own.

## Why one VM per container

A single shared VM boots once and its containers start faster, but they share one kernel:
one kernel exploit, one runaway process, or one `--privileged` container reaches all of
them. Here each container has its own kernel, memory, and network card; a VM's limits
are its size; and stopping the last container frees everything.

All run options: [run-options.md](run-options.md). Design notes: [design/runtime.md](design/runtime.md).
Decisions: SPEC D-34, D-41, D-42, D-45.
