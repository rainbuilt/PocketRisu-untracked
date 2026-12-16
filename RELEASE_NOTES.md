## PocketRisu Untracked v1.19.0

Upstream PocketRisu v1.19.0 sync (including the Windows portable packaging fix) for `rainbuilt/PocketRisu-untracked`, keeping all privacy and sponsorship-free fork patches intact.

### Upstream PocketRisu v1.19.0 Highlights
- **Settings, search & presets**: keyboard-navigable settings search (long-term memory, embeddings, prompt editor, advanced settings), unified list/folder search that searches inside collapsed folders and restores fold state, modal focus containment & layered `Esc` handling, prompt editor comparison for presets without templates, preset-bound tokenizer prompt counting, and bundled model registry update (30 new profiles including GPT-6.3 Astra, 9 updated).
- **Chats, assets & exports**: restore upstream split chat blocks on import/export, fix chat/folder rename selection & collapse bugs, paginate asset viewer thumbnails (96 per page) with bounded zoom slides and full search, lower memory usage and use character names on card exports, and make browser file pickers cancellable with asset ID validation and unreadable attachment recovery.
- **Mobile, Lua, plugins & server**: mobile back navigation on linked settings pages, narrow-screen & large-font layout fixes, per-character NovelAI v4/v4.5 prompts in Lua, load bundled Lua WASM from app origin, expose supported V3 plugin methods and inlay timestamps, keep V3 abort signals alive during streaming, preserve target identity across async storage/request retries, and pass bodyless (`204`/`205`/`304`) proxy responses through cleanly.

### Fork Patches Preserved
- Telemetry, persistent installation IDs (`save/__instance_id`), and `/api/public-stats` remain unconditionally removed (upstream's optional `RISU_PUBLIC_STATS_CHECK` toggle and its proxy/tests are omitted since public stats do not exist in this fork).
- All sponsorship buttons, links, supporter lists, `/api/supporters`, and funding metadata remain removed.
- Update checks compare against `rainbuilt/PocketRisu-untracked` GitHub releases locally without sending installation metadata.
- Realm proxy header stripping and removal of remote Realm announcement HTML (`hubAdditionalHTML`) remain preserved.

### Podman (Linux amd64 / arm64)

```sh
podman pull ghcr.io/rainbuilt/pocketrisu-untracked:v1.19.0
podman volume create pocketrisu-save
podman run -d --name pocketrisu-untracked --restart=unless-stopped \
  -p 6001:6001 -v pocketrisu-save:/app/save \
  ghcr.io/rainbuilt/pocketrisu-untracked:v1.19.0
```

Open `http://YOUR_MINIPC_IP:6001`. The named volume retains data when the container is replaced. Use the existing save volume instead when migrating an installation, and back it up before migration.

The `latest` tag tracks this fork's latest container release. Both CPU architectures are included in the image manifest. Portable archives are also attached for Windows, Linux, and macOS.

### Validation

Typecheck, production build, server/unit tests, privacy regression tests, and portable server-deps verification pass. Existing UI accessibility warnings remain. Arbitrary user-installed plugins and remote content can make their own network requests.
