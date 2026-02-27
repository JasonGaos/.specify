# ML-DSA SVE Optimization Constitution

## Core Principles

### I. NEON Preservation (NON-NEGOTIABLE)
- All existing NEON assembly code in `src/sig/ml_dsa/mldsa-native_ml-dsa-{44,65,87}_aarch64/` MUST remain unchanged
- NEON implementations remain the default and primary implementation
- SVE variants are ADDITIVE ONLY - no removal or modification of existing code
- SVE code coexists with NEON, not replaces it

### II. Correctness Gate (NON-NEGOTIABLE)
- **KAT tests must pass**: `python3.11 tests/test_kat.py` - ALL ML-DSA variants
- **ACVP tests must pass**: `python3.11 tests/test_acvp_vectors_local.py` - ALL test vectors (cached, ~1s)
- Tests are the ONLY measure of correctness for a function
- No function is considered "complete" until ALL tests pass
- Performance optimization NEVER comes before correctness
- A single failing test means the implementation is NOT ready

### III. One Function Per Iteration
- Each SVE implementation is self-contained and independently reviewable
- Each function in its own separate `.S` file with clear naming convention: `{function}_sve.S`
- Functions can be individually enabled/disabled via preprocessor macros
- Each function can be independently reverted without affecting others
- No interdependencies between SVE functions

### IV. API Stability (NON-NEGOTIABLE)
- NO changes to public liboqs API
- NO changes to function signatures
- NO changes to data structures
- SVE is an internal implementation detail only
- Build system integration only - no user-facing changes

## Implementation Constraints

### SVE Hardware Assumptions
- **Fixed 256-bit SVE registers**: Code assumes `svcntd()` returns 4 (256-bit)
- No variable-length SVE handling required
- Target hardware: Neoverse V2/V3 or similar with SVE support
- No runtime capability detection required initially (can be added later)

### Build System Integration
For each SVE function:
1. Add new `.S` file to appropriate CMakeLists.txt (lines 26-33 for 44, 53-60 for 65, 80-87 for 87)
2. Add `-march=armv8-a+sve` compile flag for SVE files
3. Configure with clang: `cmake -DCMAKE_C_COMPILER=clang ...`
4. Build with make: `make -j$(nproc)`
5. Create new `config_sve.h` following pattern of `config_aarch64.h`
6. Add conditional compilation guards: `#if defined(MLD_ARITH_BACKEND_SVE)`
7. Update `meta.h` with `MLD_USE_NATIVE_*` macros for SVE variants

### File Naming Conventions
- SVE assembly files: `{function}_sve.S` (e.g., `poly_caddq_sve.S`)
- SVE backend identifier: `MLD_ARITH_BACKEND_SVE`
- SVE meta.h: `src/sig/ml_dsa/mldsa-native_ml-dsa-{44,65,87}_sve/mldsa/src/native/sve/meta.h`

## Quality Gates

### Gate 1: Correctness (MANDATORY)
- [ ] KAT tests pass for ALL ML-DSA variants (44, 65, 87)
- [ ] ACVP tests pass for ALL test types (keygen, sign, verify)
- [ ] No regressions in NEON baseline
- [ ] End-to-end ML-DSA operations work with SVE enabled

### Gate 2: Build Verification
- [ ] Clean build succeeds with SVE code
- [ ] Build succeeds with NEON only (SVE disabled)
- [ ] No compiler warnings in SVE code
- [ ] CMake configuration works correctly

### Gate 3: Performance (After Correctness)
- [ ] Benchmark SVE vs NEON baseline using `tests/speed_sig`
- [ ] Document performance improvement/degradation
- [ ] Performance delta noted in spec (positive OR negative)

### Gate 4: Code Review
- [ ] Assembly code reviewed for correctness
- [ ] Constant-time properties verified (no secret-dependent branches)
- [ ] Code follows liboqs style guidelines
- [ ] Documentation is complete

## Candidate Functions for SVE Optimization

