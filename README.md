# qubes-virtgpu-rpm

Signed custom DNF/RPM repository for testing Qubes OS R4.3 virtio-GPU native-context updates in dom0 (Fedora 41) and guest templates (Fedora 44). It is mirrored on both GitHub and Radicle with the exact same signed RPMs and signed `repodata/` metadata.

- GitHub: `https://github.com/faycalbaklouti/qubes-virtgpu-rpm`
- Radicle: `rad:z2oKbtLCdwgWpZMHynqjsjGujsjj9`
- Verified Radicle HTTP seeds: `iris.radicle.network`, `seed.cielago.xyz`, `radicle.jarg.io`, `radicle.jobby.work`
- Main lab repository and test evidence: `https://github.com/faycalbaklouti/graphics-virtualization`

## Signing keys (`RPM-GPG-KEY-virtgpu-lab`)

Both public keys are bundled in `RPM-GPG-KEY-virtgpu-lab`:

- `7406 F760 8848 0BD9 E8FA  7D24 BFE7 78D7 F452 0614` — frozen `r10-rc5` lab packages (unchanged from `virtgpu-test-r10` / `r10.1`)
- `DCC9 B959 0A63 C23A A334  D414 D7C2 2BBA 30E4 355C` — repository metadata (`repomd.xml.asc`), `qubes-virtgpu-lab-repo`, `qubes-virtgpu-lab-vm-repo`, `qubes-virtgpu-test-tools`, and future testing updates

The 7 packages in `r4.3/fedora-fc44-agent-deps/` keep Fedora 44's official signatures (`36F6 12DC F27F 7D1A 48A8  35E4 DBFC F71C 6D9F 90A6`) and are never re-signed.

## Channels

| Path | Target | Contents |
|---|---|---|
| `r4.3/dom0-fc41/` | Qubes R4.3 dom0 (fc41) | 35 signed `r10-rc5` dom0 RPMs + `qubes-virtgpu-lab-repo-1.0-2.fc41.noarch.rpm` |
| `r4.3/vm-fc44/` | Fedora 44 GPU template | 14 signed `r10-rc5` VM RPMs + `qubes-virtgpu-lab-vm-repo` + `qubes-virtgpu-test-tools` (`render-check`, `vk-nonce-present`) |
| `r4.3/fedora-fc44-agent-deps/` | Fedora 44 GPU template | 7 Fedora-44-signed Wayland agent runtime dependencies |

## Testing updates from a clean-installed system

On a Qubes OS R4.3.2 system installed from the testing ISO (`qubes-virtgpu-lab-repo-1.0-1` pre-installed):

```sh
sudo qubes-dom0-update --disablerepo='*' --enablerepo=virtgpu-lab
```

To pull directly from a Radicle HTTP seed instead of GitHub (`repodata/` and all 48 RPMs up to `radicle-httpd`'s ~10 MiB raw-file cap):

```sh
sudo qubes-dom0-update --disablerepo='*' --enablerepo=virtgpu-lab \
  --setopt=virtgpu-lab.baseurl=https://iris.radicle.network/raw/z2oKbtLCdwgWpZMHynqjsjGujsjj9/head/r4.3/dom0-fc41/
```

Public `radicle-httpd` seeds return HTTP 413 on `/raw/` files larger than ~10 MiB (11 packages here, including `kernel-latest`, `qubes-virtgpu-vm-kernel`, `xen-hypervisor`, and `mesa-vulkan-drivers`). With the default multi-`baseurl` config, `dnf5` serves every package from GitHub and fails over to Radicle for metadata and packages under ~10 MiB. For a completely GitHub-free update covering all 59 RPMs (including the 140.4 MiB `qubes-virtgpu-vm-kernel`), clone directly from Radicle inside your UpdateVM or template and point `baseurl=` at the local clone:

```sh
git clone --depth=1 https://iris.radicle.network/z2oKbtLCdwgWpZMHynqjsjGujsjj9.git /var/tmp/qubes-virtgpu-rpm
```

For test machines only. None of these packages is reviewed or shipped by the Qubes OS project.
