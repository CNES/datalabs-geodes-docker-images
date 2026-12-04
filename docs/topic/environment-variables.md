# Runtime environment and startup hooks

The image entrypoint sets `PANGEO_ENV=vregeodes`. When both
`PANGEO_SCRATCH_PREFIX` and `JUPYTERHUB_USER` are set, it also sets
`PANGEO_SCRATCH` to `<PANGEO_SCRATCH_PREFIX>/<JUPYTERHUB_USER>/`. The scratch
path is a URL and can refer to cloud storage; the image does not create or
grant access to that storage location.

Before executing the container command, the entrypoint sources each file in
`/usr/local/bin/` whose name contains `start-notebook-`. These scripts run in
the entrypoint shell, so exported variables are inherited by the requested
command. Keep startup scripts short, executable, and explicit about failures.
Do not put credentials in the image or scripts.

For an application-specific startup hook, place the script in
`vregeodes/resources/<application>/` and have the corresponding installer copy
it to `/usr/local/bin/` and mark it executable. For example:

```bash
cp resources/example/start-notebook-example.sh /usr/local/bin/
chmod +x /usr/local/bin/start-notebook-example.sh
```

```bash
#!/bin/bash
export EXAMPLE_MODE="enabled"
```

The image's main `start` script finally executes the command passed to
`docker run`, so a startup hook should configure the environment rather than
replace the container command.
