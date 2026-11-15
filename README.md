# ModSync

| Side | Status | Notes |
| --- | --- | --- |
| **Server** | Optional | Only to keep a dedicated server's own `mods/` in line with the manifest. Clients sync without it (the manifest URL is set on the client). |
| **Client** | Required | Syncing happens here, before the player joins. Clients without it can still join, they just don't sync. |
| **Singleplayer** | Supported | Packs with singleplayer content can [sync at startup](#syncing-at-startup-for-packs-with-singleplayer-content). |

A Minecraft mod that keeps a client's `mods/` folder in sync with what a server requires.
The player joins, sees a diff of what will change, accepts it, and the files are swapped in
after the game exits. A pack with singleplayer content can
[sync at startup](#syncing-at-startup-for-packs-with-singleplayer-content) instead. A
dedicated server can keep its own `mods/` in line with the same manifest.

Multi-loader: Fabric, NeoForge and Forge, Minecraft 1.20.1 through 1.21.8.

> **Status: syncing works with a client-side manifest URL.** List the server's manifest in
> `config/modsync-servers.json` (see [Configuration](#configuration)) and joining that server
> syncs first.
> The server cannot announce its manifest yet. See [Roadmap](#roadmap).

## How it works

1. When the player joins a server, before any connection is opened, the client fetches that
   server's manifest — a JSON file listing every managed file with its size, hashes and download
   URLs. The URL comes from `config/modsync-servers.json`. Syncing before connecting
   matters: a client with the wrong mods is usually refused during the handshake.
2. It scans the game directory and diffs it against that manifest. Files are matched by hash,
   so a renamed-but-identical jar is not re-downloaded.
3. The player is shown what will be installed, replaced and moved aside, and can sync, join
   without syncing, or go back. A client that is already up to date joins without seeing it.
4. Accepted files download into a content-addressed cache, verified by hash as they stream.
5. The plan is written to a journal, Minecraft exits, and a small helper JVM applies the
   journal and swaps the files in. Windows will not let a running game's jars be replaced,
   which is why the swap happens after exit rather than in-process.

Nothing is ever deleted. Files the manifest displaces are **moved to quarantine**, so a bad
plan is always recoverable by hand.

### Profiles and the content cache

Downloads land in one content-addressed store (`modsync/cache/`) shared by every server, and
each pack gets a profile that hard-links out of it. A mod used by five servers is stored once,
and switching between servers is a relink rather than a re-download. Hard links fall back to
copies where the filesystem refuses them; symlinks are deliberately unused, because they need
Developer Mode or elevation on Windows.

### Crash safety

The journal has three verbs — `MKDIR`, `MOVE`, `LINK` — and none of them destroy anything.
Every operation is idempotent, so recovering from a crash mid-apply means replaying the
journal from the top. The test suite kills the applier between every pair of operations and
asserts the end state is identical each time.

## Manifest format

Format version 1. A bare JSON array is the pre-v1 sketch and is rejected by the parser.
**[docs/manifest-format.md](docs/manifest-format.md)** is the complete field-by-field
reference for anyone generating manifests.

```json
{
  "formatVersion": 1,
  "packId": "my-pack",
  "packName": "My Pack",
  "packVersion": "1.2.3",
  "generatedAt": "2026-09-04T11:30:00Z",
  "unlistedPolicy": "quarantine",
  "files": [
    {
      "id": "modrinth:AANobbMI",
      "label": "sodium.jar",
      "path": "mods/sodium.jar",
      "size": 1234567,
      "hashes": { "sha512": "...", "sha1": "..." },
      "urls": ["https://cdn.modrinth.com/..."],
      "policy": "require",
      "side": "both"
    }
  ]
}
```

| Field | Values | Meaning |
|---|---|---|
| `policy` | `require`, `recommend`, `optional`, `forbid` | Whether the player may decline the file |
| `side` | `client`, `server`, `both` | Where the file belongs |
| `urls` | list of mirrors | First URL that verifies wins |
| `manual` | `{ "url", "fileName" }` | Page the player downloads the file from in their browser, for files with no `urls` (see below) |
| `unlistedPolicy` | `quarantine` (default), `keep` | What happens to files the manifest does not mention |

Before syncing, the player gets one page of tick boxes for `recommend` files (ticked by default)
and one for `optional` files (unticked by default). A page only lists files that are missing or
have changed. **Don't ask again** keeps those choices, stored per pack in
`modsync/profiles/<pack>/choices.json`, until the server ships a different version of one of
the files. `require` and `forbid` files are never asked about.

To change a choice later, use `/modsync optional` (client-side; a screen for this is planned):

```
/modsync optional <pack>                 # list remembered choices
/modsync optional <pack> remove <mod>    # move an installed optional mod aside on the next join
/modsync optional <pack> forget <mod>    # ask about this mod again
/modsync optional <pack> reset           # ask about everything again
```

`<pack>` is the folder name under `modsync/profiles/`, and `<mod>` is the id shown by the list;
both tab-complete. Removal goes through the normal sync, so the jar is moved to
`modsync/quarantine/` when Minecraft closes, not deleted.

### Files that must be downloaded in the browser

Many CurseForge authors disable third-party downloads, so ModSync is not allowed to fetch
their jars. Such an entry carries a `manual` block instead of `urls`:

```json
"manual": {
  "url": "https://www.curseforge.com/minecraft/mc-mods/jei/download/5846880",
  "fileName": "jei-1.21.1-neoforge-19.21.0.247.jar"
}
```

After the player clicks **Sync**, a screen lists these files. Clicking one opens its CurseForge
page in the browser. ModSync watches the downloads folder, and copies each file into its cache
once one arrives with the right SHA-512. The browser renaming a file does not matter. When
everything has arrived, the sync carries on by itself. Files can also be dragged onto the game
window, and **Add folder…** points ModSync at a different downloads folder. The page has to be
on an [allowed host](#security-model), so a manifest cannot send players to an arbitrary site.
A file downloaded once is cached for every pack that uses it.

A dedicated server has no browser. It looks in `modsync/import/` instead, and its log lists the
pages to download from. `/modsync export resolve` writes `manual` blocks for CurseForge files
whose download is withheld. Building them by hand is described in
[docs/manifest-format.md](docs/manifest-format.md#manual-downloads).

### Updates

`quarantine` makes the manifest a whitelist, which is what makes updates free: when a pack
moves from `sodium-0.6.12.jar` to `0.6.13`, the old jar simply becomes unlisted, is moved
aside, and the new one is installed. No install-state bookkeeping, and two versions of one mod
can never coexist.

## Keeping the server in sync

A dedicated server running ModSync can follow the same manifest as its players. Set
`manifestUrl` in `config/modsync-server.json`, which is created on first start:

```json
{
  "manifestUrl": "https://packs.example.net/main.json",
  "alwaysKeep": ["mods/spark-*.jar"],
  "approvedHosts": [],
  "parallelDownloads": 4,
  "restartAfterUpdate": false
}
```

The server checks the manifest in the background as it starts, and again when an operator runs
`/modsync update`. It takes the entries with `side` set to `server` or `both`, installs
`require` and `recommend` files, skips `optional` ones (nobody is there to pick them), and
downloads into the same content cache a client uses. The swap happens **after the server
stops**, once the world has been saved, so a running server is never changed under itself.
Displaced files go to `modsync/quarantine/` exactly as on a client.

| Key | Default | Meaning |
|---|---|---|
| `manifestUrl` | `""` | The manifest to follow. Empty means the server never syncs |
| `alwaysKeep` | `[]` | Globs ModSync must never quarantine or replace |
| `approvedHosts` | `[]` | Extra download hosts, beyond the built-in allowlist |
| `parallelDownloads` | `4` | Concurrent downloads (clamped to 1–16) |
| `restartAfterUpdate` | `false` | Stop the server as soon as a startup update is ready, so it is applied straight away |

`restartAfterUpdate` only helps when something starts the server again after it stops: a
hosting panel, a systemd unit, or a start script with a loop. It never stops a server with players
online; the update then waits for the next stop. Without it, updates found at startup or by
`/modsync update` are applied the next time the server is stopped.

With `unlistedPolicy: quarantine`, the manifest is a whitelist on the server too. A
server-only mod the manifest does not list, such as a permissions plugin, is moved aside
unless the manifest lists it with `"side": "server"` or it matches `alwaysKeep`. Client-only
jars that ended up on the server are moved aside for the same reason. The same applies to
`config/` if the manifest manages any file in it.

Files the manifest marks for [browser download](#files-that-must-be-downloaded-in-the-browser)
have to be placed in `modsync/import/` by hand. Until a `require` one is there, the update is
blocked and the log lists each missing file with the page to download it from. A missing
`recommend` one is skipped and the rest of the update goes ahead. Drop the files in and run
`/modsync update`.

If the check fails (manifest host down, bad manifest, a download that does not verify), nothing is
staged and the server starts with what it has. On Windows, where a running JVM locks its jars,
the swap is handed to the same helper process the client uses.

## Creating a manifest — `/modsync export`

Exports the files in a folder into a publishable manifest, with filenames, sizes and hashes
filled in for you.

```
/modsync export <folder> [packName] [packVersion]
/modsync export resolve <folder> [packName] [packVersion]
```

The plain form is offline and writes hashes only. Add `resolve` to look each file up on
Modrinth and CurseForge and fill in its download URL. A CurseForge file whose author disabled
third-party downloads gets a `manual` block pointing at its CurseForge page instead, so
players download it in their browser. Anything neither host recognises is still exported,
just without a `urls` entry, and the command tells you how many need one
before the manifest is publishable. A host being down degrades to "fewer URLs filled in",
never to a lost export.

`<folder>` must be one of `config`, `defaultconfigs`, `kubejs`, `mods`, `resourcepacks`,
`scripts` or `shaderpacks` — tab-completion lists them. Only `mods`, `resourcepacks` and
`shaderpacks` are looked up remotely; a config file has no project behind it, so querying it
would spend a request to learn nothing.

Exported entries start as `require`/`both`, except `resourcepacks` and `shaderpacks` which
start as `optional`/`client` — nobody should be blocked from joining because they declined a
shaderpack. Edit the exceptions before publishing.

Each run writes a new timestamped file to `.minecraft/modsync/exports/`, so an export you have
already edited is never overwritten. Files starting with `.` and files ending in `.disabled`
are skipped, as are symlinks.

The command is client-side, so it sees your shaderpacks and client-only mods. It is also
registered on dedicated servers for operators (permission level 2), where it warns that
client-only content is not installed there and will be missing from the export.

## Hosting a manifest

A manifest is a static JSON file; ModSync does not care what serves it. A web server, GitHub
Pages, an object-storage bucket or your own tooling all work, as long as:

- it is reachable over **HTTPS** by every player (and by the server, if it syncs too);
- the file is valid format v1. Start from `/modsync export resolve` and edit the result;
- every non-`forbid` entry has a `sha512`, a `size` and at least one URL ModSync may download
  from, or a [`manual`](#files-that-must-be-downloaded-in-the-browser) page.

Mods hosted on Modrinth, CurseForge or GitHub can keep their original URLs. Anything else
(private builds, configs, a jar no public host carries) can sit on the same host as the
manifest: that host is trusted automatically over HTTPS, so players do not have to add it to
`approvedHosts`. Every file is pinned by its SHA-512, so the host cannot serve anything the
manifest does not describe.

The client fetches the manifest once per join, so caching headers are optional. To ship an
update, replace the file: the next join diffs against the new version. Keep old file URLs
working until players have moved on, or a client that fetched the old manifest moments earlier
fails its download and has to rejoin.

### modsync-web

[modsync-web](https://github.com/frs-projects/modsync-web) is a standalone web app that
builds, publishes and serves manifests, so nobody has to edit the JSON by hand. Its admin panel
adds files from Modrinth and CurseForge search, from an HTTPS URL, or by upload (for jars and
configs no mod site carries), and can import a `/modsync export resolve` manifest to start a
pack from. It checks files for updates daily.

Publishing freezes the pack into a release, and players always get the live one, so edits change
nothing until you publish again and any earlier release can be rolled back to. Publishing is
refused for a manifest the client would reject, and warns about download hosts the client does
not trust by default. Each pack is served at `/manifests/<pack>.json`, which is the URL to put in
`config/modsync-servers.json`. Uploads are served from the same host, so they are trusted
automatically when the app runs over HTTPS.

It ships as a Docker image; see its README for deployment.

## Commands and controls

ModSync has no key bindings.

| Command | Side | Action |
| --- | --- | --- |
| `/modsync export [resolve] <folder> [packName] [packVersion]` | Client; dedicated server for operators (level 2) | Writes a manifest for a folder ([details](#creating-a-manifest--modsync-export)) |
| `/modsync optional <pack>` | Client | Lists remembered choices for optional files |
| `/modsync optional <pack> remove\|forget <mod>` | Client | Moves an optional mod aside on the next join, or asks about it again |
| `/modsync optional <pack> reset` | Client | Asks about everything again |
| `/modsync update` | Dedicated server, operators | Checks the server's manifest now; changes are applied when the server stops |

On the sync screen:

| Input | Action |
| --- | --- |
| Click a row (tick box pages) | Ticks or unticks that file |
| Click a row (browser download page) | Opens that file's download page in the browser |
| Drag files onto the game window (browser download page) | Imports them, like a download arriving in the watched folder |
| Scroll wheel | Scrolls the list |
| **Esc** | Same as **Cancel** / **Back**: leaves the screen without syncing |

## Configuration

Two files, both created the first time the game starts. They are separate because one is meant
to ship with a modpack and the other must never be.

### `config/modsync-servers.json` — which manifest each server uses

Ship this one with your pack, so players sync without editing anything:

```json
{
  "servers": {
    "play.example.net": "https://packs.example.net/main.json",
    "test.example.net:25566": "https://packs.example.net/test.json"
  }
}
```

`servers` is an object, not a list. The key is the address as typed in the server list. A key
without a port means port 25565, and host names match regardless of case. If the file is
malformed, the log says so and nothing syncs; if no key matches, the log says that too. The
file is read on every join, so an edit takes effect without restarting the game. Files served
from the manifest's own host are trusted for download when the manifest URL is `https://`, so
the host can serve jars of its own (see [Hosting a manifest](#hosting-a-manifest)).

#### Syncing at startup, for packs with singleplayer content

Syncing on join leaves singleplayer worlds running whatever mods the player last had. A pack
with singleplayer content can sync when the game starts instead, by naming its manifest in
the same file:

```json
{
  "servers": {},
  "startupManifest": "https://packs.example.net/main.json"
}
```

It is off unless the pack sets it (a new file has `"startupManifest": ""`, and a file from
before 0.1.7 gets the key added the next time the game starts). When it is set,
the first title screen of each session is replaced by the sync screen, with the same pages of
tick boxes, review and browser downloads as on join. A pack that is already up to date goes
straight on to the title screen. After a sync the player quits and restarts, as on join; the
player can also choose **Continue without syncing** or **Later** and play with the mods they
have. `servers` keeps working alongside it, so a server with its own manifest still syncs on
join. If it uses the startup manifest, the join finds the pack already up to date and goes
straight in.

The sync screen takes the place of Minecraft's own title screen. Menu mods that restyle that
screen, such as Mod Menu, work fine. So do mods that swap in a main menu of their own through
Forge's or NeoForge's `ScreenEvent.Opening`, such as Battlegrounds Menu: ModSync takes the
title screen before that event fires, and the custom menu appears once the sync screen is done.
A mod that never opens Minecraft's title screen at all, or replaces it from a mixin of its own
that runs first, means the startup sync never starts; players then sync only when they join a
listed server. Check a pack that uses such a mod before relying on this.

0.1.2 kept these URLs as `manifestOverrides` in the client config. They are moved here
automatically the first time a newer version starts.

### `modsync/modsync.json` — personal client settings

| Key | Default | Meaning |
|---|---|---|
| `alwaysKeep` | `mods/iris-*.jar`, `mods/sodium-extra-*.jar`, `shaderpacks/**` | Game-dir-relative globs ModSync must never quarantine or replace |
| `approvedHosts` | `[]` | Extra download hosts you trust, beyond the built-in allowlist |
| `parallelDownloads` | `4` | Concurrent downloads (clamped to 1–16) |
| `autoProbe` | `true` | Probe the server's endpoint automatically when joining |
| `curseForgeApiKey` | `""` | Personal key for `/modsync export resolve` |
| `downloadFolders` | `[]` | Extra folders to watch for files downloaded in the browser, on top of the detected downloads folder and `modsync/import/`. `~/` is expanded. **Add folder…** on the sync screen adds to this list |

`alwaysKeep` is the important one. Without it, the first sync to any server sweeps away the
client-side mods that no server can know about.

### CurseForge API key

CurseForge lookups need a personal API key from
[console.curseforge.com](https://console.curseforge.com):

```json
{
  "curseForgeApiKey": "your-key-here"
}
```

Without a key, `resolve` asks Modrinth only, and CurseForge-only files come back with no URL.

> **⚠️ Never ship `modsync/modsync.json` in a published modpack.** Most packs are built by
> zipping a working game directory, which is exactly how a private API key ends up on the
> internet. The key is yours, not the pack's. That is why the server URLs live in a separate
> file under `config/`, and exports in `modsync/exports/`: both can be handed out without
> handing over your config. If you
> ever do leak a key, revoke it in the CurseForge console.

## Security model

A manifest arrives from a remote server, so it is treated as untrusted input throughout.

- **Where files may be written.** Only `mods`, `config`, `defaultconfigs`, `resourcepacks`,
  `shaderpacks`, `kubejs` and `scripts`. Traversal, absolute paths and writes through
  pre-existing symlinks are all rejected.
- **Where files may come from.** Downloads are restricted to `modrinth.com`, `curseforge.com`,
  `forgecdn.net`, `github.com` and `githubusercontent.com`, plus anything you add to
  `approvedHosts`. The same list decides which `manual` pages ModSync will open in your
  browser.
- **Files you download by hand are hash-checked like any other.** ModSync copies a file out of
  your downloads folder only if its SHA-512 matches the manifest. The original is never moved
  or deleted.
- **Parser limits, enforced before allocation.** 10,000 files, 512-character paths, 16 URLs per
  entry, 2,048-character URLs, 16 GiB per file. The parser reads field by field off the JSON
  rather than reflecting into a class, so its errors name what an admin actually needs to fix.
- **Your keep rules beat the server's instructions.** `alwaysKeep`, plus built-in protection
  for ModSync's own jar and the loader, override any manifest. Losing ModSync mid-sync is not
  recoverable from inside the game. The one exception is a self-update: when a manifest
  `require`s a ModSync jar, any other ModSync jar in `mods/` is quarantined, so two copies
  never load side by side.
- **Quarantine stays inside the roots the manifest touches.** A pack that only manages `mods/`
  cannot sweep your `shaderpacks/`.
- **Everything is verified by hash while it streams**, against SHA-512 (and SHA-1 where given).

## Building

Requires JDK 25 for the Gradle daemon — Loom refuses to set up Minecraft on a daemon older
than the version Minecraft itself requires, and the newest targets want 25. Individual nodes
still compile to Java 17 or 21 as appropriate.

```bash
./gradlew :core:test      # loader-independent engine tests
./gradlew buildAll        # all 8 loader/version nodes
./gradlew checkAll        # every node's checks, including verifyModMetadata
./gradlew collectJars     # gather every node's jar into build/libs
```

To work on a single node, switch the tree with
`./gradlew "Set active project to 1.21.1-fabric"`.

### Supported targets

| Minecraft | Fabric | NeoForge | Forge | Java |
|---|---|---|---|---|
| 1.20.1 | ✅ | — | ✅ 47.4.23 | 17 |
| 1.21.1 | ✅ | ✅ 21.1.249 (primary) | — | 21 |
| 1.21.4 | ✅ | ✅ 21.4.157 | — | 21 |
| 1.21.8 | ✅ | ✅ 21.8.54 | — | 21 |
| 26.2 | blocked | blocked | — | 25 |

Adding a target is one `match(...)` line in `settings.gradle.kts` plus a
`versions/<node>/gradle.properties`. 26.x is blocked on toolchain support for unobfuscated
Minecraft; [NOTES.md](NOTES.md) explains why, along with the rest of the build's reasoning.

## Project layout

```
core/     Pure Java engine — no Minecraft, no mappings, compiled and tested once
src/      Loader-facing layer — entrypoints and the /modsync command tree
versions/ Per-target Stonecutter nodes and their dependency versions
```

`:core` is where nearly everything lives:

| Package | Responsibility |
|---|---|
| `manifest` | Format v1 model, hand-written parser, limits |
| `security` | `PathSandbox` (where a manifest may write), `HostAllowlist` (where files may come from) |
| `hash` | SHA-512 + SHA-1 in one pass; Murmur2 for CurseForge lookups |
| `diff` | Scanner, hash cache, `Differ`, `SyncPlan`, `KeepRules` |
| `profile` | `ModSyncPaths`, `ContentCache`, `Profile`/`ProfileStore` |
| `apply` | `Journal`, `JournalOp`, `JournalApplier` |
| `net` | `Downloader` with mirrors, retries and streaming verification |
| `config` | Client settings |
| `export` | Folder scan, Modrinth/CurseForge lookup, manifest writer |
| `sync` | `SyncSession`: fetch, sandbox check, scan and diff, download, journal — the join-time sequence; `ServerUpdater` runs it headless for a dedicated server |

The applier has to run in a bare JVM after Minecraft has exited, where Gson is not on the
classpath — so the journal is tab-separated rather than JSON, and everything the applier
touches stays Gson-free.

## Roadmap

- [x] Manifest format v1, parser and security limits
- [x] Scanner, differ and keep rules
- [x] Content cache, profiles and hard-linking
- [x] Downloader with mirrors and streaming verification
- [x] Crash-safe journal and standalone applier
- [x] `/modsync export`, with Modrinth and CurseForge resolution
- [x] Sync before joining, with the manifest URL from the client config
- [x] Diff screen, download progress, and applier hand-off when the game exits
- [x] Picking `recommend` and `optional` files before syncing, with "don't ask again"
- [x] Dedicated servers following their own manifest, applied when the server stops
- [x] Browser downloads for CurseForge files with third-party downloads disabled
- [x] Syncing at startup instead of on join, opt-in per pack, for singleplayer content
- [ ] A screen for managing optional mods, replacing `/modsync optional` (reachable from the
      mod list via Mod Menu on Fabric and the loader's config-screen hook on Forge/NeoForge)
- [ ] The server announcing its manifest URL (needs a channel that works before the mod check)
- [ ] Windows validation of the post-exit file swap (only exercised on Linux so far)

## License

[LGPL-3.0-only](LICENSE).
