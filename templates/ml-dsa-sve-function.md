## Function: {{FUNCTION_NAME}}

### NEON Reference
- **File**: `src/sig/ml_dsa/mldsa-native_ml-dsa-{{PARAMETER_SET}}_aarch64/mldsa/src/native/aarch64/src/{{NEON_FILE}}`
- **Function Symbol**: `{{ASM_SYMBOL}}`
- **Semantics**: {{DESCRIPTION_OF_WHAT_FUNCTION_COMPUTES}}

### SVE Implementation
- **File**: `src/sig/ml_dsa/mldsa-native_ml-dsa-{{PARAMETER_SET}}_sve/mldsa/src/native/sve/src/{{FUNCTION_NAME}}_sve.S`
- **SVE Assumptions**: 256-bit fixed-length registers (`svcntd() == 4`)
- **Status**: In Progress | Testing | Done | Accepted

### Function Signature
```c
{{C_FUNCTION_SIGNATURE}}
```

### Implementation Notes
<!-- Describe the SVE approach vs NEON approach -->
- NEON approach: {{BRIEF_NEON_APPROACH}}
- SVE approach: {{BRIEF_SVE_APPROACH}}
- Key differences: {{KEY_DIFFERENCES}}

### Build Integration

#### CMakeLists.txt Changes
Location: `src/sig/ml_dsa/CMakeLists.txt`

Add new SVE variant block (similar to aarch64 block):
```cmake
if(OQS_ENABLE_SIG_ml_dsa_{{PARAMETER_SET}}_sve)
    add_library(ml_dsa_{{PARAMETER_SET}}_sve OBJECT
        # ... base files ...
        mldsa-native_ml-dsa-{{PARAMETER_SET}}_sve/mldsa/src/native/sve/src/{{FUNCTION_NAME}}_sve.S
        # ... other files ...
    )
    target_include_directories(ml_dsa_{{PARAMETER_SET}}_sve PRIVATE ${CMAKE_CURRENT_LIST_DIR}/mldsa-native_ml-dsa-{{PARAMETER_SET}}_sve)
    target_include_directories(ml_dsa_{{PARAMETER_SET}}_sve PRIVATE ${PROJECT_SOURCE_DIR}/src/common/pqclean_shims)
    target_compile_options(ml_dsa_{{PARAMETER_SET}}_sve PRIVATE -march=armv8-a+sve)
    target_compile_options(ml_dsa_{{PARAMETER_SET}}_sve PUBLIC -DMLD_CONFIG_PARAMETER_SET={{PARAMETER_SET}} -DMLD_CONFIG_FILE="../../integration/liboqs/config_sve.h")
    set(_ML_DSA_OBJS ${_ML_DSA_OBJS} $<TARGET_OBJECTS:ml_dsa_{{PARAMETER_SET}}_sve>)
endif()
```

#### meta.h Changes
Location: `mldsa-native_ml-dsa-{{PARAMETER_SET}}_sve/mldsa/src/native/sve/meta.h`

Add function macro:
```c
#define MLD_USE_NATIVE_{{FUNCTION_NAME_UPPER}}
```

Add function wrapper (if needed):
```c
static MLD_INLINE int {{FUNCTION_NAME}}_native(...)
{
    {{FUNCTION_NAME}}_sve_asm(...);
    return MLD_NATIVE_FUNC_SUCCESS;
}
```

### Correctness Verification (REQUIRED)

#### Test Commands
```bash
# KAT tests
python3.11 tests/test_kat.py

# ACVP tests (fast, using cached vectors)
python3.11 tests/test_acvp_vectors_local.py
```

#### Checklist
- [ ] KAT tests pass for ML-DSA-{{PARAMETER_SET}}
- [ ] KAT tests pass for all ML-DSA variants (44, 65, 87)
- [ ] ACVP keygen tests pass
- [ ] ACVP sign tests pass
- [ ] ACVP verify tests pass
- [ ] No test regressions in NEON baseline
- [ ] Clean build succeeds
- [ ] No compiler warnings

#### Test Results
<!-- Document test results after running -->
```
<PASTE TEST OUTPUT HERE>
```

### Performance

#### Benchmark Command
```bash
# Build with benchmarking (using clang)
cmake -DCMAKE_C_COMPILER=clang -DOQS_ENABLE_SIG_ml_dsa=ON -DOQS_SPEED_SIG=ON ..
make -j$(nproc)

# Run benchmark
./tests/speed_sig ml_dsa_{{PARAMETER_SET}}
```

#### Results
<!-- Fill after benchmarking -->
- **NEON baseline**: {{CYCLES}} cycles
- **SVE implementation**: {{CYCLES}} cycles
- **Delta**: {{PERCENTAGE}}%
- **Assessment**: {{IMPROVEMENT/REGRESSION/NEUTRAL}}

### Code Review
- [ ] Assembly follows SVE coding conventions
- [ ] Constant-time properties verified (no secret-dependent branches)
- [ ] No memory safety issues
- [ ] Proper handling of edge cases
- [ ] Code comments are clear and accurate

### Notes
<!-- Any additional notes, issues, or considerations -->

---

## Template Usage

Copy this template into `specs/ml-dsa-sve-implementations.md` and fill in the placeholders:

| Placeholder | Description |
|-------------|-------------|
| `{{FUNCTION_NAME}}` | Name of the function (e.g., `poly_caddq`) |
| `{{PARAMETER_SET}}` | 44, 65, or 87 |
| `{{NEON_FILE}}` | Name of the NEON .S file |
| `{{ASM_SYMBOL}}` | Assembly symbol name (e.g., `MLD_ASM_NAMESPACE(poly_caddq_asm)`) |
| `{{DESCRIPTION_OF_WHAT_FUNCTION_COMPUTES}}` | What the function does |
| `{{C_FUNCTION_SIGNATURE}}` | C function signature |
| `{{BRIEF_NEON_APPROACH}}` | How NEON implements it |
| `{{BRIEF_SVE_APPROACH}}` | How SVE will implement it |
| `{{KEY_DIFFERENCES}}` | Main differences between approaches |
| `{{FUNCTION_NAME_UPPER}}` | Uppercase function name for macros |
