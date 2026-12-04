# shyUBlue &nbsp; [![bluebuild build badge](https://github.com/shymega/shyublue/actions/workflows/build.yml/badge.svg)](https://github.com/shymega/shyublue/actions/workflows/build.yml)

Personal [Universal Blue](https://universal-blue.org/) images, built with [BlueBuild](https://blue-build.org/). All images share a [common base](recipes/common/base.yml) (ZFS support, signing, fonts, and general CLI tooling) layered onto the upstream Aurora or Bazzite image.

| Recipe | Base image | Target |
| --- | --- | --- |
| [`bazzite-deck.yml`](recipes/bazzite-deck.yml) | `ghcr.io/ublue-os/bazzite-deck` | Steam Deck, Win4, Win Max 2 |
| [`bazzite-deck-nvidia.yml`](recipes/bazzite-deck-nvidia.yml) | `ghcr.io/ublue-os/bazzite-deck-nvidia` | Steam Deck, Win4, Win Max 2, Nvidia GPU |
| [`bazzite-desktop.yml`](recipes/bazzite-desktop.yml) | `ghcr.io/ublue-os/bazzite` | Bazzite desktop/laptop |
| [`bazzite-desktop-nvidia.yml`](recipes/bazzite-desktop-nvidia.yml) | `ghcr.io/ublue-os/bazzite-nvidia` | Bazzite desktop/laptop, Nvidia GPU |
| [`aurora-work.yml`](recipes/aurora-work.yml) | `ghcr.io/ublue-os/aurora-dx` | Work laptop (adds OpenVPN) |
| [`aurora-work-nvidia.yml`](recipes/aurora-work-nvidia.yml) | `ghcr.io/ublue-os/aurora-dx-nvidia-open` | Work laptop, Nvidia GPU (adds OpenVPN) |
| [`aurora-desktop.yml`](recipes/aurora-desktop.yml) | `ghcr.io/ublue-os/aurora-dx` | Personal desktop/laptop |

## Installation

> [!WARNING]  
> [This is an experimental feature](https://www.fedoraproject.org/wiki/Changes/OstreeNativeContainerStable), try at your own discretion.

Each recipe above publishes its own image, named after the recipe's `name:` field (e.g. `shyublue-deck`, `shyublue-aurora-work`). To rebase an existing atomic Fedora installation to one of these images:

- First rebase to the unsigned image, to get the proper signing keys and policies installed:
  ```
  rpm-ostree rebase ostree-unverified-registry:ghcr.io/shymega/<image-name>:latest
  ```
- Reboot to complete the rebase:
  ```
  systemctl reboot
  ```
- Then rebase to the signed image, like so:
  ```
  rpm-ostree rebase ostree-image-signed:docker://ghcr.io/shymega/<image-name>:latest
  ```
- Reboot again to complete the installation
  ```
  systemctl reboot
  ```

The `latest` tag will automatically point to the latest build of that image. That build will still always use the Fedora version specified in the recipe's `image-version`, so you won't get accidentally updated to the next major version.

Old, superseded package versions for each image are pruned automatically after 14 days (at least one version is always kept) — see [`cleanup-packages.yml`](.github/workflows/cleanup-packages.yml).

## ISO

If build on Fedora Atomic, you can generate an offline ISO with the instructions available [here](https://blue-build.org/learn/universal-blue/#fresh-install-from-an-iso). These ISOs cannot unfortunately be distributed on GitHub for free due to large sizes, so for public projects something else has to be used for hosting.

## Verification

These images are signed with [Sigstore](https://www.sigstore.dev/)'s [cosign](https://github.com/sigstore/cosign). You can verify the signature by downloading the `cosign.pub` file from this repo and running the following command:

```bash
cosign verify --key cosign.pub ghcr.io/shymega/<image-name>
```
