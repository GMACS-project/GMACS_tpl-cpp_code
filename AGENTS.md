# Copilot instructions for GMACS

## Build, test, and lint

GMACS requires AD Model Builder (ADMB) and CMake 3.24 or newer. Set `ADMB_HOME` to the ADMB installation directory containing `bin`, `include`, and `lib`; the library `libadmb-contrib.a` must be available under `lib`.

From the repository root, configure and build:

```sh
cmake -S . -B _build -G "Unix Makefiles"
cmake --build _build
```

After changing a `.TPL`, C++ source, or header, rebuild with `cmake --build _build`. The executable is `_build/gmacs` (or `_build/gmacs.exe` on Windows). There is no configured CTest suite or lint target.

Model-level regression tests are in `testing/scripts/runTests1.r` and use the separate `GMACS_Models` repository, which supplies the model inputs and expected results. In an R session, from an existing, empty test-run directory, source the script and run one stock, adjusting the repository and executable paths:

```r
source("/path/to/GMACS_tpl-cpp_code/testing/scripts/runTests1.r")
runTests(
  repoDir = "/path/to/GMACS_Models",
  exeDir = "/path/to/GMACS_tpl-cpp_code/_build",
  stocks = "AIGKC_EAG",
  testDir = ".",
  scriptsDir = "/path/to/GMACS_tpl-cpp_code/testing/scripts",
  usePin = "par",
  compareWith = "par"
)
```

Set `stocks = NULL` to run every model listed in `models-for_testing.csv`. The test function changes to `testDir` and writes its run outputs there; keep runs in a separate working directory. See `README.md` and the script's examples for comparison and initialization options.

## Architecture

- The model definition is primarily ADMB TPL in `gmacsbase.TPL`; `personal.TPL` is appended to it as the user extension template. CMake concatenates these into `_build/gmacs.tpl`, then invokes ADMB's `tpl2cpp` to generate `_build/gmacs.cpp` and `_build/gmacs.htp`. Those generated files are build outputs, not the source of truth.
- `gmacsbase.TPL` defines the ADMB data and parameter sections, preliminary calculations, objective-function procedure, reporting, and model functions. At a high level, the procedure initializes and updates population numbers-at-size, predicts catches, indices and compositions, computes likelihoods and penalties, and supports projections and management reference points. `quarto/q04-Functions.qmd` and `quarto/q05-ObjectiveFunction.qmd` describe these parts.
- Supporting C++ declarations live in `include/` and implementations in `src/`; CMake explicitly lists the compiled source files. These helpers use ADMB types and are linked with the ADMB contrib library.
- `testing/scripts/` contains R-based model regression and result-comparison utilities. `quarto/` contains the source documentation rendered into `docs/`.

## C++ and TPL conventions

- Target C++17, as configured by `CMakeLists.txt`. Keep helper declarations in the matching `include/` header and implementations in `src/`, and add new implementation files to the CMake executable sources.
- TPL is ADMB input, not ordinary C++: preserve its section structure and generated-code context. ADMB arrays and vectors commonly use explicit, often 1-based bounds; retain the established bounds and ADMB container types when changing model calculations.
- Edit the `.TPL` inputs rather than generated files in `_build/`. Rebuild after TPL changes so generated C++ and the executable stay synchronized.
- Keep model and C++ source changes in the existing top-level, `src/`, `include/`, and `testing/` organization. The README asks contributors not to add parallel source-folder structures on `main`.
- Repository-specific task agents are available in `.github/agents/` for selected-block C++ formatting, TPL scope inventories, and TPL function-call tracing; follow their task-specific boundaries when invoking them.
