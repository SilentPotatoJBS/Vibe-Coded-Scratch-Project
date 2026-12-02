## What you're building

I need a **Scratch 3.0 project (.sb3 file)** built by editing `project.json` from an uploaded blank-project zip, then repackaging it as a valid `.sb3`. Treat `.sb3` as a zip archive with `project.json` at its root plus flat (non-nested) asset files referenced by md5-hash filenames.

## Step 1 — Inspect the uploads

There are two `.zip`-based Scratch files attached, and they serve different purposes:

- **`untitled.zip` is the project template.** Unzip it and read its `project.json`. Note the existing Stage and Sprite target(s), their variable/list dicts (usually empty besides Scratch's default "my variable"), the blank backdrop costume, the blank sprite costume, and the one built-in sound. Reuse these assets (don't discard the sound/costume asset files) unless the design calls for new visuals.
- **`block_sources.sb3` is the block reference.** It contains every block that Scratch supports. Inspect its `project.json` and use it as the authoritative, comprehensive lookup when creating blocks. Check the actual opcode, input names and shapes, fields, menu/shadow blocks, and extension requirements there instead of guessing or relying on memory. It is a reference only; do not use it in place of `untitled.zip` as the blank project template.

When a block or extension detail is uncertain, consult `block_sources.sb3` before writing the project JSON. Do not invent unsupported blocks or block structures.

## Step 2 — Confirm scope before building

If my description is ambiguous about layout, which Scratch extension(s) to use, or how many sprites/screens are needed, ask ONE clarifying question — otherwise pick a reasonable default and state the assumption, then build.

If the project needs the **Translate extension**, remember its real constraints:
- Opcode `translate_getTranslate` takes a `WORDS` input and a `LANGUAGE` input (a `translate_menu_languages` shadow dropdown or a reporter substituted in).
- It has **no "translate FROM" input** — it auto-detects the source language. To go A→B via an intermediate language, translate twice (A→intermediate, intermediate→B) and store intermediate results, e.g. in a list, ID'd by position or a variable.
- Supported languages (menu, en locale) — 48 total:
  Amharic, Arabic, Azerbaijani, Basque, Bulgarian, Catalan, Chinese (Simplified), Chinese (Traditional), Croatian, Czech, Danish, Dutch, English, Estonian, Finnish, French, Galician, German, Greek, Hebrew, Hungarian, Icelandic, Indonesian, Irish, Italian, Japanese, Korean, Latvian, Lithuanian, Maori, Norwegian, Persian, Polish, Portuguese, Romanian, Russian, Scots Gaelic, Serbian, Slovak, Slovenian, Spanish, Swedish, Thai, Turkish, Ukrainian, Vietnamese, Welsh, Zulu.
  Don't invent languages outside this list for anything driven by the Translate block.
- Add `"translate"` to the top-level `"extensions"` array in project.json.

Scratch has **no native text-input box or dropdown widget** — emulate them with `sensing_askandwait` (a text prompt) and left/right "arrow" click zones or a numbered index cycled with a custom block, respectively. List monitors (`data_listcontents`, shown via the `monitors` array) are the closest thing to a scrollable output panel.

## Step 3 — Generate the JSON programmatically, don't hand-write it

Write a Python script that builds the `project.json` target-by-target. This keeps block IDs, parent/next links, and input references consistent. Recommended structure:

- A running integer counter for unique block/variable/list/broadcast IDs.
- Small helper functions for each Scratch input shape:
  - literal text input: `[1, [10, "text"]]`
  - literal number input: `[1, [4, "number"]]`
  - reporter-block input: `[3, "<block_id>", [10, ""]]`
  - variable reporter input: `[3, [12, "varname", "<var_id>"], [10, ""]]`
  - substack input: `[2, "<first_block_id_of_stack>"]`
- A `chain(ids)` helper that links a list of block IDs via `next`/`parent`.
- Wrapper functions for common opcodes you'll reuse a lot: `data_setvariableto`, `data_addtolist`, `data_itemoflist`, `control_if`/`control_if_else`, `operator_*`, `procedures_definition`/`procedures_prototype`/`procedures_call` (for custom blocks — remember the `mutation` dict with `proccode`, `argumentids`, `argumentnames`, `argumentdefaults`, `warp`).
- Build each sprite as a `Sprite` object whose `.blocks` dict accumulates everything, then assign it into that target's `"blocks"` field.

For custom blocks/procedures specifically:
- `procedures_prototype` is a shadow block containing `argument_reporter_string_number` children, one per parameter.
- `procedures_definition` is the top-level hat; its `next` continues into the procedure body.
- Any procedure whose body calls `sensing_askandwait` (or otherwise needs to yield) must NOT be marked `"warp": "true"` — warp blocks run every sub-block same-frame without truly waiting.

## Step 4 — Validate before packaging

Zero access to a live Scratch VM here, so integrity has to be checked structurally. Run a validation pass over the generated JSON per target:
- Every block ID referenced in `next`, in any input's block-id slot, or in a substack, must exist in that target's `blocks` dict.
- Every non-top-level block must have a `parent` that actually points back to it (or be the direct child noted in that parent's `inputs`/`next`).
- No orphan blocks (a non-top-level block with `parent: null`).
- Every `md5ext` referenced by any costume or sound must correspond to a file actually included in the zip.
- `"extensions"` array includes anything the blocks depend on (e.g. `"translate"`).

Report the counts (blocks per target, orphans found) so I can sanity-check scale.

## Step 5 — Package and deliver

Zip `project.json` plus every asset file **flat at the archive root** (no subfolders) into a `.sb3`:
```
zip -q -X -r output.sb3 project.json *.svg *.wav *.png
```
Save it under `/mnt/user-data/outputs/` and present it as a file (this is a downloadable file, not something to publish as a web artifact).

## Step 6 — Be upfront about limits

There's no way to actually render Scratch's SVG canvas or run the VM in this environment, so any visual layout is generated blind from coordinates/text — flag that the result is untested and ask me to load it in Scratch and report back anything that looks visually off (positions, overlapping text, wrong colors) so it can be adjusted.

---

### My request for this project:

*(Describe here what you want the new Scratch project to do — layout, interactions, any extensions needed, etc.)*
