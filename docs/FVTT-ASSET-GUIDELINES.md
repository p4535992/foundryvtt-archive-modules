# Foundry VTT - Asset Management Guidelines

Updated for Foundry VTT v14 on 2026-12-25.

A practical, text-only English adaptation of the earlier campaign asset guide, for GMs, players and content creators. The goal is to make assets easy to find, portable between worlds, safe to share, and fast to load on ordinary computers and internet connections.

[Shared v14 modules](FVTT-V14-MODULES-SHARED.md) | [D&D5e modules](FVTT-V14-MODULES-DND5E.md) | [PF2e modules](FVTT-V14-MODULES-PF2E.md) | [WFRP4e modules](FVTT-V14-MODULES-WFRP4E.md) | [Black Flag modules](FVTT-V14-MODULES-BLACK-FLAG.md) | [Repository catalog](../README.md)

## 1. Preparing a campaign

Agree on the game's file organization before producing content. Keep a campaign brief for GMs and players, a separate character-background document for players who want detailed backstories, and a campaign reference containing house rules, session summaries, locations, NPCs and factions. Use the appropriate v14 module catalog instead of reusing old settings or module lists.

- Share player-facing material separately from GM-only documents. Never treat a secret-looking filename as an access control.
- Collect only the documents and media necessary for the campaign. Obtain permission for player portraits, recordings and shared artwork.
- Keep the editable original of each asset outside the live game's optimized media folder.
- Maintain a backup of the world, assets and module versions before major updates.

## 2. File and folder names

These conventions reduce case-sensitivity, URL encoding and portability problems:

1. **Do not use spaces** in asset file or folder names. Replace spaces with underscores or hyphens.
2. Avoid quotes, braces, brackets, parentheses, path separators, backticks, commas, semicolons, colons, angle brackets and other special characters. Keep a period only as the separator before the file extension unless a project specifically requires otherwise. Prefer ASCII letters, numbers, underscores and hyphens.
3. Use lowercase folder names consistently; for example, `Character Portraits` becomes `character_portraits`.
4. Prefer descriptive and stable names rather than numbered downloads. Do not rename files that are already referenced by documents without updating those references.

Optional conventions for maps:

| Meaning | Example |
| --- | --- |
| Grid dimensions (in squares) | `cavern_48x64.webp` |
| Lit variant | `cavern_lit_48x64.webp` |
| Unlit variant | `cavern_unlit_48x64.webp` |
| Seasonal or weather variant | `cavern_summer_lit_48x64.webp` |
| Separate scene floor | `cavern_level_02_48x64.webp` |
| Actor portrait / token | `harbor_guard_PRT.webp` / `harbor_guard_TKN.webp` |

If you encode grid dimensions in a filename, use a single convention throughout the collection and record the pixel dimensions/grid size separately when needed. Preserve the role suffix when batch-renaming portrait and token pairs.

## 3. Directory layout

