# Qubes OS R4.3 virtio-GPU Lab RPM Repository (`r10.2`)

Signed RPM repository for the Qubes OS R4.3.2 virtio-GPU testing ISO and its live updates: `qubes-dom0-update` in dom0 and `dnf` in Fedora 44 GPU templates.

## Channels

| Channel | Contents | Signature enforcement |
|---|---|---|
| `r4.3/dom0-fc41/` | 39 dom0 packages: the `r10-rc5` stack (`xen-hypervisor`, `kernel-latest`, `libvirt`, `qubes-virtgpu-dom0`, `qubes-virtgpu-vm-kernel`, `qubes-video-va-radeonsi`) and the `r10.2` packages `qubes-core-dom0-4.3.53-1.virtgpulab5` (GPU and video decode for the unnamed PVH disposables of an opted-in disposable template), multi-vendor `qubes-video-host`, `qubes-video-va-intel`, `qubes-virtgpu-manager-1.0-5`, `qubes-virtgpu-lab-repo-1.0-14` and `qubes-virtgpu-lab-offline-vm-repo-1.0-3` | `gpgcheck=1`, `repo_gpgcheck=1` (`repomd.xml.asc` signed by `30E4355C`) |
| `r4.3/vm-fc44/` | 17 Fedora 44 packages: native-context Mesa `26.2.8-1.fc44.gpuvirtio4`, `qubes-gui-agent-wayland`, `qubes-virtgpu-lab-vm-repo-1.0-3`, `qubes-virtgpu-test-tools-10.2-3`, `qubes-virtgpu-video-guest-1.0-1` | `gpgcheck=1`, `repo_gpgcheck=1` (`repomd.xml.asc` signed by `30E4355C`) |
| `r4.3/fedora-fc44-agent-deps/` | 7 unmodified Fedora 44 Wayland dependency packages (opt-in only, `enabled=0` by default) | `gpgcheck=1` (`RPM-GPG-KEY-fedora-44-primary`), `repo_gpgcheck=0` |

Every package is signed with one of the two keys in `RPM-GPG-KEY-virtgpu-lab` (`30E4355C`, and `F4520614` for the unchanged `r10-rc5` packages), except the Fedora packages, which keep Fedora's own signatures.

## Testing dom0 updates

Testing ISOs built from this release carry `qubes-virtgpu-lab-repo-1.0-13.fc41`, and earlier `r10.2` ISO builds carry `1.0-11.fc41` or `1.0-9.fc41`. This repository serves `1.0-14.fc41`, so all of them see an update:

```sh
sudo qubes-dom0-update --disablerepo='*' --enablerepo=virtgpu-lab --action=upgrade
```

To pull directly from a Radicle HTTP seed, edit `baseurl=` in `/etc/yum.repos.d/virtgpu-lab.repo` rather than passing `--setopt` on the `qubes-dom0-update` command line.

Mirrors:
- GitHub: `https://github.com/faycalbaklouti/qubes-virtgpu-rpm`
- Radicle: `rad:z2oKbtLCdwgWpZMHynqjsjGujsjj9`

Full install guide and verification records: `https://github.com/faycalbaklouti/graphics-virtualization/blob/main/docs/testing-iso-and-rpm-repo.md`
