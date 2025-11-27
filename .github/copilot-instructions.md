# pandaPIpgrRepairVerify - AI Coding Agent Instructions

## Project Overview
This C++14 codebase transforms HTN (Hierarchical Task Network) planning problems into specialized variants for:
- **Plan & Goal Recognition (PGR)** - identifying agent goals from observed actions (fully/partially observable)
- **Plan Repair** - finding new solutions when execution fails
- **Plan Verification** - validating action sequences as HTN solutions (transformation-based or CYK algorithm)

Core approach: Restricts HTN solution space to sequences starting with/containing a specific prefix by transforming the problem.

## Architecture & Components

### Three-Layer Structure
1. **HTN Model Layer** (`htnModel/`)
   - `Model.h/.cpp` - Parses grounded PANDA `.psas` files, stores HTN representation (tasks, methods, actions, state bits)
   - `ProgressionNetwork.h/.cpp` - Core data structures: `searchNode`, `planStep`, `solutionStep`
   - Handles both classical and hierarchical planning models

2. **Prefix Encoding Layer** (`prefEncoding/`)
   - `GroundPrefixEncoding.cpp` - Transforms HTN models by enforcing action prefixes
   - Reads solution files (e.g., `sas_plan`), maps action names to indices (handles case-insensitive matching)
   - Technical actions (prefix `__`) filtered unless `techVisible=true`
   - Performs state-based pruning for verification tasks

3. **Verification Layer** (`verifier/`)
   - `to_verifier/TOVerifier` - CYK-based algorithm for 2-normal form HTN verification
   - `util/` - Helper classes: `PlanExecution` (executability check), `InverseMapping`, `MethodGraph`
   - Does NOT use transformation; directly verifies plans against HTN structure

### Key Data Flow
```
HDDL files → pandaPIparser → pandaPIgrounder → .psas file
.psas + plan prefix → htnPrefixEncoding → transformed .pgr problem
.pgr → PANDA planner → solution (or verification result)
```

## Build System & Configuration

### Build Types
- **Release** (default): `-O2`, link-time optimization, static linking (Linux), NDEBUG defined
- **Debug**: `-Og -ggdb3`, dynamic linking, enables verbose output
- Always use Release for performance; Debug is 10-100x slower

```bash
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..  # Explicit release
make -j
```

### Executable Modes
The single binary `pandaPIpgrRepairVerify` has multiple modes:

```bash
# Transformation-based approaches
./pandaPIpgrRepairVerify pgrfo <grounded.psas> <plan> [stop_after]    # Fully observable PGR
./pandaPIpgrRepairVerify pgrpo <grounded.psas> <plan> [stop_after]    # Partially observable PGR
./pandaPIpgrRepairVerify verify <grounded.psas> <plan>                # Verification via transformation
./pandaPIpgrRepairVerify verify-all <grounded.psas> <plan>            # Include technical actions

# Direct CYK verification (faster, requires 2-normal form)
./pandaPIpgrRepairVerify cyk <grounded.psas> <plan>
```

## Critical Conventions

### File Format Expectations
- **Input**: PANDA `.psas` format (grounded, not HDDL)
- **Plan files**: One action per line in format `(action-name[params])` or `action-name[params]`, semicolon-separated
- **Action matching**: Case-insensitive fallback, hyphens/underscores normalized
- **Technical actions**: Prefixed with `__`, often filtered for readability

### Code Patterns
- **Namespace**: All core types in `namespace progression`
- **Memory management**: Manual `new`/`delete`, raw pointers (no smart pointers)
- **Error handling**: `exit(-1)` on fatal errors, `cout`/`cerr` for messages
- **Conditional compilation**: Heavy use of `#ifdef` for features (e.g., `MAINTAINREACHABILITY`, `TRACESOLUTION`)

### State Representation Variants
Multiple `STATEREP` modes (compile-time):
- `SRCOPY` - vector<bool>
- `SRLIST` - int array with size
Choose via CMake defines if extending (not currently exposed)

## Development Workflows

### Running PGR Benchmarks
Example workflow (see `example-pgr/pgr.sh`):
```bash
# 1. Parse HDDL to intermediate format
./pandaPIparser domain.hddl problem.hddl temp.parsed

# 2. Ground the problem
./pandaPIgrounder -q temp.parsed domain-problem.psas

# 3. Generate PGR problems (0 to N observations)
for i in $(seq 0 $steps); do
  ./htnPrefixEncoding pgrfo domain-problem.psas solution.txt $i
done

# 4. Solve with PANDA planner
./pplanner solution.txt-003.pgr

# 5. Extract human-readable results
./pandaPIparser -c planner.log human-readable.plan
# Look for lines like: "198 tlt -> m-tlt-clear-road-wreck 1916"
```

**Important**: PGR problems require modifying the initial task:
- Replace specific task (e.g., `(clear-road-wreck pittsford-plaza airport)`)
- With generic top-level task `(tlt)`
- See `benchmarks/readme.txt` for details

### Verification Workflow
Two approaches:

**Transformation-based** (works for any HTN):
```bash
./pandaPIpgrRepairVerify verify domain-problem.psas plan.txt
# Creates plan.txt.pgr, solve with PANDA planner
```

**Direct CYK** (faster, requires 2-normal form):
```bash
./pandaPIpgrRepairVerify cyk domain-problem.psas plan.txt
# Immediate yes/no answer
```

### Testing & Debugging
- No automated test suite; use benchmark problems in `benchmarks/`
- Example files in `example-verify/` and `example-pgr/`
- Debug mode adds verbose tracing (search for `#ifndef NDEBUG` blocks)
- Check `NDEBUG` warning at runtime if performance is poor

## External Dependencies

### Required PANDA Framework Components
Must be compiled separately from panda-planner-dev.github.io:
- `pandaPIparser` - HDDL to intermediate format
- `pandaPIgrounder` - Grounding engine
- `pplanner` (or other PANDA-compatible planner) - Solves transformed problems

**Setup Instructions**: See `SETUP_PANDA_TOOLS.md` for detailed build instructions.

**Recommended placement** (Option 2 from setup guide):
- Place executables in project root directory
- Scripts like `example-pgr/pgr.sh` expect tools in parent directory
- Alternatively, add tools to PATH for system-wide access

### Optional: Boost
If Boost headers found, `HAS_BOOST` defined (currently minimal usage).

## Common Pitfalls
1. **Forgot to ground**: Must run `pandaPIgrounder` before `htnPrefixEncoding`
2. **Wrong build type**: Debug builds are very slow, always use Release for benchmarks
3. **Plan format mismatch**: Ensure plan actions match task names exactly (ignoring case)
4. **2-normal form requirement**: CYK verifier exits with error if methods have >2 subtasks
5. **Missing PANDA tools**: Script will fail silently if `pandaPIparser`/`pandaPIgrounder` not in PATH

## Key Files to Reference
- `main.cpp` - Entry point, mode dispatch, usage examples
- `example-pgr/pgr.sh` - Complete PGR workflow template
- `benchmarks/readme.txt` - Benchmark-specific instructions (Kitchen/Monroe domains)
- `README.md` - Academic citations, high-level usage

## When Extending
- Add new encoding types to `enum encodingType` in `GroundPrefixEncoding.h`
- Implement transformation logic in `GroundPrefixEncoding::prefixEncoding()`
- Update `main.cpp` mode dispatch
- Follow manual memory management patterns (avoid RAII for consistency)
- Use `cout` for timing info: `[timeCreatingVerifyproblem=XYZ]` format
