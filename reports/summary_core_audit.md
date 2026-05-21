# CERT-C Audit Summary — modules/core (OpenCV 4.5.0)

## cppcheck Results (1,759 total violations)

| Severity    | Count |
|-------------|-------|
| error       | 45    |
| warning     | 426   |
| style       | 1,122 |
| information | 159   |
| performance | 5     |
| portability | 2     |

### Top violation IDs (all files)

| Rule ID                   | Count | Relevance          |
|---------------------------|-------|--------------------|
| cstyleCast                | 838   | style / INT32-C    |
| dangerousTypeCast         | 414   | warning / INT30-C  |
| constParameterPointer     | 153   | style              |
| missingInclude            | 101   | info only          |
| constVariablePointer      | 34    | style              |
| uninitvar                 | 4     | **EXP34-C**        |
| invalidPrintfArgType_uint | 4     | **FIO47-C**        |
| uninitdata                | 1     | **ERR33-C**        |

### CERT-C rule violations (errors/warnings only)

| CERT-C Rule | ID                        | File(s)                                  | Count |
|-------------|---------------------------|------------------------------------------|-------|
| EXP34-C     | uninitvar                 | array.cpp:310,1737; matrix_c.cpp:77(×2)  | 4     |
| ERR33-C     | uninitdata                | hal_internal.cpp:149                     | 1     |
| FIO47-C     | invalidPrintfArgType_uint | cuda_info.cpp:945,946,952,953            | 4     |

---

## Forbidden Function Occurrences (production src/ only, excluding test/)

| Function   | Count | Primary Files                                              | CERT-C Rule          |
|------------|-------|------------------------------------------------------------|----------------------|
| sprintf    | 32    | persistence*.cpp, out.cpp, arithm.cpp, ocl.cpp, system.cpp | STR31-C, FIO47-C    |
| strlen     | 39    | persistence*.cpp, ocl.cpp, system.cpp, cuda_info.cpp       | STR11-C (informational) |
| strcpy     | 6     | persistence.cpp (×4), persistence_xml.cpp (×1), persistence.cpp:1897 | STR31-C |
| strcat     | 0     | —                                                          | —                    |
| gets (C)   | 0     | persistence.cpp/.hpp `gets()` are class methods, not C-lib | —                   |
| printf(var)| 3     | out.cpp:78-80 (floatFormat variable as format string)      | FIO47-C              |
| malloc/-NC | 1     | system.cpp:92 (no null check)                              | EXP34-C              |

---

## Top 10 Files by Forbidden-Function Hits (src/ only)

| Rank | File                              | Hits |
|------|-----------------------------------|------|
| 1    | src/cuda_info.cpp                 | 41   |
| 2    | src/persistence.cpp               | 27   |
| 3    | src/command_line_parser.cpp       | 17   |
| 4    | src/trace.cpp                     | 14   |
| 5    | src/ocl.cpp                       | 12   |
| 6    | src/persistence_yml.cpp           | 11   |
| 7    | src/persistence_xml.cpp           | 10   |
| 8    | src/out.cpp                       | 10   |
| 9    | src/lpsolver.cpp                  | 8    |
| 10   | src/parallel_impl.cpp             | 7    |

---

## Mechanical Fix Candidates (Step 4 — safe bulk replacements)

### sprintf → snprintf (buffer size determinable from context)

| Location                       | Pattern                             | Buf size    |
|--------------------------------|-------------------------------------|-------------|
| out.cpp:73-77,154,157          | `sprintf(buf, "literal", ...)`      | `sizeof(buf)` = 32 |
| persistence.cpp:69,71,111,113,119,121,164 | `sprintf(buf, "literal", ...)` | needs context |
| persistence.cpp:594            | `sprintf(buf, "<?xml ...", ...)`    | needs context |
| persistence_xml.cpp:211,302,337| `sprintf(data/ptr, "literal", ...)` | needs context |
| persistence_yml.cpp:43,52,62,155 | `sprintf(buf, "literal", ...)`   | needs context |
| system.cpp:1274                | `sprintf(buf, "Unknown ...", ...)`  | needs context |
| ocl.cpp:6717,6720,6722         | `sprintf(buf, "convert_...", ...)`  | needs context |

### strcpy → literal assignment or strncpy+null (source is always a literal)

| Location                       | Pattern                              |
|--------------------------------|--------------------------------------|
| persistence.cpp:90,92,133,135  | `strcpy(buf, ".Nan"/.Inf/-.Inf)`     |
| persistence.cpp:1897           | `strcpy(name, "unnamed")`            |
| persistence_xml.cpp:307        | `strcpy(ptr, "<!--")`                |

All strcpy sources are string literals with known lengths — safe to convert.

---

## Logic-Sensitive Violations (Step 5 — requires manual review)

| CERT-C Rule | Location                    | Issue                                      |
|-------------|-----------------------------|--------------------------------------------|
| EXP34-C     | system.cpp:92               | `malloc()` return not null-checked         |
| EXP34-C     | array.cpp:310,1737          | Uninitialized variable used                |
| EXP34-C     | matrix_c.cpp:77 (×2)        | Uninitialized variable used                |
| ERR33-C     | hal_internal.cpp:149        | Allocated memory not initialized           |
| FIO47-C     | out.cpp:78-80               | Variable `floatFormat` used as format str  |
| FIO47-C     | cuda_info.cpp:945,946,952,953 | `%u` with signed int argument             |
| STR31-C     | persistence.cpp:1897        | Buffer may be too small for "unnamed" (7+1 bytes) |
| MEM35-C     | persistence.cpp:1862 area   | `name_buf` sized from filename but may be < 8 bytes |
