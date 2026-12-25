# Building and releasing vramfs

## Supported binary target

The automated release pipeline builds **Linux x86_64 on Debian 13 (Trixie)** using
the project's Makefile. The archive contains the executable, the project README,
the MIT license notice, runtime dependency instructions, and build metadata.

This is a build target, not a claim that every GPU or OpenCL driver is supported.
vramfs requires an OpenCL-capable GPU and a working vendor OpenCL implementation.
The CI build validates compilation, dynamic linkage, command-line argument
handling, archive contents, and checksums; it does not mount a filesystem or
exercise GPU memory transfers.

## Build dependencies

On Debian 13:

```sh
sudo apt update
sudo apt install build-essential pkg-config libfuse3-dev ocl-icd-opencl-dev opencl-clhpp-headers
make
```

The source Makefile uses C++20, FUSE 3 (via `pkg-config fuse3`), and OpenCL.
The OpenCL C++ headers are supplied by `opencl-clhpp-headers`.

## Runtime dependencies

Install the Debian runtime packages:

```sh
sudo apt install libfuse3-3 ocl-icd-libopencl1
```

Also install an OpenCL ICD/driver supplied by your GPU vendor. The ICD loader
does not itself provide an OpenCL device. FUSE kernel support, `/dev/fuse`,
and suitable device permissions are required to mount a filesystem.

The release archive intentionally does not bundle system libraries.

## Download and install a release

Download `vramfs-linux-x86_64-debian13.tar.gz` and its adjacent
`.sha256` file from the [GitHub Releases page](https://github.com/reboost/vramfs/releases).
Verify the archive before extracting:

```sh
sha256sum --check vramfs-linux-x86_64-debian13.tar.gz.sha256
tar -xzf vramfs-linux-x86_64-debian13.tar.gz
sudo install -m 0755 package/vramfs /usr/local/bin/vramfs
```

The extracted `package/` directory also contains `README.md`, `LICENSE`,
`DEPENDENCIES.md`, and `BUILD-INFO.txt`.

Use the program's built-in usage output for its mount arguments. The upstream
README recommends keeping the requested disk size at or below 50% of available
GPU VRAM.

## Reproduce the CI build

Use Debian 13 x86_64 and install the build dependencies above. Then:

```sh
git checkout <source-ref>
export SOURCE_DATE_EPOCH="$(git show -s --format=%ct HEAD)"
export TZ=UTC LC_ALL=C
make clean
make -j"$(nproc)"
```

The workflow derives the archive timestamp and recorded build date from the
source commit timestamp, normalizes archive ownership and ordering, and disables
gzip timestamp metadata. This makes packaging deterministic for a given build
environment and source revision; compiler/toolchain and dependency versions can
still affect the binary.

## Manual builds and versioned releases

- Open **Actions → Debian 13 build and release → Run workflow** to build a
  selected branch, tag, or commit (the default is `master`). The archive and
  checksum are uploaded as a downloadable workflow artifact.
- Push a new, unused version tag beginning with `v` (for example, `v1.0.0`)
  to build and publish a GitHub Release. The workflow refuses to replace an
  existing release with the same tag.
- The release attaches the archive and checksum and uses GitHub-generated
  release notes. The archive's build metadata records the exact source commit.

No hardware-dependent GPU or FUSE mount test is run by hosted CI. Verify runtime
behavior on a machine with a supported OpenCL GPU and working FUSE setup.
