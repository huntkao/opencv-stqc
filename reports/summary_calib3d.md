# CERT-C Remediation Summary — modules/calib3d (OpenCV 4.5.0)

## Scope
Standard: C++14, GCC, Linux. Ruleset: CERT-C highest safety level.

---

## Audit Results (cppcheck 2.18.0)

| Metric | Count |
|--------|-------|
| Total violations | 687 |
| Error | 36 |
| Warning | 36 |
| Style | 495 |
| Information | 97 |

---

## Forbidden Functions — Before / After

| Function | Before (src/) | After | Rule |
|----------|--------------|-------|------|
| `sprintf` | 0 | 0 | — |
| `strcpy` | 0 | 0 | — |
| `strlen` | 0 | 0 | — |
| `printf(literal)` | 4 | 4 | not a violation (literal format string, debug logging in `levmarq.cpp`) |

No forbidden function changes needed.

---

## Changes Applied (Step 5 only — all logic-sensitive)

| File | Rule | Change |
|------|------|--------|
| `src/circlesgrid.cpp:1337` | ARR38-C | Added `if(bestPathIdx < 0) return bestGraphIdx;` guard before `longestPaths.at(bestPathIdx)` — prevents `at(-1)` throw when no path found |
| `src/epnp.h:72-73` | — | Corrected parameter names in `copy_R_and_t` declaration to match implementation (`R_dst`↔`R_src` were swapped) |
| `src/chessboard.hpp:166` | EXP34-C | Added `max_tests(50)`, `super_resolution(false)`, `larger(false)`, `marker(false)` to 2-param `Parameters` constructor |
| `src/usac.hpp:424` | EXP34-C | `SPRT_history()` constructor: initialised `epsilon`, `delta`, `A` to 0 via initializer list |
| `src/rho.cpp:555` | EXP34-C | Added `prng.s[0] = prng.s[1] = 0` in `RHO_HEST_REFC` default constructor |
| `src/rho.cpp:331,611` | ERR33-C | Disabled copy constructor changed from empty body to `= delete`; removed now-dead implementation |
| `src/calibinit.cpp:1269` | ARR38-C | Added `CV_Assert(min_box_area_index >= 0)` before array access (defensive; loop invariant guarantees index ≥ 0) |

---

## False Positives Noted

- `calibinit.cpp:1269,1298` — cppcheck reports `negativeContainerIndex` but the outer loop invariant (`quad_count > count ≥ 0`) guarantees the inner loop always runs at least once, setting `min_box_area_index ≥ 0`. CV_Assert added for explicitness.
- `quadsubpix.cpp:114` — `negativeContainerIndex`: already guarded by `CV_Assert(min_idx >= 0)` on the preceding line.
- `usac.hpp:311` / `usac/degeneracy.cpp:337` — `duplInheritedMember`: intentional virtual method override; not a safety issue.

---

## Patch
See `patches/calib3d.patch` (108 lines).
