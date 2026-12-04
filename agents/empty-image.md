# Empty image (the dist-installer-cli `--dev` fixture)

`dist-installer-cli --dev` downloads a deliberately EMPTY image -- a valid, importable VM
image with a blank disk and no OS -- as a fast download/verify/import smoke-test fixture. It
is published at a fixed "frozen" version (currently `18.0.9.5`) and signed with the real
release key, exactly like a normal release.

There is NO separate "empty" flavor or target. The empty image IS a `--dry-run true` build:
`--dry-run` builds real, format-valid, signed OVA + qcow2 whose disk is a blank 1M image (no
packages, no rootfs). See `build-paths.md` for which build steps run vs skip under dry-run.

## What `--dev` expects (the invariant the fixture must meet)

- Published at the exact per-hypervisor name/path/version that `dist-installer-cli --dev`
  computes, e.g. version `18.0.9.5`:
  - VirtualBox: `https://download.whonix.org/ova/18.0.9.5/Whonix-LXQt-18.0.9.5.Intel_AMD64.ova`
  - KVM:        `https://download.whonix.org/libvirt/18.0.9.5/Whonix-LXQt-18.0.9.5.Intel_AMD64.qcow2.libvirt.xz`
- Signed with the REAL release key (`--dev` does not relax verification), so the image and
  whatever signature/checksum companions the client fetches all verify -- exactly like a
  normal release. Disk size / OS contents are NOT checked, so a blank disk is fine.

The EXACT companion-file set, verification mechanism, and per-hypervisor import behavior are
owned by `dist-installer-cli` and VARY BY VERSION -- read its `download_files`,
`check_integrity` and `import_*` functions (in `packages/kicksecure/usability-misc`) as the
authority rather than hard-coding them here (the dm gitlink and the checked-out submodule can
pin different dist-installer-cli versions).

The unified 2-vsys `Whonix-LXQt` OVA is produced by the `whonix-workstation-lxqt` build
(gateway built first), which exports both VMs into one OVA. `dist_unified_name=Whonix-LXQt`.

## Build the empty image

Fixed version via env; empty disk via `--dry-run true`; targets via
`dist_build_multi_target_list`. Build on OVH / the normal build host (the OVA export needs the
VirtualBox-in-cowbuilder chroot). Unified Whonix fixture:

    cd ~/derivative-maker
    export dist_build_version=18.0.9.5
    export flavors_list='whonix-gateway-lxqt whonix-workstation-lxqt'
    export dist_build_multi_target_list='virtualbox qcow2'
    ./help-steps/dm-build-official --freshness frozen --dry-run true

Kicksecure-CLI fixture (single vsys): `flavors_list='kicksecure-cli'`, same otherwise.

Artifacts land in the version-derived binary folder for `18.0.9.5`, already signed
(`5200_prepare-release` -> `dm-prepare-release`: real tar+xz, 2-vsys `VBoxManage export`,
torrent, sha512, `sq`/signify). Real-key signing is the key-holder's step.

## Publish the empty image (SEPARATE, non-dry-run step)

A `--dry-run` build is fail-closed NON-publishable: `variables.d/35_rsync.bsh` forces
`rsync_cmd="echo simulate-only rsync"` whenever `build_dry_run=true` -- even with
`--upload true`. So the build above never uploads; it only produces + signs the files.

Publish with a FRESH `dm-upload-images` invocation that does NOT set `build_dry_run`, over the
already-produced version-`18.0.9.5` artifacts (needs `~/.ssh` upload credential):

    cd ~/derivative-maker
    export dist_build_version=18.0.9.5
    dm-upload-images --flavor whonix-workstation-lxqt \
       --target virtualbox --target qcow2 \
       --arch amd64 --freshness frozen --repo true --upload true

`dm-upload-images` sources `help-steps/variables` -> `parse-cmd`, which makes `--arch`,
`--freshness` and the repository setting (`--repo true`) MANDATORY: omit any and it exits 1
before uploading (`parse-cmd`; `variables.d/15_redistributable.bsh`). This is the honest way
to publish a deliberately-empty fixture without loosening the "dry-run never auto-publishes"
safety invariant (do NOT add a flag or weaken the guard).

Verified (isolated test of `35_rsync.bsh`): `build_dry_run=true` + `--upload true` ->
`echo simulate-only rsync`; `--upload true` with `build_dry_run` unset -> real `rsync`.

## Status of this recipe

- Verified by code + isolated tests: the dry-run empty-disk build path (VM disk targets; the
  iso target writes only a placeholder), the per-hypervisor artifact + signing path, the
  fixed-version honoring, the fail-closed upload guard and its non-dry-run bypass, and the
  mandatory `dm-upload-images` args above.
- To confirm on first real run (needs the OVH VBox-in-cowbuilder chroot + the release key):
  end-to-end build -> `VBoxManage import --dry-run` suggested-name match -> signed publish ->
  `dist-installer-cli --dev` download+verify+import. Not yet executed end to end here.
