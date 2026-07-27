# Audio Pipeline

Desktop app that identifies your music by **audio fingerprint**, pulls correct metadata from the web, rewrites the ID3 tags, embeds synchronised lyrics and album art, and renames files to a consistent convention — in bulk.

> **Canonical repository.** [`musicpipeline--best`](https://github.com/Namans12/musicpipeline--best) is a copy from 2026-02-21 where all later development happened. See [Related repositories](#related-repositories).

## Overview

Music libraries assembled over years end up with wrong artists, missing album art, no lyrics, and filenames in six different conventions. Tag editors let you fix that by hand; this does it automatically.

Each file is fingerprinted with AcoustID so identification does not depend on existing tags being correct — a file called `track03.mp3` with empty metadata identifies just as well as a properly named one. The fingerprint is resolved against Spotify, iTunes, and Genius, the results are reconciled, and the file is retagged and renamed.

Built as an Electron desktop app for Windows, with a batch processor for whole-library runs.

## Features

- **Audio fingerprinting** via AcoustID — identifies tracks regardless of existing tags
- **Multi-source metadata** — Spotify, iTunes, and Genius, reconciled rather than trusted blindly
- **ID3 tag rewriting** across MP3, FLAC, M4A, WAV, OGG, and WMA
- **Synchronised lyrics** fetched and embedded
- **Album art** fetched and embedded
- **Consistent renaming** to a configurable convention
- **Bulk processing** with live progress
- **Persistent cache** — SQLite-backed, so re-runs don't re-query the APIs

## Tech Stack

TypeScript · Electron · Node.js · `better-sqlite3` (native module — see [rebuild note](#native-modules)) · Vitest · ESLint · Prettier · electron-builder

## Prerequisites

- Node.js LTS and npm
- Windows (the packaging target; the code is otherwise cross-platform)
- Build tools for native modules — Visual Studio Build Tools on Windows
- API credentials for all three providers (below)

## API Credentials

Three services are required. All have free tiers.

| Service | Where to get it | What you need |
|---|---|---|
| [AcoustID](https://acoustid.org/api-key) | Request an API key | API key |
| [Spotify Web API](https://developer.spotify.com/dashboard) | Create an App | Client ID + Client Secret |
| [Genius](https://genius.com/developers) | Create an API Client | Client Access Token |

## Installation

```bash
git clone https://github.com/Namans12/musicpipeline.git
cd musicpipeline
npm install
npm run rebuild      # rebuild better-sqlite3 against Electron's ABI
npm run build
npm start
```

### Native modules

`better-sqlite3` is compiled against Node's ABI by default, but Electron ships its own. If you see `NODE_MODULE_VERSION` errors at startup, run:

```bash
npm run rebuild
```

`prestart` and `pretest` hooks do this automatically, so you rarely need it by hand.

## Scripts

| Command | Does |
|---|---|
| `npm run build` | Compile TypeScript and copy the renderer HTML into `dist/` |
| `npm run dev` | `tsc --watch` |
| `npm start` | Launch the Electron app from `dist/` |
| `npm test` | Vitest suite |
| `npm run test:watch` | Vitest in watch mode |
| `npm run test:coverage` | Coverage report |
| `npm run lint` / `lint:fix` | ESLint over `src/` and `tests/` |
| `npm run format` / `format:check` | Prettier |
| `npm run package` | Build a Windows installer via electron-builder |
| `npm run rebuild` | Rebuild `better-sqlite3` for Electron |

## Project Structure

```
src/
  main/                      Electron main process
    index.ts                 entry point, IPC wiring
    preload.ts               context bridge
    services/
      fingerprinter.ts       AcoustID fingerprinting
      metadataFetcher.ts     orchestrates the providers
      spotifyFetcher.ts      Spotify Web API
      itunesFetcher.ts       iTunes Search API
      geniusFetcher.ts       Genius
      lyricsFetcher.ts       synchronised lyrics
      albumArtFetcher.ts     cover art
      audioReader.ts         decode and read existing tags
      tagWriter.ts           write ID3 / Vorbis / MP4 tags
      batchProcessor.ts      whole-library runs
      persistentCache.ts     SQLite result cache
      settingsManager.ts     user settings
      logger.ts / errors.ts
    utils/fileScanner.ts     walk the library
  renderer/                  UI
    index.html
    app.ts / appController.ts
    fileListManager.ts / progressTracker.ts
  shared/types.ts            types shared across processes
tests/
  fixtures/                  sample audio: tagged, partial, unicode, corrupt, silence
  main/ renderer/ shared/    Vitest suites
SPEC.md                      full specification
DEVELOPMENT-LOG.md           build history
Spotify.md                   Spotify integration notes
```

## Testing

```bash
npm test
```

Fixtures cover realistic edge cases — files with partial tags, unicode tags, multiple genres, corrupt audio, non-audio files misnamed as audio, and silence in MP3/FLAC/WAV.

## Moving the project

Copy source only; let `node_modules` rebuild on the target machine, since native modules are platform-specific:

```powershell
robocopy "C:\path\to\musicpipeline" "D:\new\location" /E /XD node_modules dist .git
```

Then `npm install && npm run rebuild && npm run build`.

## Documentation

- [`SPEC.md`](SPEC.md) — full specification, feature by feature with acceptance criteria
- [`DEVELOPMENT-LOG.md`](DEVELOPMENT-LOG.md) — build history
- [`Spotify.md`](Spotify.md) — Spotify integration notes

## Branches

| Branch | Date | Ahead | Contents |
|---|---|---|---|
| `master` *(default)* | 2026-02-21 | — | Current |
| `updated_packages-broken` | 2026-02-21 | +1 | Dependency bump — `package.json`, `package-lock.json`, `DEVELOPMENT-LOG.md` |

**The branch name says `broken` and should be believed.** It is a dependency update that did not work; the +3128/−3883 diff is almost entirely lockfile churn. Kept as a record of what to avoid rather than work to merge.

## Related Repositories

| Repo | Relationship |
|---|---|
| [`musicpipeline--best`](https://github.com/Namans12/musicpipeline--best) | Copy from 2026-02-21. Its `master` is near-identical to this one, but five unmerged branches add Deezer and YouTube Music providers, artwork/lyrics/metadata validators, album-coherence checking, and track verification. **That is where the real work is** |
| [`tunerpipeline`](https://github.com/Namans12/tunerpipeline) | Separate ground-up rewrite of the same idea in Python (`tagpipe`). Shares no code |

## License

MIT
