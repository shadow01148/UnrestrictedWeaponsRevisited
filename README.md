# Unrestricted Weapons

A fan favourite BepInEx mod for Nuclear Option that allows any weapon on any pylon.
Originally by **nikkorap**, maintained by **JUSTJ7780**. This fork is maintained by **shadow01148**.

<img width="637" height="319" alt="image" src="https://github.com/user-attachments/assets/5f259be8-cebd-4609-ba19-29581171d705" />

## What it does

- **Any weapon on any pylon** — every weapon mount in the game (including modded mounts
  loaded by Blueprinter) becomes available on every hardpoint in the loadout screen.
- **Cargo included** — cargo bay mounts from other aircraft also appear; in game 0.35 the
  bay limits come from the target pylon, so a foreign bay works anywhere. The cargo
  *contents* picker is vanilla's and untouched.
- **AI stays sane (optional)** — with `BlockAI` on (default), AI aircraft keep their normal
  loadouts; only the player's loadout screen gets the expanded list.
- **Filter by name** — a blacklist/whitelist of lowercase substrings matched against mount
  names, so e.g. containers, hooks or turrets can be hidden from the list.
- **Searchable dropdown** — type in the search bar at the top of the weapon dropdown to
  filter ~200 mounts instantly (multi-word, all words must match).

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

## Search behaviour

- The search text **persists** when you pick an item and reopen the dropdown — you can
  pick several weapons from one search without retyping.
- While the search bar has focus, **game keybinds are suppressed** — typing a search
  cannot fire throttle/weapon/etc. bindings. Click anything else (or close the dropdown)
  and keybinds work again.
- Scroll speed scales with the list length, so scrolling ~200 mounts takes a few notches,
  not hundreds.

## Revisited fork fixes (shadow01148)

- **Search text no longer disappears** when an item is clicked / dropdown reopened
  (it was cleared on every dropdown close).
- **Dropdown scrolling works** — removed the per-frame scroll-to-top pinning that made
  the list impossible to scroll while searching, and stopped fighting the template's
  layout group with manual row positioning (the jitter source).
- **Search bar sits inside the popup** with the list viewport shrunk below it, instead of
  floating above the popup (where clicks could hit the screen catcher and close it).
- **Keybind suppression while searching** (see above) and **list-length scroll speed**.
- **Game 0.35 compile fix**: `SavedLoadout.SelectedMount` no longer exists; the patch
  now targets `SavedMount`.
- Deleted the never-called options-rebuild/remap machinery (−330 lines).

## Build

Requires the .NET SDK and the reference DLLs in `lib/` (game 0.35 assemblies + BepInEx 5):

```
dotnet build UnrestrictedWeapons.csproj -c Release
```

Copy `bin\Release\netstandard2.1\UnrestrictedWeapons.dll` to
`<game>\BepInEx\plugins\UnrestrictedWeapons\`.

Releases are published by GitHub Actions (`.github/workflows/release.yml`) on any
`v*` tag push, or manually from the Actions tab.

## Credits

Original mod by **nikkorap**; maintained by **JUSTJ7780**; 0.35 fixes and search rework
by **shadow01148**. Game code is not included or redistributed (`lib/` holds reference
assemblies for building only).
