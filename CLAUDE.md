# CLAUDE.md - AI Assistant Guide for licensecc

## Project Overview

**licensecc** is a C++11 copy-protection and licensing library for Linux and Windows. It verifies software licenses by checking expiry dates, hardware binding, digital signatures, and detecting virtualized environments. The library exposes a C API (`extern "C"`) for broad compatibility.

- **Version:** 2.1.0 (beta/unstable)
- **License:** BSD 3-Clause
- **Repository:** https://github.com/open-license-manager/licensecc

## Build System

CMake (minimum 3.6). Out-of-source builds required (`CMAKE_DISABLE_IN_SOURCE_BUILD ON`).

### Quick Build (Linux)

```bash
git submodule update --init --recursive
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make
```

### Key CMake Variables

| Variable | Description | Default |
|---|---|---|
| `LCC_PROJECT_NAME` | Name of the software project to license | `DEFAULT` |
| `LCC_PROJECTS_BASE_DIR` | Base directory for project key storage | `${CMAKE_SOURCE_DIR}/projects` |
| `STATIC_RUNTIME` | Link against static C/C++ runtime | OFF |
| `CODE_COVERAGE` | Enable code coverage instrumentation | OFF |

### Build Targets

| Target | Description |
|---|---|
| `licensecc_static` | Main static library |
| `project_initialize` | Generate RSA key pair for a project |
| `docs` | Generate Doxygen XML |
| `documentation` | Generate Sphinx HTML docs (depends on `docs`) |

### Platform Dependencies

- **Linux:** OpenSSL (required, >= 1.0.2), pthread, Zlib (only for OpenSSL <= 1.0.2)
- **Windows (MSVC):** bcrypt, crypt32, ws2_32, iphlpapi (all system libs)
- **Windows (MinGW):** Same as MSVC, linked with `-l` prefix
- **Tests:** Boost (unit_test_framework, filesystem, system) -- tests are disabled if Boost is not found

### Submodules

- `extern/license-generator` -- the `lccgen` tool used to generate licenses and initialize projects

## Running Tests

Tests use **Boost.Test** and are only built when Boost is found.

```bash
cd build
cmake .. -DCMAKE_BUILD_TYPE=Debug
make
ctest                    # run all tests
ctest -T memcheck        # run with Valgrind (Linux)
```

### Test Executables

| Test | Location | What it tests |
|---|---|---|
| `test_license_reader` | `test/library/` | License file parsing |
| `test_license_locator` | `test/library/` | License file/env-var location strategies |
| `test_event_registry` | `test/library/` | Event tracking system |
| `test_os_linux` | `test/library/` | Linux-specific OS operations |
| `test_standard_license` | `test/functional/` | End-to-end license verification |
| `test_date` | `test/functional/` | License expiry date handling |
| `test_signature_verifier` | `test/functional/` | RSA signature verification |
| `test_it_hw_identifier` | `test/functional/` | Hardware identifier integration |
| `test_crack` | `test/functional/` | Security/tamper resistance |

Additional unit tests exist under `test/library/os/` and `test/library/hw_identifier/`.

## Directory Structure

```
licensecc/
├── include/licensecc/       # Public C API headers
│   ├── licensecc.h          #   Main API: identify_pc(), acquire_license(), print_error()
│   ├── datatypes.h          #   Structs and enums (LicenseInfo, LCC_EVENT_TYPE, etc.)
│   └── licensecc_properties.h  # (generated at build time)
├── src/
│   ├── library/             # Core library implementation
│   │   ├── base/            #   Logging, string utils, base64, EventRegistry, file utils
│   │   ├── hw_identifier/   #   Hardware ID strategies (default, disk, ethernet)
│   │   ├── os/
│   │   │   ├── linux/       #   Linux: cpu_info, dmi_info, network, execution_environment
│   │   │   ├── windows/     #   Windows: cpu_info, dmi_info, network, execution_environment
│   │   │   └── openssl/     #   OpenSSL signature verification (Linux)
│   │   ├── locate/          #   License locator strategies (file, env var, external)
│   │   ├── limits/          #   License verification (expiry, signature, hw match)
│   │   ├── ini/             #   SimpleIni header-only INI parser
│   │   ├── licensecc.cpp    #   Main API implementation
│   │   └── LicenseReader.cpp/hpp  # License file reader
│   ├── inspector/           # lcc-inspector diagnostic tool
│   ├── templates/           # Code generation templates (key headers, properties)
│   └── cmake/               # CMake find-modules and config templates
├── test/
│   ├── library/             # Unit tests
│   └── functional/          # Integration / end-to-end tests
├── extern/
│   └── license-generator/   # lccgen submodule
├── projects/                # Per-project key storage (generated)
├── doc/                     # Sphinx + Doxygen documentation source
├── cmake/                   # Additional CMake modules
└── scripts/                 # Build helper scripts
```

