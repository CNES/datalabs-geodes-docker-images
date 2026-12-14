# Image design and build flow

This repository builds one VRE image, `cnes/vregeodes`, from the
[`vregeodes/` Docker build context](../../vregeodes). Its
[`Dockerfile`](../../vregeodes/Dockerfile) extends `cnes/base-image`; the base
image contains `ONBUILD` instructions that consume the environment lock,
startup entrypoint, and resources supplied by this project.

## Dependency inputs

- `vregeodes/environment.yml` declares VRE-specific Conda and pip dependencies.
- `.base_layer/*-environment.yml` snapshots the base-notebook and
  pangeo-notebook Conda dependencies used when resolving this VRE.
- `vregeodes/conda-lock.yml` and `vregeodes/conda-linux-64.lock` record the
  solved, platform-specific environment.
- `vregeodes/packages.txt` is a generated, readable inventory of the explicit
  lock.
- `vregeodes/apt.txt` combines the VRE apt packages with the apt snapshots in
  `.base_layer/`.
- `vregeodes/resources/` holds install scripts, runtime hooks, applications,
  and configuration copied into the image.

The lock file makes the Conda environment reproducible; changing an
`environment.yml` alone does not change the packages installed by a build.
Regenerate the locks and merged apt list with the commands in
[Maintain the image](../howto/maintenance.md) and commit the generated results.

## Build and release lifecycle

The `Build` GitHub Actions workflow builds on pushes to `master`, `main`, and
`cookiecutter`, then publishes the `master` and short-SHA tags to Docker Hub.
Before building, it copies shared resources listed by `vregeodes/modules.txt`
from `CNES/datalabs-common-modules`. A pushed Git tag triggers the `Publish`
workflow, which adds the release tag and `latest` aliases to Docker Hub and
GHCR from the current `master` image.

For the precise commands and current CI limitations, see
[Contributing and releases](../contributing.md). The image build targets
`linux/amd64`.
