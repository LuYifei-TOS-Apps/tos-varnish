# Varnish Cache for TOS 7

Varnish listens on the NAS at `http://127.0.0.1:19563` with a 64 MiB in-memory cache. The bundled page is served until an upstream is configured. Place one full backend URL, such as `https://example.com`, in the `backend-url` file under `DockerAppData/varnish` on the selected volume, then restart the app.

Use this cache in front of a service whose responses are suitable for sharing. Use an authenticated HTTPS gateway if clients outside the NAS need access. Preserve the backend URL when backing up application configuration. Cache contents are rebuilt after a restart.

[Official image guide](https://hub.docker.com/_/varnish#how-to-use-this-image) · [Privacy policy](PRIVACY.md)