Organize media by purpose, collection and source instead of storing everything in a single folder. For world assets, use a dedicated user-data directory (not the Foundry application installation or another module's files).

```text
assets/
  images/
    shared/
      actors/
      artwork/
      cards/
      items/
      maps/
      tiles/
      tokens/
  sounds/
    shared/
      ambience/
      effects/
      music/
  documents/
  licenses/
```

For content modules, use the [compendium template's media layout](https://github.com/p4535992/foundryvtt-module-compendium-template/blob/main/wiki/development.md#where-to-put-media): keep images under `src/assets/images/<collection>/` and sounds under `src/assets/sounds/<collection>/`. Use `shared/` as the default collection and add sibling collections when needed. The installed module directory already supplies the module ID; do not repeat it or add a `custom/` wrapper inside the asset tree. For example, a token is installed as `modules/my-module/assets/images/shared/tokens/harbor_guard_TKN.webp`, and an audio effect as `modules/my-module/assets/sounds/shared/effects/bell.ogg`. Do not edit a third-party module's installed assets in place: an update can overwrite them. Keep custom replacements in your own world asset collection or content module and update references deliberately.

Moulinette Media Search is optional. If you use it, configure the installed collection directories as local index sources and reindex them after moving files. The content module does not need to reproduce Moulinette's default publisher/pack hierarchy.

When migrating an existing module from the older publisher-style tree, move its collections into `images/` and `sounds/` without changing filenames or document IDs. Back up the world and export locally edited compendiums first. Update references, rebuild and recompile affected packs; update previously imported world documents separately. Reconfigure any media indexes.

When moving assets, check actor portraits, prototype tokens, item images, journal pages, cards, playlist entries, tile textures, scene backgrounds and embedded Adventure documents. Keep paths relative to Foundry's supported asset locations. Never link to local workstation absolute paths in distributed content.

## 4. File format, size and performance

**Campaign budget: aim for no individual runtime media file larger than 20 MB.** This is a conservative project guideline, not a Foundry engine limit. Some complex maps or videos may need an exception; profile them and agree on the exception first. Foundry's own guidance allows larger assets in suitable hosting situations.

| Asset | Preferred format | Practical advice |
| --- | --- | --- |
| Portrait, token, tile, static map, handout | WebP | Preserve transparency for tokens; choose a quality setting appropriate to the final display size. |
| Simple icons and diagrams | SVG or WebP | Prefer trusted SVGs; flatten complex diagrams when necessary. |
| Lossless editable image | PNG or original project format | Keep as an authoring source; export an optimized copy for play. |
| Music, ambiance and effects | OGG (Vorbis or Opus where supported) | Use sensible bitrates; test looping and browser playback. MP3 remains a reasonable fallback. |
| Animated token, tile or visual effect | WebM | Preserve alpha transparency if required; test the specific browser and Foundry object. |
| Animated background / video | WebM or MP4 | Trim repeated footage, downscale when possible and loop the shortest clean segment in Foundry. |

A 169 MB video that repeats the same 30 seconds need not be shipped in full: extract the loop, choose a suitable resolution and bitrate, then set playback to loop. Exact savings depend on codec, duration, complexity and quality. Converting a large PNG to WebP can greatly reduce its size, but do not assume a fixed compression percentage.

Suggested starting targets (adjust for the actual artwork and table):

- Individual tokens and item icons: hundreds of kilobytes or less when practical.
- Portraits and handouts: usually below 1–2 MB.
- Maps: prefer a few megabytes; split large multi-level assets where appropriate and retain grid alignment.
- Audio: use short effects and compressed tracks rather than unnecessarily large uncompressed recordings.
- Video: respect the 20 MB budget whenever practical; test concurrent playback and avoid excessive frame rates.

File size alone is not enough: a highly compressed, huge image still expands into GPU memory, and several simultaneous animated objects can overwhelm weaker clients. Test realistic scenes on the slowest device and connection in the group. In v14, use native Scene Levels and test which backgrounds, walls, lights, tiles and sounds are visible on each level. Preload scenes only when useful, and avoid sending the entire campaign's unused media to clients.

See the official [Media Optimization Guide](https://foundryvtt.com/article/media/), [Asset Management](https://foundryvtt.com/article/asset-management/) and [v14 Scene Levels overview](https://foundryvtt.com/releases/14.359).

## 5. Working with Git

Install [Git](https://git-scm.com/downloads) and use either the command line or a graphical client such as [TortoiseGit](https://tortoisegit.org/download/) on Windows.

| Command | Purpose |
| --- | --- |
| `git clone <repository-url>` | Download a working copy and its history. |
| `git status` | Inspect local changes before staging. |
| `git pull --ff-only` | Update the current branch when fast-forwarding is possible. |
| `git add <path>` | Stage selected changes for a commit. |
| `git commit -m "Describe the change"` | Create a local commit. |
| `git push` | Publish commits to the configured remote branch. |

Pull before editing shared files. Review staged changes, use descriptive commits, and avoid committing temporary files, exported world backups, secrets, credentials or copyrighted media you cannot redistribute.

### Large files and Git LFS

GitHub's normal Git storage rejects individual files above 100 MiB. That is a repository constraint, not a reason to ignore the campaign's 20 MB runtime budget. Use [Git LFS](https://git-lfs.com/) for large binary authoring sources that must be versioned, or store them in an appropriate licensed asset store. Check LFS storage and bandwidth limits for the repository.

Example for source video files in a new or existing repository (choose only patterns that actually need LFS):

```bash
git lfs install
git lfs track "source-media/**/*.mp4"
git add .gitattributes
git add source-media/
git lfs ls-files
git commit -m "Track large source media with Git LFS"
git push
```

Tracking a pattern does not retroactively convert existing Git history. If a large file is already committed and a push is rejected, back up your working tree and coordinate a history migration with collaborators; do not blindly reset or force-push shared history. Check that the release packaging process downloads real LFS content rather than distributing pointer files.

## 6. Tools for preparing assets

These are retained tools and resources from the earlier guide, plus a few format-specific suggestions. Their links are reference links, not a fresh review of pricing, maintenance, licensing or service availability. Check the current download, platform support, license and privacy policy before using them. Prefer offline tools for unreleased campaign material, and never upload sensitive player data to a public converter.

### Documents, images and diagrams

| Tool | Use |
| --- | --- |
| [UPDF](https://updf.com/) | PDF editing, OCR and compression. |
| [NAPS2](https://www.naps2.com/) | Scan pages and create searchable PDFs using OCR. |
| [NewOCR](https://www.newocr.com/) | Online OCR for non-sensitive documents only. |
| [Paint.NET](https://www.getpaint.net/) | Image editing, transparency and conversion on Windows. |
| [XnConvert](https://www.xnview.com/en/xnconvert/) | Batch-convert images while preserving a folder hierarchy. |
| [GIMP](https://www.gimp.org/) | Image editing, masks, compositing and token preparation. |
| [Caesium Image Compressor](https://saerasoft.com/caesium) | Reduce image file size. |
| [DP Animation Maker](https://www.animationsoftware7.com/) | Add animated effects to static artwork. |
| [diagrams.net / Draw.io](https://app.diagrams.net/) | Draw family trees, factions, relationship charts and maps of campaign information. |
| [Adapter](https://macroplant.com/adapter) | General media conversion; check supported formats on your platform. |
| [Imgur](https://imgur.com/) | Optional external image hosting for content intended to be public; never rely on unrestricted hotlinking, permanent availability or guaranteed CORS support. |

### Audio

| Tool or resource | Use |
| --- | --- |
| [QWinFF](https://qwinff.github.io/) | Graphical media conversion; verify availability and codec support. |
| [FFmpeg](https://ffmpeg.org/) | Convert, trim and normalize licensed audio/video locally. |
| [Voxal Voice Changer](https://www.nchsoftware.com/voicechanger/index.html) | Optional live voice effects. |
| [MorphVOX Pro](https://screamingbee.com/morphvox-voice-changer) | Optional live voice effects; check voice-chat integration. |
| [Juke Host](https://jukehost.co.uk/) | External hosting for audio you are permitted to share; check usage limits. |
| [Free Sound Effects](https://www.freesoundeffects.com/) | Sound-effect source; review the license of each file. |
| [SoundBible](https://soundbible.com/) | Sound effects; record the applicable asset license and attribution. |
| [Adapter](https://macroplant.com/adapter) | Convert supported audio formats. |

### Video and animation

| Tool | Use |
| --- | --- |
| [HandBrake](https://handbrake.fr/) | Trim or re-encode video for smaller playback files; choose a supported output format. |
| [FFmpeg](https://ffmpeg.org/) | Fine-grained WebM/MP4 conversion and trimming; check alpha and audio handling. |
| [GifTuna](https://giftuna.io/) | Legacy GIF conversion reference; prefer WebM for runtime animations. |
| [OBS Studio](https://obsproject.com/) | Record tutorials or session clips with participants' consent. |
| [Adapter](https://macroplant.com/adapter) | General video conversion. |
| [WebMConverter](https://github.com/argorar/WebMConverter) | WebM conversion utility; check platform and current release. |

### Tokens and portraits

| Tool | Use |
| --- | --- |
| [TokenTool](https://www.rptools.net/toolbox/token-tool/) | Create customized token frames offline. |
| [Token Stamp](https://rolladvantage.com/tokenstamp/) | Browser-based token generation. |
| [AnimatedTokenMaker](https://github.com/EttienneS/AnimatedTokenMaker) | Create animated token media; verify actual output playback in v14. |
| [GIMP](https://www.gimp.org/) | Remove backgrounds, crop portraits and export transparent WebP or PNG. |

### Browser, voice and campaign management

| Tool | Use |
| --- | --- |
| [Brave](https://brave.com/) | Chromium-based browser alternative. Test WebGL, hardware acceleration and compatibility; do not assume it is faster on every device. |
| [Mumble](https://www.mumble.info/) | Self-hosted or hosted voice chat alternative; plan server setup and permissions. |
| [Kanka](https://kanka.io/) | Campaign notes, NPCs, calendars, session journals and worldbuilding. Share only player-authorized content. The old Foundry connector is not assumed compatible with v14. |
| [SinusBot](https://www.sinusbot.com/) | Historical audio-bot reference; check platform rules and whether the service is still supported. |
| [Discord Audio Pipe](https://github.com/QiCuiHub/discord-audio-pipe) | Historical local stereo-audio routing reference; check support and security before installing. |
| [VB-CABLE](https://vb-audio.com/Cable/index.htm) | Optional virtual audio device for local voice/audio routing. |

A separate campaign knowledge base can be available even when Foundry is offline, but permission boundaries must be preserved. Voice-chat software and bots should play only audio you have the right to transmit; do not bypass streaming-service restrictions. Use separate volume controls for music and conversation where possible.

## 7. Map icons and symbols

The following icon libraries may help distinguish map locations, points of interest, weather and campaign features. They are external references, not embedded images. Check each project's license and attribution requirements before packaging icons in a module.

- [Map Icons](https://map-icons.com/)
- [Maki](https://www.mapbox.com/maki/)
- [Map Icons Collection](https://mapicons.mapsmarker.com/)
- [Google Maps Markers](https://github.com/Concept211/Google-Maps-Markers)
- [OpenStreetMap icons](https://wiki.openstreetmap.org/wiki/Icons)
- [OpenStreetMap Carto symbols](https://github.com/gravitystorm/openstreetmap-carto/tree/master/symbols)
- [Weather Icons](https://github.com/erikflowers/weather-icons)
- [Game-icons.net](https://game-icons.net/)

## 8. Licensing and distribution

Keep the creator, source URL, license, attribution requirements and any modifications for each collection. Buying an asset or being able to download it does not automatically grant the right to redistribute it. Use original, public-domain or appropriately licensed material, and distribute third-party packs only as permitted. Do not include restricted commercial assets in public Git repositories. Prefer local assets or trusted hosts to unreliable external links, and avoid exposing private media through public hosting.

## 9. Pre-session and release checklist

- [ ] Filenames and folders follow the agreed convention; no broken or case-mismatched paths.
- [ ] Media uses supported formats, suitable resolution and reasonable file sizes.
- [ ] Originals and backups are preserved; generated copies are reproducible.
- [ ] Maps align with the intended grid and scene levels; walls, lights, notes, tiles and audio work on the appropriate levels.
- [ ] Portrait and token images are assigned correctly; embedded Adventure references still resolve.
- [ ] A player account can load scenes and handouts without accessing GM-only material.
- [ ] Audio loops and video playback work on the slowest practical client.
- [ ] Source and licensing records are complete; no secrets or unlicensed files are staged.
- [ ] A clean installation or imported content sample works with the documented v14 package versions.

The guide intentionally contains no screenshots or embedded media.
