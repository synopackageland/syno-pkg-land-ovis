# Ovis 0.5.13-0002

Restore the shared-folder list in the install wizard on DSM versions before 7.2.2

The package uses CLI 0.54.20 and SDK 0.53.72.

# Ovis 0.5.13-0001

Fix shared-folder selection in the install wizard on DSM versions before 7.2.2 and update to Ovis 0.5.13 with improved Chat and terminal controls

The runtime includes Bun 1.4.4, herdr 0.9.3 and remote bundle protocol 57.
The package uses SDK 0.53.72 and CLI 0.54.18. The installer distinguishes an
empty app data directory from data to retain, shows recovery guidance on
conflicts, and retries the first Open request while DSM loads the route.

# Ovis 0.5.4-0001

Update to upstream Ovis 0.5.4 (from 0.5.1): an agent inbox that lists every
agent with the ones that need you first, settings explained where you look, and
one verified, compiled server for installers and remote PCs. The runtime image
is rebuilt (0.5.4-0001) with Bun 1.4.2 and herdr 0.9.3 unchanged; the remote
bundle protocol is 48. SDK 0.53.26 and CLI 0.53.16 are unchanged. Validation is
limited to check, build, inspect and leak scans; tests and NAS checks were not
run.

# Ovis 0.5.1-0007

Improve installation reliability in Package Center. Rebuilt with CLI 0.53.16,
which declares the gateway nginx reload only for start and stop
(`startstop_restart_services="nginx.service"`); INFO no longer declares
`instuninst_restart_services`, so installing no longer reloads nginx while DSM
is loading package information. CLI 0.53.16 also refuses a package whose
installed INFO (with the base64 icons DSM embeds) exceeds the 64 KiB the SDK
executor reads; 0.5.1-0006 was about 73 KiB, so `assets/icon/icon_256.png` is
posterized to 6 bits per colour channel (same artwork, 46 KB to 26 KB), bringing
the installed INFO to about 47 KiB. SDK 0.53.26, the upstream version, the
runtime image and the token helper are unchanged. Validation is limited to check,
build, inspect, a file-by-file comparison with 0.5.1-0006 (the new CLI rejects
0.5.1-0006 as an inspect baseline because of its INFO size) and leak scans;
tests and NAS checks were not run.

# Ovis 0.5.1-0006

Package Center descriptions in all nine languages now recommend running agents
on another computer on NAS models with less than 4 GB of memory, or using a
lightweight agent such as Pi. This is a description-only rebuild.

# Ovis 0.5.1-0005

On a NAS with less than 4 GB of RAM (MemTotal below 3400 MiB; 4 GB models
report about 3.7 GB), the install wizard now warns, without blocking, that AI
agents such as Codex and Claude Code can exhaust memory and slow the system, and
recommends connecting a remote PC with **Add PC** (Settings → Devices and PCs →
Add a connection) to run them there. Installation, upgrades and silent upgrades
are never blocked, and Ovis has no hard memory minimum. Requires CLI 0.52.18
(`install.recommended_memory_mb`).

# Ovis 0.5.1-0004

Ovis terminals may now run single commands as container root with `sudo`, for
example `sudo apt-get install` for build tools; Ovis, herdr, shells and agents
still run as the DSM package account. SDK 0.53.26 and CLI 0.52.17 supply the
container init that replaces the package's own account, HOME and SSH permission
code: it sets the account, HOME, TMPDIR (disk scratch at `/scratch`) and private
credential file modes on every start. `/tmp` is now on disk instead of memory,
tini reaps orphaned processes, and `synopkgland container fix-permissions`
tightens a loosened SSH key. Packages installed with apt are gone when the
container is recreated. The `/run/ovis` memory tmpfs is gone: DSM's Docker
recreated it as root 0755 on a container restart, so the previous build did not
start again after a restart. Ovis stays unlisted; this build does not change the catalog.

# Ovis 0.5.1-0003

