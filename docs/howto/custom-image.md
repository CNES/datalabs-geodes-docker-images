# Create an image derived from `vregeodes`

If you only need a few extra packages or files, build a small image on top of a
published VRE tag instead of forking this repository. Pin a release tag or
commit tag when you need a stable base.

Create a `Dockerfile`:

```dockerfile
FROM cnes/vregeodes:<tag>

USER root
RUN apt-get update \
    && apt-get install --yes --no-install-recommends <apt-package> \
    && rm -rf /var/lib/apt/lists/*

USER ${NB_USER}
```

Replace `<tag>` and `<apt-package>` with the desired values. For Python
dependencies, prefer a Conda environment managed in a fork of this project so
that packages are locked and tested with the rest of the environment. If you
install Python packages in a derived Dockerfile, install them into the
environment that the base image activates and validate the resulting image.

Build and run it:

```bash
docker build --platform linux/amd64 -t my-vregeodes:dev .
docker run --rm -it \
  -p 127.0.0.1:8888:8888 \
  -v "$PWD:/workspace" \
  -w /workspace \
  my-vregeodes:dev \
  jupyter lab --ip=0.0.0.0
```

If the change is intended to be part of the shared GEODES environment, update
this repository instead. See [Maintain the image](maintenance.md) for Conda,
pip, apt, and resource changes.
