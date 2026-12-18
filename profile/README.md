# BS-decomp

Unofficial, community-driven recovery of **Block Strike** Unity projects, version by version,
from the original Android releases.

For each game version we take the original APK, export the Unity project, repair what the export
and the editor migration break — scenes, static-batch geometry, shaders, lightmaps, script
references — and publish the result as a working Unity project, together with the recovery
tooling and technical notes.

**This is not an official Block Strike project and not a game distribution.** The goal is study,
preservation, and repair. Block Strike is developed by Rexet Studio; all rights to the game and
its content belong to their respective owners.

## Versions

| Version | Repository | Unity target | Status |
| --- | --- | --- | --- |
| 3.7.0 | [BS-decomp/3.7.0](https://github.com/BS-decomp/3.7.0) | 2021.3.45f2 | ✅ Decompilation complete — recovered project, tooling, docs, build scripts |
| 5.0.5 | [BS-decomp/5.0.5](https://github.com/BS-decomp/5.0.5) | 2021.3.45f2 | ✅ Decompilation complete — recovered project, tooling, docs; open runtime items are tracked in `docs/export-status.md` |
| 6.1.4 | [BS-decomp/6.1.4](https://github.com/BS-decomp/6.1.4) | 2021.3.45f2 | ✅ Decompilation complete — recovered project, tooling, docs, build scripts |

Archived versions, kept read-only for reference: [4.1.0](https://github.com/BS-decomp/4.1.0),
[6.5.1](https://github.com/BS-decomp/6.5.1).

Repository names follow the game version (`<major>.<minor>.<patch>`). The Unity version of the
original build differs between releases — 3.7.0, 5.0.5 and 6.1.4 all shipped on Unity 4.7.2f1 —
while the recovered projects are kept on a modern editor so they open and build today.

## What a version repository contains

Most version repositories follow the same layout:

| Path | Contents |
| --- | --- |
| `client/` | Recovered Unity project: scenes, scripts, assets, and editor tooling. Open this folder in the Unity version listed in that repository's README |
| `original/` | Reference material from the original Android release, e.g. the untouched APK |
| `tools/` | Scripts and Unity editor tools reproducing parts of the recovery process |
| `docs/` | Technical notes: export status, scene names, geometry, shaders, lightmaps, compatibility |
| `exports/` | Generated manifests (hashes, sizes, counts), not the asset data itself |

The recovered project in `client/` already contains the repairs known at publish time — you do not
need to run installer scripts just to open it.

## Limitations

These are reconstructions, so bugs, missing functionality, and differences from the original game
are possible. Opening a scene in the editor does not guarantee that an Android build or online
gameplay will work: some platform integrations and services depend on components outside the
recovered Unity project.

Shaders are a known gap in some versions: the shipped APK carries them compiled only, so the
export contains placeholders until their source is decompiled from bytecode or substituted.

## Contributing

Issues and fixes are welcome. When reporting a problem, please include:

- the game version and repository,
- the scene or feature involved,
- steps to reproduce,
- your Unity version,
- any relevant logs or screenshots.

## Rights

Block Strike and its original content belong to Rexet Studio and their respective rights holders.
The presence of a LICENSE file in a repository does not by itself grant permission to redistribute
the original game, APK, or third-party assets; please respect their applicable rights when using
these repositories. Rights holders may contact organization members regarding any concerns.

---

**Search terms:** Block Strike decompiled · Block Strike decompilation · Block Strike Unity project ·
Block Strike APK recovery · Block Strike 6.1.4 · Block Strike 5.0.5 · Block Strike 3.7.0 ·
blockstrike · IL2CPP decompilation · Unity reverse engineering.
