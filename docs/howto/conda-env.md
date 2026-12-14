# Install the Python environment outside Docker

The image's Conda environment is resolved for Linux (`linux-64`). To recreate
the exact environment on a compatible Linux machine, install `conda-lock` and
use the explicit lock file:

```bash
conda create -n vregeodes --file \
  https://raw.githubusercontent.com/CNES/datalabs-geodes-docker-images/master/vregeodes/conda-linux-64.lock
conda activate vregeodes
```

For reproducible work, replace `master` with a Git tag or commit that matches
the image tag you use. The lock file does not install all system applications
or services in the Docker image (for example QGIS desktop, VNC, or code-server);
it only describes the Conda environment.

To resolve a changed environment locally, see
[Maintain the image](maintenance.md). `vregeodes/packages.txt` is a readable
generated inventory; the explicit lock file is the installation source.
