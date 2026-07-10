# ⚙️ gc: A C++17 to WebAssembly Compiler

![C++](https://img.shields.io/badge/C++-17-blue.svg?style=for-the-badge&logo=c%2B%2B)
![WebAssembly](https://img.shields.io/badge/WebAssembly-Target-654FF0.svg?style=for-the-badge&logo=webassembly)
![Docker](https://img.shields.io/badge/Docker-Build-2496ED.svg?style=for-the-badge&logo=docker)

A single-threaded, highly modular compiler built from scratch in **C++17**. This project translates high-level source code into **WebAssembly Text Format (`.wat`)** and automatically assembles it into an executable binary (`.wasm`) if the appropriate toolchain is present.

![Compiler Demo](docs/demo.gif)

---

## 🏗️ Compiler Architecture

The project implements a full compilation pipeline, strictly separating concerns across different modules:

* **Lexical Analyzer (`src/lexical-analyzer`):** Custom state-machine implementation for tokenizing raw source code, handling string literals, numeric constants, and reserved words.
* **Syntax Analyzer (`src/syntax-analyzer`):** Integrates standard parser generation (`yacc.y`) to validate grammar and build the syntactic structure.
* **Semantic Analyzer (`src/semantic-analyzer`):** Extensive validation layer featuring specific checkers for Types, Variables, Functions, Return statements, and Lambdas.
* **Code Generator (`src/code-generator`):** Transforms the validated AST into an Intermediate Representation (Triples) before mapping it down to WebAssembly (WAT) segments, globals, and instruction blocks.
* **Test Suite (`tests/`):** Robust test coverage including unit tests, integration tests for each compilation phase, and a runtime environment tester.

---

## ✨ Key Features

* **Modern C++ Design:** Leverages C++17 features, including `<filesystem>` for cross-platform path management and smart pointers for memory safety.
* **WebAssembly Target:** Compiles directly to intermediate `.wat` code, maintaining human-readability for debugging.
* **Automatic Assembly:** Detects the presence of `wat2wasm` (from the WABT toolkit) in the host environment to seamlessly generate the final `.wasm` binary.
* **Flexible CLI:** Robust command-line interface supporting custom input/output routing, verbose logging, and state reporting.
* **Web Runtime:** Includes a lightweight HTML/JS host environment to execute and visualize the compiled WebAssembly output directly in a browser.

---

## 🚀 Build Instructions (Docker)

To ensure a consistent build environment and avoid dependency conflicts, this project is built using **Docker** and **CMake**.

### 1. Build the Docker Image
From the root of the repository (where the `Dockerfile` is located), run:
```bash
docker build -t gc-build-env .
```

### 2. Compile the Project
Run the appropriate command for your OS to mount the local directory and compile the binaries (`gc` and `gc_tests`) into a new `./bin` folder.

**Linux / macOS:**
```bash
docker run --rm \
  -v "$(pwd)":/generic_compiler \
  -w /generic_compiler gc-build-env \
  bash -c "set -e && mkdir -p /tmp/build && cd /tmp/build && cmake /generic_compiler && make && mkdir -p /generic_compiler/bin && cp gc /generic_compiler/bin/ && cp gc_tests /generic_compiler/bin/"
```

**Windows (PowerShell):**
```powershell
docker run --rm -v "${PWD}:/generic_compiler" gc-build-env bash -c "set -e && mkdir -p /tmp/build && cd /tmp/build && cmake -DCMAKE_TOOLCHAIN_FILE=/generic_compiler/windows-toolchain.cmake /generic_compiler && make && mkdir -p /generic_compiler/bin && cp gc.exe /generic_compiler/bin/ && cp gc_tests.exe /generic_compiler/bin/"
```

---

## 💻 Usage

Once compiled, the executable binaries will be available in the `./bin` directory.

### Running the Compiler (`gc`)

**Syntax:**
```bash
./bin/gc -i <input_file> [options]
```

**CLI Options:**
| Flag | Full Name | Description |
| :--- | :--- | :--- |
| `-i` | `--input` | **(Optional)** Path to the source code file. |
| `-o` | `--output` | Base output path. Defaults to the input filename with a `.wat` extension. |
| `-r` | `--report` | Path to save the compilation log (Tokens, AST, Symbol Table). |
| `-v` | `--verbose` | Enables detailed console output and triggers the compilation report. |
| `-h` | `--help` | Displays help information. |

**Examples:**
```bash
# Basic compilation (Generates .wat and .wasm in the examples/ folder)
./bin/gc examples/program002.txt

# Specify output location and generate a detailed compilation report
./bin/gc -i examples/program002.txt -o outputs/my_program.wat -r outputs/debug.log -v
```
> **Note:** If you see the warning `[Warning] Local 'wat2wasm' not found`, it means the `.wat` file was successfully generated, but the system lacks the tool to assemble it. Install **WABT** (WebAssembly Binary Toolkit) locally to resolve this.

### Running the Test Suite (`gc_tests`)

To verify the integrity of the compiler components:
```bash
./bin/gc_tests --input=. --verbose=outputs
```

---

## 🌐 Browser Runtime

The repository includes a web environment to execute your compiled `.wasm` files.

1. **Start a local web server** from the project root:
   ```bash
   python3 -m http.server
   ```
2. **Open your browser** and navigate to the runtime URL, passing your compiled file as a parameter:
   `http://localhost:8000/runtime/index.html?file=../outputs/program001.wasm`
   *(Ensure the relative path in `file=` points to your generated `.wasm` location).*
