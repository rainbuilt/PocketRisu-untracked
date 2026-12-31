## PocketRisu Untracked v1.20.2

Fork update for `rainbuilt/PocketRisu-untracked` based on PocketRisu v1.20.1.

### Changes
- Remove the **Related Links** section and its bottom divider from the home screen (`MainMenu.svelte`).
- Remove the unused `GithubIcon.svelte` component and unused `related*` translation keys (`en`, `ko`, `zh-Hant`).

### Fork Patches Preserved
- Telemetry, persistent installation IDs (`save/__instance_id`), and `/api/public-stats` remain unconditionally removed.
- All sponsorship buttons, links, supporter lists, `/api/supporters`, and funding metadata remain removed.
- Update checks compare against `rainbuilt/PocketRisu-untracked` GitHub releases locally without sending installation metadata, and `update.sh` / `install.sh` / `scripts/updater.cjs` target this fork.
- Realm proxy header stripping (`hub-proxy-headers.cjs`), removal of remote Realm announcement HTML (`hubAdditionalHTML`), removal of external CDN fonts/KaTeX/CC badges, and removal of identifying OpenRouter/proxy headers remain preserved.

### Podman (Linux amd64 / arm64)

```sh
podman pull ghcr.io/rainbuilt/pocketrisu-untracked:v1.20.2
podman volume create pocketrisu-save
podman run -d --name pocketrisu-untracked --restart=unless-stopped \
  -p 6001:6001 -v pocketrisu-save:/app/save \
  ghcr.io/rainbuilt/pocketrisu-untracked:v1.20.2
```

Open `http://YOUR_MINIPC_IP:6001`. The named volume retains data when the container is replaced. Use the existing save volume instead when migrating an installation, and back it up before migration.

The `latest` tag tracks this fork's latest container release. Both CPU architectures are included in the image manifest. Portable archives are also attached for Windows, Linux, and macOS.
