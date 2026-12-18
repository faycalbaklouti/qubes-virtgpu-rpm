# Qubes OS R4.3 virtio-GPU Lab RPM Repository (`r10.2`)

Signed RPM repository for the Qubes OS R4.3.2 virtio-GPU testing ISO and live updates (`qubes-dom0-update` in dom0 and `dnf` in Fedora 44 GPU templates).

## Channels

| Channel | Contents | Signature enforcement |
|---|---|---|
| `r4.3/dom0-fc41/` | Signed `r10-rc5` / `r10.2` dom0 packages (`xen-hypervisor`, `kernel-latest`, `libvirt`, `qubes-core-dom0-4.3.53-1.virtgpulab4` with DispVM opt-in, `qubes-virtgpu-dom0`, `qubes-virtgpu-vm-kernel`, multi-vendor `qubes-video-host`, `qubes-video-va-radeonsi`, `qubes-video-va-intel`, `qubes-virtgpu-manager`, `qubes-virtgpu-lab-repo-1.0-10`, `qubes-virtgpu-lab-offline-vm-repo`) | `gpgcheck=1`, `repo_gpgcheck=1` (`repomd.xml.asc` signed by `30E4355C`) |
| `r4.3/vm-fc44/` | Signed Fedora 44 native-context Mesa `26.2.8-1.fc44.gpuvirtio4`, `qubes-gui-agent-wayland`, `qubes-virtgpu-lab-vm-repo-1.0-3`, `qubes-virtgpu-test-tools-10.2-2`, `qubes-virtgpu-video-guest-1.0-1` | `gpgcheck=1`, `repo_gpgcheck=1` (`repomd.xml.asc` signed by `30E4355C`) |
| `r4.3/fedora-fc44-agent-deps/` | 7 unmodified stock Fedora 44 Wayland dependency RPMs (opt-in only, `enabled=0` by default) | `gpgcheck=1` (`RPM-GPG-KEY-fedora-44-primary`), `repo_gpgcheck=0` |

## Testing dom0 updates

The `r10.2` testing ISO ships `qubes-virtgpu-lab-repo-1.0-9.fc41`, while this repository serves `1.0-10.fc41`:

```sh
sudo qubes-dom0-update --disablerepo='*' --enablerepo=virtgpu-lab --action=upgrade
```

To pull directly from a Radicle HTTP seed, edit `baseurl=` in `/etc/yum.repos.d/virtgpu-lab.repo` rather than passing `--setopt` on the `qubes-dom0-update` command line.

Mirrors:
- GitHub: `https://github.com/faycalbaklouti/qubes-virtgpu-rpm`
- Radicle: `rad:z2oKbtLCdwgWpZMHynqjsjGujsjj9`

Full install guide and verification records: `https://github.com/faycalbaklouti/graphics-virtualization/blob/main/docs/testing-iso-and-rpm-repo.md`
