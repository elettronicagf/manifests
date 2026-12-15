# EGF MINA — i.MX8M Mini BSP manifests

This repository provides the Repo manifests used to acquire the Elettronica GF
MINA BSP source workspace. Build configuration, supported images and deployment
instructions are maintained in `sources/meta-egf/README.md`.

## 1. Release information

| Component | Release |
| --- | --- |
| Target platform | EGF MINA — NXP i.MX8M Mini |
| Yocto Project | 6.0 (Wrynose) |
| NXP BSP | LF-6.18.20_2.0.0 |
| Linux kernel | 6.18.20 |
| U-Boot | 2026.04 |
| Manifest and EGF layer branch | `imx8mm-mina-wrynose` |

## 2. Prepare the host

Use a 64-bit Linux build host with Bash, a case-sensitive Linux filesystem
(e.g. ext4), and network access to the upstream repositories and recipe sources.
Ubuntu 24.04 LTS is a suitable starting point according to the Yocto Project
6.0 host requirements; this is not a claim of EGF-specific host certification.

For a full graphical BSP build, 64 GiB RAM and 500 GB of free SSD space are
recommended planning allowances, not measured minimum requirements. Actual
usage depends on the selected image, build parallelism and shared caches.

On Ubuntu 24.04, install the standard Yocto host dependencies and Repo:

```sh
sudo apt update
sudo apt install build-essential chrpath cpio debianutils diffstat file gawk gcc git \
    iputils-ping libacl1 libcrypt-dev locales python3 python3-git python3-jinja2 \
    python3-pexpect python3-pip python3-subunit python3-websockets socat texinfo \
    unzip wget xz-utils zstd ca-certificates repo
sudo locale-gen en_US.UTF-8
repo --version
```

If the `repo` package is unavailable, install the launcher following the
[official Repo installation instructions](https://android.googlesource.com/tools/repo/).
For other distributions, tool versions and buildtools packages, consult the
[Yocto Project 6.0 system requirements](https://docs.yoctoproject.org/6.0/ref-manual/system-requirements.html).
Run Repo and BitBake as a regular user, not as root.

## 3. Select a manifest

| Manifest | EGF layer source | EGF BitBake Git source |
| --- | --- | --- |
| `imx8mm-mina-6.18.20-2.0.0.xml` | GitHub (HTTPS) | `github` |
| `imx8mm-mina-6.18.20-2.0.0-local.xml` | Local shared repository | `local` |
| `imx8mm-mina-6.18.20-2.0.0-common.xml` | Shared upstream definitions | Not an entry point |

Choose one of the first two manifests. Both include the common definitions,
which pin the 21 upstream projects to explicit Git commit IDs. The EGF layer
tracks the `imx8mm-mina-wrynose` branch in either repository.

The manifest selection also determines the default origin of the EGF kernel,
U-Boot and TF-A repositories in newly initialized builds. No manual
`EGF_GIT_SOURCE` setting is required.

## 4. Acquire the BSP from GitHub (standard procedure)

Create a new workspace:

```sh
mkdir -p imx8mm-mina-wrynose
cd imx8mm-mina-wrynose
repo init -u https://github.com/elettronicagf/manifests.git -b imx8mm-mina-wrynose -m imx8mm-mina-6.18.20-2.0.0.xml
repo sync
```

If any EGF GitHub repository requires authentication, use credentials with
read access. Do not embed credentials in URLs or configuration files committed
to Git.

## 5. Acquire the BSP from local EGF repositories

This alternative requires access to the internal EGF shared filesystem and
read access to the following Git repositories:

```text
/home/repo-shared/manifests/yocto-manifests.git
/home/repo-shared/meta-layers/meta-egf
/home/repo-shared/bsp/kernel/linux-imx.git
/home/repo-shared/bsp/bootloader/uboot-imx.git
/home/repo-shared/bsp/bootloader/imx-atf.git
```

The local repositories must contain the release branch or the pinned
revisions required by the EGF layer. Use a separate workspace:

```sh
mkdir -p imx8mm-mina-wrynose-local
cd imx8mm-mina-wrynose-local
repo init -u file:///home/repo-shared/manifests/yocto-manifests.git -b imx8mm-mina-wrynose -m imx8mm-mina-6.18.20-2.0.0-local.xml
repo sync
```

Only the EGF manifest, layer and three EGF BitBake Git sources use the local
repositories. The upstream layers retain their original network URLs, and
other recipe downloads are unchanged. This is not an offline build procedure.

## 6. Verify the workspace

After `repo sync`, the workspace contains the following structure (abridged):

```text
<workspace>/
├── .repo/
├── egf-setup-release.sh -> sources/meta-egf/tools/egf-setup-release.sh
├── setup-environment -> sources/meta-egf/tools/setup-environment
└── sources/
    ├── bitbake/
    ├── openembedded-core/
    ├── meta-imx/
    ├── meta-egf/
    └── ...
```

Both setup entry points are created automatically by the manifest linkfiles.
Check the synchronized workspace before initializing a build:

```sh
repo status
ls -l egf-setup-release.sh setup-environment
```

To record the exact synchronized revisions, including the EGF layer commit:

```sh
repo manifest -r -o manifest-resolved.xml
```

## 7. Initialize the build environment

From the workspace root, use Bash and source the EGF release setup script:

```sh
source ./egf-setup-release.sh
```

By default this creates or opens the `build` directory. When creating a new
configuration, read and accept the NXP EULA if you agree to its terms.
The script configures the OpenEmbedded environment and enters the selected
build directory.

For new builds, the script reads `.repo/manifest.xml` and writes the appropriate
`EGF_GIT_SOURCE` value into `conf/local.conf`:

- Standard GitHub manifest: `EGF_GIT_SOURCE = "github"`.
- Local EGF manifest: `EGF_GIT_SOURCE = "local"`.

Check the resulting assignment from the build directory:

```sh
grep '^EGF_GIT_SOURCE' conf/local.conf
```

Existing build configurations are preserved. Changing a manifest does not
rewrite an existing `local.conf`; use a new build directory or explicitly
review the existing configuration. For the available machine and distro
settings and named build directories, follow the BSP layer documentation.

## 8. Build and deployment documentation

Continue with `sources/meta-egf/README.md` (relative to the workspace root).
It documents MACHINE, DISTRO, available image recipes, BitBake commands,
SDK generation, storage layouts and eMMC provisioning.

The GitHub copy is available at:
[EGF MINA BSP layer README](https://github.com/elettronicagf/meta-egf-bsp-imx/blob/imx8mm-mina-wrynose/README.md).
