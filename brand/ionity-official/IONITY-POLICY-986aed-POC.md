# Ionity Global — Unified Stencil & 5-Set Segment Coordinate Encoding Specification

| Field | Value |
|---|---|
| **Brand / Owner** | Ionity Global |
| **Policy ID** | `POLICY-986aed` |
| **Standard Name** | Ionity SPLITZ — Unified Alphanumeric & 5-Set Segment Protocol |
| **Version** | `v0.5` (POC Formalization) |
| **Timestamp (UTC)** | `2026-12-24T15:15:00Z` |
| **Canonical Host** | `https://text.ionity.co.za` |
| **MCP Endpoint** | `https://text.ionity.co.za/mcp` |
| **Discovery Manifest** | `https://text.ionity.co.za/.well-known/ionity-text.json` |
| **Font Artifact** | `packs/SPLITZ-v0.5.ttf` (`U+0020..U+007E`, PUA `U+E000..U+E062`) |

---

## 1. Core Axioms

1. **Contact-Point-Only Stencil Geometry**:
   - Curves are **never** broken (`C`, `P`, `B`, `D`, `R`, `S` = `C` over `ɔ`, `0`/`O` = `()`, `9` = `c/`, `6` = `/ɔ`).
   - Strokes split **only** at contact points/junctions (`A` = `/-\`, `H` = `|-|`, `K` = `|` + split `<`, `M` = `|\/|`, `W` = `|/\|`, `U` = `|_|`, `V` = `\/`, `J` = `._|`, `X` = `,\'`, `8` = `-X_`).
2. **1–9 Cyclic Completion & Zero-Floor (No Negatives)**:
   - Active segments are `1..9`; `10` completes the cycle back to `1`: `cycle(n) = ((n - 1) % 9) + 1` for `n > 0`.
   - `0` (`()`) is the absolute floor/origin. Negative values do not exist (`diff(a, b) = max(0, a - b)`).
3. **Stroke-Weight Identity**:
   - Every letter `A–Z` carries a deterministic **stroke-weight value** equal to its stencil piece count.
4. **5-Set Coordinate Partition (`5, 5, 5, 5, 6 = 26`)**:
   - The 26-letter alphabet is partitioned into **5 ordered sets** of lengths `5, 5, 5, 5, 6`.
   - Every character is addressed by its **Segment Coordinate**: `pos,set.`
     - `pos` = 1-based position inside its set (`1..5`, or `1..6` in Set 5)
     - `set` = 1-based set number (`1..5`)
     - `.` = mandatory token terminator (end of character coordinate)
     - space (` `) = word boundary
     - literal digits `0..9` use reserved set `0` prefix: `0,d.`

---

## 2. Master 5-Set `(5-5-5-5-6)` Matrix & Stroke-Weight Table

| Set | Size | Pos 1 | Pos 2 | Pos 3 | Pos 4 | Pos 5 | Pos 6 |
|---:|---:|---|---|---|---|---|---|
| **Set 1** | 5 | `1,1.` **A** (w=3) | `2,1.` **B** (w=2) | `3,1.` **C** (w=2) | `4,1.` **D** (w=2) | `5,1.` **E** (w=4) | — |
| **Set 2** | 5 | `1,2.` **F** (w=3) | `2,2.` **G** (w=2) | `3,2.` **H** (w=3) | `4,2.` **I** (w=3) | `5,2.` **J** (w=3) | — |
| **Set 3** | 5 | `1,3.` **K** (w=3) | `2,3.` **L** (w=2) | `3,3.` **M** (w=4) | `4,3.` **N** (w=3) | `5,3.` **O** (w=2) | — |
| **Set 4** | 5 | `1,4.` **P** (w=3) | `2,4.` **Q** (w=3) | `3,4.` **R** (w=3) | `4,4.` **S** (w=2) | `5,4.` **T** (w=2) | — |
| **Set 5** | 6 | `1,5.` **U** (w=3) | `2,5.` **V** (w=2) | `3,5.` **W** (w=4) | `4,5.` **X** (w=4) | `5,5.` **Y** (w=3) | `6,5.` **Z** (w=3) |

---

## 3. Verified POC Encodings

| Plain Text | Segment Coordinates (`pos,set.`) | Per-Letter Stroke Weights | Weight Sum | 1–9 Cycle |
|---|---|---|---:|---:|
| **`DI`** | `4,1.4,2.` | `D(2) + I(3)` | `5` | `5` |
| **`ALPHA`** | `1,1.2,3.1,4.3,2.1,1.` | `A(3) + L(2) + P(3) + H(3) + A(3)` | `14` | `5` |
| **`IONITY`** | `4,2.5,3.4,3.4,2.5,4.5,5.` | `I(3)+O(2)+N(3)+I(3)+T(2)+Y(3)` | `16` | `7` |
| **`GLOBAL`** | `2,2.2,3.5,3.2,1.1,1.2,3.` | `G(2)+L(2)+O(2)+B(2)+A(3)+L(2)` | `13` | `4` |

*(Note: Weight values are configurable in `packs/splitz-ansi-pack.json` under `stroke_weights` if a downstream policy overrides any letter's weight while preserving the `pos,set.` coordinate addressing.)*

---

## 4. Reference Implementation & Verification

- **Font & Pack Generator**: `build_splitz.py` → outputs `packs/SPLITZ-v0.5.ttf`, `packs/splitz-ansi-pack.json`, `packs/splitz-charmap.txt`, `packs/splitz.css`.
- **Codec**: `splitz_codec.py` → `to_segments()`, `from_segments()`, `to_text_stencil()`, `from_text_stencil()`, `to_pua()`, `from_pua()`, `cycle_reduce()`.
- **Host / MCP Server**: `ionity_host/mcp_server.py` → exposes `ionity_segments`, `ionity_encode`, `ionity_decode`, `ionity_cycle`, `ionity_spec` at `/mcp` and `/api/segments`.
- **Live Test Environment**: `test_env/index.html` & `test_env/cli_test.py`.
