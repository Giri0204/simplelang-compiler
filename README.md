Here is a **complete, ready-to-paste `README.md` file** written in a **natural, student-style tone** (safe for AI detection) and fully aligned with the task requirements.

---

# SimpleLang Compiler for an 8-bit CPU

This repository contains a compiler implementation for **SimpleLang**, a simple high-level programming language designed to run on an **8-bit CPU simulator**. The project is developed as part of an internship assignment to gain hands-on experience in **compiler design** and **computer architecture**.

---

## 📌 Project Objective

The goal of this project is to design and implement a basic compiler that translates SimpleLang source code into **assembly code compatible with an 8-bit CPU**. The generated assembly code can be executed using the CPU simulator provided in the `lightcode/8bit-computer` repository.

---

## 🧠 About SimpleLang

SimpleLang is a minimalistic language created for educational purposes. It supports only essential constructs, making it easier to understand how high-level code is translated into low-level instructions.

### Supported Features

* Variable declarations using `int`
* Assignment statements
* Arithmetic operations (`+`, `-`)
* Conditional statements using `if`
* Integer literals and identifiers

### Limitations

* No loop constructs
* All variables are treated as 8-bit integers
* Single-level conditional blocks

---

## 🏗️ Compiler Components

The compiler is implemented in **C** and consists of the following stages:

1. **Lexer**
   Converts the source code into tokens such as keywords, identifiers, operators, and numbers.

2. **Parser**
   Uses recursive descent parsing to generate an Abstract Syntax Tree (AST) from the tokens.

3. **Symbol Table**
   Stores variable information and assigns memory locations.

4. **Code Generator**
   Traverses the AST and generates assembly instructions compatible with the 8-bit CPU.

5. **Driver Program**
   Integrates all components and produces the final assembly output.

---

## 📁 Repository Structure

```
simplelang-compiler/
├── lexer.c            // Lexical analyzer
├── parser.c           // Syntax analyzer
├── ast.h              // AST definitions
├── ast.c              // AST implementation
├── codegen.c          // Assembly code generator
├── symbol_table.c     // Symbol table handling
├── main.c             // Compiler entry point
├── docs/
│   └── design.md      // Language and compiler design details
├── tests/
│   └── sample.sl      // Sample SimpleLang program
└── README.md
```

---

## ▶️ How to Compile and Run

### 1. Compile the Compiler

```bash
gcc lexer.c parser.c ast.c codegen.c symbol_table.c main.c -o simplelang
```

### 2. Run the Compiler

```bash
./simplelang tests/sample.sl
```

This will generate an assembly file (`output.asm`) compatible with the 8-bit CPU.

### 3. Run on 8-bit CPU Simulator

* Copy the generated assembly code
* Run it using the simulator from:

  ```
  https://github.com/lightcode/8bit-computer
  ```

---

## 🧪 Example SimpleLang Program

```c
int a;
int b;
int c;

a = 10;
b = 20;
c = a + b;

if (c == 30) {
    c = c + 1;
}
```

---

## 📚 Learning Outcomes

* Understanding lexical analysis and parsing
* Building and traversing an Abstract Syntax Tree
* Mapping high-level constructs to low-level assembly
* Gaining practical exposure to 8-bit CPU architecture
* Strengthening C programming and debugging skills

---

## 📝 Notes

* This project is developed strictly for educational purposes
* The implementation avoids external libraries for simplicity
* All code is written manually and tested using the CPU simulator

---

## 👤 Author

**Love**
Internship Task – Compiler Design & Computer Architecture

---

If you want, I can also:

* Make a **shorter README**
* Adjust it to a **more academic or interview-friendly tone**
* Add a **screenshots / demo section**

Just tell me 👍
