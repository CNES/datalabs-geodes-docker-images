# Maintain the `vregeodes` image

The Docker build context is [`vregeodes/`](../../vregeodes). The repository
root contains the Makefile and the base-layer snapshots used to resolve
dependencies.

## Where to make changes

| Change | Edit | Then |
|---|---|---|
| Conda package or version constraint | `vregeodes/environment.yml` | Run `make conda-lock`. |
| pip-only Python package | `vregeodes/requirements.txt` | Installed during `make build`. |
| Debian/Ubuntu package shared by the image | `vregeodes/apt.txt` | Run `make apt`. |
| Application or configuration files | Add them under `vregeodes/resources/<name>/` | Follow the neighboring resource install-script pattern and build/test. |
| Shared module from `CNES/datalabs-common-modules` | Add its directory name to `vregeodes/modules.txt` | CI copies the listed module into `vregeodes/resources/`; see local-build notes below. |
| Base image package set | The relevant `.base_layer/*` snapshot | Regenerate both the Conda lock and merged apt list, then review the full diff. |
| To retrieve updates from `cnes/datalabs-docker-images` | Nothing | Run `make update` |


`environment.yml` expresses direct dependencies and constraints. The lock
files capture the resolved environment; do not hand-edit them. `packages.txt`
is generated from `conda-linux-64.lock` and should not be edited manually.
The lock is platform-specific (`linux-64`), matching the published
`linux/amd64` image.

## Add Conda or packages

Add a Conda package to `vregeodes/environment.yml` under `dependencies`, with
an appropriate version constraint. 

`make conda-lock` combines `vregeodes/environment.yml` with
`.base_layer/base-notebook-environment.yml` and
`.base_layer/pangeo-notebook-environment.yml`, creates `vregeodes/conda-lock.yml`
and `vregeodes/conda-linux-64.lock`, then regenerates `vregeodes/packages.txt`.
Commit all generated changes together with the source YAML. Review the lock
diff to make sure the solver did not unexpectedly upgrade unrelated packages.

If solving fails, resolve the incompatible package constraints in the source
environment files. Do not repair the generated lock manually.

## Add apt packages

Add ordinary OS package names, one per line, to `vregeodes/apt.txt`, then run:

```bash
make apt
```

This merges the VRE list with the base-notebook and pangeo-notebook apt
snapshots, removing comments, blank lines, and duplicates, and writes the
sorted result back to `vregeodes/apt.txt`. Review the resulting file before
committing. Dependencies needed only by one application can instead be
installed in that application's `resources/<name>/install.sh`, following the
existing scripts and keeping installation failures visible.

## Add resources and shared modules

Put application files, install scripts, and configuration under
`vregeodes/resources/<name>/`. Use executable `install.sh` scripts for
installation steps and name runtime hooks `start-notebook-<name>.sh`. Existing
examples include `resources/otb/`, `resources/vscode/`, `resources/vnc/`, and
`resources/qgis/`. Keep a runtime hook in the application folder and have its
installer copy it to `/usr/local/bin/` and mark it executable, as the existing
OTB and VNC installers do.

For code maintained in the common-modules repository, add the module directory
name on its own line in `vregeodes/modules.txt`. The `Build` workflow checks out
`CNES/datalabs-common-modules` and copies each listed module into
`vregeodes/resources/` before building. For a local build, perform the same
copy into `vregeodes/resources/` before `docker build`; `make docker` does not
fetch shared modules itself. Do not commit generated copies of shared modules
unless the project intentionally adopts them as local resources.

The base image supplies the Docker `ONBUILD` behavior used by this project.
When changing resource layout or build hooks, follow the existing patterns and
validate against the actual base image; consult the
[base-image repository](https://github.com/CNES/datalabs-docker-images) if the
base-image hook behavior needs to change.

## Build and test a change

From the repository root, after preparing any shared-module resources:

```bash
make conda-lock
make apt
make build
```

The test command follows the CI workflow and runs the repository's pytest
checks in the image. Start the resulting image interactively using the
commands in [Use the `vregeodes` image](launch.md).
