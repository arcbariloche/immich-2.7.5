# Immich Fotos — v2.7.5

Community App Store package for **UmbrelOS 2.1 / x86-64 (AMD64)**.

## Repository layout

```text
.
├── umbrel-app-store.yml
└── immich-2-7-5/
    ├── umbrel-app.yml
    └── docker-compose.yml
```

The store ID is `immich-2-7-5`; therefore the app ID and directory name are
`immich-2-7-5`.

## Add the store to Umbrel

1. Create a GitHub repository from the Umbrel Community App Store template.
2. Copy the contents of this ZIP into the repository root.
3. Push the repository to GitHub.
4. In Umbrel, open **App Store → Community App Stores → Add**, and paste the
   repository URL.
5. Refresh the store and install **Immich 2.7.5**.

Template and instructions: https://github.com/getumbrel/umbrel-community-app-store

## Important notes

- This package pins the Immich server and machine-learning images to `v2.7.5`.
- `platform: linux/amd64` intentionally restricts this package to x86-64 systems.
- Uploads, PostgreSQL, Valkey and the ML model cache are persisted below
  `${APP_DATA_DIR}/data`.
- The PostgreSQL and Valkey image digests were retained from the uploaded
  `docker-compose.yml`.
- This is a **separate Immich installation** with a fresh database and media
  directory. It does not import or reuse an existing Immich database or library.
- Do not point this app at an existing Immich database or upload directory.
  Back up any existing Immich installation before attempting migrations.
- Immich has its own login, so the Umbrel app proxy authentication is disabled;
  create a strong Immich administrator password on first launch.
- The compose package has not been installed or integration-tested on the
  user's Umbrel device. Validate it on a test system before relying on it for
  irreplaceable photos.