Select an existing NAS folder, including nested subfolders, for HOME and local
workspaces. HOME stays at `/data/home`; the default workspace is `/data/workspace`.
The container runs as the DSM package UID:GID, with all capabilities dropped
and no added capabilities. OpenSSH account lookup uses a private nonroot runtime
account mapping. SDK 0.53.23 and CLI 0.52.15 provide the folder chooser and
startup permission Dialog with Retry.

This storage change supports fresh installations. No old volume is mounted,
imported, chowned or deleted. The selected NAS folder and its contents remain
after uninstall. Ovis stays unlisted; this build does not change the catalog.

# Ovis 0.5.1-0002

Improve page loading reliability when signing in with SDK 0.53.21 and CLI 0.52.13.
Session admission is shared and parallel asset requests queue. The upstream
version, pinned container image, root policy and authentication policy are unchanged.
The saved image metadata and token helpers from the previous released SPKs are
reused for this rebuild. Check, build, baseline inspect and leak scans only;
tests and NAS checks were not run. Ovis remains unlisted in the catalog.

# Ovis 0.5.1-0001

Upgrade to upstream [Ovis v0.5.1](https://github.com/devswha/ovis/releases/tag/v0.5.1),
including the changes in v0.5.0. Ovis is maintained by devswha; the DSM package
is distributed by Syno Package Land.

## Changes

- Find SSH connections under **Settings > Devices and PCs > Add a connection > SSH**.
  The Add PC dialog retains the package's SSH guidance and **Copy public key** action.
- Receive upstream improvements to agent conversations, conversation search,
  file viewing, agent grouping and alerts. Version 0.5.1 also fixes terminal
  cursor movement, Safari sidebar height and phone file scrolling.
- Repair SSH account lookup and retained-home ownership when upgrading from
  0.4.22-0006. Existing private keys, SSH aliases and workspace data are retained.
- Rebuild both runtime architectures from the unmodified v0.5.1 source, using
  SDK 0.53.9 and CLI 0.52.6, with an immutable container image digest.

## Requirements and sign-in

Requires DSM 7.2.1-69057 or later, Container Manager installed and running,
and a compatible x86_64 or aarch64 NAS. Select the matching SPK. Installation
downloads the pinned runtime image from the internet; image layers are not
included in the SPK.

Open Ovis from the DSM menu or Package Center using a DSM administrator session.
All administrators share the same Ovis identity, home, credentials and settings.
There is no separate Ovis password. The package does not require executor
approval or an additional DSM password confirmation. Standard third-party
package consent and Ovis's remote bridge confirmation still apply. Remote PCs
retain their own SSH authentication and host-key verification.

## Runtime and privacy

Shells, agents and SSH run as root inside the package's Ubuntu container, with
HOME and root's passwd home set to `/data/home`. Without user namespace remapping,
container UID 0 is also host UID 0. Host package control and the gateway run as
the DSM package account.

The container has a read-only root filesystem, no-new-privileges, dropped
capabilities with DAC_OVERRIDE and CHOWN explicitly enabled for retained home
migration, and its own named data volume. Container Manager may additionally
supply NET_BIND_SERVICE. No NAS Shared Folder or Docker socket is mounted.
The memory limit is 2 GiB. The image includes common shell tools and Python
with pip and virtual environments; its system filesystem cannot be modified.

The container has internet access for agents, downloads and SSH. Relay and
Portal remain disabled in this package, including upstream's account relay
connection flow. Anonymous usage counts start off and remain user-controlled
under Settings > About. Updates come through Package Center.

## Retained data

Upgrades reuse the data volume. Uninstalling retains it even when the wizard's
delete-data option is selected; retained data may contain credentials and
agent history. The ownership migration stays within the private home and does
not follow symlinks. Earlier native preview data is not imported automatically.

The package version is upstream version plus packaging build; the build resets
to 0001 for this upstream upgrade. Ovis and the DSM wrapper are MIT licensed;
bundled dependencies retain their included licenses and notices.