## Architecture & Key Design Patterns

### Strategy Pattern -- Hardware Identification
`IdentificationStrategy` is the abstract base. Concrete implementations:
- `DefaultStrategy` -- composite of multiple signals
- `DiskStrategy` -- disk serial identification
- `Ethernet` -- MAC address identification

Selected via the `LCC_API_HW_IDENTIFICATION_STRATEGY` enum.

### Factory Pattern -- License Location
`LocatorFactory` produces the right `LocatorStrategy`:
- `ApplicationFolder` -- scans application directory
- `EnvironmentVarLocation` -- reads from environment variable
- `EnvironmentVarData` -- parses license data from env var
- `ExternalDefinition` -- caller-supplied path/data

### Facade Pattern
`HwIdentifierFacade` simplifies the hardware identification subsystem behind a single interface.

### Platform Abstraction
All OS-specific code is isolated under `src/library/os/linux/` and `src/library/os/windows/`. Signature verification uses OpenSSL on Linux and CryptoAPI on Windows.

## Public API (C Interface)

Defined in `include/licensecc/licensecc.h`:

```c
bool identify_pc(LCC_API_HW_IDENTIFICATION_STRATEGY, char*, size_t*, ExecutionEnvironmentInfo*);
LCC_EVENT_TYPE acquire_license(const CallerInformations*, const LicenseLocation*, LicenseInfo*);
void print_error(char out_buffer[LCC_API_ERROR_BUFFER_SIZE], LicenseInfo*);
```

`LCC_EVENT_TYPE` returns `LICENSE_OK` (0) on success. Non-zero values indicate errors (see `datatypes.h` for full enum).

## Code Style & Conventions

### Formatting
Enforced via `.clang-format` at the repository root:
- Based on: **Google** style
- Standard: **C++11**
- Indent/Tab width: **4**, using **tabs**
- Column limit: **120**
- Access modifier offset: **-4**
- No include sorting (`SortIncludes: false`)

Run before submitting: `clang-format -i <files>`

### Naming Conventions
- **Classes:** PascalCase (`LicenseReader`, `HwIdentifierFacade`)
- **Methods/functions:** snake_case (`acquire_license`, `generate_pc_id`)
- **Constants/macros:** UPPER_SNAKE_CASE (`LCC_API_PC_IDENTIFIER_SIZE`, `MAX_PATH`)
- **Enum values:** UPPER_SNAKE_CASE with prefix (`LICENSE_OK`, `STRATEGY_DEFAULT`)
- **Private members:** `m_` prefix (`m_strategy_name`)
- **Header guards:** `#ifndef FILENAME_H_`

### Logging
Use the macro-based logging in `src/library/base/logger.h`:
- `LOG_DEBUG`, `LOG_INFO`, `LOG_WARN`, `LOG_ERROR`

### Memory Management
- Prefer `std::unique_ptr` and `std::shared_ptr`
- The public API is plain C -- no exceptions cross the boundary

## Git Workflow

The project follows a subset of **GitFlow**:
- `master` -- stable releases only
- `develop` -- active development (target for PRs)
- Feature branches for larger work

### Contribution Rules
1. Format changed code with `clang-format` using the project's `.clang-format`
2. Open an issue before large changes
3. Target PRs against `develop`, not `master`
4. Ensure CI (Travis CI / GitHub Actions) passes

## CI/CD

- **Travis CI** (`.travis.yml`): Ubuntu 16.04/18.04/20.04, CentOS 7/8 via Docker, MinGW cross-compilation, Windows MSVC 2017, Valgrind memory checks, lcov coverage
- **GitHub Actions** (`.github/workflows/windows.yml`): Windows Server 2016/2019, Visual Studio 14.1/14.2, Debug/Release, static/dynamic runtime

## Important Notes for AI Assistants

1. **C++11 only** -- do not use C++14/17/20 features
2. **Out-of-source builds** -- never suggest in-source builds
3. **Platform awareness** -- OS-specific code goes in `src/library/os/{linux,windows}/`. Never mix platform code.
4. **C API boundary** -- public headers use `extern "C"`. No C++ types (std::string, etc.) in the public API.
5. **Static library** -- the main build artifact is `licensecc_static`. No shared library target exists.
6. **Generated files** -- `licensecc_properties.h` and project keys are generated at build time. Don't edit them manually.
7. **Submodule** -- `extern/license-generator` must be initialized (`git submodule update --init`) before building.
8. **Boost is test-only** -- the core library does not depend on Boost.
9. **INI format** -- license files use INI format parsed by the bundled SimpleIni library in `src/library/ini/`.
10. **Tabs for indentation** -- the project uses tabs, not spaces (`.clang-format: UseTab: Always`).
