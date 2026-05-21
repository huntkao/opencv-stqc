# CERT-C Remediation Summary — modules/imgcodecs (OpenCV 4.5.0)

## Scope
Standard: C++14, GCC, Linux. Ruleset: CERT-C highest safety level.

---

## Audit Results (cppcheck 2.18.0)

| Metric | Count |
|--------|-------|
| Total violations | 436 |
| Error | 10 |
| Warning | 120 |
| Style | 256 |
| Information | 33 |

---

## Forbidden Functions — Before / After

| Function | Before (src/) | After | Rule |
|----------|--------------|-------|------|
| `sprintf` | 17 | **0** | STR31-C |
| `strcpy` | 0 | 0 | — |
| `strlen` | 3 | **0** | STR11-C |
| `printf` | 0 | 0 | — |

---

## Changes Applied

### Step 4 — Mechanical Bulk Fixes

#### `grfmt_pam.cpp` (8 changes)
Sequential `sprintf(buffer+tmp, …)` pattern building PAM header; buffer is `AutoBuffer<char>(bufsize)`:

| Lines | Change |
|-------|--------|
| 690–697 | All `sprintf` → `snprintf(…, bufsize-tmp, …)` with running-offset bound; `tmp +=` for final "ENDHDR\n" line |
| 699 | `strlen(buffer)` → `tmp` (exact byte count already tracked) |

#### `grfmt_pxm.cpp` (9 changes)
| Lines | Change |
|-------|--------|
| 470, 475 | Header `sprintf` → `snprintf(buffer, bufferSize, …)` / `snprintf(&buffer[header_sz], bufferSize-header_sz, …)` |
| 563–602 | 7× `sprintf(ptr,"% 4d",…)` / `sprintf(ptr,"% 6d",…)` → `snprintf(ptr,5,…)` / `snprintf(ptr,7,…)` (fixed-width pixel text output) |

#### `grfmt_bmp.cpp`, `grfmt_sunras.cpp` (2 changes)
`strlen(fmtSignBmp/fmtSignSunRas)` of compile-time literals → `sizeof(…) - 1` after changing declarations from `const char*` to `const char[]`.

### Step 5 — Logic-Sensitive Fixes

| File | Rule | Change |
|------|------|--------|
| `src/grfmt_gdal.cpp:322` | EXP34-C | Added `return;` after null-check `write_pixel` call — without it, execution fell through to `gdalColorTable->GetPaletteInterpretation()` with a null pointer |
| `src/grfmt_jpeg2000_openjpeg.cpp:87` | — | `return &(operator*())` → `return ptr_` in `ChannelsIterator::operator->()` — eliminates dangling-reference warning; semantically identical |
| `src/grfmt_bmp.cpp:53` | EXP34-C | `memset(m_palette, 0, sizeof(m_palette))` in `BmpDecoder` constructor |
| `src/grfmt_pxm.cpp:103` | EXP34-C | `memset(m_palette, 0, sizeof(m_palette))` in `PxMDecoder` constructor |
| `src/grfmt_sunras.cpp:55` | EXP34-C | `memset(m_palette, 0, sizeof(m_palette))` in `SunRasterDecoder` constructor |
| `src/grfmt_gdal.cpp:138` | EXP34-C | `hasColorTable = false` in `GdalDecoder` constructor |

---

## False Positives Noted

- `grfmt_jpeg2000.cpp:162-188`, `grfmt_pxm.cpp:92`, `grfmt_tiff.cpp:491,660`, `grfmt_webp.cpp:112-158` — `incorrectStringBooleanError`: all are `CV_Assert(cond && "message")` or `CV_Error(code, "message")` patterns where the string is the error description, not a condition.
- `bitstrm.cpp/hpp` — `duplInheritedMember`: `RMByteStream`/`WMByteStream` intentionally override endianness-specific methods of their base classes.

---

## Patch
See `patches/imgcodecs.patch` (197 lines).
