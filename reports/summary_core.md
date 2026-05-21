# CERT-C Remediation Summary — modules/core (OpenCV 4.5.0)

## Scope
Standard: C++14, GCC, Linux. Ruleset: CERT-C highest safety level.

---

## Audit Results (cppcheck 2.18.0)

| Metric | Count |
|--------|-------|
| Total violations (before) | 1,759 |
| Error | 45 |
| Warning | 426 |
| Style | 1,122 |
| Information | 159 |

---

## Forbidden Functions — Before / After

| Function | Before (src/) | After | Rule |
|----------|--------------|-------|------|
| `sprintf` | 32 | **0** | STR31-C, FIO47-C |
| `strcpy` | 6 | **0** | STR31-C |
| `strcat` | 0 | 0 | — |
| `strlen` | 39 | 39 | STR11-C (informational; no unsafe pairing) |
| `gets` (C-lib) | 0 | 0 | — |
| `printf(var)` | 3 | **0** | FIO47-C |

---

## Changes Applied

### Step 4 — Mechanical Bulk Fixes (17 changes)

| File | Change |
|------|--------|
| `src/out.cpp:73-80,154,157` | 10× `sprintf(buf,…)` → `snprintf(buf,sizeof(buf),…)` |
| `src/arithm.cpp:115,513` | 2× `sprintf(opts,…)` → `snprintf(opts,sizeof(opts),…)` |
| `src/persistence_yml.cpp:43,52,62` | 3× `sprintf(buf,…)` → `snprintf(buf,sizeof(buf),…)` |
| `src/system.cpp:1274` | `sprintf(buf,…)` → `snprintf(buf,sizeof(buf),…)` |
| `src/persistence.cpp:594` | `sprintf(buf,…)` → `snprintf(buf,sizeof(buf),…)` |

### Step 5 — Logic-Sensitive Fixes

| File | Rule | Change |
|------|------|--------|
| `src/persistence.hpp:89-90` | STR31-C | Added `size_t buf_size` param to `doubleToString` / `floatToString` |
| `src/persistence.cpp:55-138` | STR31-C | All internal `sprintf`/`strcpy` → `snprintf(buf, buf_size, …)` |
| `src/persistence.cpp:1117,1121,1125` | STR31-C | Call sites updated with `sizeof(buf)` |
| `src/persistence_yml.cpp:113` | STR31-C | Call site updated |
| `src/persistence_xml.cpp:151` | STR31-C | Call site updated |
| `src/persistence_json.cpp:90` | STR31-C | Call site updated |
| `src/persistence.cpp:1897` | STR31-C | `strcpy(name, stubname)` → `return std::string(stubname)` (buffer overflow fix) |
| `src/persistence_xml.cpp:211` | STR31-C | `sprintf(data,"#x%02x",c)` → direct char writes (fixed 4-byte output) |
| `src/persistence_xml.cpp:302` | STR31-C | `sprintf(ptr,"<!-- %s -->",…)` → `snprintf(ptr,len+10,…)` + resize by len+10 |
| `src/persistence_xml.cpp:307` | STR31-C | `strcpy(ptr,"<!--")` → `memcpy(ptr,"<!--",4)` |
| `src/persistence_xml.cpp:337` | STR31-C | `sprintf(ptr,"-->")` → `memcpy(ptr,"-->",3)` |
| `src/persistence_yml.cpp:155` | STR31-C | `sprintf(data,"x%02x",c)` → direct char writes |
| `src/persistence.cpp:164` | STR31-C | `sprintf(dt,…)` → `snprintf(dt,8,…)` |
| `src/ocl.cpp:6717-6722` | STR31-C | 3× `sprintf(buf,…)` → `snprintf(buf,32,…)` |
| `src/cuda_info.cpp:945,946,952,953` | FIO47-C | `(int)` cast → `(unsigned int)` to match `%u` |
| `src/array.cpp:305,1729` | EXP34-C | `int sizes[]` / `int _idx[]` → `= {}` (zero-init) |
| `src/matrix_c.cpp:67-68` | EXP34-C | `int _sizes[]` / `size_t _steps[]` → `= {}` |
| `src/system.cpp:92` | EXP34-C | `malloc()` → null-check + `CV_Error(StsNoMem,…)` |
| `src/hal_internal.cpp:103` | ERR33-C | `new int[m]` → `new int[m]()` (value-init) |

---

## Patch
See `patches/core.patch` (442 lines, 35 files total across all modules).
