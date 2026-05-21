# CERT-C Remediation Summary — modules/features2d (OpenCV 4.5.0)

## Scope
Standard: C++14, GCC, Linux. Ruleset: CERT-C highest safety level.

---

## Audit Results (cppcheck 2.18.0)

| Metric | Count |
|--------|-------|
| Total violations | 507 |
| Error | 22 |
| Warning | 13 |
| Style | 398 |
| Information | 66 |

---

## Forbidden Functions — Before / After

| Function | Before (src/) | After | Rule |
|----------|--------------|-------|------|
| `sprintf` | 0 | 0 | — |
| `strcpy` | 0 | 0 | — |
| `strlen` | 0 | 0 | — |
| `printf` | 0 | 0 | — |

No forbidden function changes needed.

---

## Changes Applied (Step 5 only)

| File | Rule | Change |
|------|------|--------|
| `src/sift.dispatch.cpp:152` | INT32-C | `1 << octave` / `1 << -octave` → `ldexpf(1.f, -octave)`: eliminates UB when `octave` is outside `[0, 30]` (SIFT octave byte field can theoretically be 0–127 after sign extension) |
| `src/orb.cpp:927` | — | Removed redundant inner `if(useOCL)` that is always true inside the outer `if(useOCL)` block; bare `copyVectorToUMat` call instead |

---

## False Positives Noted

- `kaze/AKAZEFeatures.cpp:2225` — `incorrectStringBooleanError`: `CV_Assert(cond && "message")` is an intentional and idiomatic C++ assert-with-message pattern.
- `mser.cpp:111` — `thisSubtraction`: `this - ptr0` is intentional pointer arithmetic to get pixel offset within a flat array, not a mistyped `->`.

---

## Patch
See `patches/features2d.patch` (27 lines).
