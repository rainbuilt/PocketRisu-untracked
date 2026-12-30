## PocketRisu Untracked v1.20.1

Upstream PocketRisu v1.20.0 & v1.20.1 sync for `rainbuilt/PocketRisu-untracked`, keeping all privacy and sponsorship-free fork patches intact.

### Upstream PocketRisu v1.20.0 & v1.20.1 Highlights
- **RapidCBS & Character Onboarding (v1.20.1)**: RapidCBS enabled by default with a legacy CBS parser option and aligned token counting / database context; character onboarding forms, live custom HTML support, and preserved plugin button widths alongside custom onboarding.
- **Character management, lorebooks & UI**: inactivity filters, estimated size sorting, and protection pins; lorebook scanning of the selected greeting within search depth and all available messages in short chats; chat controls, image hiding, streamed module imports, filtered plugin data, guarded patches, and configurable plugin load order; bundled model registry sync (including Claude Opus/Sonnet 5.6 and Gemini Helium profiles).
- **Storage, backups & reliability**: batch reclamation of unreferenced database chunks without `VACUUM`; atomic save migrations and serialized database saves; staged backup imports restoring the database and inlays together across interruptions; preserved SaveKV blocks, cold storage identity, and non-PNG backup assets; pending send guards and reply recovery after character reactivation; single-run preset body interceptors with native JSON callbacks; complete model response recovery and single post-processing pass.
- **Security, updates & hardening**: hardened proxy handling, authentication, asset access, logs, MCP endpoint validation, pagination bounds, CharX size limits, TLS certificate preservation during `update.sh`, and rejection of unsupported portable update targets before downloading.

### Fork Patches Preserved
- Telemetry, persistent installation IDs (`save/__instance_id`), and `/api/public-stats` remain unconditionally removed.
- All sponsorship buttons, links, supporter lists, `/api/supporters`, and funding metadata remain removed.
- Update checks compare against `rainbuilt/PocketRisu-untracked` GitHub releases locally without sending installation metadata, and `update.sh` / `install.sh` / `scripts/updater.cjs` target this fork.
- Realm proxy header stripping (`hub-proxy-headers.cjs`), removal of remote Realm announcement HTML (`hubAdditionalHTML`), removal of external CDN fonts/KaTeX/CC badges, and removal of identifying OpenRouter/proxy headers remain preserved.

### Podman (Linux amd64 / arm64)

```sh
podman pull ghcr.io/rainbuilt/pocketrisu-untracked:v1.20.1
podman volume create pocketrisu-save
podman run -d --name pocketrisu-untracked --restart=unless-stopped \
  -p 6001:6001 -v pocketrisu-save:/app/save \
  ghcr.io/rainbuilt/pocketrisu-untracked:v1.20.1
```

Open `http://YOUR_MINIPC_IP:6001`. The named volume retains data when the container is replaced. Use the existing save volume instead when migrating an installation, and back it up before migration.

The `latest` tag tracks this fork's latest container release. Both CPU architectures are included in the image manifest. Portable archives are also attached for Windows, Linux, and macOS.

### Validation

Typecheck, production build, server/unit tests, compat/privacy regression tests, `update.sh` tests, and portable server-deps verification pass. Existing UI accessibility warnings remain. Arbitrary user-installed plugins and remote content can make their own network requests.
