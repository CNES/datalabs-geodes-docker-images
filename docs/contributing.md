# Contributing and releases

## Local development

Work from a fork or a feature branch of this repository. A Linux host with
Conda and Docker is required to resolve the complete environment and build the
published `linux/amd64` image.

```bash
git clone https://github.com/CNES/datalabs-geodes-docker-images.git
cd datalabs-geodes-docker-images
git checkout -b my-change
conda env create -f environment-condalock.yml
conda activate condalock
```

Edit the relevant files in `vregeodes/`. Regenerate the lock files and merged
apt list before building:

```bash
make conda-lock
make apt
make build
```

See [Maintain the image](howto/maintenance.md) for the dependency workflow and
local handling of shared modules. The `make docker` target combines the image
build and test run; it uses `TESTDIR` for the container work directory, so set
it explicitly if using that target, for example `TESTDIR=/srv/test make docker`.

Commit source and generated dependency files together, then push the branch and
open a pull request. Inspect CI output and the image build logs. The PR workflow
currently posts a Binder link, but this alone does not confirm that Binder ran
the VRE image; see [launching with Binder](howto/launch.md#launch-with-binder).

## CI and image publication

The GitHub Actions workflows in `.github/workflows/` currently define these
behaviors:

- `Build.yml` builds `vregeodes` for `linux/amd64` on pushes to `master`,
  `main`, and `cookiecutter`, and publishes `cnes/vregeodes:master` plus a
  short-SHA tag to Docker Hub. It also checks out the common-modules repository
  and copies modules listed in `vregeodes/modules.txt` into the build context.
- `Test.yml` is configured for pull requests. Its image build and test steps
  are currently commented out; run the local build and test commands above
  rather than assuming this workflow validates the image.
- `BinderPR.yml` posts a Binder launch link on newly opened pull requests.
  Binder's build context is the repository root, while the VRE Dockerfile is
  under `vregeodes/`, so the link should not be treated as an image test.
- `Publish.yml` runs when a Git tag is pushed. It retags the current `master`
  image as both the pushed tag and `latest` on Docker Hub and GHCR. It does not
  rebuild the source at the tag; ensure the intended commit has already been
  built as `master` before creating a release tag.

The publication workflow uses registry credentials configured as GitHub
Actions secrets. Do not put credentials in the repository or image.

## Updating base-layer snapshots

The `.base_layer/` files record the base-notebook and pangeo-notebook package
inputs used by this VRE. `make update` runs `update_base_layer.py` to copy those
inputs from `CNES/datalabs-docker-images`. Review the copied Conda and apt
changes, then run `make conda-lock` and `make apt` and test the resulting image.
Treat this as a deliberate dependency upgrade rather than a routine build step.