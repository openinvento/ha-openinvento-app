# OpenInvento for Home Assistant

Home Assistant app for [OpenInvento](https://github.com/openinvento/openinvento), a self-hosted inventory manager. It runs the upstream container, persists all application data in the Home Assistant app data volume, and exposes its web interface on a configurable host port.

## Add this repository

Add this repository to Home Assistant using the button below:

[![Open your Home Assistant instance and show the add app repository dialog with this repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fopeninvento%2Fha-openinvento-app)

Or open the OpenInvento app directly; the repository is added first if needed:

[![Open your Home Assistant instance and show the dashboard of the OpenInvento app.](https://my.home-assistant.io/badges/supervisor_app.svg)](https://my.home-assistant.io/redirect/supervisor_app/?app=6483f44e_openinvento&repository_url=https%3A%2F%2Fgithub.com%2Fopeninvento%2Fha-openinvento-app)

Alternatively, add it manually: open **Settings → Apps → Install app → ⋮ → Repositories**, enter the URL below, and select **Add**:

`https://github.com/openinvento/ha-openinvento-app`

Then install **OpenInvento**, configure its URL, initial administrator credentials, and secret key, and start the app. Host port `8080` is configured by default; change it under **Network** if needed. See [DOCS.md](DOCS.md) for details.

## Development

The repository root is the app directory. The Dockerfile extends the upstream multi-architecture image and uses `run.py` to translate Supervisor options into the environment variables documented by OpenInvento.

## Publishing an app image

The release workflow builds `amd64` and `aarch64` images and publishes a combined image to GitHub Container Registry. A scheduled workflow checks the upstream OpenInvento releases daily. When it finds a newer stable release, it removes the leading `v` from the version, updates `config.yaml`, adds a linked entry to [CHANGELOG.md](CHANGELOG.md), builds and publishes the image, and creates a matching GitHub release here. You can also start the check from the Actions tab with **Sync OpenInvento release → Run workflow**.
