## PocketRisu Untracked v1.18.0

Upstream PocketRisu v1.18.0 sync for `rainbuilt/PocketRisu-untracked`, keeping all privacy and sponsorship-free fork patches intact.

### Upstream PocketRisu v1.18.0 Highlights
- **Data-loss prevention (11 fixes)**: preserve session write locks across server restarts, flush pending saves on `SIGHUP`, preserve `save/`, `backups/`, and TLS certificates across updates/reinstalls, keep pre-import snapshots during backup imports, prevent autosave deadlocks after connection drops, and keep replies/rerolls/continues attached to their target chats.
- **RisuAI v2026.10.295 sync & security**: V3 plugin `dbWrite` permission prompt, `.risum` low-level access confirmation, stricter hub origin and file path checks, V3 `createInlay`, ComfyUI workflow JSON import, NovelAI `nai-diffusion-5-full-medium`, and bundled model registry refresh.
- **Fixes & UX**: mask password dialog inputs, fix special-token counting in tiktoken, fix V3 `getFetchLogs()` for bracketed/spaced provider names, preserve server `backups/` during portable updates, add delete-all for regex script lists, and add fixed-size Realm preview with card skeleton loading.

### Fork Patches Preserved
- Telemetry, persistent installation IDs (`save/__instance_id`), and `/api/public-stats` remain removed.
- All sponsorship buttons, links, supporter lists, `/api/supporters`, and funding metadata remain removed.
- Update checks compare against `rainbuilt/PocketRisu-untracked` GitHub releases locally without sending installation metadata.
- Realm proxy header stripping and removal of remote Realm announcement HTML (`hubAdditionalHTML`) are preserved alongside upstream's new card skeleton loading.

### Podman (Linux amd64 / arm64)

```sh
podman pull ghcr.io/rainbuilt/pocketrisu-untracked:v1.18.0
podman volume create pocketrisu-save
podman run -d --name pocketrisu-untracked --restart=unless-stopped \
  -p 6001:6001 -v pocketrisu-save:/app/save \
  ghcr.io/rainbuilt/pocketrisu-untracked:v1.18.0
```

Open `http://YOUR_MINIPC_IP:6001`. The named volume retains data when the container is replaced. Use the existing save volume instead when migrating an installation, and back it up before migration.

The `latest` tag tracks this fork's latest container release. Both CPU architectures are included in the image manifest. Portable archives are also attached for Windows, Linux, and macOS.

### Validation

Typecheck, production build, server/unit tests, privacy regression tests, and portable server-deps verification pass. Existing UI accessibility warnings remain. Arbitrary user-installed plugins and remote content can make their own network requests.
