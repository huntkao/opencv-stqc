# CERT-C Remediation Summary — modules/imgproc (OpenCV 4.5.0)

## Scope
Standard: C++14, GCC, Linux. Ruleset: CERT-C highest safety level.

---

## Audit Results (cppcheck 2.18.0)

| Metric | Count |
|--------|-------|
| Total violations | 1,694 |
| Error | 106 |
| Warning | 333 |
| Style | 1,023 |
| Information | 209 |

---

## Forbidden Functions — Before / After

| Function | Before (src/) | After | Rule |
|----------|--------------|-------|------|
| `sprintf` | 6 | **0** | STR31-C |
| `strcpy` | 0 | 0 | — |
| `strlen` | 0 | 0 | — |
| `printf(literal)` | 2 | 2 | not a violation (literal format string) |

---

## Changes Applied

### Step 4 — Mechanical Bulk Fixes (6 changes)

All in OpenCL kernel option-string builders with `char[1024]` local buffers:

| File | Lines | Change |
|------|-------|--------|
| `src/filter.dispatch.cpp` | 640 | `sprintf` → `snprintf(…,sizeof(…),…)` |
| `src/deriv.cpp` | 387, 687 | 2× same |
| `src/smooth.dispatch.cpp` | 357 | same |
| `src/box_filter.dispatch.cpp` | 92, 199 | 2× same |

### Step 5 — Logic-Sensitive Fixes

| File | Rule | Change |
|------|------|--------|
| `src/hough.cpp:1646` | ARR38-C | Added `if(accumVec.empty()) return;` guard before `accumVec[0]` access (crash fix) |
| `src/grabcut.cpp:90` | EXP34-C | `memset` all 6 POD members of `GMM` to zero in constructor |
| `src/color.hpp:219` | EXP34-C | `globalSize[0] = globalSize[1] = 0` in `OclHelper` constructor body |
| `src/connectedcomponents.cpp:306,410,489,862` | ERR33-C | 4× `operator=(…){return *this;}` → `= delete` (parallel invoker classes; shared-pointer semantics were always intentional) |

---

## False Positives Noted

- `bilateral_filter.dispatch.cpp:385` — `identicalConditionAfterEarlyExit`: second `!ok` check is an intentional post-`parallel_for_` status check, not a duplicate.

---

## Patch
See `patches/imgproc.patch` (153 lines).
