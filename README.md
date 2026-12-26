# Jyutcitzi Johab keyboard

Schemas `jcz_johab` (composed squares) and `jcz_johab_ids` (letters as Chinese characters).

## Install

1. Install [Rime Cantonese](https://github.com/rime/rime-cantonese). It provides `jyut6ping3` and `jyut6ping3.phrase`.
2. Install Jyutcitzi Johab Sans or Serif.
3. Copy this folder's `jcz_*.yaml` files, `rime.lua`, and the `lua/` directory into your Rime user folder.
   - macOS: `~/Library/Rime`
   - Windows: `%APPDATA%\Rime`
4. Add `jcz_johab` to `schema_list` in `default.custom.yaml`.
5. Deploy.

`rime.lua` loads `jcz_favourites`, `jcz_spell`, `jcz_wrap_filter`, `jcz_repeat`, and `jcz_linear_span`. If you already have a `rime.lua`, add those lines instead of replacing the file.

The old `jyutcitzi_web` and `jyutcitzi_font` schemas are not in this folder.
