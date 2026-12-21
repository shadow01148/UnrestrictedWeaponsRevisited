# Unrestricted Weapons

A fan favourite BepInEx mod for Nuclear Option that allows any weapon on any pylon.
Originally by **nikkorap**, maintained by **JUSTJ7780**. This fork is maintained by **shadow01148**.

<img width="637" height="319" alt="image" src="https://github.com/user-attachments/assets/5f259be8-cebd-4609-ba19-29581171d705" />

## What it does

- **Any weapon on any pylon** — every weapon mount (including Blueprinter mods) on every hardpoint.
- **Cargo included** — foreign cargo bays work on any pylon; bay limits follow the target pylon.
- **AI stays sane** — `BlockAI` (default on) keeps AI on vanilla loadouts.
- **Name filter** — comma-separated blacklist/whitelist substrings to hide or limit mounts.
- **Searchable dropdown** — instant multi-word search inside the popup (doesn't block results).
- **Persistent search & safe typing** — search text stays across picks; game keybinds pause while typing.
- **Fixed scrolling** — no scroll-to-top lock or row jitter; scroll speed scales with list length.
- **Game 0.35 compatible** — patched `SavedMount` instead of removed `SavedLoadout.SelectedMount`.

## Install

Needs BepInEx 5 (Mono x64) in the game folder.

1. Take `UnrestrictedWeapons.dll` (and `meta.json`) from the
   [latest release](https://github.com/shadow01148/UnrestrictedWeaponsRevisited/releases/latest),
   or build it yourself (below).
2. Put them in `Nuclear Option\BepInEx\plugins\UnrestrictedWeapons\`.
3. Start the game. Config is written to `BepInEx\config\com.nikkorap.justj.UnrestrictedWeapons_1.6.0.cfg`.

## Configuration

| Key | Default | Meaning |
|---|---|---|
| `ModEnabled` | `true` | Enable the mod |
| `BlockAI` | `true` | Force AI to use normal (vanilla) loadouts |
| `ToggleWhitelist` | `false` | Use the list below as a whitelist instead of a blacklist |
| `Part Blacklist (comma-separated)` | `flare, afv, lcv, hlt, container, hook, flex, Turret, 750` | Lowercase substrings matched against mount names; matching mounts are hidden (or, in whitelist mode, only matching mounts are shown) |

## Build

Requires the .NET SDK and local reference DLLs (game 0.35 assemblies + BepInEx 5) placed in `lib/` (gitignored, not redistributed):

```
dotnet build UnrestrictedWeapons.csproj -c Release
```

Copy `bin\Release\netstandard2.1\UnrestrictedWeapons.dll` to
`<game>\BepInEx\plugins\UnrestrictedWeapons\`.

## NOMNOM compliance

- **Open-source & unobfuscated** — full source in this repo.
- **No game/third-party DLLs redistributed** — `lib/` is removed and gitignored.
- **Credits** — Original mod by **nikkorap**; maintained by **JUSTJ7780**; 0.35 fixes and search rework by **shadow01148**.
- **AI Assistance** — declare via NOMNOM's `Update isAiAssisted` issue template if AI assistance applies.
- **BepInEx 5** compatible; releases are packaged as a zip with a `v*` semver tag.
