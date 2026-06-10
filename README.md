# 🪐 Orbit Programming Language (v0.3-beta)

![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![Version](https://img.shields.io/badge/version-0.3--beta-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20ZorinOS%20%7C%20Ubuntu-orange)

Welcome to the official repository of the **Orbit Programming Language**. Orbit is a high-performance, statically typed, dual-language (Hindi/English) compiler built completely from scratch using C++. It is designed for low-level systems programming, hardware interfacing, and absolute execution speed.

---

## 📑 Table of Contents
1. [Core Features](#-core-features)
2. [System Architecture](#-system-architecture)
3. [Installation Guide](#-installation-guide)
4. [Syntax & Examples](#-syntax--examples)
5. [Hardware Interfacing (IoT)](#-hardware-interfacing-iot)
6. [Roadmap](#-roadmap)
7. [Contributing](#-contributing)

---

## 🚀 Core Features

* **Dual-Language Lexer:** Write logic in standard English or native Hindi syntax seamlessly.
* **Zero Dependencies:** The compiler is built from scratch in C++ without relying on heavy external tools like LLVM (for the core educational implementation).
* **Bare-Metal Performance:** Compiles down to highly optimized machine code, making it perfect for microcontrollers and IoT devices.
* **Memory Safety Controls:** Explicit memory management designed to prevent memory leaks while keeping the developer in full control.

> **Note:** Orbit is currently in active development. Features marked as `experimental` might change in future releases.

---

## 🏗️ System Architecture

Orbit operates on a multi-pass compilation model. The pipeline is strictly divided into the following phases:

| Phase | Component | Description | Output |
| :--- | :--- | :--- | :--- |
| **1. Lexical Analysis** | `lexer.cpp` | Tokenizes the raw Hindi/English source code. | Stream of Tokens |
| **2. Parsing** | `parser.cpp` | Generates the Abstract Syntax Tree (AST). | AST Structure |
| **3. Semantic Analysis** | `analyzer.cpp` | Checks for type safety and variable scoping. | Validated AST |
| **4. Code Generation** | `codegen.cpp` | Translates the AST into raw Assembly/Machine code. | Executable Binary |

---

## 💻 Installation Guide

Since Orbit is heavily optimized for Linux environments (especially Zorin OS and Ubuntu), the installation process utilizes native GNU tools.

### Prerequisites
Ensure you have the following installed on your Linux distribution:
* `g++` (Version 11 or higher)
* `make`
* `cmake`

### Build from Source

```bash
# Clone the repository
git clone [https://github.com/Sphare-Co/orbit-compiler.git](https://github.com/Sphare-Co/orbit-compiler.git)

# Navigate to the build directory
cd orbit-compiler/build

# Configure and compile the source code
cmake ..
make -j4

# Install globally
sudo make install

```

---

## ✍️ Syntax & Examples

Orbit supports a unique paradigm where you can write code in both English and Hindi. The AST evaluates them identically.

### Example 1: Hello World (English)

```orbit
func main() -> int {
    print("Hello, Sphare Ecosystem!");
    return 0;
}

```

### Example 2: Hello World (Hindi Syntax)

```orbit
karya mukhya() -> ank {
    likho("Namaste, Sphare Ecosystem!");
    wapas 0;
}

```

### Example 3: Hardware Interfacing (NodeMCU / Arduino)

Orbit provides native hooks for low-level pin manipulation, making it ideal for custom hardware modules.

```orbit
#include <hardware/gpio>

func setup() {
    // Set Pin 13 to OUTPUT for LED
    pinMode(13, OUTPUT);
}

func loop() {
    digitalWrite(13, HIGH);
    delay(1000);
    digitalWrite(13, LOW);
    delay(1000);
}

```

---

## 🛣️ Roadmap

* [x] Phase 1: Basic Tokenization and AST Generation.
* [x] Phase 2: Dual-Language Grammar Implementation.
* [ ] Phase 3: Advanced Memory Management and Pointers.
* [ ] Phase 4: Integration with Sphare-Sentinel for static code security analysis.
* [ ] Phase 5: Self-hosting compiler (Compiling Orbit using Orbit).

---

## 🤝 Contributing

We welcome contributions from the community! If you are interested in low-level systems programming, compiler design, or C++, feel free to fork this repository.

1. Fork the Project.
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the Branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

### License

Distributed under the MIT License. See `LICENSE` for more information.

---

*Developed with dedication by the Sphare Co. Systems Team.*
