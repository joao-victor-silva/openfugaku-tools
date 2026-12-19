# X-Pro2 5.11 static analysis: the key-scanner corpus pass

Working notes for the first static-analysis step on the Fujifilm X-Pro2
(X-Processor Pro): building a cross-firmware function corpus from the
catalog-verified updates, and using it to locate the X-Pro2 5.11
`control-ids` key-scanner facts by family matching against the sibling
firmwares X-T20 2.11 and X-T2 4.41. Written against commit `6969babe8`
("scripts/corpus: build a family index from catalog-verified updates",
branch `xpro2-capture-endpoint`).

Everything here was established by decoding the three updates through the
repo's own firmware binding and corpus index, not from upstream
documentation.

## 1. Why a corpus, and which firmwares

`catalog/firmware/xpro2/5.11/` holds bulk/flash/settings/state records but
none of the control documents (`control-ids`, `control-links`, …). The
X-T20 2.11 and X-T2 4.41 records are complete, and all three bodies sit on
the same `xpp` SoC (`catalog/soc/xpp/soc.json`: gfx50r, x100f, xe3, xh1,
xpro2, xt20, xt2) — same instruction set, same peripheral map, largely
shared vendor code. A cross-firmware function index turns "the X-T20's
located facts" into "the X-Pro2's located facts" through family matching.

`scripts/corpus/build_family_index.py` builds that index:

    uv run --locked python scripts/corpus/build_family_index.py \
        --library $FUJIMOD_FIRMWARE_LIBRARY \
        --update xpro2-511=firmware/FWUP0008.DAT \
        xt20-211 xt2-441 xpro2-511

Each firmware decodes through its recovery recipe
(`catalog/recovery/recipes.generated.json`) after its update file is checked
against the recipe's SHA-256. Function boundaries come from an A32 word
sweep (BL/BLX targets plus `STMDB sp!, {…lr}` prologue sites); only
sections whose BL targets stay at least half in-image are indexed as code.
Data sections float near two percent and index no functions.

Verified output: 152,184 functions over 92,966 families —
xpro2-511 49,607 / xt2-441 51,932 / xt20-211 50,645.

## 2. The scanner family

The X-T20's `control-ids.generated.json` names the facts to propagate:

- `scanner` — table at 0xf79c68, 79 rows, 28-byte stride, 7 words per row;
  word0 is the physical key id, the reader consumes a stable byte at offset
  21 (0x15) of each row (value 1 pressed, 0 released)
- `scanner.lookup` @ 0xc8bb64 — maps a key id to its row index
- `input_readers.scanner.routine` @ 0xc8e5bc — 64-byte routine: call the
  lookup, return the stable byte's press state

Family matching (seeded from the X-T20 record, candidates into xpro2-511):

| Routine | xt20-211 | xt2-441 | xpro2-511 | Grade |
| --- | --- | --- | --- | --- |
| scanner lookup | 0xc8bb64 | 0xc97d40 | 0xb46d90 | call-site |
| scanner reader | 0xc8e5bc | 0xc9?? | 0xb495a0 | identical |

The three lookups are byte-identical except two immediate pairs: the
`movw/movt` table base and the loop bound `cmp r2, #N`:

| Firmware | table base | `cmp r2, #` | scanner count |
| --- | --- | --- | --- |
| xt20-211 | 0xf79c68 | 0x4f | 79 |
| xt2-441 | 0xfa4d00 | 0x82 | 130 |
| xpro2-511 | 0xe29a98 | 0x67 | **103** |

The count is the loop bound, so the X-Pro2's count is located with the same
evidence as the X-T20's. The reader routines (`input_readers.scanner`) are
byte-identical modulo the table-base pair and one BL offset: same
`ldrb r5, [row, #0x15]`, same `cmp r5, #1` press test, 16 instructions,
64 bytes.

## 3. Located X-Pro2 5.11 key-scanner facts

Cross-checked against both references and the decode:

- `scanner.base` = 0xe29a98 (14850712) — the value every dispatch
  `movw/movt` pair loads
- `scanner.count` = 103 — `cmp r2, #0x67` in the family-5546 lookup
- `scanner.stride` = 28 — the lookup's `add r3, r3, #28` row advance, and
  the 7-word row structure matches the X-T20 row-for-row
- `scanner.lookup` = 0xb46d90 (11824528)
- `scanner.sha256` =
  `bf032b2f45f75186bf1fdebe1b501883ed3b77cb02118b9239dd416e397edaf` —
  SHA-256 of the first count*stride bytes, the same extent rule the X-T20
  (79*28) and X-T2 (130*28) records use
- `input_readers.scanner.routine` = 0xb495a0 (11834784), size 64, SHA-256
  `89c2b0ba69bfe72c9849615220c87335e7496492c6a9850092b25abd10acc8d6`
- `input_readers.scanner` semantics carry over unchanged:
  `stable_offset` 21, `stable_width` 1, `pressed_value` 1,
  `released_value` 0
- `input_readers.calibration` = null, as in both references

Key ids 2..127 with gaps (103 keys: 2-14, 20-31, 34, 37, 39-45, 51, 59-127),
so the X-Pro2 has ~30% more scan inputs than the X-T20 — the hybrid
viewfinder's extra switches.

## 4. What did not propagate: the event translation

The X-T20 record's `event_translation` (0xec6e10) maps physical keys to UI
events: 6-byte rows `[key u16][event u16][flags u16]`, flags ∈ {0, 1},
terminated by an all-zero row, and its `sha256` covers **rows + one
terminator row** (xt20: 167*6 = 1002 bytes; xt2: 163*6 = 978 — the extent
rule differs from the scanner's, which excludes its trailing data).

The X-Pro2 counterpart did not propagate:

- the two X-T20 readers of the event table (families 75499, 52380) nominate
  **no** xpro2-511 candidates at any grade, nor from X-T2 — the event
  dispatch code is generation-specific
- content search is dead: only 45 (key, event, flags) triples are stable
  across both references, and none of them cluster in the X-Pro2 image
- an all-alignment structure scan over every X-Pro2 unit (rows with key ≤
  255, flags ∈ {0, 1}, events drawn from the family event universe) finds
  one 27-row run at 0xd7fc89 — nothing references it from code

So the `event_translation` table needs X-Pro2-native reversing: start from
the unrolled scanner dispatch @ 0xb46ec0 (family 5549 — sixteen loads of the
0xe29a98 table base) and walk its callers until the key→event mapping
appears. That is the open work for this record.

## 5. Deliverables and artifacts

- `scripts/corpus/build_family_index.py` — the committed, generic builder
  (recipe-driven decode, SHA-256 gate, A32 sweep, index build, optional
  store save)
- scratch (session-local): the built store (`corpus.sqlite`, loads via
  `fujimod.corpus.Index.open`) and the walk scripts that produced the facts
  above
- this document

## 6. Next steps

1. Reverse the X-Pro2's event dispatch (family 5549 dispatch + callers) to
   locate `event_translation`, then draft `catalog/firmware/xpro2/5.11/
   control-ids.generated.json` with §3's located facts
2. With `control-ids` in place, the booted camera (see
   `xpro2-emulator-boot.md`) gains timed `--actions` input — the loop with
   the emulation step closes
3. Propagate the remaining control records (`control-links`,
   `application-startup` — the latter already exists as the hand-built
   loader-start plan, and should be regenerated from these same decodes)