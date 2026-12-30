# keelcpp

**keelcpp** is a modular ecosystem of zero-dependency modern C++20 libraries released under the permissive **`0BSD`** license.

It is designed as a fast, predictable, and tightly controlled foundation for systems software, scientific computing, multimedia, and graphical applications — addressing areas where the C++ standard library (`std`) incurs heavy compile times, high `Debug` runtime overhead, or hidden heap allocations, while transparently accepting `std` types at API boundaries through non-owning `Ref` views.

The exact same **keelcpp** codebase runs across **Windows, Linux, macOS, mobile and embedded targets, WebAssembly (Emscripten / WASI)**, and directly **on bare metal (`-ffreestanding`)** without a traditional operating system (`x86_64`, `aarch64`, `riscv64`, `loongarch64`) — including inside our bare-metal operating system **[`cmdeck`](https://github.com/cmdeck)**.

Projects built on **keelcpp**:

- **[`guikit`](https://github.com/guikit)** — autonomous cross-platform immediate-mode vector GUI and 2D visualization framework with native rendering backends (Desktop, Mobile, WebAssembly, and Bare-Metal);
- **[`stemcpp`](https://github.com/stemcpp)** — zero-STL applied mathematics and scientific/engineering libraries (signal processing, control systems, optimization, ODEs, statistics, wavelets, digital communications, computational geometry, and computer algebra CAS);
- **[`numkit`](https://github.com/numkit)** — open-source scientific and engineering computing environment for `.m` scripts featuring a bytecode runtime, a native GPU-accelerated IDE with interactive 2D/3D plotting, and an ahead-of-time C++20 transpiler;
- **[`cmdeck`](https://github.com/cmdeck)** — modular bare-metal operating system written in freestanding C++20, running full-featured desktop and computing software directly atop hardware.

---

## Architectural Principles

- **Zero-STL Public Headers & Instant Builds** — core `keel` headers stay around ~100–250 lines and transitively `#include` **only** `<cstddef>`, `<cstdint>`, and `<new>` (strictly enforced in CI), relying on compiler builtins instead of heavy `<type_traits>` instantiations.
- **Exception & RTTI Neutral** — the entire stack compiles cleanly under `-fno-exceptions -fno-rtti` (`/EHs-c- /GR-`), using value-type `Result<T, E>` and `Optional<T>` error handling while remaining fully RAII-safe.
- **Explicit Ownership & Memory Hierarchy** — move-only containers with explicit `.clone()` and a runtime `Allocator*` pointer (zero template bloat), virtual-memory `Arena`s and thread-local ping-pong scratch arenas (`get_scratch()`), alongside a tailored hierarchy of string types (`StringRef`, `FixedString<N>`, `SmallString<N>`, `String`) and smart pointers:
  - `FixedPtr<T, N>` and `SmallPtr<T, N>` — inline polymorphic ownership and zero-heap Fast Pimpl;
  - `UniquePtr<T>`, thread-safe `Arc<T>`, and single-threaded `Rc<T>` / `TraceableRc` with deterministic Bacon–Rajan cycle collection.
- **Built-In Memory Sanitizer & Real-Time Guarantees (`KEEL_MEM_DIAG`)** — zero raw `new`/`delete` or `malloc`/`free` across the entire ecosystem. Any binary switches memory diagnostics modes **at startup without recompilation**: from zero-overhead (`off`, `telemetry`) and probabilistic GWP-ASan (`sampled`) to 100% deterministic canary, UAF / Use-After-Rewind quarantine, and leak verification (`full`) or per-allocation OS hardware guard pages (`guard`), paired with `NoAllocScope` to enforce zero allocations in real-time functions and `MemoryTagScope` for subsystem memory budgets.
- **UTF-8 Everywhere Without `std` Fragmentation** — instead of the standard library's split across `std::string`, `std::wstring`, and `char*`-incompatible `std::u8string` (`char8_t`), platform-divergent `std::filesystem::path` (where `.string()` breaks on non-ASCII Windows paths under narrow ANSI codepages), `/` vs `\` separator mismatches, and legacy Win32 `MAX_PATH` limits, the entire ecosystem uses uniform `char`-based UTF-8 strings and canonical `/`-separated paths. UTF-16 marshaling and `\\?\` long-path prefixes are completely encapsulated inside the Windows platform layer.
- **Automated CMake Guidelines Enforcement (`keel_enforce_guidelines`)** — a built-in incremental linter blocks STL and OS-macro leaks into headers, raw heap allocations, and implicit C casts, while verifying standalone compilation of every public header.

---

## Ecosystem Repositories

### Foundation

| Repository | Purpose |
| :--- | :--- |
| [`keelcpp/keel`](https://github.com/keelcpp/keel) | Core foundation: fixed-width types & bit ops, allocators (`Arena`, `CachingAllocator`, `QuotaAllocator`) & `memory_diag` sanitizer, UTF-8 strings, flat `HashMap`/`HashSet`, `Array`/`SmallArray`, `Ring`/`SpscRing`/`MpmcRing`, `LruCache`, spatial `RTree`, smart pointers (`FixedPtr`, `SmallPtr`, `UniquePtr`, `Arc`, `Rc`), number/calendar parsing & formatting, filesystem & `FileWatcher`, subprocesses, `DynLib`, sync primitives, `ThreadPool`, per-ISA `CpuFeatures`, and system telemetry |

### Mathematics, SIMD & Scientific Computing

| Repository | Purpose |
| :--- | :--- |
| [`keelcpp/vmath`](https://github.com/keelcpp/vmath) | Vectorized (Google Highway SIMD: AVX2, AVX-512, NEON, SVE, WASM SIMD128) and multi-threaded vector math, reductions, and elementwise kernels |
| [`keelcpp/linalg`](https://github.com/keelcpp/linalg) | Dense linear algebra (`f32`, `f64`, `c32`, `c64`): BLAS Level 1/2/3, linear solvers, orthogonal & spectral decompositions, Schur/QZ, and matrix functions with SIMD and physical-core multi-threading |
| [`keelcpp/sparse`](https://github.com/keelcpp/sparse) | Compressed Sparse Column (CSC) matrices, quotient-graph AMD ordering, and direct solvers (supernodal BLAS-3 Cholesky, LU, QR) |
| [`keelcpp/fft`](https://github.com/keelcpp/fft) | High-performance arbitrary-length FFT (`N >= 1`, `f32`/`f64`/`c32`/`c64`): SIMD Stockham mixed-radix `{2,3,4,5,7,8}`, cache-blocked Six-Step, Bluestein, 1D/2D/N-D strided batches, universal RFFT/IRFFT, and deterministic zero-allocation `Arena&` execution |
| [`keelcpp/bignum`](https://github.com/keelcpp/bignum) | Arbitrary-precision signed integers (`BigInt`) and canonical exact rational arithmetic (`Rational`) |
| [`keelcpp/random`](https://github.com/keelcpp/random) | Deterministic cross-platform PRNGs (bit-identical across MSVC, GCC, and Clang), probability distributions, and OS cryptographic entropy |

### Compression, Cryptography & Security

| Repository | Purpose |
| :--- | :--- |
| [`keelcpp/compress`](https://github.com/keelcpp/compress) | Checksums (`CRC-32`, `CRC-32C`, `Adler-32`, `xxHash32/64`), streaming and one-shot `Deflate`/`Inflate`, `ZLIB`, `GZIP`, `LZ4` (Raw & Frame v1.6.4), and `ZIP` / `ZIP64` archives |
| [`keelcpp/crypto`](https://github.com/keelcpp/crypto) | Constant-time cryptographic primitives: `SHA-2`, `SHA-3`/SHAKE, `BLAKE2b/s`, `BLAKE3`, `HMAC`, `HKDF`, `PBKDF2`, `Argon2id/i/d`, hardware-accelerated `AES-GCM`/CBC/CTR (AES-NI/PCLMUL, ARMv8 Crypto), `ChaCha20-Poly1305` / `XChaCha20`, `X25519`, `Ed25519`, `NIST P-256`, and misuse-resistant `secret_box` / `sealed_box` |

### Text, Tabular & Scientific Data Formats

| Repository | Purpose |
| :--- | :--- |
| [`keelcpp/json`](https://github.com/keelcpp/json) | Fast, strict RFC 8259 JSON + JSONC parser, immutable arena-backed DOM (`ValueView`), mutable DOM (`Value`), RFC 6901 JSON Pointer, and streaming `Writer` |
| [`keelcpp/xml`](https://github.com/keelcpp/xml) | Strict W3C XML 1.0 (5th Ed.) + Namespaces streaming pull parser (`XmlReader`), immutable arena DOM, mutable DOM, and streaming `XmlWriter` |
| [`keelcpp/regex`](https://github.com/keelcpp/regex) | ECMAScript-compatible regular expression engine hardened against catastrophic backtracking (ReDoS) |
| [`keelcpp/csv`](https://github.com/keelcpp/csv) | RFC 4180 CSV, TSV, and ASCII-delimited tabular grid and dense numeric matrix parser and writer |
| [`keelcpp/xls`](https://github.com/keelcpp/xls) | Reader and writer for binary OLE2/CFBF BIFF8 (`.xls`) and OpenXML (`.xlsx`) Excel workbooks |
| [`keelcpp/hdf5`](https://github.com/keelcpp/hdf5) | General-purpose HDF5 engine (Superblock v0–v3, B-Tree v1/v2, Fixed/Extensible Array, Virtual Datasets, SIMD `Shuffle`/`Deflate`/`LZ4`/`Fletcher32`/`NBit`/`ScaleOffset` filter pipeline, hyperslabs, and `O(1)` streaming writes) |
| [`keelcpp/matfile`](https://github.com/keelcpp/matfile) | Reader, streaming table-of-contents (`read_toc`), selective variable loader, and writer for MATLAB `.mat` files (Level 4, Level 5 `-v6` / `-v7`, and HDF5 `-v7.3`) |

### Multimedia, Typography & Medical Imaging

| Repository | Purpose |
| :--- | :--- |
| [`keelcpp/imagefile`](https://github.com/keelcpp/imagefile) | Image decoding, encoding, and header inspection: `PNG`, `JPEG` (Baseline & Progressive), `TIFF` / `BigTIFF`, `BMP`, `TGA`, `PNM` (`PBM`/`PGM`/`PPM`), and multi-frame `GIF` |
| [`keelcpp/dicom`](https://github.com/keelcpp/dicom) | Medical and industrial DICOM / DICONDE (ISO 12052 / NEMA PS3.5 & PS3.10) container parser, pixel decoder, encoder, tag dictionary, and UID generator |
| [`keelcpp/audiofile`](https://github.com/keelcpp/audiofile) | Audio and MIDI codecs: `WAV` (PCM, IEEE float, μ-law/A-law, Extensible), `FLAC` (RFC 9639), `MP1`/`MP2`/`MP3` (full ISO decoder with gapless trimming), `AIFF`/`AIFF-C`, `AU`/`SND`, and Standard MIDI (`SMF` 0 & 1) |
| [`keelcpp/audiodevice`](https://github.com/keelcpp/audiodevice) | Low-latency multichannel real-time audio I/O: `WASAPI` (Shared/Exclusive/Loopback) and `ASIO` on Windows, runtime-loaded `ALSA` and `JACK`/PipeWire on Linux, `AudioWorklet` on WebAssembly, and deterministic `Dummy` backend |
| [`keelcpp/font`](https://github.com/keelcpp/font) | TrueType / OpenType font parser, variable font engine, vector outline extractor, and analytical glyph rasterizer with stem hinting |

### Networking, Protocols & IPC

| Repository | Purpose |
| :--- | :--- |
| [`keelcpp/net`](https://github.com/keelcpp/net) | Cross-platform TCP/UDP sockets, DNS, RFC 3986 URI, readiness polling, and client/server **TLS 1.2 / 1.3** (including a zero-OS-dependency Native TLS 1.3 + X.509v3 engine alongside OS TLS integration) |
| [`keelcpp/http`](https://github.com/keelcpp/http) | HTTP/HTTPS and WebSocket client (native OS backends + pure `keel::net` engine) and embeddable `HttpServer`: RFC 9110 redirects, jittered retry/backoff, thread-safe `CookieJar`, `MultipartFormData`, and streaming downloads |
| [`keelcpp/ftp`](https://github.com/keelcpp/ftp) | Cross-platform FTP & FTPS client and embeddable VFS-backed server |
| [`keelcpp/webdav`](https://github.com/keelcpp/webdav) | RFC 4918 WebDAV Class 1 & Class 2 client and embeddable server (locking, `PROPFIND`/`PROPPATCH`, collections) |
| [`keelcpp/ipc`](https://github.com/keelcpp/ipc) | Binary framing, zero-JSON wire serialization (`WireReader`/`WireWriter`), full-duplex channels (Win32 Overlapped Pipes, UNIX Domain Sockets, Web Worker `postMessage` / `SharedArrayBuffer`), and named shared memory (`ShmRegion`) |

### Hardware Diagnostics & Mobile HAL

| Repository | Purpose |
| :--- | :--- |
| [`keelcpp/hwinfo`](https://github.com/keelcpp/hwinfo) | Cross-platform hardware bus (`PCI`, `USB`), `GPU`, kernel module/log inspection, and local network diagnostics |
| [`keelcpp/mobile`](https://github.com/keelcpp/mobile) | Cross-platform hardware abstraction layer (HAL) for mobile, embedded targets, and desktop simulation |

---

## Code Quality & Verification

[![PVS-Studio](https://img.shields.io/badge/PVS--Studio-SAST%20Verified-01a8e5?style=for-the-badge)](https://pvs-studio.com/pvs-studio/?utm_source=website&utm_medium=github&utm_campaign=open_source)

Reliability across the ecosystem is maintained through a multi-layered verification pipeline:

- **Static Application Security Testing (SAST)** — continuous analysis with **[PVS-Studio](https://pvs-studio.com/pvs-studio/?utm_source=website&utm_medium=github&utm_campaign=open_source)** and **GitHub CodeQL**.
- **Memory Sanitizers** — test suites verified under `KEEL_MEM_DIAG=full` and `KEEL_MEM_DIAG=guard`, alongside MSVC/Clang **AddressSanitizer (ASan)** and UBSan.
- **Differential Reference Verification** — binary codecs and numerical solvers are bidirectionally cross-checked against established reference implementations: OpenSSL & PyCryptodome (`crypto`), `zlib` & `liblz4` (`compress`), W3C XML Conformance Suite & Expat (`xml`), Pillow / `libpng` / `libjpeg-turbo` / `libtiff` / FFmpeg (`imagefile`), and `h5py` / MATLAB / SciPy (`hdf5`, `matfile`, `linalg`, `sparse`, `fft`).

---

## Quickstart (CMake)

Every library integrates cleanly via `add_subdirectory`, `FetchContent`, or `find_package`:

```cmake
find_package(keel REQUIRED)
target_link_libraries(my_app PRIVATE keel::keel)

# Optional: enforce keel architectural & header guidelines on your target
keel_enforce_guidelines(my_app
    SCOPE ALL
    HEADERS_DIR "${CMAKE_CURRENT_SOURCE_DIR}/include"
    STANDALONE_HEADERS ON
)
```

Build and run tests with full deterministic memory verification:

```bash
cmake -B build
cmake --build build
KEEL_MEM_DIAG=full ctest --test-dir build --output-on-failure
```

---

## License

All projects in the **keelcpp** organization are released under the **BSD Zero Clause License (`0BSD`)** — free for any open-source or proprietary use without binary attribution requirements.
