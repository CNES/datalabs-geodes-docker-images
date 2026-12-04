# Datalabs GEODES Docker image

This documentation covers the `cnes/vregeodes` image: how to use it, build it,
and maintain its Conda, pip, apt, and resource dependencies.

## Get started

- [Launch the image](howto/launch.md): registries, Docker, Binder, and local use.
- [Maintain the image](howto/maintenance.md): add dependencies and resources,
  regenerate lock files, build, and test.
- [Create a derived image](howto/custom-image.md): extend the published image
  without maintaining a fork.
- [Install the Conda environment](howto/conda-env.md) outside Docker.

## Project reference

- [Contributing and releases](contributing.md)
- [Image design and build flow](topic/design.md)
- [Runtime environment variables](topic/environment-variables.md)

```{toctree}
:hidden:
:maxdepth: 2
howto/launch.md
howto/maintenance.md
howto/custom-image.md
howto/conda-env.md
contributing.md
topic/design.md
topic/environment-variables.md
```
