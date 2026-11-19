# Use the `vregeodes` image

The image contains the GEODES Python/Conda environment and desktop/Jupyter
components. It is built for `linux/amd64`.

## Get a published image

The CI publishes the development image to Docker Hub:

- [`cnes/vregeodes` on Docker Hub](https://hub.docker.com/r/cnes/vregeodes)
- `cnes/vregeodes:master`: latest successful build from the `master` branch.
- `cnes/vregeodes:<short-sha>`: immutable commit-specific build.
- `cnes/vregeodes:<release-tag>` and `cnes/vregeodes:latest`: release aliases
  created when a Git tag is pushed.

The release workflow also publishes the same aliases to
[`ghcr.io/cnes/vregeodes`](https://github.com/orgs/CNES/packages/container/package/vregeodes).
Use a release tag or commit SHA when reproducibility matters; `master` and
`latest` can move.

Pull and start JupyterLab:

```bash
docker pull cnes/vregeodes:master
docker run --rm -it \
  -p 127.0.0.1:8888:8888 \
  cnes/vregeodes:master \
  jupyter lab --ip=0.0.0.0
```

Open the URL and token printed by JupyterLab in the terminal. The port is
published only on the local host. To work with local files, mount a directory
and set it as the working directory:

```bash
docker run --rm -it \
  -p 127.0.0.1:8888:8888 \
  -v "$PWD:/workspace" \
  -w /workspace \
  cnes/vregeodes:master \
  jupyter lab --ip=0.0.0.0
```

Replace `master` with the desired published tag. To start a shell instead of
JupyterLab, replace the command after the image name with `/bin/bash`.

## Launch with Binder

The repository advertises this MyBinder URL, which launches JupyterLab for
`HEAD`:

[Launch this repository on MyBinder](https://mybinder.org/v2/gh/cnes/datalabs-geodes-docker-images/HEAD?urlpath=lab)

**Important:** this repository's image definition is
[`vregeodes/Dockerfile`](../../vregeodes/Dockerfile), not a root-level
`Dockerfile`, and the repository does not currently contain a Binder
configuration directory. BinderHub normally builds from the repository root;
therefore the link alone does not guarantee that Binder will run the published
`cnes/vregeodes` image. Check the Binder build log and environment before using
it for work that requires the GEODES packages. A BinderHub deployment intended
to run this VRE must be configured for this image/build context, or the
repository must add a supported root-level Binder build configuration.

The `BinderPR` GitHub workflow posts a Binder link on new pull requests; that
link is a convenience, not a verification that the VRE image was selected.
For a reproducible interactive session, use Docker or an organization-managed
JupyterHub configured with a pinned `cnes/vregeodes` tag.

## Build and run locally

From the repository root, prepare the generated dependency files and build:

```bash
make conda-lock
make apt
make build
```

Or simply to launch every make steps: 

```bash
make
```

The build requires access to `cnes/base-image:master` (or to the base image tag
selected with `--build-arg PANGEO_BASE_IMAGE_TAG=<tag>`). See
[Maintain the image](maintenance.md) for package and resource changes and
[Contributing and releases](../contributing.md) for the full build/test flow.

To run the local image after building it:

```bash
docker run --rm -it \
  -p 127.0.0.1:8888:8888 \
  -v "$PWD:/workspace" \
  -w /workspace \
  cnes/vregeodes:master \
  jupyter lab --ip=0.0.0.0
```
