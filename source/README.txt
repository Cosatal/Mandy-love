Source of Mandy Love, a Mandy-only build of the Protagonist Swap Mod alpha 2.0 (https://github.com/Sweet-Victory/protagonist-swap-mod).
Build: cargo build --release (Rust, windows-sys 0.61.2 only). The output target\release\protagonist_swap.dll is the mod: winmm.dll beside larp.exe, mandy-love.asi in VISE's plugins folder, or mandy-love.dll in Darner's mods folder.
Changed from upstream (2026-12-08): the roster holds Mandy alone (src\roster.rs), Lucia starts as Mandy and "swap places" starts on (src\settings.rs), and the F5 menu is removed (src\ui.rs, src\iat.rs deleted; src\lib.rs, src\wears.rs).
GPL-3.0-or-later.
Also changed: src\lib.rs exports vise_plugin_init / vise_plugin_shutdown (VISE C ABI 1.1, winmm.def) so VISE loads it as a plugin on any runner, and a per-process mutex keeps a second copy off.
