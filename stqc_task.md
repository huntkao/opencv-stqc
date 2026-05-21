# STQC CERT-C Remediation — OpenCV 4.5.0 Core

## Environment
- Repo: https://github.com/opencv/opencv.git  tag: 4.5.0
- Standard: C++14, GCC, Linux (no MSVC _s functions)
- Ruleset: CERT-C highest safety level

## Target Modules (in order)
1. modules/core
2. modules/imgproc
3. modules/calib3d
4. modules/features2d
6. modules/imgcodecs

## Skip Entirely
- modules/highgui
- modules/videoio
- modules/photo
- modules/ml
- modules/objdetect
- modules/flann
- python/
- java/
- samples/
- 3rdparty/
- doc/

## Forbidden Functions (must be replaced)
| Forbidden     | Replacement                                      |
|---------------|--------------------------------------------------|
| strlen()      | strnlen(s, BOUND) — derive BOUND from context    |
| strcpy()      | strncpy() + explicit null termination            |
| strcat()      | strncat() with remaining space calculation       |
| sprintf()     | snprintf()                                       |
| gets()        | fgets()                                          |
| scanf("%s")   | scanf("%Ns") with explicit width                 |
| printf(var)   | printf("%s", var)                                |
| malloc(n)     | malloc(n) + mandatory null check                 |

## CERT-C Rules to Enforce
- STR31-C: No writing past end of array
- STR32-C: No non-null-terminated string passed to library
- STR11-C: No inconsistent buffer size
- EXP34-C: No null pointer dereference
- MEM35-C: Allocate sufficient memory
- ERR33-C: Detect and handle all library call errors
- INT30-C: No unsigned integer wrap
- INT32-C: No signed integer overflow
- ARR38-C: No out-of-bounds pointer arithmetic
- FIO47-C: Valid format strings only
- MSC24-C: No deprecated/obsolete functions

## Session Workflow — repeat per module

### Step 1 — Clone (first session only)
```bash
git clone --branch 4.5.0 --depth 1 \
  https://github.com/opencv/opencv.git opencv-stqc
cd opencv-stqc
```

### Step 2 — Audit current module
```bash
cppcheck --enable=all --std=c++14 \
  --suppress=missingIncludeSystem \
  --suppress=unmatchedSuppression \
  --template="{file}:{line}:{severity}:{id}:{message}" \
  modules/<MODULE>/ 2> reports/violations_<MODULE>.txt

# Also grep for forbidden functions
grep -rn "\bstrlen\b\|\bstrcpy\b\|\bstrcat\b\|\bsprintf\b\|\bgets\b\|\bprintf\b" \
  --include="*.cpp" --include="*.hpp" --include="*.h" \
  modules/<MODULE>/ > reports/grep_<MODULE>.txt
```

### Step 3 — Report summary
Show me:
- Total violation count by rule ID
- Top 10 files with most violations
- Count of each forbidden function occurrence

### Step 4 — Mechanical bulk fixes
Apply safe bulk replacements where BOUND can be determined 
mechanically (e.g. sizeof(buf), fixed array sizes).

### Step 5 — Logic-sensitive fixes
For each remaining violation, show me:
- File + line number
- Original code (5 lines context)
- Proposed fix with reasoning
- Wait for my approval before applying

### Step 6 — Verify
```bash
cppcheck --enable=all --std=c++14 \
  modules/<MODULE>/ 2> reports/violations_<MODULE>_after.txt
diff reports/violations_<MODULE>.txt reports/violations_<MODULE>_after.txt
```

### Step 7 — Output per module
- Unified diff: `patches/<MODULE>.patch`
- Summary report: `reports/summary_<MODULE>.md`

## Start
Begin with Step 1 (clone) then Step 2 on modules/core.
Show me the violation summary before making any changes.
Wait for my go-ahead at each phase transition.