The following NEON functions are candidates for SVE implementation (from `meta.h`):

| Function | Description | Priority |
|----------|-------------|----------|
| `mld_ntt_asm` | NTT transform | High |
| `mld_intt_asm` | Inverse NTT transform | High |
| `mld_poly_pointwise_montgomery_asm` | Polynomial multiplication | High |
| `mld_rej_uniform_asm` | Rejection sampling | Medium |
| `mld_rej_uniform_eta2_asm` | Eta=2 rejection sampling | Medium |
| `mld_rej_uniform_eta4_asm` | Eta=4 rejection sampling | Medium |
| `mld_poly_decompose_32_asm` | Polynomial decomposition | Medium |
| `mld_poly_decompose_88_asm` | Polynomial decomposition | Medium |
| `mld_poly_caddq_asm` | Conditional add | Low |
| `mld_poly_use_hint_32_asm` | Hint usage | Low |
| `mld_poly_use_hint_88_asm` | Hint usage | Low |
| `mld_poly_chknorm_asm` | Norm check | Low |
| `mld_polyz_unpack_17_asm` | Polynomial unpacking | Low |
| `mld_polyz_unpack_19_asm` | Polynomial unpacking | Low |
| `mld_polyvecl_pointwise_acc_montgomery_l4_asm` | Vector polynomial acc | Medium |
| `mld_polyvecl_pointwise_acc_montgomery_l5_asm` | Vector polynomial acc | Medium |
| `mld_polyvecl_pointwise_acc_montgomery_l7_asm` | Vector polynomial acc | Medium |

## Workflow

1. **Select Function**: Choose one function from candidate list
2. **Create Spec Section**: Add function section to `specs/ml-dsa-sve-implementations.md`
3. **Implement SVE**: Write SVE assembly in new `.S` file
4. **Build Integration**: Update CMakeLists.txt and meta.h (use clang + make)
5. **Test Correctness**: Run `python3.11 tests/test_kat.py` and `python3.11 tests/test_acvp_vectors_local.py` - MUST PASS
6. **Benchmark**: Measure performance vs NEON
7. **Review**: Document results in spec
8. **Repeat**: Move to next function

## Governance

- This constitution supersedes all other practices for ML-DSA SVE work
- Amendments require documentation and approval
- When in doubt: CORRECTNESS FIRST, performance second
- The constitution is enforced by test results - if tests fail, the implementation is wrong

## Development Environment

### Target Platform
- **OS**: Kylin V10 (Chinese Linux distribution)
- **Compiler**: clang (NOT gcc)
- **Build System**: CMake + make (NOT Ninja - build uses `make -j$(nproc)`)

### Python Environment
- **Python Version**: 3.11 (installed separately, NOT system Python)
- **Python Command**: `python3.11` (explicit version required)
- **Why**: System Python doesn't have required hash algorithms (sha512_224, sha512_256)

### Testing Status
- ✅ KAT tests pass: 3/3 variants (ML-DSA-44, ML-DSA-65, ML-DSA-87)
- ✅ ACVP tests pass: 9/9 test suites (615 test cases total)

### Optimized Testing Scripts
Two helper scripts are available for faster ACVP testing:

| Script | Purpose | Duration |
|--------|---------|----------|
| `tests/download_acvp_vectors.py` | Download and cache ACVP vectors | One-time setup |
| `tests/test_acvp_vectors_local.py` | Run ACVP tests from cached files | ~1s (vs ~10 min) |

### Build Commands
```bash
# Configure with clang
cmake -DCMAKE_C_COMPILER=clang -DOQS_ENABLE_SIG_ml_dsa=ON ..

# Build with make
make -j$(nproc)
```

### Test Commands
```bash
# KAT tests
python3.11 tests/test_kat.py

# ACVP tests (fast, using cached vectors)
python3.11 tests/test_acvp_vectors_local.py
```

**Version**: 1.1.0 | **Ratified**: 2025-02-27 | **Last Amended**: 2025-02-27
