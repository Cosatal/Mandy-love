# Mandy Love

**Play the whole game as Mandy, in place of Lucia**: gameplay, missions and cutscenes. One file, no menu, nothing to set up.

*Français plus bas.*

Mandy Love is a Mandy-only build of the [Protagonist Swap Mod](https://github.com/Sweet-Victory/protagonist-swap-mod) alpha 2.0 by Sweet-Victory. All the hard work (the hooks that dress Lucia as another character, Swap places) is theirs; this build keeps only Mandy and starts with her on.

**Works with:** the Xbox version of the game, **1.0.2.1** only, on a larp runner (LarpCity, CNF and other larp builds that load `winmm.dll` next to `larp.exe`). No game files are included; you need your own copy.

## What it does

- **Lucia is Mandy** everywhere the game shows Lucia: in the world, in missions, in cutscenes. Mandy keeps Lucia's moves, phone and missions.
- **Swap places is on:** in the scenes where Mandy appears as herself, the game shows Lucia in her place, so Mandy is never there twice.
- **Jason stays Jason.**
- **No menu, no list.** The original mod's F5 menu and its 312 characters are gone.
- Voices stay as they are.

## Install

1. Download this repository (green **Code** button, **Download ZIP**) and unzip it.
2. Drag your larp folder (the one with `series-x.cmd`) onto **`Install.cmd`**. Or double-click it and paste the folder's path.
   By hand: copy `mod\winmm.dll` into the larp folder's `bin`, next to `larp.exe`.
3. Start the game as usual and load your save.
4. **Save, then load that save once.** After the change, the game's wardrobe only dresses Mandy after one load.

**Darner:** copy `mod\winmm.dll` into `%LOCALAPPDATA%\darner\mods` and rename it `protagonist-swap.dll`.

Only one mod can sit next to `larp.exe` as `winmm.dll`. Do not use it with the full Protagonist Swap Mod, The Vicky Mod or Menyoo's "Wear Appearance Mode": they change the same things.

## Settings (optional)

At the first start the mod writes `protagonist-swap.ini` next to `winmm.dll`. It is read again every second while the game runs: edit, save, it applies.

| Line | What it does |
|---|---|
| `lucia_look = 0` | Mandy's own outfit, from `0` to `8`. |
| `wardrobe = on` | `on`: the game's wardrobe, barber and shops dress Mandy. `off`: she always wears the outfit above. |
| `swap_places = on` | `off`: Mandy's own story scenes show her twice. |
| `mod = on` | `off`: Lucia is Lucia again. |

## Removing the mod

A save made as Mandy keeps her clothes as Lucia's outfit. Before deleting the file:

1. Set `mod = off` in `protagonist-swap.ini`.
2. Save the game, then load that save once.
3. Play as Lucia and as Jason once each, then save again and quit.
4. Delete `winmm.dll` (and `protagonist-swap.ini`).

## Problems

Send `protagonist-swap.log` (next to `winmm.dll`). A good start says:

```
Protagonist Swap alpha 2.0 (Mandy-only build: Mandy in place of Lucia, no menu) loaded as winmm.dll
game found at 0x... (game_scarlett_master.exe 1.0.2.1)
5 hooks placed (dress, build, repeat filter, session, every frame)
```

Tested so far: it loads and places its hooks on LarpCity v1.2.4 (NVIDIA). The upstream mod's known issues apply too: see its [README](https://github.com/Sweet-Victory/protagonist-swap-mod#known-issues).

## Build from source

```
cd source
cargo build --release
```

The output `source\target\release\protagonist_swap.dll` is `mod\winmm.dll`. What changed from upstream is listed in `source\README.txt`.

## Licence and credits

GPL-3.0-or-later (see `LICENSE`), like the mod it comes from. The complete source is in `source\`.

- **Protagonist Swap Mod** by [Sweet-Victory](https://github.com/Sweet-Victory/protagonist-swap-mod): everything this mod does.
- Its hook mechanism is ported from Darner (`callhook`, by TrustNo1 and Darner's contributors).
- Model keys from Menyoo DX12 3.1.0's names.json (MIT).

---

## Français

**Joue tout le jeu avec Mandy à la place de Lucia** : en jeu, en mission et dans les cinématiques. Un seul fichier, pas de menu, rien à régler.

C'est une version « Mandy seule » du [Protagonist Swap Mod](https://github.com/Sweet-Victory/protagonist-swap-mod) alpha 2.0 de Sweet-Victory. Tout le gros du travail est le leur ; cette version ne garde que Mandy et l'active d'office.

**Pour :** la version Xbox du jeu en **1.0.2.1**, sur un runner larp (LarpCity, CNF...). Aucun fichier du jeu n'est fourni.

**Installation**

1. Télécharge ce dépôt (**Code**, **Download ZIP**) et décompresse-le.
2. Glisse ton dossier larp (celui avec `series-x.cmd`) sur **`Install.cmd`**. À la main : copie `mod\winmm.dll` dans `bin\`, à côté de `larp.exe`.
3. Lance le jeu, charge ta save, **sauvegarde puis recharge une fois** pour que la garde-robe habille Mandy.

**Réglages** dans `protagonist-swap.ini` (créé au premier lancement, relu chaque seconde) : `lucia_look` (tenue de Mandy, 0 à 8), `wardrobe` (on/off), `swap_places` (on/off), `mod = off` pour retrouver Lucia.

**Désinstaller** : `mod = off`, sauvegarde, recharge, joue Lucia et Jason une fois chacun, sauvegarde, puis supprime `winmm.dll`. Sinon ta save garde les vêtements de Mandy.

**Un problème ?** Envoie `protagonist-swap.log`.
