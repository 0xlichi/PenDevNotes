---
title: "Golang programming notes"
description: "Comprehensive Go programming notes inspired by some of the best Go books."
category: "Programming"
tags: ['programming', 'golang']
date: "24-12-2026"
---

# The Ultimate Go Programming Book

**From first program to production concurrency, networking, and performance**

A single-file study book that merges the ideas of six Go books into one learning path, then adds what changed in Go after those books were written.

---

# Credits

1. **Effective Concurrency in Go** — Burak Serdar
2. **Go Cookbook: Expert Solutions for Commonly Needed Go Tasks** — Aaron Torres
3. **Go Standard Library Cookbook** — Radomir Sohlich
4. **Learn Concurrent Programming with Go** — James Cutajar
5. **Learning Go: An Idiomatic Approach to Real-World Go Programming** — Jon Bodner
6. **Network Programming with Go: Essential Skills for Using and Securing Networks** — Jan Newmarch

---

## Table of Contents

**[Part I: The Language](#part-i-the-language)**
- [Chapter 0: How to Use This Book](#chapter-0-how-to-use-this-book)
- [Chapter 1: Setting Up and the Go Toolchain](#chapter-1-setting-up-and-the-go-toolchain)
- [Chapter 2: Types, Variables, and Constants](#chapter-2-types-variables-and-constants)
- [Chapter 3: Composite Types: Arrays, Slices, Strings, Maps, Structs](#chapter-3-composite-types-arrays-slices-strings-maps-structs)
- [Chapter 4: Control Flow, Blocks, and Shadowing](#chapter-4-control-flow-blocks-and-shadowing)
- [Chapter 5: Functions, Closures, and defer](#chapter-5-functions-closures-and-defer)
- [Chapter 6: Pointers, Memory, and the Garbage Collector](#chapter-6-pointers-memory-and-the-garbage-collector)
- [Chapter 7: Methods, Interfaces, and Embedding](#chapter-7-methods-interfaces-and-embedding)
- [Chapter 8: Generics](#chapter-8-generics)
- [Chapter 9: Errors, Panic, and Recover](#chapter-9-errors-panic-and-recover)
- [Chapter 10: Modules, Packages, and Project Layout](#chapter-10-modules-packages-and-project-layout)
- [Chapter 11: Go Tooling](#chapter-11-go-tooling)

**[Part II: The Standard Library in Practice](#part-ii-the-standard-library-in-practice)**
- [Chapter 12: Strings, Numbers, Regular Expressions, and Time](#chapter-12-strings-numbers-regular-expressions-and-time)
- [Chapter 13: I/O, Files, and Data Formats](#chapter-13-io-files-and-data-formats)
- [Chapter 14: Programs and Their Environment](#chapter-14-programs-and-their-environment)
- [Chapter 15: Logging](#chapter-15-logging)
- [Chapter 16: Data Structures and Sorting](#chapter-16-data-structures-and-sorting)
- [Chapter 17: Reflection, unsafe, and cgo](#chapter-17-reflection-unsafe-and-cgo)

**[Part III: Concurrency](#part-iii-concurrency)**
- [Chapter 18: Concurrency Foundations](#chapter-18-concurrency-foundations)
- [Chapter 19: The Memory Model and Data Races](#chapter-19-the-memory-model-and-data-races)
- [Chapter 20: Shared Memory: Mutexes, Cond, Semaphores, WaitGroups, Once](#chapter-20-shared-memory-mutexes-cond-semaphores-waitgroups-once)
- [Chapter 21: Channels and select](#chapter-21-channels-and-select)
- [Chapter 22: Concurrency Patterns](#chapter-22-concurrency-patterns)
- [Chapter 23: The Context Package](#chapter-23-the-context-package)
- [Chapter 24: Errors, Timers, and Tickers in Concurrent Code](#chapter-24-errors-timers-and-tickers-in-concurrent-code)
- [Chapter 25: Handling Requests Concurrently](#chapter-25-handling-requests-concurrently)
- [Chapter 26: Atomics and Low-Level Synchronization](#chapter-26-atomics-and-low-level-synchronization)
- [Chapter 27: Deadlocks and Troubleshooting](#chapter-27-deadlocks-and-troubleshooting)

**[Part IV: Networking and the Web](#part-iv-networking-and-the-web)**
- [Chapter 28: Network Fundamentals and Sockets](#chapter-28-network-fundamentals-and-sockets)
- [Chapter 29: Data Serialization and Text Encodings](#chapter-29-data-serialization-and-text-encodings)
- [Chapter 30: Security and TLS](#chapter-30-security-and-tls)
- [Chapter 31: HTTP Clients and Servers](#chapter-31-http-clients-and-servers)
- [Chapter 32: RPC, REST, and WebSockets](#chapter-32-rpc-rest-and-websockets)
- [Chapter 33: Databases](#chapter-33-databases)

**[Part V: Quality and Performance](#part-v-quality-and-performance)**
- [Chapter 34: Testing](#chapter-34-testing)
- [Chapter 35: Benchmarking, Profiling, and Performance](#chapter-35-benchmarking-profiling-and-performance)
- [Chapter 36: Idiomatic Go and Design](#chapter-36-idiomatic-go-and-design)

**[Part VI: Modern Go and the Ecosystem](#part-vi-modern-go-and-the-ecosystem)**
- [Chapter 37: Modern Go: Versions 1.21 to 1.27](#chapter-37-modern-go-versions-121-to-127)
- [Chapter 38: Building Command-Line Tools with Cobra and Viper](#chapter-38-building-command-line-tools-with-cobra-and-viper)
- [Chapter 39: Terminal UIs with the Charm Stack](#chapter-39-terminal-uis-with-the-charm-stack)
- [Chapter 40: Forms, Markdown, and Logs in the Terminal: Huh, Glamour, and Charm Log](#chapter-40-forms-markdown-and-logs-in-the-terminal-huh-glamour-and-charm-log)
- [Chapter 41: Web and API Libraries](#chapter-41-web-and-api-libraries)
- [Chapter 42: Data Libraries](#chapter-42-data-libraries)
- [Chapter 43: Testing, Logging, and Utility Libraries](#chapter-43-testing-logging-and-utility-libraries)
- [Chapter 44: Security and Network Tooling Libraries](#chapter-44-security-and-network-tooling-libraries)

**[Part VII: Capstone Projects and Study Plans](#part-vii-capstone-projects-and-study-plans)**
- [Chapter 45: Capstone Projects](#chapter-45-capstone-projects)
- [Chapter 46: Study Plans](#chapter-46-study-plans)

**Appendices**
- [Appendix A: Cheat Sheets](#appendix-a-cheat-sheets)
- [Appendix B: Exam Questions](#appendix-b-exam-questions)
- [Appendix C: Hints and Answer Sketches](#appendix-c-hints-and-answer-sketches)
- [Appendix D: Glossary](#appendix-d-glossary)
- [Appendix E: Source Map and Credits](#appendix-e-source-map-and-credits)

***

# Part I: The Language

## Chapter 0: How to Use This Book

[Back to the table of contents](#table-of-contents)

### Who this book is for

You may be a beginner who wants a clear path, or an experienced developer who wants to turn "I can write Go" into "I understand Go". Both groups can use this book. Read the chapters in order the first time. After that, use it as a reference.

### Start here: computing from zero

If you have never programmed before, read this section slowly. Everything later in the book builds on it. If you already program in another language, skim it and move on.

#### What is a program?

A **program** is a list of instructions that a computer follows, one after another, exactly as written. A computer is very fast and very obedient, but it has no common sense. It will never guess what you meant. If you give a wrong instruction, it carries out the wrong instruction perfectly.

A cooking recipe is a good comparison. "Boil water. Add rice. Wait 12 minutes. Drain." Each line is an instruction, the order matters, and the result is a meal. A program does the same with data instead of food: "Read the number. Add 1. Show the result."

#### What is a programming language?

Computers only understand electrical signals that we write as 1s and 0s. Nobody wants to write programs that way, so people invented **programming languages**: a set of words and rules that humans can read and write, and that a tool can translate into the 1s and 0s. **Go** (also called Golang) is one such language. It was created at Google and released in 2009. It is popular for servers, command-line tools, cloud software, and security tools because it is simple to read, fast, and good at doing many things at the same time.

The text you write is called **source code**. A file that holds source code is a **source file**. Go source files end in `.go`.

#### What is a compiler?

Your computer's processor cannot run source code directly. A **compiler** is a program that translates your source code into **machine code**, the low-level instructions a processor understands. The result is an **executable**, a file you can run (it ends in `.exe` on Windows and has no ending on Linux and macOS).

```
 source code           compiler            executable
 (you write it)  ==>  (go build)  ==>  (the computer runs it)
 main.go                             main  or  main.exe
```

Go is a **compiled language**. The compiler also checks your code for mistakes before anything runs. Many beginners find the compiler's complaints annoying at first. They are actually a gift: each complaint is a bug that you found before your users did.

Some other languages (Python, for example) are **interpreted**: a program called an interpreter reads and runs the source directly. Compiled programs usually start faster and run faster, and you can give the executable to someone who does not have Go installed.

#### How a computer remembers things

A computer stores information in its **memory** (often called **RAM**). Picture memory as a very long street of tiny boxes. Each box has a number, called its **address** (box 0, box 1, box 2, and so on). Each box can hold one small piece of information.

The smallest piece of information is a **bit**. A bit is either 0 or 1, like a light switch that is off or on. One bit is not very useful, so bits are grouped:

- **8 bits make 1 byte.** A byte can hold 256 different values (from 0 to 255), because each of the 8 switches has 2 positions, and 2 multiplied by itself 8 times is 256.
- **1 kilobyte (KB)** is about 1,000 bytes, **1 megabyte (MB)** about a million, **1 gigabyte (GB)** about a billion.

How can bits store a number? In the same way we write numbers with digits. We normally use **decimal**, which has 10 digits (0 to 9). When we count past 9 we start a new column: 10. A computer uses **binary**, which has only 2 digits (0 and 1), and it starts a new column after every 1.

| Decimal | Binary | How to read the binary |
|:-|:-|:-|
| 0 | 0 | zero |
| 1 | 1 | one |
| 2 | 10 | one two, zero ones |
| 3 | 11 | one two, one one |
| 4 | 100 | one four, zero twos, zero ones |
| 5 | 101 | one four, zero twos, one one |
| 10 | 1010 | one eight, one two |

Each column is worth twice the column to its right: 1, 2, 4, 8, 16, 32, 64, 128. So binary `101` means 4 + 0 + 1 = 5.

Programmers also use **hexadecimal** ("hex"), which has 16 digits: 0 to 9 and then a to f. One hex digit stands for exactly 4 bits, so two hex digits describe one byte. That makes hex a compact way to write bytes: the byte 255 (binary 11111111) is `ff` in hex. You will see hex in colors (`#FF8800`), memory addresses, and network data.

You can see all of this with a tiny Go program. Do not worry about the unfamiliar words in it. We explain each one in the next chapters. For now, just run it and read the output.

```go
package main

import "fmt"

func main() {
	for _, n := range []int{0, 1, 2, 3, 4, 5, 10, 255} {
		fmt.Printf("decimal %3d = binary %08b = hex %02x\n", n, n, n)
	}
}
```

Output:

```
decimal   0 = binary 00000000 = hex 00
decimal   1 = binary 00000001 = hex 01
decimal   2 = binary 00000010 = hex 02
decimal   3 = binary 00000011 = hex 03
decimal   4 = binary 00000100 = hex 04
decimal   5 = binary 00000101 = hex 05
decimal  10 = binary 00001010 = hex 0a
decimal 255 = binary 11111111 = hex ff
```

Why does this matter for programming? Because every value your program stores takes a fixed number of bits, and that limit decides how big a number can be. Chapter 2 explains this fully with the types `int8`, `int16`, `int32`, and `int64`.

#### How text is stored

Computers store text as numbers too. Each character gets a number. The letter `A` is 65, `a` is 97, and the digit `0` is 48. This table of numbers is called a **character set**. The modern, worldwide one is **Unicode**, which has a number (called a **code point**) for letters in nearly every language, plus symbols. How those numbers are turned into bytes is an **encoding**. The most common encoding is **UTF-8**. Go source code and Go text use UTF-8. Chapters 3 and 12 return to this.

#### The terminal (command line)

Before graphical windows existed, people controlled computers by typing commands. That is still the fastest way to do many programming tasks. The program that accepts typed commands is called the **terminal** (or **console**, or **shell**).

How to open it:
- **Windows:** search for "Terminal" or "PowerShell".
- **macOS:** open the app called "Terminal".
- **Linux:** press Ctrl+Alt+T, or search for "Terminal".

A command is a program name followed by **arguments** (extra information). For example, `go version` runs the program `go` and gives it the argument `version`.

Computers organize files into **folders** (also called **directories**). A folder can contain files and other folders, forming a tree. A **path** is the address of a file in that tree, such as `/home/ana/projects/hello/main.go` on Linux and macOS, or `C:\Users\ana\projects\hello\main.go` on Windows. The terminal is always "standing" in one folder, the **current directory** (or **working directory**).

Commands you will use constantly (the right-hand column is for Windows PowerShell):

| Task | Linux and macOS | Windows |
|:-|:-|:-|
| Show the current folder | `pwd` | `pwd` |
| List files here | `ls` | `ls` or `dir` |
| Make a folder | `mkdir hello` | `mkdir hello` |
| Go into a folder | `cd hello` | `cd hello` |
| Go up one folder | `cd ..` | `cd ..` |
| Show a file's text | `cat main.go` | `type main.go` |
| Clear the screen | `clear` | `cls` |

Tips: press the Up arrow to repeat the previous command, and press the Tab key to auto-complete file names. Press Ctrl+C to stop a program that is running.

#### Editors and tools

You write source code in a **text editor**, a program for editing plain text. Do not use a word processor like Word, because it adds hidden formatting. Good choices are **Visual Studio Code** (free, with the official Go extension) or **GoLand**. These are often called **IDEs** (integrated development environments) because they add helpers such as automatic completion and error underlining.

#### Words you will meet in every chapter

Programming has its own vocabulary. Here are the basic words, with a tiny example for each. Do not try to memorize them. Come back to this list whenever a word feels unfamiliar. (Appendix D has a full glossary.)

- **Statement:** one instruction, such as "print this message".
- **Expression:** a piece of code that produces a value, such as `2 + 3` (which produces 5).
- **Variable:** a named box that holds a value, such as `age`. Chapter 2 explains this.
- **Function:** a named, reusable group of instructions, like a mini-recipe you can use again by calling its name. Chapter 5.
- **Keyword:** a word with a special meaning in the language, such as `func` or `if`. You cannot use keywords as your own names.
- **Syntax:** the grammar rules of the language: where the brackets go, how words are spelled.
- **Comment:** text for humans that the compiler ignores. In Go it starts with `//`.
- **Library** or **package:** a collection of ready-made code that you can use instead of writing everything yourself.
- **API:** the set of functions and types a library offers for you to use. Short for "application programming interface".
- **Algorithm:** a step-by-step method for solving a problem, such as "to find the biggest number, look at each one and remember the largest so far".
- **Data structure:** a way of organizing data so that certain operations are easy, such as a list or a dictionary.
- **Bug:** a mistake in a program. **Debugging** is finding and fixing bugs.
- **Output** and **input:** what a program shows or writes, and what it receives.

There are three kinds of mistakes, and learning to tell them apart saves a lot of time:

1. **Compile error:** you broke a grammar rule or a type rule. The compiler refuses to build the program and tells you the file and line. Example: forgetting a closing bracket.
2. **Runtime error:** the program builds and starts, but crashes while running. Example: dividing by zero. Go prints a message called a **panic** with the line where it happened.
3. **Logic bug:** the program runs without errors but gives the wrong answer. Example: you wrote `+` where you needed `-`. These are the hardest, because nothing tells you that something is wrong. Tests (Chapter 34) catch them.

#### How to read an error message

Go's messages have a pattern: `file:line:column: what went wrong`. For example:

```
./main.go:8:2: declared and not used: total
```

This means: in `main.go`, at line 8, column 2, you created something named `total` but never used it. Read the message slowly. It usually says exactly what to fix. When there are many errors, fix the first one and recompile, because later errors are often caused by the first one.

#### How to use this book as a beginner

1. **Read in order.** Each chapter uses ideas explained before it.
2. **Type every example yourself** and run it. Then change something and predict what will happen before you run it again.
3. **Do the exercises** before reading the hints. Being stuck for a few minutes is how learning happens.
4. **Do not memorize.** Understand the idea, and look up the exact spelling when you need it.
5. **When confused, go back one section.** Almost every confusion comes from a word that was not understood earlier.
6. Every chapter now starts with a "Start here" section that explains the basic ideas from scratch. The rest of the chapter goes deeper, and later parts of a chapter may assume you read that section.

### The six source books and what each is best at

This book was built by reading six Go books and combining their strengths. Each one has a different personality.

1. **Learning Go, 2nd Edition (Jon Bodner).** The best guide to idiomatic Go. It explains why Go code looks the way it does. It covers the language, modules, tooling, concurrency basics, the standard library, context, testing, and reflection.
2. **Go Cookbook (Sau Sheong Chang).** Short problem and solution recipes: modules, errors, logging, strings, CSV, JSON, time, structs, data structures, images, networking, web, testing, and benchmarking.
3. **Go Standard Library Cookbook (Radomir Sohlich).** Recipes that show what the standard library can already do: environment, strings, numbers, time, I/O, filesystem, networking, databases, servers, and concurrency.
4. **Learn Concurrent Programming with Go (James Cutajar).** A deep and patient course on concurrency theory and practice: threads, race conditions, mutexes, condition variables, semaphores, barriers, channels, patterns, deadlocks, atomics, and futexes.
5. **Effective Concurrency in Go (Burak Serdar).** Practical concurrency engineering: the memory model, classic problems, worker pools, pipelines, error handling, timers, request handling, atomics, and troubleshooting.
6. **Network Programming with Go (Jan Newmarch).** Sockets, serialization, protocols, character sets, security and TLS, HTTP, templates, RPC, REST, and WebSockets. It is older than the others, so this book modernizes its examples.

### A note on versions

The newest of these books covers Go up to about version 1.22. Go keeps its compatibility promise, so almost everything you learn here still works. A few things have changed or been added since. Chapter 37 covers Go 1.21 through 1.27 in one place, and small version notes appear where a feature matters. Chapters 38 to 44 add the most useful third-party modules, such as Cobra, Bubble Tea, and Lip Gloss, which the six books do not cover.

### Chapter layout

Every chapter follows the same shape so you always know where to look.

- **What you will learn**: a short goal list.
- **Core ideas**: explanations with examples.
- **Common mistakes**: the errors people really make.
- **Best practices**: habits that keep code clean.
- **Exercises**: marked [easy], [medium], [hard], or [very hard]. Try them before reading the hints in Appendix C.
- **Mini challenge**: one small project that combines the chapter ideas.
- **Go deeper**: pointers to the matching chapters in the source books.

### Rules for learning Go well

1. **Type every example.** Do not paste. Your fingers learn syntax your eyes skip.
2. **Run with the race detector.** Whenever goroutines are involved, use `go run -race` and `go test -race`.
3. **Read the standard library source.** It is some of the best Go code you will ever read.
4. **Write the exercise before you read the hint.**
5. **Keep a notes vault.** Short notes in your own words beat long highlights.

### How the code in this book was checked

Every complete program in this book (the ones that start with `package main`) was formatted with `gofmt`, compiled, passed `go vet`, and run. Programs that use goroutines were run with the race detector. Where a comment shows an output, that output came from a real run. Test files were run with `go test -race`, the fuzz test was run, and the benchmarks were run. The libraries of Chapters 38 to 44 were compiled against their real sources. Fragments without a `main` function are teaching excerpts. Appendix E lists exactly what was and was not compiled. Go itself changes, so run the examples on your own machine and read the release notes when something differs.

### How code samples are marked

Complete programs start with `package main` and can be run as they are. Fragments show only the part that matters. Where a sample needs a third-party module, the text says so.

***

## Chapter 1: Setting Up and the Go Toolchain

[Back to the table of contents](#table-of-contents)

### What you will learn
- Install Go and verify it
- Create a module and run your first program
- Use the core `go` commands
- Choose an editor and set up a Makefile
- Understand the Go compatibility promise and toolchain versions

### Start here: your first program, line by line

#### Checking your setup

After installing Go, open your terminal (explained in Chapter 0) and type:

```
go version
```

You should see something like `go version go1.26.0 linux/amd64`. That means Go is installed. The words after the version are your **operating system** (`linux`, `darwin` for macOS, or `windows`) and your processor type (`amd64` or `arm64`). If the terminal says the command is not found, the Go program is not on your **PATH**. The PATH is a list of folders that the terminal searches when you type a command name. Reinstalling Go or restarting the terminal usually fixes it.

#### Hello, world !

The traditional first program prints a greeting. Create a folder, make a file inside it called `main.go`, and type this:

```go
package main

import "fmt"

func main() {
	fmt.Println("Hello, Go!")
}
```

Let us read it one line at a time.

**`package main`**
A **package** is a group of Go files that belong together, like a chapter of a book. Every Go file must say which package it belongs to, on its first line. The special name `main` means "this is a program you can run", not a library for other programs to use.

**`import "fmt"`**
`import` says "I want to use code from another package". `fmt` (short for "format") is a package that comes with Go. It knows how to print text to the screen and format values. The name is written in double quotes. Anything you import must be used, or the compiler complains.

**`func main() {`**
`func` is the keyword that starts a **function**. A function is a named group of instructions. This one is named `main`. The round brackets `()` are where **parameters** would go (information the function receives). Here there are none. The curly bracket `{` starts the **body**, the instructions that belong to the function.

The function named `main` is special: when you run the program, Go starts by running `main`. If there is no `main` function inside `package main`, the compiler refuses to build.

**`fmt.Println("Hello, Go!")`**
This is a **function call**: it runs the function `Println`, which lives in the package `fmt`. The dot means "the thing named Println inside fmt". Inside the round brackets is the **argument**, the information we pass to the function. `"Hello, Go!"` is a **string**: text between double quotes. `Println` prints its argument followed by a new line (the "ln" stands for "line").

**`}`**
The closing curly bracket ends the function body.

Some small rules to notice:
- Go is **case sensitive**. `Println` and `println` are different names. `Println` starts with a capital letter, which is how Go marks a name as **exported**, meaning other packages may use it. (More in Chapter 2.)
- Indentation (the empty space at the start of a line) is a tab character. It is not required by the compiler, but the standard formatting tool `go fmt` always applies it, so every Go program looks the same.
- You do not end lines with semicolons.
- A line that starts with `//` is a comment. For example: `// this prints a greeting`.

#### Running and building

In the terminal, inside your folder, type `go run .` (the dot means "the package in this folder").
> Note: Before using `go run .`, you must first initialize a Go module using `go mod init`. For now use `go run file_name.go`

Behind the scenes, Go compiles your program into a temporary executable, runs it, and then throws the output away. You see `Hello, Go!` on the screen.

If you type `go build` instead, Go creates a real executable file in your folder (named after the folder, plus `.exe` on Windows). You can run it directly (`./hello` on Linux and macOS, `hello.exe` on Windows), copy it to another computer of the same type, and it will run there without Go installed.

Use `go run` while learning and testing. Use `go build` when you want a file to share or deploy.

#### What is a module, and why is there a go.mod file?

Real programs are made of many packages and use code written by other people. A **module** is a whole project: a folder tree of packages that are versioned together, with a file named `go.mod` at the top that describes it. You create one with:

```
go mod init example.com/hello
```

The text after `init` is the **module path**, the name of your project. It looks like a web address because tradition says to use the address where the code will be published, but for a learning project any name works, such as `hello`. The command creates `go.mod`, which looks like this:

```
module example.com/hello

go 1.26
```

- The `module` line is the name of your project. Other packages in your project import each other by starting with this name.
- The `go` line is the Go version your project expects.

Later, when your project uses someone else's module, Go adds a `require` line to `go.mod` listing it and its version, and it writes checksums (fingerprints that detect tampering) into a second file, `go.sum`. This is why you rarely download libraries by hand. Chapter 10 explains modules properly.

**Why does Go insist on a module?** Without one, Go cannot know where your project begins or which versions of libraries it needs. The module file makes your build repeatable on any computer.

#### Useful Go Module Commands

| Command                          | Description              |
| -------------------------------- | ------------------------ |
| `go mod init <name>`             | Initialize a module      |
| `go mod tidy`                    | Add/remove dependencies  |
| `go mod download`                | Download dependencies    |
| `go mod verify`                  | Verify dependencies      |
| `go mod graph`                   | View dependency graph    |
| `go mod vendor`                  | Create vendor directory  |
| `go mod edit -json`              | View go.mod as JSON      |
| `go mod why <package>`           | Explain dependency usage |
| `go get <package>`               | Install a dependency     |
| `go get -u ./...`                | Update all dependencies  |
| `go get <package>@none`          | Remove a dependency      |
| `go list -m all`                 | List all dependencies    |
| `go list -m -versions <package>` | List available versions  |
| `go env GOMOD`                   | Show go.mod location     |

#### Common Workflow

```
go mod init github.com/username/project
go get github.com/spf13/cobra
go mod tidy
go mod verify
go build ./...
go test ./...
```

#### The commands you will use all the time

You do not need to memorize these now. Each one is used in later chapters.

- `go run .` : compile and run the program in this folder.
- `go build` : compile into an executable file.
- `go fmt ./...` : fix the formatting of all files (the `./...` means "this folder and everything below it").
- `go vet ./...` : look for mistakes that compile but are probably wrong.
- `go test ./...` : run the project's tests (Chapter 34).
- `go mod tidy` : update `go.mod` so it lists exactly the modules your code uses.
- `go doc fmt.Println` : read documentation in the terminal.

#### Common beginner errors in this chapter

- `go: go.mod file not found in current directory or any parent directory`: you are not inside a module folder. Run `go mod init name` first, or `cd` into the right folder.
- `package main is not in std` or `no Go files in ...`: you are in the wrong folder, or the file does not end with `.go`.
- `declared and not used`: Go refuses to compile when you create something and never use it, because that is usually a mistake. Use it, or delete it.
- `"fmt" imported and not used`: you wrote an import that the code does not use.
- `undefined: Println`: you wrote `Println` instead of `fmt.Println`.
- `expected 'package', found ...`: the file does not start with a `package` line.

#### Try it

Change the message, add a second `fmt.Println` line with your name, and run again. Then deliberately break the program (remove one quote, misspell `Println`) and read the compiler's message. Learning to read these messages is one of the most useful early skills.

### Installing Go

Download the installer for your platform from the official Go download page, or use your system package manager. After installing, check it:

```
go version
go env GOPATH GOROOT GOOS GOARCH
```

`GOROOT` is where Go itself lives. `GOPATH` is where downloaded modules and installed tools go by default (`$HOME/go`). Make sure `$GOPATH/bin` is on your `PATH` so tools you install can be run by name.

### Your first module and program

Go code lives in modules. A module is a tree of packages with a `go.mod` file at its root.

```
mkdir hello && cd hello
go mod init example.com/hello
```

Create `main.go`:

```go
package main

import "fmt"

func main() {
	fmt.Println("Hello, Go!")
}
```

Run it:

```
go run .
```

`package main` with a `func main()` makes an executable program. Any other package name makes a library that other packages import.

### The go commands you will use every day

- `go run .` compiles and runs the main package without keeping the binary.
- `go build` compiles and writes an executable (or checks a library).
- `go install` builds and places the binary in `$GOPATH/bin`.
- `go fmt ./...` formats all code. Go has one official style, so there are no style debates.
- `go vet ./...` finds suspicious code that compiles but is probably wrong.
- `go test ./...` runs tests. Add `-race` for the race detector and `-cover` for coverage.
- `go doc fmt.Println` shows documentation in the terminal.
- `go mod tidy` adds missing and removes unused dependencies.
- `go get example.com/pkg@v1.2.3` adds or changes a dependency.
- `go list -m all` lists every module your build uses.
- `go env` prints the Go environment.

### Editors and tools

Most people use Visual Studio Code with the Go extension, GoLand, or Neovim with `gopls`. All of them rely on `gopls`, the official language server, which gives completion, go-to-definition, rename, and formatting on save. Pick one and learn it well. The Go Playground is useful for sharing small snippets, but it cannot read files or open sockets, so use your machine for real work.

### A starter Makefile

A Makefile gives your whole team the same commands. This is a sensible minimum:

```
.PHONY: build test vet lint run

build:
	go build -o bin/app ./cmd/app

test:
	go test -race -cover ./...

vet:
	go vet ./...

run:
	go run ./cmd/app
```

Makefiles need real tab characters before commands.

### The compatibility promise

Go 1 promises that programs written for Go 1.x will keep compiling and running with later Go 1.y releases. That promise is the reason old tutorials mostly still work. A few narrow exceptions exist for security fixes and bugs in the spec, and Go also uses the `go` line in `go.mod` to decide new behavior per module (the loop variable change in Go 1.22 is the famous example).

### Toolchain versions

Since Go 1.21 the `go` line in `go.mod` states the minimum Go version for the module, and the optional `toolchain` line suggests a specific toolchain. If your installed `go` is older than the module requires, the `go` command can download and use the newer toolchain automatically. This is controlled with the `GOTOOLCHAIN` environment variable.

### Common mistakes
- Putting the project outside a module and wondering why imports fail. Run `go mod init` first.
- Forgetting that `go run main.go` only compiles that one file. Use `go run .` for a package.
- Ignoring `go vet` output. It finds real bugs, such as wrong `Printf` verbs.
- Committing without running `go fmt`.

### Best practices
- Run `go vet ./...` and `go test -race ./...` before every commit.
- Keep `go.mod` and `go.sum` in version control.
- Use `go mod tidy` after changing imports.
- Learn `go help <command>`; the built-in help is excellent.

### Exercises
1. [easy] Install Go, create a module named `example.com/playground`, and print your name.
2. [easy] Run `go doc strings.Builder` and read the output. Then run `go doc -src strings.Builder`.
3. [medium] Build your program for Windows from Linux or macOS using `GOOS=windows GOARCH=amd64 go build`.
4. [medium] Write a Makefile with `build`, `test`, and `clean` targets.

### Mini challenge
Create a command-line tool that prints the Go version it was built with. Hint: look at `runtime.Version()` and the `runtime/debug` package's `ReadBuildInfo`.

### Go deeper
Learning Go chapter 1; Go Cookbook chapters 1 and 2; Go Standard Library Cookbook chapter 1.

***

## Chapter 2: Types, Variables, and Constants

[Back to the table of contents](#table-of-contents)

### What you will learn
- Go's predeclared types and zero values
- Declaring variables with `var` and `:=`
- Why Go has no implicit conversions
- Constants, `iota`, and untyped constants
- Naming conventions

### Start here: variables, numbers, and types from scratch

#### What is a variable?

A **variable** is a named box in memory that holds a value. You choose the name, and the computer picks where in memory the box lives. Because the box has a name, you can read it or replace its contents later. Think of a label on a jar: the label is the name, the contents are the value.

```go
package main

import "fmt"

func main() {
	var age int = 30
	var price float64 = 19.99
	var name string = "Ana"
	var isMember bool = true

	fmt.Println(name, age, price, isMember)

	age = age + 1 // replace the contents of the box
	fmt.Println("next year:", age)
}
```

Read `var age int = 30` as: "create a variable named `age`, of type `int`, holding 30". The `=` here means **assignment** ("put this value in the box"), not "equals" as in math. To say that `age` is replaced by one more than its old value, we write `age = age + 1`. That would be nonsense in a math class, but in programming it means: compute the right side first, then store the result in the left side.

The three parts of a declaration are the keyword `var`, the **name**, and the **type**.

#### What is a type, and why does Go care?

A **type** says what kind of value a variable holds and therefore how many bits of memory it needs and what you may do with it. You can add two numbers, but you cannot add a number and a piece of text. Go checks types while compiling, so this kind of mistake is caught before the program ever runs:

```go
var age int = 30
var name string = "Ana"
fmt.Println(age + name) // compile error: mismatched types int and string
```

This is called being **statically typed**: every variable has one type, fixed when you write the program. It makes programs safer and faster, at the cost of a little extra typing.

The basic types are:

| Type | What it holds | Example values |
|:-|:-|:-|
| `int`, `int8` and relatives | whole numbers (positive, negative, zero) | `42`, `-7`, `0` |
| `uint`, `uint8` and relatives | whole numbers that are never negative | `0`, `255` |
| `float32`, `float64` | numbers with a decimal point | `3.14`, `-0.5` |
| `bool` | true or false | `true`, `false` |
| `string` | text | `"hello"` |

#### Whole numbers: why there are so many integer types

An **integer** is a whole number with no fractional part. Go has many integer types, and the differences come straight from the bits you met in Chapter 0.

A variable that uses **8 bits** can hold only 2 multiplied by itself 8 times, which is 256, different values. A variable with **16 bits** holds 65,536 different values. More bits means more possible values but also more memory. The number after `int` in the type name is the number of bits.

There are two families:
- **Signed** integers (`int8`, `int16`, `int32`, `int64`) can be negative, zero, or positive. One of the bits is used to remember the sign (the computer actually uses a clever scheme called **two's complement**, but you only need to know that half of the values are negative).
- **Unsigned** integers (`uint8`, `uint16`, `uint32`, `uint64`) can be zero or positive only. Because they do not waste a bit on the sign, they can reach twice as high.

This program prints the exact limits (it uses the `math` package, which holds these constants, and `unsafe.Sizeof`, which reports how many bytes a type uses):

```go
package main

import (
	"fmt"
	"math"
	"unsafe"
)

func main() {
	fmt.Println("int8   range:", math.MinInt8, "to", math.MaxInt8, "| bytes:", unsafe.Sizeof(int8(0)))
	fmt.Println("int16  range:", math.MinInt16, "to", math.MaxInt16, "| bytes:", unsafe.Sizeof(int16(0)))
	fmt.Println("int32  range:", math.MinInt32, "to", math.MaxInt32, "| bytes:", unsafe.Sizeof(int32(0)))
	fmt.Println("int64  range:", int64(math.MinInt64), "to", int64(math.MaxInt64), "| bytes:", unsafe.Sizeof(int64(0)))
	fmt.Println("uint8  range: 0 to", math.MaxUint8)
	fmt.Println("uint16 range: 0 to", math.MaxUint16)
	fmt.Println("uint32 range: 0 to", uint32(math.MaxUint32))
	fmt.Println("uint64 range: 0 to", uint64(math.MaxUint64))
	fmt.Println("plain int uses bytes:", unsafe.Sizeof(int(0)))
}
```

Output on a typical 64-bit computer:

```
int8   range: -128 to 127 | bytes: 1
int16  range: -32768 to 32767 | bytes: 2
int32  range: -2147483648 to 2147483647 | bytes: 4
int64  range: -9223372036854775808 to 9223372036854775807 | bytes: 8
uint8  range: 0 to 255
uint16 range: 0 to 65535
uint32 range: 0 to 4294967295
uint64 range: 0 to 18446744073709551615
plain int uses bytes: 8
```

As a summary table:

| Type | Bits | Bytes | Smallest | Largest | Typical use |
|:-|:-|:-|:-|:-|:-|
| `int8` | 8 | 1 | -128 | 127 | tiny signed values, rarely used |
| `int16` | 16 | 2 | -32,768 | 32,767 | audio samples, compact data files |
| `int32` | 32 | 4 | about -2.1 billion | about 2.1 billion | file formats, Unicode code points (`rune`) |
| `int64` | 64 | 8 | about -9.2 quintillion | about 9.2 quintillion | big counts, timestamps, database ids |
| `uint8` (`byte`) | 8 | 1 | 0 | 255 | raw bytes, pixel color values, network data |
| `uint16` | 16 | 2 | 0 | 65,535 | network port numbers (0 to 65535) |
| `uint32` | 32 | 4 | 0 | about 4.3 billion | IPv4 addresses, checksums |
| `uint64` | 64 | 8 | 0 | about 18.4 quintillion | hash values, very large counters |
| `int`, `uint` | 32 or 64 | 4 or 8 | depends | depends | everyday counting and indexing |

**Which one should you use?** Use plain **`int`** for almost everything: counters, ages, quantities, loop numbers, positions in a list. It is the natural size for your computer, and Go's own functions (such as `len`) use it, so you avoid constant conversions. Choose a specific size only when you have a reason:

- **A file format or network protocol defines the size.** For example, a protocol says "the length is a 16-bit unsigned number", so you use `uint16`.
- **Raw data:** use `byte` (an alias for `uint8`) for one byte, and `[]byte` for a list of bytes.
- **Memory matters and you have millions of values.** A list of 10 million `int8` values uses 10 MB, but as `int64` it would use 80 MB.
- **You need a guaranteed range on every computer.** `int` is 32 bits on old 32-bit machines and 64 bits on modern ones. If a number must be able to exceed 2 billion everywhere, use `int64`.
- **Unicode characters:** `rune` is an alias for `int32`.

Do not choose `uint` just because a value "cannot be negative". Subtracting from an unsigned zero does not give -1. It wraps around to a huge number (see below), which causes subtle bugs.

#### What happens when a number gets too big: overflow

Each type has a maximum. If you go past it, the value **overflows**: it wraps around like a car's odometer rolling from 99999 back to 00000. Go does not warn you.

```go
package main

import "fmt"

func main() {
	var a int8 = 127 // the maximum for int8
	a++
	fmt.Println(a) // -128: wrapped around to the smallest value

	var b uint8 = 0 // the minimum for uint8
	b--
	fmt.Println(b) // 255: wrapped around to the largest value
}
```

When you pick a type, ask: "what is the biggest value this could ever hold?" If it could exceed the limit, pick a bigger type. Overflow bugs have caused real-world accidents, so take this seriously.

#### Converting between number types

Go never converts numbers automatically between different types, not even from a smaller type to a bigger one. You must write the conversion yourself by using the type name like a function:

```go
var small int8 = 100
var big int64 = int64(small) + 5000 // int64(small) converts, so both sides match
fmt.Println(big)                    // 5100

var f float64 = 7.9
n := int(f) // converting a float to an int cuts off the decimal part (truncates)
fmt.Println(n) // 7, not 8: it does NOT round
```

Converting to a smaller type can lose information (for example `int8(300)` does not fit), so do it only when you are sure the value fits.

Printing numbers in other bases is easy with `Printf`. The `%b` verb prints binary, `%o` octal, `%x` hex, and `%d` ordinary decimal. `%08b` means "binary, padded with zeros to 8 digits":

```go
fmt.Printf("%b %o %x %d\n", 13, 13, 255, 0b1010) // 1101 15 ff 10
fmt.Printf("%08b\n", 5)                          // 00000101
```

#### Numbers with decimal points: floating point

Numbers such as 3.14 are stored as **floating-point** values. The name comes from the way they work, like scientific notation (1.5 times 10 to the power of 3): the computer stores the digits and separately remembers where the decimal point "floats" to. Go has two sizes:

- `float64` uses 64 bits and has about 15 to 16 correct decimal digits. **Use this by default.**
- `float32` uses 32 bits, about 7 correct digits. Use it only for large arrays where memory matters, such as graphics data.

Because computers work in binary, some decimal fractions such as 0.1 cannot be stored exactly, just as 1/3 cannot be written exactly in decimal (0.3333...). The tiny leftover error is why `0.1 + 0.2` is not exactly `0.3` when computed by the processor. So:
- Never compare two computed floating-point numbers with `==`. Check whether they are close enough (the rest of this chapter shows how).
- **Never use floating point for money.** Store money as a whole number of cents in an `int64` instead.

#### Truth values and text

A **bool** holds either `true` or `false`. You use it to answer yes or no questions: `isMember`, `hasPaid`, `isEmpty`.

A **string** is text. Write it between double quotes: `"hello"`. A string is a sequence of bytes (usually UTF-8 text). Strings cannot be changed in place, but you can make new ones. Use `len(s)` to get the number of bytes, and `+` to join strings:

```go
first := "Go"
second := "lang"
fmt.Println(first + second) // Golang
fmt.Println(len(first))     // 2
```

Text between **backticks** (`` ` ``) is a **raw string**, where backslashes and newlines are kept exactly as typed, which is handy for file paths and patterns. Chapter 3 covers strings in more depth.

#### Naming, declaring, and the short form

Inside a function you can use the **short declaration** `:=`, which creates a variable and works out its type from the value:

```go
city := "Lima"   // string
count := 3       // int
ratio := 0.75    // float64
```

Rules for names: they must start with a letter or underscore, can contain letters, digits, and underscores, and cannot be a keyword. Names are case sensitive. By convention, use `camelCase` (`userAge`) for names used inside a package and `PascalCase` (`UserAge`) for names that other packages may use (**exported**). Pick names that explain themselves: `totalPrice` is better than `tp`.

#### Doing arithmetic and comparisons

**Operators** are symbols that combine values. Here are the ones to learn first:

```go
package main

import "fmt"

func main() {
	a, b := 17, 5
	fmt.Println(a+b, a-b, a*b) // 22 12 85
	fmt.Println(a / b)         // 3: whole-number division throws away the remainder
	fmt.Println(a % b)         // 2: the REMAINDER of 17 divided by 5 (called modulo)

	fmt.Println(a > b, a == b, a != b) // true false true: comparisons give a bool
	fmt.Println(a > 10 && b > 10)      // false: && means AND, both must be true
	fmt.Println(a > 10 || b > 10)      // true: || means OR, at least one must be true
	fmt.Println(!(a > 10))             // false: ! means NOT, it flips true and false

	x := 10
	x += 5         // same as x = x + 5
	x *= 2         // same as x = x * 2
	x++            // same as x = x + 1
	fmt.Println(x) // 31
}
```

Note: `=` stores a value, while `==` asks whether two values are equal. Mixing them up is a classic beginner mistake.

When both numbers are integers, `/` gives an integer: `17 / 5` is 3, not 3.4. If you want the fraction, convert to floats first: `float64(a) / float64(b)`.

#### Constants and zero values

A **constant** is a value that is fixed forever. Use `const` for numbers that should never change, such as `const maxRetries = 3`. The compiler then stops you from changing it by accident, and your code explains itself.

If you declare a variable without giving it a value, Go gives it a safe default called its **zero value**: `0` for numbers, `false` for bool, and the empty string `""` for text. This means a Go variable is never random garbage, which prevents a whole class of bugs.

#### Why it matters

Every program is mostly values moving between variables. If you understand the type of each value (how big, what you can do with it, what happens at its limits), you can predict what the program will do. The rest of this chapter covers the details; this section is the foundation.

### The zero value

Every variable in Go has a value from the moment it exists. If you do not assign one, it gets the **zero value** for its type. This is a design feature: it removes a whole class of "uninitialized variable" bugs, and well-designed types are useful in their zero state.

- Numbers: `0`
- Booleans: `false`
- Strings: `""` (the empty string)
- Pointers, slices, maps, channels, functions, interfaces: `nil`
- Structs: every field set to its own zero value

### Declaring variables

```go
package main

import "fmt"

func main() {
	var a int           // zero value: 0
	var b int = 10      // explicit
	var c = 20          // type inferred: int
	d := 30             // short declaration, only inside functions
	var x, y = 1, "two" // multiple
	e, f := 3.5, true   // multiple short declaration

	fmt.Println(a, b, c, d, x, y, e, f)
}
```

Rules of thumb:
- Inside functions, prefer `:=`.
- Use `var name type` when you want the zero value and want it to be obvious.
- Use `var name type = value` rarely, mostly when the right side would give the wrong type.
- At package level you must use `var` (or `const`), not `:=`.
- Go refuses to compile if a local variable is declared and never used. That keeps code tidy.

### Numeric types

- Integers: `int8`, `int16`, `int32`, `int64`, and the unsigned `uint8` through `uint64`. Plain `int` and `uint` are 32 or 64 bits depending on the platform. `byte` is an alias for `uint8`. `rune` is an alias for `int32` and holds one Unicode code point.
- Floats: `float32` and `float64`. Use `float64` unless you have a reason not to.
- Complex numbers: `complex64` and `complex128`.

Use plain `int` for most things. Use sized types only when a format, protocol, or memory layout demands it.

Integer behavior to remember:
- Integer division truncates toward zero: `7 / 2` is `3`, and `-7 / 2` is `-3`.
- Overflow wraps around silently for fixed-size integers. `var x uint8 = 255; x++` gives `0`.
- Dividing an integer by zero at runtime panics. Dividing a float by zero gives `+Inf` or `NaN`.
- Floating point is inexact. Never compare computed floats with `==`. Compare with a tolerance.

```go
package main

import (
	"fmt"
	"math"
)

func almostEqual(a, b, eps float64) bool {
	return math.Abs(a-b) <= eps
}

func main() {
	a, b := 0.1, 0.2
	fmt.Println(a+b == 0.3)                  // false: variables use inexact float64 arithmetic
	fmt.Println(0.1+0.2 == 0.3)              // true: constant expressions are computed exactly
	fmt.Println(almostEqual(a+b, 0.3, 1e-9)) // true
}
```

The second line surprises people: when both sides are untyped **constants**, the compiler computes them with exact arithmetic, so the result is `true`. The moment the values live in variables, the CPU's binary floating point arithmetic applies and the result is `false`.

Number literals can use `0b1010` for binary, `0o17` for octal, `0xFF` for hex, and underscores for readability: `1_000_000`.

### Explicit conversion only

Go never converts between numeric types for you, even from a smaller to a larger integer. You must write the conversion:

```go
var i int = 10
var f float64 = float64(i) * 1.5
var small int8 = int8(i)
```

This is deliberate. It makes lossy conversions visible in the source.

### Strings and booleans

A string is an immutable sequence of bytes, usually holding UTF-8 text. Booleans are `true` and `false`, and Go has no truthy or falsy values: `if x` requires `x` to be a real `bool`. Chapter 3 covers strings in depth.

### Constants and iota

`const` declares values fixed at compile time. Only numbers, strings, booleans, and runes can be constants. You cannot make a constant slice, map, or struct.

```go
package main

import "fmt"

const Pi = 3.14159
const (
	AppName = "demo"
	Retries = 3
)

type Weekday int

const (
	Sunday  Weekday = iota // 0
	Monday                 // 1
	Tuesday                // 2
)

const (
	_  = iota             // skip 0
	KB = 1 << (10 * iota) // 1 << 10
	MB                    // 1 << 20
	GB                    // 1 << 30
)

func (d Weekday) String() string {
	return [...]string{"Sun", "Mon", "Tue"}[d]
}

func main() {
	fmt.Println(Pi, AppName, Retries)
	fmt.Println(Monday, KB, MB, GB)
}
```

`iota` starts at 0 in each `const` block and increases by one per line. The pattern of a named integer type plus `iota` is how Go does enumerations.

### Typed and untyped constants

A constant written as `10` has no fixed type yet. It adapts to the context. That is why `var f float64 = 10` works while `var i int = 10; var f float64 = i` does not. Untyped constants also have far more precision than runtime values, which lets compile-time math be exact.

### Naming

- Use `camelCase` for local names and `PascalCase` for exported names.
- Capitalization controls visibility: `Name` is visible outside its package, `name` is not.
- Keep names short in small scopes (`i`, `n`, `err`) and descriptive in large scopes.
- Acronyms keep one case: `URL`, `HTTPServer`, `userID`.
- Do not use underscores in names.

### Common mistakes
- Using `:=` inside an inner block and accidentally creating a new variable (called shadowing, see Chapter 4).
- Assuming `int` is always 64 bits.
- Comparing floats with `==`.
- Expecting integer division to give a fraction.

### Best practices
- Choose `int` and `float64` by default.
- Make zero values useful so callers do not need constructors.
- Give enumeration types a `String()` method so printing is readable.
- Keep the first value of an enumeration meaningful. If zero should mean "unset", start at `iota + 1`.

### Exercises
1. [easy] Declare one variable of each basic type without assigning, and print them to see the zero values.
2. [easy] Write a function `celsiusToFahrenheit(c float64) float64`.
3. [medium] Create a `Level` enumeration (`Debug`, `Info`, `Warn`, `Error`) with a `String()` method.
4. [medium] Show what happens when a `uint8` counter increments past 255, then explain it.
5. [hard] Define byte-size constants up to `TB` using `iota`, and write `humanSize(n int64) string`.

### Mini challenge
Build a temperature converter that reads a number and a unit from command-line arguments and prints the converted value.

### Go deeper
Learning Go chapter 2; Go Standard Library Cookbook chapter 3 (numbers); Go Cookbook chapters 5 and 6.

***

## Chapter 3: Composite Types: Arrays, Slices, Strings, Maps, Structs

[Back to the table of contents](#table-of-contents)

### What you will learn
- Why slices replace arrays in everyday code
- How a slice really works (pointer, length, capacity)
- Strings, bytes, and runes
- Maps and their rules
- Structs and anonymous structs

### Start here: collections of data, from scratch

So far a variable has held one value. Real programs need to hold many values: a list of names, the scores of a game, the details of a customer. Go gives you four tools for this. Learn them in this order: **arrays**, **slices**, **maps**, and **structs**. Then we will look at how text works as a collection of characters.

#### Arrays: a fixed row of boxes

An **array** is a numbered row of boxes of the same type. You choose the number of boxes when you write the program, and it can never change. The position of each box is called its **index**, and counting starts at **0**, not 1. (Counting from zero is a tradition that comes from memory addresses: the first box is at offset zero from the start.)

```go
package main

import "fmt"

func main() {
	var scores [3]int // three boxes of int, all starting at 0
	scores[0] = 90    // the FIRST box
	scores[1] = 75
	scores[2] = 88

	fmt.Println(scores)      // [90 75 88]
	fmt.Println(scores[1])   // 75
	fmt.Println(len(scores)) // 3: len gives the number of boxes

	days := [3]string{"Mon", "Tue", "Wed"} // create and fill at once
	fmt.Println(days)
}
```

If you ask for a box that does not exist, such as `scores[3]` (the valid indexes are 0, 1, and 2), Go stops the program with an **index out of range** error (a panic). This protects you from reading memory that does not belong to the array.

Arrays are rare in everyday Go because their size is fixed. They are the building block that slices use.

#### Slices: a list that can grow

A **slice** is a flexible list. You use slices in nearly every Go program. A slice does not have a fixed size: you can add items to it.

```go
package main

import "fmt"

func main() {
	var shopping []string // an empty slice (nothing in it yet)
	shopping = append(shopping, "milk")
	shopping = append(shopping, "eggs", "bread")

	fmt.Println(shopping)      // [milk eggs bread]
	fmt.Println(len(shopping)) // 3
	fmt.Println(shopping[0])   // milk

	for i, item := range shopping {
		fmt.Println(i, item)
	}
}
```

- `[]string` means "a slice of strings". The empty square brackets (no number) are what make it a slice instead of an array.
- `append(list, newItem)` returns a **new slice** containing the extra items. You must store the result, which is why you write `shopping = append(shopping, ...)`.
- `for i, item := range shopping` is a **loop** that visits each item in turn. `i` is the index and `item` is the value. (Loops are explained fully in Chapter 4.)

**How does a slice work inside?** A slice does not hold the data itself. It is a small note that points to an array and records two numbers: its **length** (how many items it currently has) and its **capacity** (how many items fit in the array before more room is needed). Think of a bookshelf: the length is how many books are on it, and the capacity is how many would fit. When you add a book and the shelf is full, Go quietly gets a bigger shelf (usually about double the size) and moves the books over.

```go
var s []int
for i := 0; i < 10; i++ {
	s = append(s, i)
	fmt.Print(cap(s), " ") // cap(s) is the capacity
}
// prints: 4 4 4 4 8 8 8 8 16 16   (the exact numbers depend on the Go version)
```

You can see that the capacity jumps in steps instead of growing by one each time. That makes `append` fast on average. If you know in advance how many items you will have, you can reserve room once with `make`:

```go
scores := make([]int, 0, 100) // length 0, capacity 100: no regrowing needed
```

`make([]int, 5)` instead creates a slice with five zeros already in it. Beginners often write that and then `append`, ending up with five zeros followed by their values. Choose `make([]T, 0, n)` when you plan to append.

**Slicing** takes a part of a list: `list[1:3]` means "from index 1 up to, but not including, index 3". The result shares the same underlying data, so changing one changes the other. The rest of this chapter explains the sharing trap and how to avoid it.

**When to use an array and when a slice?** Almost always a slice. Use an array only when the size is truly fixed and part of the meaning, such as `[2]float64` for an x and y point, or `[32]byte` for a SHA-256 hash.

#### Maps: look things up by a key

A **map** stores pairs: a **key** and its **value**. You look up a value by giving the key, like finding a phone number by looking up a name in a phone book, or a word's meaning in a dictionary. In other languages this idea is called a dictionary, hash table, or associative array.

```go
package main

import "fmt"

func main() {
	ages := map[string]int{"Ana": 31, "Bo": 27} // keys are strings, values are ints
	ages["Cy"] = 40                             // add a pair
	fmt.Println(ages["Ana"])                    // 31

	age, found := ages["Dee"] // ask for a key that is not there
	fmt.Println(age, found)   // 0 false

	delete(ages, "Bo")     // remove a pair
	fmt.Println(len(ages)) // 2

	// count words: a very common use of a map
	text := []string{"go", "is", "fun", "go", "go"}
	counts := map[string]int{}
	for _, w := range text {
		counts[w]++ // a missing key starts at 0, so this works the first time too
	}
	fmt.Println(counts) // map[fun:1 go:3 is:1]
}
```

- `map[string]int` is read "a map from string to int".
- Asking for a missing key does not crash. You get the zero value (0 for an int). To tell "missing" from "stored as zero", use the **two-value form**: `age, found := ages["Dee"]`, where `found` is `true` or `false`. This is called the **comma ok** idiom.
- Lookups are very fast, even with millions of entries, because a map uses a clever technique called **hashing**: it turns the key into a number that tells it which "drawer" to check.
- The order of items in a map is **not defined**. If you loop over it twice you may get a different order, so never rely on it. To print in order, collect the keys in a slice and sort them.
- You must create a map before writing to it (with `make` or a literal like `map[string]int{}`). Writing to a map that is `nil` (never created) crashes the program.

**When to use a map and when a slice?** Use a **slice** when you have an ordered list and you work through it from the start (names in a queue, lines in a file). Use a **map** when you need to find items by a key (look up a user by id, count how often each word appears, check whether you have seen something before).

#### Structs: your own custom type that groups related values

This is one of the most important ideas in the language, so we will go slowly.

**The problem.** Imagine you are writing a program about people. A person has a name, an age, and an email address. Without structs you might create three separate variables:

```go
name1 := "Ana"
age1 := 31
email1 := "ana@example.com"

name2 := "Bo"
age2 := 27
email2 := "bo@example.com"
```

With ten people you would have thirty variables, you could not pass "a person" to a function as one thing, and nothing would warn you if you mixed up `name1` with `age2`.

**The solution.** A **struct** (short for **structure**) lets you bundle related values into one custom **type** that you design yourself. Each value inside is called a **field**, and each field has a name and a type. You can think of a struct as a form with labeled blanks, or a row in a spreadsheet where each column has a name.

You describe the shape of the form once, with a **type declaration**:

```go
type Person struct {
	Name  string
	Age   int
	Email string
}
```

Read it as: "I am defining a new type called `Person`. It is a struct with three fields: `Name` (a string), `Age` (an int), and `Email` (a string)." Nothing is stored yet. This is only the blueprint, like the empty form. (Capital letters on field names make them **exported**, visible to other packages, which is the usual choice.)

Now you can create actual people, each one a **value** of the type `Person`. Creating a value is called **creating an instance**:

```go
package main

import "fmt"

type Person struct {
	Name  string
	Age   int
	Email string
}

func main() {
	// 1. Name each field (recommended: clear and safe)
	ana := Person{Name: "Ana", Age: 31, Email: "ana@example.com"}

	// 2. Leave fields out: they get their zero values
	bo := Person{Name: "Bo"}

	// 3. Start with an empty one and fill it in
	var cy Person
	cy.Name = "Cy"
	cy.Age = 40

	fmt.Println(ana)        // {Ana 31 ana@example.com}
	fmt.Println(bo)         // {Bo 0 }
	fmt.Printf("%+v\n", cy) // {Name:Cy Age:40 Email:}

	// read and change a field with a dot
	fmt.Println(ana.Name)
	ana.Age = ana.Age + 1
	fmt.Println(ana.Age) // 32
}
```

- The dot (`ana.Name`) means "the `Name` field of `ana`".
- `%+v` in `Printf` prints the field names too, which is useful for debugging.
- A struct's fields that you leave out get their **zero values** (0, empty string, false), like any variable.

**Structs can contain other structs.** This is how you build bigger ideas out of smaller ones:

```go
type Address struct {
	City    string
	Country string
}

type Employee struct {
	Name   string
	Home   Address // a struct inside a struct
	Salary float64
}

e := Employee{
	Name:   "Dee",
	Home:   Address{City: "Lima", Country: "Peru"},
	Salary: 52000,
}
fmt.Println(e.Home.City) // Lima: use two dots to go deeper
```

**A struct is a value, so assignment makes a copy.** When you write `b := a` for a struct, `b` becomes a completely separate copy. Changing `b` does not change `a`. (Chapter 6 explains how to share one struct between several places by using a **pointer**.)

```go
a := Person{Name: "Ana", Age: 31}
b := a        // b is a separate copy
b.Name = "Bea"
fmt.Println(a.Name, b.Name) // Ana Bea
```

**Comparing.** Two structs are equal (`==`) when all their fields are equal, as long as every field can be compared.

**A slice of structs** gives you a table of records, the most common shape for real data:

```go
people := []Person{
	{Name: "Ana", Age: 31},
	{Name: "Bo", Age: 27},
}
people = append(people, Person{Name: "Cy", Age: 40})

for _, p := range people {
	fmt.Println(p.Name, p.Age)
}

// To CHANGE items, use the index. The loop variable p is only a copy.
for i := range people {
	people[i].Age++
}
fmt.Println(people[0].Age) // 32
```

**A gotcha with maps of structs.** You may not change one field of a struct stored in a map directly. The compiler says `cannot assign to struct field people["ana"].Age in map`. Copy the struct out, change it, and put it back:

```go
byName := map[string]Person{"ana": {Name: "Ana", Age: 31}}
// byName["ana"].Age = 32      // compile error
p := byName["ana"]
p.Age = 32
byName["ana"] = p
fmt.Println(byName["ana"].Age) // 32
```

**Why use a struct at all?** Because it
- keeps related data together so you can pass it around as one thing (`func printPerson(p Person)`),
- gives every piece of data a meaningful name,
- lets the compiler catch mistakes (you cannot put an email where an age belongs),
- is the base on which you attach behavior with **methods** (Chapter 7), which is how Go does what other languages call "classes".

**Struct or map?** If you know the field names when you write the program (name, age, email), use a **struct**. If the keys are only known while the program runs (counting arbitrary words), use a **map**.

**Anonymous structs.** For a one-off group of values, you can skip the type name: `point := struct{ X, Y int }{3, 4}`. This is handy in small tests and quick scripts.

**Struct tags.** A field can carry a small label in backticks, such as `` Email string `json:"email"` ``. Packages like `encoding/json` read these labels to decide how to name the field in JSON text. You will use tags in Chapter 13.

#### Text is a collection too

A **string** is a read-only sequence of **bytes**. If your text only uses English letters, each letter is one byte, so everything is simple. But many characters (like `é`, `世`, or an emoji) need two, three, or four bytes in UTF-8 (the encoding from Chapter 0). So the number of bytes and the number of characters can differ:

```go
s := "héllo"
fmt.Println(len(s))         // 6: the letter é takes two bytes
fmt.Println(len([]rune(s))) // 5: five characters
```

A **rune** is Go's word for one character (technically, one Unicode code point), stored as an `int32`. A **byte** is one 8-bit value, stored as a `uint8`. So:
- Looking at `s[i]` gives you a byte.
- Looping with `for i, r := range s` gives you each character (a rune) together with the byte position where it starts.
- Converting `[]rune(s)` gives you a list you can index by character.

When you only need to look at English text or bytes, indexing is fine. When you handle names, messages, or user input from around the world, loop with `range` to get whole characters.

**Building long strings.** Because strings never change, joining many with `+` in a loop creates a new copy every time. For lots of pieces use `strings.Builder`, which collects them efficiently.

#### Making your own type names

You can also name a new type based on an existing one:

```go
type Celsius float64
type UserID int

var temp Celsius = 36.6
var id UserID = 1001
```

Why do this? It makes code easier to read (`UserID` says more than `int`), and Go treats them as different types, so you cannot accidentally pass a `Celsius` where a `UserID` is expected. You can also attach methods to your own types (Chapter 7).

#### Reading the typical errors

- `index out of range [3] with length 3`: you asked for a box that does not exist. Remember that the last valid index is `len - 1`.
- `assignment to entry in nil map`: you wrote to a map you never created. Use `make` or a literal.
- `cannot use "x" (untyped string constant) as int value`: you put text where a number belongs.
- `unknown field Nme in struct literal`: you misspelled a field name.

Now you have the vocabulary for the rest of the chapter, which shows the finer points (how slices share memory, how maps work, what happens when you copy).

### Arrays

An array has a fixed length that is part of its type. `[3]int` and `[4]int` are different types. Arrays are values: assigning or passing an array copies all its elements.

```go
var a [3]int            // [0 0 0]
b := [3]int{1, 2, 3}
c := [...]int{1, 2, 3}  // compiler counts
```

Because of the fixed size and copy semantics, arrays are rarely used directly. They matter as the storage behind slices and for fixed-size data such as hashes (`[32]byte`).

### Slices

A slice is a window onto an underlying array. Internally it is a small header with three fields: a pointer to the first element, a length, and a capacity.

```go
package main

import "fmt"

func main() {
	var s []int // nil slice: len 0, cap 0
	fmt.Println(s == nil, len(s), cap(s))

	s = append(s, 1, 2, 3)
	t := []int{10, 20, 30}
	s = append(s, t...) // append another slice with ...

	u := make([]int, 3)     // len 3, cap 3: [0 0 0]
	v := make([]int, 0, 10) // len 0, cap 10, ready for append
	fmt.Println(s, u, v)
}
```

Key facts:
- A `nil` slice has length 0 and works fine with `len`, `append`, and `range`. Prefer it over an empty literal unless you need `[]` in JSON output.
- `append` may allocate a new backing array when capacity runs out. The runtime roughly doubles small slices and grows large ones by about 25 percent. Always write `s = append(s, x)` and use the result.
- If you know the size ahead, preallocate with `make([]T, 0, n)`. It avoids repeated copying.
- Slices cannot be compared with `==` (only to `nil`). Use `slices.Equal` from the `slices` package (Go 1.21+).
- `make([]int, 5)` then `append` gives you five zeros followed by your value. A common beginner surprise.

### Slicing and shared memory

A slice expression `s[low:high]` makes a new slice header that shares the same backing array. Changing one can change the other.

```go
package main

import "fmt"

func main() {
	a := []int{1, 2, 3, 4, 5}
	b := a[1:3] // [2 3], shares memory with a
	b[0] = 99
	fmt.Println(a) // [1 99 3 4 5]

	// append on b can overwrite a's data because b has spare capacity
	b = append(b, 100)
	fmt.Println(a) // [1 99 3 100 5]

	// full slice expression limits capacity: s[low:high:max]
	c := a[1:3:3]
	c = append(c, 7) // forces a new array, a is untouched
	fmt.Println(a, c)

	// to get an independent copy
	d := make([]int, len(a))
	copy(d, a)
	fmt.Println(d)
}
```

This sharing is the source of many subtle bugs. When you hand out a sub-slice and do not want the receiver to affect your data, use a full slice expression or `slices.Clone`.

Removing elements: use `slices.Delete(s, i, j)` (it also zeroes the vacated tail in newer versions) or the classic `append(s[:i], s[i+1:]...)`. Use `clear(s)` (Go 1.21+) to zero all elements.

Useful helpers from the `slices` package: `Sort`, `SortFunc`, `Contains`, `Index`, `Equal`, `Reverse`, `Max`, `Min`, `BinarySearch`, `Insert`, `Delete`, `Clone`, `Compact`.

### Strings, bytes, and runes

A Go string is an immutable sequence of bytes. Source files are UTF-8, so string literals usually hold UTF-8 text. That means `len(s)` counts bytes, not characters.

```go
package main

import (
	"fmt"
	"strings"
	"unicode/utf8"
)

func main() {
	s := "héllo, 世界"
	fmt.Println(len(s))                    // bytes
	fmt.Println(utf8.RuneCountInString(s)) // characters (code points)

	for i, r := range s { // range over a string yields runes
		fmt.Println(i, string(r))
	}

	b := []byte(s)  // copies bytes
	rs := []rune(s) // copies code points
	fmt.Println(len(b), len(rs))

	var sb strings.Builder // efficient string building
	for i := 0; i < 3; i++ {
		fmt.Fprintf(&sb, "item%d ", i)
	}
	fmt.Println(sb.String())
}
```

Rules:
- Indexing `s[i]` gives a `byte`. Ranging gives `rune`s and the byte offset of each.
- Strings are immutable. Repeated `+=` in a loop copies every time. Use `strings.Builder`.
- Converting between `string`, `[]byte`, and `[]rune` copies data.
- A `rune` is a code point, not necessarily what a human sees as one character, because combining marks exist. For most programs, ranging over runes is right.

### Maps

A map is a hash table. Keys must be comparable (so slices, maps, and functions cannot be keys).

```go
package main

import (
	"fmt"
	"maps"
	"slices"
)

func main() {
	ages := map[string]int{"ana": 31, "bo": 27}
	ages["cy"] = 40

	age, ok := ages["dee"] // comma-ok idiom
	fmt.Println(age, ok)   // 0 false

	delete(ages, "bo")
	fmt.Println(len(ages))

	// iteration order is random on purpose; sort keys for stable output
	keys := slices.Sorted(maps.Keys(ages)) // needs Go 1.23+
	for _, k := range keys {
		fmt.Println(k, ages[k])
	}

	// a set is a map with empty-struct values
	seen := map[string]struct{}{}
	seen["go"] = struct{}{}
	_, has := seen["go"]
	fmt.Println(has)
}
```

Note: `slices.Sorted(maps.Keys(m))` uses the iterator functions added in Go 1.23. On Go 1.21 or 1.22, collect keys with a loop and call `slices.Sort`.

Facts to remember:
- Reading a missing key returns the zero value. Use the comma-ok form to tell "missing" from "zero".
- A `nil` map can be read but writing to it panics. Always create maps with `make` or a literal.
- Iteration order is intentionally unspecified. Never depend on it.
- Maps are not safe for concurrent writes. See Chapter 20 for `sync.Mutex` and `sync.Map`.
- `maps.Equal`, `maps.Clone`, `maps.Copy`, and `clear(m)` are available in modern Go.

### Structs

A struct groups named fields.

```go
package main

import "fmt"

type Point struct {
	X, Y int
}

type User struct {
	Name  string
	Email string `json:"email,omitempty"` // struct tag: metadata for packages
	Age   int
}

func main() {
	p := Point{X: 1, Y: 2} // named fields: preferred
	q := Point{3, 4}       // positional: fragile
	var z Point            // zero value {0 0}
	fmt.Println(p, q, z, p == Point{1, 2})

	// anonymous struct: handy for one-off data and tests
	cfg := struct {
		Host string
		Port int
	}{"localhost", 8080}
	fmt.Println(cfg)

	u := &User{Name: "Ana"} // pointer to struct
	u.Age = 30              // automatic dereference
	fmt.Printf("%+v\n", *u)
}
```

- Structs are comparable with `==` if all fields are comparable.
- Two struct types with identical fields but different names are different types, though you can convert between them if the fields match.
- Struct tags (`json:"email"`) are read by packages like `encoding/json` through reflection.
- Field order affects memory size because of alignment padding. Large structs in hot paths may be worth ordering from biggest to smallest field.

### Common mistakes
- Appending to a sub-slice and overwriting the parent's data.
- Keeping a tiny sub-slice of a huge slice, which keeps the whole big array alive in memory.
- Writing to a nil map.
- Assuming `len(str)` is the number of letters.
- Depending on map iteration order.
- Using positional struct literals that break when a field is added.

### Best practices
- Prefer slices over arrays; prefer `nil` slices over empty ones.
- Preallocate when the size is known.
- Use `strings.Builder` for building text in loops.
- Use named fields in struct literals.
- Use `map[T]struct{}` for sets.

### Exercises
1. [easy] Count how many times each word appears in a sentence using a map.
2. [easy] Reverse a slice of ints in place.
3. [medium] Write `dedupe(s []string) []string` that removes duplicates and keeps first occurrences in order.
4. [medium] Write a function that reverses a string correctly for Unicode input.
5. [hard] Demonstrate the shared-backing-array bug with two slices, then fix it three different ways.
6. [hard] Write `groupBy` that groups a slice of structs into a `map[string][]T`.

### Mini challenge
Build a tiny contact book: a `map[string]Contact` with add, find, delete, and sorted list operations.

### Go deeper
Learning Go chapter 3; Go Cookbook chapters 6, 12, 13, 14; Go Standard Library Cookbook chapter 2.

***
## Chapter 4: Control Flow, Blocks, and Shadowing

[Back to the table of contents](#table-of-contents)

### What you will learn
- How blocks and scope work, and how shadowing bites
- `if`, `for`, `range`, `switch`, labels, and `goto`
- The Go 1.22 change to loop variables
- Choosing the right loop form

### Start here: how a program makes decisions and repeats work

#### The default: top to bottom

A program normally runs **one statement after another, from top to bottom**. This is called the **flow** of the program. If that were all a program could do, it would be a fixed list of steps that could never react to anything. Real programs need two abilities:

1. **Decisions:** "If the password is correct, let the user in. Otherwise, show an error."
2. **Repetition:** "For every file in this folder, do the same thing."

Go gives you `if` and `switch` for decisions, and `for` for repetition. Together they are called **control flow**, because they control which statements run and how often.

#### Conditions: questions with a yes or no answer

A decision depends on a **condition**, an expression that is either `true` or `false` (a **bool**, from Chapter 2). Conditions are built from comparisons:

| Operator | Meaning | Example | Result |
|:-|:-|:-|:-|
| `==` | equal to | `5 == 5` | `true` |
| `!=` | not equal to | `5 != 3` | `true` |
| `<` and `>` | less than, greater than | `3 < 2` | `false` |
| `<=` and `>=` | less than or equal, greater than or equal | `4 >= 4` | `true` |

You can combine conditions with `&&` (AND: both must be true), `||` (OR: at least one must be true), and `!` (NOT: flips true and false).

#### The if statement

```go
package main

import "fmt"

func main() {
	score := 72

	if score >= 90 {
		fmt.Println("Grade A")
	} else if score >= 70 {
		fmt.Println("Grade B")
	} else {
		fmt.Println("Keep practicing")
	}
}
```

How it runs: Go checks the first condition. If it is `true`, it runs the block inside the curly brackets and skips everything else. If it is `false`, it tries the next `else if`. If none are true, the final `else` block runs. Here `72 >= 90` is false, `72 >= 70` is true, so it prints `Grade B`.

Rules to remember:
- The condition has no round brackets around it (write `if x > 3 {`, not `if (x > 3) {`).
- The curly brackets are always required, even for one line.
- The opening `{` must be on the same line as `if`.
- The condition must be a real `bool`. In Go, `if 1 {` is an error. Numbers are not "truthy".

A **block** is a group of statements inside curly brackets. Blocks matter because of **scope**, described below.

#### The switch statement

When you compare one value against many possibilities, a `switch` is tidier than a long chain of `else if`:

```go
package main

import "fmt"

func main() {
	day := "Sat"

	switch day {
	case "Sat", "Sun": // several values can share one case
		fmt.Println("Weekend")
	case "Mon":
		fmt.Println("Back to work")
	default: // runs when nothing else matched
		fmt.Println("Weekday")
	}
}
```

Go runs only the matching case and then leaves the `switch` (some languages require a `break` here. Go does not).

#### Loops: doing something many times

A **loop** repeats a block of statements. Go has only one loop keyword, `for`, but it is used in a few shapes.

**Shape 1: counting.** Three parts separated by semicolons: where to start, when to keep going, and what to do after each round.

```go
package main

import "fmt"

func main() {
	sum := 0
	for i := 1; i <= 5; i++ { // start at 1, continue while i <= 5, add 1 each time
		sum += i
	}
	fmt.Println(sum) // 15, because 1+2+3+4+5
}
```

Read `for i := 1; i <= 5; i++` as: "set `i` to 1. While `i` is at most 5, run the body, then add 1 to `i`." One pass through the body is called an **iteration**.

**Shape 2: while-style.** Only a condition, like "keep going until I say stop":

```go
n := 100
for n > 1 {
	n = n / 2
}
```

**Shape 3: forever.** No condition. Use `break` to leave:

```go
for {
	// ... do work ...
	break // leave the loop now
}
```

`break` leaves the loop completely. `continue` skips the rest of this iteration and goes to the next one.

**Shape 4: range.** Visit every item of a collection (slice, array, map, string):

```go
package main

import "fmt"

func main() {
	fruits := []string{"apple", "banana", "cherry"}

	for index, fruit := range fruits {
		fmt.Println(index, fruit)
	}

	for _, fruit := range fruits { // _ means "I do not need the index"
		fmt.Println(fruit)
	}

	for i := range 3 { // Go 1.22+: count 0, 1, 2
		fmt.Println("round", i)
	}
}
```

The underscore `_` is the **blank identifier**. Go forbids unused variables, so when you do not need a value, you assign it to `_`.

**Loops inside loops** are called **nested loops**. The inner loop runs completely for every iteration of the outer one:

```go
for row := 1; row <= 3; row++ {
	for col := 1; col <= 3; col++ {
		fmt.Print(row*col, "\t")
	}
	fmt.Println()
}
```

This prints a 3 by 3 multiplication table (rows 1 2 3, then 2 4 6, then 3 6 9).

**Infinite loops.** If the condition never becomes false, the program never stops. In a terminal, press Ctrl+C. Beginners often write `for i := 0; i < 10; { ... }` and forget to change `i`. Servers use deliberate infinite loops, for example "wait for the next request, forever".

**Off-by-one errors** are the most common loop bug: running one time too many or too few. Remember that indexes start at 0, so a slice with 3 items has indexes 0, 1, 2, and a loop `i < len(items)` visits exactly those.

#### Scope: where a variable can be seen

A variable exists only inside the **block** (the curly brackets) where it was created, and in blocks inside it. Outside, it does not exist. This is called its **scope**. It keeps names from colliding and keeps variables from living longer than needed.

```go
package main

import "fmt"

func main() {
	total := 0 // visible in all of main

	for i := 1; i <= 3; i++ {
		square := i * i // visible only inside this loop body
		total += square
	}

	fmt.Println(total) // 14
	// fmt.Println(square) // compile error: undefined: square
	// fmt.Println(i)      // compile error: undefined: i
}
```

**Shadowing** happens when you create a new variable with the same name as an outer one. The inner one hides the outer one inside its block, which confuses beginners:

```go
x := 10
if true {
	x := 99 // a NEW variable also named x; the outer x is untouched
	fmt.Println(x) // 99
}
fmt.Println(x) // 10
```

To change the outer variable, use `=` (assignment) instead of `:=` (create new).

#### Why this matters

Every useful program is built from sequence, decisions, and loops. Once you can describe a task as "for each item, if it matches, do this", you can solve a huge number of problems. The rest of this chapter covers the details and the traps.

### Blocks and scope

Every pair of braces creates a block. Names declared inside a block are visible only in that block and the blocks inside it. Go also has a package block (names at file top level, shared across the package's files) and a universe block (names like `int`, `true`, `nil`, `len`, `append`).

### Shadowing

If you declare a name in an inner block that already exists in an outer block, the inner one **shadows** the outer one. It is a different variable that happens to have the same name.

```go
package main

import "fmt"

func main() {
	x := 10
	if x > 5 {
		x := 5 // new variable, shadows the outer x
		fmt.Println("inner", x)
	}
	fmt.Println("outer", x) // still 10
}
```

The most harmful form is shadowing `err`:

```go
var err error
if cond {
	result, err := compute() // new err! the outer err stays nil
	_ = result
	_ = err
}
return err // always nil here
```

Use `=` instead of `:=` when you mean to assign an existing variable. Be careful with the names `true`, `nil`, `len`, and package names such as `fmt`. Go allows you to shadow them, and it is almost never a good idea.

### if

```go
package main

import (
	"fmt"
	"strconv"
)

func main() {
	if n, err := strconv.Atoi("42"); err != nil {
		fmt.Println("bad number:", err)
	} else if n > 40 {
		fmt.Println("big", n)
	} else {
		fmt.Println("small", n)
	}
	// n and err are not visible here
}
```

The optional first statement (`n, err := ...;`) keeps variables scoped to the `if` chain. Conditions need no parentheses, and braces are always required.

### for: the only loop keyword

Go has one loop keyword with four forms.

```go
package main

import "fmt"

func main() {
	// 1. complete (C style)
	for i := 0; i < 3; i++ {
		fmt.Println("c-style", i)
	}

	// 2. condition only (like while)
	n := 3
	for n > 0 {
		n--
	}

	// 3. infinite, exit with break or return
	for {
		n++
		if n > 2 {
			break
		}
	}

	// 4. for-range
	nums := []int{10, 20, 30}
	for i, v := range nums {
		fmt.Println(i, v)
	}
	for i := range 3 { // range over an integer: Go 1.22+
		fmt.Println("count", i)
	}
}
```

What `range` gives you depends on what you range over:
- slice or array: index and a **copy** of the element
- string: byte offset and rune
- map: key and value, in random order
- channel: values until the channel is closed (one variable only)
- integer (Go 1.22): `0` up to `n-1`
- function (Go 1.23): values produced by an iterator function (see Chapter 37)

Because `v` is a copy, changing it does not change the slice. Use the index:

```go
for i := range nums {
	nums[i] *= 2
}
```

### The loop variable change in Go 1.22

Before Go 1.22 a `for` loop created one variable shared by all iterations. Closures and goroutines started in the loop all saw the same variable and often printed the last value. Since Go 1.22, each iteration gets its own copy.

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var wg sync.WaitGroup
	for i := 0; i < 3; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			fmt.Println(i) // each goroutine sees its own i in Go 1.22+
		}()
	}
	wg.Wait()
}
```

This new behavior applies only to modules whose `go.mod` says `go 1.22` or later. In older modules, copy the variable with `i := i` before starting the closure or pass it as an argument. Knowing both behaviors matters when you maintain older code.

### Labels, break, and continue

`break` leaves the innermost `for`, `switch`, or `select`. `continue` jumps to the next iteration. To affect an outer loop, label it:

```go
package main

import "fmt"

func main() {
outer:
	for i := 0; i < 3; i++ {
		for j := 0; j < 3; j++ {
			if j == 2 {
				continue outer
			}
			if i == 2 {
				break outer
			}
			fmt.Println(i, j)
		}
	}
}
```

### switch

```go
package main

import "fmt"

func describe(n int) string {
	switch {
	case n < 0:
		return "negative"
	case n == 0:
		return "zero"
	case n < 10:
		return "small"
	default:
		return "large"
	}
}

func main() {
	switch day := "sat"; day {
	case "sat", "sun": // multiple values in one case
		fmt.Println("weekend")
	default:
		fmt.Println("weekday")
	}
	fmt.Println(describe(5))
}
```

- Cases do not fall through. There is no need for `break` at the end of a case.
- The `fallthrough` keyword exists but is rarely a good idea.
- A switch with no expression (a "blank switch") replaces long `if` / `else if` chains.
- A `break` inside a `switch` inside a `for` only exits the switch. Use a label to exit the loop.
- Type switches (`switch v := x.(type)`) are covered in Chapter 7.

### goto

`goto` exists, with strict rules (it cannot jump over variable declarations or into blocks). You will almost never need it.

### Choosing the right loop
- Use `for ... range` for slices, strings, maps, and channels.
- Use the complete form when you need custom stepping.
- Use `for cond` when a condition drives the loop.
- Use `for {}` with `break` or `return` for servers and event loops.

### Common mistakes
- Shadowing `err` and silently losing an error.
- Modifying the range variable and expecting the slice to change.
- Starting goroutines in loops on pre-1.22 modules without copying the loop variable.
- Using `break` in a `switch` inside a loop and expecting it to leave the loop.
- Adding or deleting map entries during iteration and relying on the result.

### Best practices
- Keep the happy path unindented: handle errors with early `return` and avoid deep `else` nesting.
- Put variables in the smallest scope that works.
- Run `go vet` regularly; extra analyzers can report shadowing if you enable them.

### Exercises
1. [easy] Print the numbers 1 to 100, with "Fizz", "Buzz", or "FizzBuzz" as usual.
2. [easy] Find the largest value in a slice without using a helper package.
3. [medium] Write a program that finds all prime numbers below 1000.
4. [medium] Use a labeled break to find the first pair `(i, j)` in a grid with `i*j == 42`.
5. [hard] Reproduce the shadowed-`err` bug, then fix it two ways.

### Mini challenge
Write a number-guessing game that uses a loop, a `switch`, and reads input with `bufio.Scanner`.

### Go deeper
Learning Go chapter 4 (and the "for-range value is a copy" discussion); Go Standard Library Cookbook chapter 1.

***

## Chapter 5: Functions, Closures, and defer

[Back to the table of contents](#table-of-contents)

### What you will learn
- Declaring functions and returning multiple values
- Variadic parameters, named returns, and optional parameters by design
- Functions as values and closures
- `defer`, and why Go is "call by value"
- The functional options pattern

### Start here: functions from scratch

#### What is a function, and why do we need them?

A **function** is a named, reusable group of statements. You write it once, give it a name, and **call** it whenever you need it. Think of a vending machine: you put in something (money and a choice), it does some work inside, and it gives something back (a snack). You do not need to know the machinery to use it.

Functions solve four problems:
1. **Repetition.** Without functions you would copy and paste the same code in many places, and every bug fix would have to be repeated in each copy.
2. **Naming.** A good function name like `calculateTax` explains what is happening, so the reader does not have to decode the steps.
3. **Size.** Big problems become small named pieces that you can think about one at a time.
4. **Testing.** A small function with clear inputs and outputs is easy to test.

You have already used functions: `fmt.Println` and `main` are both functions.

#### The anatomy of a function

```go
package main

import "fmt"

func add(a int, b int) int {
	return a + b
}

func main() {
	result := add(3, 4)
	fmt.Println(result) // 7
}
```

Let us name each part of `func add(a int, b int) int { ... }`:

- `func` is the keyword that starts a function.
- `add` is the function's **name**. Pick a verb or a clear noun.
- `(a int, b int)` is the **parameter list**. **Parameters** are the inputs, like blanks to be filled in. Each has a name and a type. When two neighbors share a type, you can write `(a, b int)`.
- `int` after the brackets is the **return type**: what kind of value the function gives back.
- `return a + b` sends a value back to whoever called the function and ends the function.

When you write `add(3, 4)`, the values 3 and 4 are the **arguments** (the actual values passed in). People mix up the words, but the idea is: parameters are the names in the definition, arguments are the values in the call.

A function with nothing to return simply has no return type, like `main`. A function with no parameters has empty brackets.

#### Returning more than one value

Go functions can return several values at once. This is very common, especially to return a result together with a possible error:

```go
package main

import (
	"errors"
	"fmt"
)

func divide(a, b float64) (float64, error) {
	if b == 0 {
		return 0, errors.New("cannot divide by zero")
	}
	return a / b, nil
}

func main() {
	result, err := divide(10, 4)
	if err != nil {
		fmt.Println("problem:", err)
		return
	}
	fmt.Println(result) // 2.5

	_, err = divide(1, 0) // _ throws away the first result
	fmt.Println(err)      // cannot divide by zero
}
```

`error` is a built-in type that describes a problem. `nil` means "nothing", so returning `nil` as the error means "no problem". The caller checks `if err != nil`. Chapter 9 explains this style fully.

#### What happens when you call a function

When a function is called, the computer sets aside a fresh area of memory for that call, holding the parameters and the variables created inside. When the function returns, that area is released and those variables are gone. This is why a variable created inside a function cannot be used outside it.

Functions can call other functions. Each call gets its own area, stacked on top of the previous one. This pile is called the **call stack**. (If a function calls itself forever, the stack runs out of room and the program crashes with a "stack overflow".)

#### Arguments are copied

When you pass a value to a function, the function receives a **copy**. If the function changes its parameter, the caller's variable is not affected:

```go
package main

import "fmt"

func addOne(n int) {
	n = n + 1 // changes only this function's own copy
	fmt.Println("inside:", n)
}

func main() {
	x := 5
	addOne(x)
	fmt.Println("outside:", x)
}
```

This prints `inside: 6` and then `outside: 5`. This is called **passing by value**. If you want a function to change the caller's variable, you pass a **pointer** to it (Chapter 6), or, usually better, you return the new value: `x = addOne(x)`.

#### Functions are values too

In Go, a function can be stored in a variable, passed to another function, and returned from a function. This is a powerful idea called **first-class functions**.

```go
package main

import "fmt"

func applyTwice(f func(int) int, x int) int {
	return f(f(x))
}

func double(n int) int { return n * 2 }

func main() {
	fmt.Println(applyTwice(double, 3)) // double(double(3)) = 12

	square := func(n int) int { return n * n } // an anonymous function stored in a variable
	fmt.Println(applyTwice(square, 3))         // square(square(3)) = 81
}
```

The type `func(int) int` means "a function that takes an int and returns an int". A function without a name, like the one assigned to `square`, is an **anonymous function** (or **function literal**).

#### Closures: functions that remember

An anonymous function can use variables from the place where it was created, and it **keeps them alive** even after that place is finished. This is called a **closure**. Imagine a function that carries a small backpack with the variables it needs.

```go
package main

import "fmt"

func newCounter() func() int {
	count := 0 // lives on because the returned function uses it
	return func() int {
		count++
		return count
	}
}

func main() {
	a := newCounter()
	fmt.Println(a(), a(), a()) // 1 2 3

	b := newCounter() // a separate counter with its own count
	fmt.Println(b())  // 1
}
```

Each call to `newCounter` creates a new `count`, and the function it returns remembers its own one. Closures are used for callbacks, middleware, and configuration options later in the book.

#### defer: do this later, when leaving

Sometimes you open something and must remember to close it: a file, a network connection. If you forget, resources leak. `defer` schedules a function call to run **when the surrounding function ends**, whichever way it ends, so the cleanup sits right next to the setup:

```go
package main

import "fmt"

func main() {
	fmt.Println("start")
	defer fmt.Println("cleanup runs last")
	fmt.Println("middle")
}
```

Output: `start`, `middle`, `cleanup runs last`. If several `defer` statements exist, they run in reverse order (the last one deferred runs first).

#### Recursion: a function that calls itself

A function may call itself to solve a smaller version of the same problem. The classic example is the factorial (5 factorial is 5 times 4 times 3 times 2 times 1):

```go
func factorial(n int) int {
	if n <= 1 { // the base case: stops the recursion
		return 1
	}
	return n * factorial(n-1) // the recursive case: a smaller problem
}
```

Every recursive function needs a **base case** that stops it, or it calls itself forever. For simple counting, a loop is usually clearer and cheaper than recursion. Recursion shines for tree-shaped data like folders inside folders.

#### When to write a function

Create a function when you notice the same steps twice, when a block of code deserves a name that explains it, or when a function grows beyond one screen. Keep each function focused on **one job**. A good test: can you describe what it does in one short sentence without using the word "and"?

### Declaring functions

```go
package main

import (
	"errors"
	"fmt"
)

func add(a, b int) int { return a + b }

func divide(a, b float64) (float64, error) {
	if b == 0 {
		return 0, errors.New("divide by zero")
	}
	return a / b, nil
}

func main() {
	fmt.Println(add(2, 3))
	q, err := divide(10, 4)
	if err != nil {
		fmt.Println("error:", err)
		return
	}
	fmt.Println(q)
}
```

Go functions can return several values. The convention is that the last value is an `error`, and callers check it right away. This is the heart of Go's error style (Chapter 9). If you really do not need a value, assign it to the blank identifier: `_, err := f()`.

Go has no default parameter values and no function overloading. If you need options, pass a struct or use functional options (below).

### Variadic parameters

```go
func sum(nums ...int) int {
	total := 0
	for _, n := range nums {
		total += n
	}
	return total
}

// sum(1, 2, 3)   sum()   sum(slice...)
```

Inside the function, `nums` is a slice. To pass an existing slice, add `...` after it.

### Named return values

You can name results. They start at their zero values and act like local variables.

```go
func parse(s string) (n int, err error) {
	n, err = strconv.Atoi(s)
	return n, err // explicit return values: preferred
}
```

Named results are useful for documentation and for `defer` to modify them (see below). Avoid the bare `return` with no values. It forces the reader to scan the function to learn what is returned.

### Functions are values

A function can be assigned to a variable, stored in a map, passed as an argument, and returned.

```go
package main

import "fmt"

type Op func(int, int) int

func apply(a, b int, op Op) int { return op(a, b) }

func main() {
	ops := map[string]Op{
		"add": func(a, b int) int { return a + b },
		"mul": func(a, b int) int { return a * b },
	}
	fmt.Println(apply(3, 4, ops["add"]), apply(3, 4, ops["mul"]))
}
```

### Closures

A function literal can use variables from the scope where it was written. The function keeps those variables alive. This is a **closure**.

```go
package main

import "fmt"

func counter() func() int {
	n := 0
	return func() int {
		n++
		return n
	}
}

func main() {
	c1, c2 := counter(), counter()
	fmt.Println(c1(), c1(), c2()) // 1 2 1
}
```

Each call to `counter` creates a fresh `n`. Closures capture variables by reference, not by value, so later changes are visible to the closure.

Closures are the basis of middleware, callbacks, sort comparison functions, and the functional options pattern.

### defer

`defer` schedules a call to run when the surrounding function returns, no matter how it returns (normal return, early return, or panic).

```go
package main

import (
	"fmt"
	"os"
)

func readFirstLine(path string) (string, error) {
	f, err := os.Open(path)
	if err != nil {
		return "", err
	}
	defer f.Close() // runs when readFirstLine returns

	buf := make([]byte, 64)
	n, err := f.Read(buf)
	if err != nil {
		return "", err
	}
	return string(buf[:n]), nil
}

func main() {
	for i := 0; i < 3; i++ {
		defer fmt.Println("deferred", i) // runs last-in first-out: 2, 1, 0
	}
	_, err := readFirstLine("does-not-exist.txt")
	fmt.Println(err)
}
```

Rules:
- Deferred calls run in last-in, first-out order.
- The **arguments** of a deferred call are evaluated immediately, when the `defer` statement runs. The call itself happens later.
- A deferred closure can read and change named results. This is how you add context to an error on the way out.
- `defer` inside a loop does not run until the function ends. In a long loop that can pile up open files. Move the loop body into its own function.
- When writing to a file, `Close` can return an important error (data may only be flushed on close). Check it for writers.

### Go is call by value

Every argument is copied into the parameter. That is true for ints, structs, pointers, and slices alike.

- Changing a copied int or struct inside the function does not affect the caller.
- A pointer parameter holds a copy of the address, so changes made through it are visible to the caller.
- A map or slice parameter holds a copy of a small header that points to shared data. Changing elements is visible to the caller. Appending to a slice parameter is not, unless you return it.

```go
package main

import "fmt"

func modify(m map[string]int, s []int, n int) {
	m["a"] = 100     // visible: map shares data
	s[0] = 100       // visible: same backing array
	s = append(s, 4) // not visible: header copy was changed
	n = 100          // not visible
}

func main() {
	m := map[string]int{"a": 1}
	s := []int{1, 2, 3}
	n := 1
	modify(m, s, n)
	fmt.Println(m, s, n) // map[a:100] [100 2 3] 1
}
```

### The functional options pattern

When a constructor has many optional settings, this pattern keeps the API stable and readable.

```go
package main

import (
	"fmt"
	"time"
)

type Server struct {
	addr    string
	timeout time.Duration
	maxConn int
}

type Option func(*Server)

func WithTimeout(d time.Duration) Option { return func(s *Server) { s.timeout = d } }
func WithMaxConn(n int) Option           { return func(s *Server) { s.maxConn = n } }

func NewServer(addr string, opts ...Option) *Server {
	s := &Server{addr: addr, timeout: 30 * time.Second, maxConn: 100} // defaults
	for _, opt := range opts {
		opt(s)
	}
	return s
}

func main() {
	s := NewServer(":8080", WithTimeout(5*time.Second), WithMaxConn(10))
	fmt.Printf("%+v\n", *s)
}
```

You can add new options later without changing existing callers.

### Other function facts
- Recursion works, but Go does not guarantee tail-call optimization. Very deep recursion can grow the stack a lot, so prefer loops for large depth.
- `init()` functions run automatically when a package loads. Use them sparingly: they hide dependencies and make testing harder. Prefer explicit setup in `main`.
- Methods are functions with a receiver (Chapter 7).

### Common mistakes
- Using a bare `return` in a long function.
- Deferring in a loop and holding resources too long.
- Expecting `defer fmt.Println(x)` to print the value of `x` at function exit. It prints the value at the `defer` line.
- Forgetting that appending inside a function does not change the caller's slice header.
- Ignoring the error returned by `Close` on a file being written.

### Best practices
- Keep functions short and single-purpose.
- Return errors; do not hide them.
- Accept the narrowest input type that works (such as `io.Reader` instead of `*os.File`).
- Use `defer` right after acquiring a resource so cleanup is never forgotten.

### Exercises
1. [easy] Write `minMax(nums ...int) (min, max int)` and decide how to handle empty input.
2. [easy] Write `makeAdder(n int) func(int) int`.
3. [medium] Write a `memoize` function that wraps `func(int) int` and caches results in a map.
4. [medium] Predict the output of a function that defers three prints in a loop, then run it to check.
5. [hard] Write a `retry(attempts int, delay time.Duration, f func() error) error` function with a closure-based test.

### Mini challenge
Create a tiny command pipeline: a slice of `func(string) string` transforms (trim, lower, replace) applied in order to input lines.

### Go deeper
Learning Go chapter 5; Go Cookbook chapter 5; Go Standard Library Cookbook chapter 1 (functional options).

***

## Chapter 6: Pointers, Memory, and the Garbage Collector

[Back to the table of contents](#table-of-contents)

### What you will learn
- What pointers are and when to use them
- Why Go says "pointers are a last resort"
- Stack, heap, and escape analysis
- How the garbage collector works and how to help it

### Start here: memory, addresses, and pointers

#### A variable lives somewhere

In Chapter 0 you saw that memory is a long street of numbered boxes. When you write `age := 30`, Go reserves a box (or a few neighboring boxes) for `age` and stores 30 there. That box has an **address**, its number on the street. You normally never see addresses because you use the variable's name, but Go lets you ask for one.

The `&` operator means "the address of":

```go
package main

import "fmt"

func main() {
	age := 30
	fmt.Println(age)  // 30
	fmt.Println(&age) // an address such as 0xc000012345; it changes on each run
}
```

#### What is a pointer?

A **pointer** is a variable whose value is an address. Instead of holding a number or text, it holds "the location of another variable". An everyday comparison: a document and a shortcut to the document. If you **copy** the document, you get a second independent file. If you share a **shortcut**, both people open and edit the same file.

The type of a pointer to an `int` is written `*int`. Two operators work with pointers:

- `&x` : "give me the address of `x`" (make a pointer).
- `*p` : "go to the address stored in `p` and use the value there" (follow the pointer). This is called **dereferencing**.

```go
package main

import "fmt"

func main() {
	age := 30
	p := &age // p is a *int: it points at age

	fmt.Println(*p)  // 30: the value that p points to
	*p = 31          // change the value through the pointer
	fmt.Println(age) // 31: the original variable changed!
}
```

Because `p` points at `age`, changing `*p` changes `age`.

The star has two roles that look the same: in a **type** (`*int`) it means "pointer to int". In an **expression** (`*p`) it means "follow the pointer". The context tells you which one.

A pointer that points at nothing has the value **`nil`**. Following a `nil` pointer (`*p` when `p` is `nil`) crashes the program with a "nil pointer dereference". So check `if p != nil` when a pointer might be empty.

#### Why do we need pointers?

Remember from Chapter 5: functions receive **copies** of their arguments. That means a function cannot change your variable. A pointer solves this, because the copy of a pointer still points at the same original:

```go
package main

import "fmt"

func addOneCopy(n int)     { n++ }  // changes a copy: no effect outside
func addOnePointer(n *int) { *n++ } // changes the original through the pointer

func main() {
	x := 5
	addOneCopy(x)
	fmt.Println(x) // 5

	addOnePointer(&x)
	fmt.Println(x) // 6
}
```

Pointers are also used for:
- **Big values.** Copying a huge struct each time you pass it is wasteful. Passing a pointer copies only the address (8 bytes on a 64-bit machine).
- **Values that may be absent.** A pointer can be `nil`, which can mean "not set". For example `*int` can distinguish "age is unknown" from "age is 0".
- **Shared state.** Several parts of a program can work with the very same value.

Go is gentler than some languages: there is no pointer arithmetic (you cannot add 1 to an address and wander through memory), so many dangerous mistakes are impossible.

#### Pointers and structs

Structs (Chapter 3) are often used through pointers. Go lets you write `p.Name` instead of `(*p).Name`:

```go
package main

import "fmt"

type Player struct {
	Name  string
	Score int
}

func addPoints(p *Player, points int) {
	p.Score += points // changes the caller's Player
}

func main() {
	ana := Player{Name: "Ana"}
	addPoints(&ana, 10)
	addPoints(&ana, 5)
	fmt.Println(ana.Score) // 15

	bo := &Player{Name: "Bo"} // create a Player and get a pointer to it
	addPoints(bo, 3)
	fmt.Println(bo.Name, bo.Score) // Bo 3
}
```

The built-in `new(T)` is another way to get a pointer to a new zero value, for example `p := new(int)`.

**Rule of thumb for beginners:** use plain values by default. Use a pointer when the function must modify the original, when the value is large, or when "no value" is meaningful.

#### The stack and the heap

Go uses two regions of memory:

- The **stack** is a fast, tidy area for the local variables of function calls. When a function returns, its part of the stack is discarded automatically.
- The **heap** is a larger area for values that must **outlive** the function that created them. The heap is managed by the **garbage collector**.

You do not choose between them. The compiler decides, using a check called **escape analysis**: if a value is still needed after the function returns (for example you return a pointer to it), it "escapes" to the heap.

```go
func newPlayer() *Player {
	p := Player{Name: "Ana"} // p must survive after this function returns...
	return &p                // ...so Go puts it on the heap. This is perfectly safe in Go.
}
```

In some older languages returning the address of a local variable is a serious bug. In Go it is fine.

#### The garbage collector

In languages like C you must free memory by hand, and forgetting causes **memory leaks** while freeing too early causes crashes. Go has a **garbage collector (GC)**: a part of the runtime that periodically finds values nothing refers to anymore and frees their memory. You allocate freely and Go cleans up.

The cost is that collection takes a little time. Go's collector is designed to run mostly alongside your program with very short pauses. You can still help it by not creating needless garbage, which the main part of this chapter explains.

#### Slices, maps, and copies

Some types already contain a built-in pointer inside. When you pass a **slice** or a **map** to a function, the small header is copied, but it still points at the same data. So changing the elements inside is visible to the caller. Structs and arrays, on the other hand, are copied completely. Remembering which is which prevents many surprises.

#### Common beginner mistakes
- Forgetting `&` when a function expects a pointer (`cannot use x (variable of type int) as *int value`).
- Dereferencing a `nil` pointer.
- Using pointers everywhere "to be fast". Copying small values is cheap and pointers add work for the garbage collector.

### Pointer basics

A pointer holds the memory address of a value. `&x` gives the address of `x`; `*p` follows the pointer.

```go
package main

import "fmt"

type Counter struct{ n int }

func incr(c *Counter) { c.n++ } // pointer: changes the caller's value

func main() {
	x := 5
	p := &x
	*p = 6
	fmt.Println(x, *p) // 6 6

	var np *int
	fmt.Println(np == nil) // true; dereferencing it would panic

	c := Counter{}
	incr(&c)
	fmt.Println(c.n)

	q := new(int) // pointer to a zeroed int
	*q = 7
	fmt.Println(*q)
}
```

Go has no pointer arithmetic. A nil pointer dereference causes a panic at runtime, so check when a pointer might legitimately be nil. For struct pointers, `p.field` works as shorthand for `(*p).field`.

### When to use pointers

Pointers are a tool, not a default. Use them when:

1. **A function must modify its argument** (and returning a new value would be awkward).
2. **The struct is large** and copying it would cost more than sharing it.
3. **You must tell "absent" from "zero"**, for example an optional JSON field `*int`.
4. **The type carries state that must not be copied**, such as one holding a `sync.Mutex`.

Prefer returning values over mutating through pointers. Code that returns new values is easier to read and to test.

Performance surprise: for small values, copying is often as fast or faster than passing a pointer, and pointers create work for the garbage collector. Do not use pointers "for speed" without measuring (Chapter 35).

### Maps and slices behave like references, but are not

A map value is internally a pointer to a runtime structure, so passing it lets the callee modify the caller's map. A slice is a small header (pointer, length, capacity). Passing it lets the callee change elements. But growing or re-slicing inside the callee changes only the callee's copy of the header. Return the slice if you need the caller to see it.

### Stack and heap

Each goroutine has its own stack, which starts small and grows as needed. Variables that live only for one function call can live on the stack, which is very cheap. Variables that must outlive the function, or whose size is unknown, live on the **heap**, which is managed by the garbage collector.

You do not choose. The compiler decides using **escape analysis**. A value escapes to the heap when, for example:
- you return a pointer to a local variable,
- you store it in an interface value that the compiler cannot prove is short-lived,
- a closure that outlives the function captures it,
- it is too big for the stack, or its size is not known at compile time.

See the decisions yourself:

```
go build -gcflags='-m' ./...
```

Lines like `moved to heap: x` or `escapes to heap` tell you what escaped. Heap allocation is not a crime, but allocations in hot loops add up.

### The garbage collector

Go's collector is concurrent and non-moving. Most of its work runs alongside your program, so pauses are usually very short. It uses a mark and sweep approach: find every value reachable from the roots (stacks, globals), then free everything else. Recent Go releases have continued to improve GC performance (Chapter 37).

Two knobs matter:
- **GOGC** (default 100): the collector starts a new cycle when the heap has grown by this percent since the last one. A larger value uses more memory and less CPU. A smaller value does the reverse.
- **GOMEMLIMIT** (Go 1.19+): a soft memory limit for the whole Go runtime. It makes the collector work harder as the program nears the limit, which is very useful in containers.

You can also set them in code with `debug.SetGCPercent` and `debug.SetMemoryLimit`.

### Writing GC-friendly code

The best way to reduce GC work is to allocate less.
- Preallocate slices and maps when you know the size.
- Reuse buffers. In I/O loops, allocate one `[]byte` and reuse it for every `Read`.
- Use `strings.Builder` or `bytes.Buffer` instead of repeated string concatenation.
- Use `sync.Pool` for temporary objects that are expensive to create, knowing the pool may drop idle items at any time (Chapter 20).
- Prefer slices of structs to slices of pointers to structs when the data is small. Fewer pointers means less for the collector to scan.
- Avoid holding a tiny sub-slice of a huge array; copy the part you need.

```go
package main

import (
	"fmt"
	"io"
	"strings"
)

func countBytes(r io.Reader) (int, error) {
	buf := make([]byte, 4096) // allocated once, reused each iteration
	total := 0
	for {
		n, err := r.Read(buf)
		total += n
		if err == io.EOF {
			return total, nil
		}
		if err != nil {
			return total, err
		}
	}
}

func main() {
	n, _ := countBytes(strings.NewReader(strings.Repeat("x", 10000)))
	fmt.Println(n)
}
```

### Common mistakes
- Dereferencing a nil pointer, often from an unchecked function result.
- Using pointers everywhere "to avoid copies" and creating GC pressure.
- Copying a struct that contains a `sync.Mutex` (`go vet` warns about it).
- Returning the address of a loop variable on old Go versions.
- Forgetting that a map's `nil` value is valid for reading but not writing.

### Best practices
- Start with values. Move to pointers when you have a reason from the list above.
- Keep a type either entirely pointer-receiver or entirely value-receiver (Chapter 7).
- Profile before optimizing memory. Use `-gcflags=-m` and heap profiles to find real problems.
- In containers, set `GOMEMLIMIT` a little under the container's memory limit.

### Exercises
1. [easy] Write `swap(a, b *int)` and call it.
2. [easy] Make a struct with an optional `*string` field and print it when present and when absent.
3. [medium] Write a function that returns a pointer to a local variable. Run `-gcflags=-m` and read the report.
4. [medium] Demonstrate that appending to a slice inside a function does not change the caller's slice, then fix it.
5. [hard] Benchmark passing a 1 KB struct by value versus by pointer (use the knowledge from Chapter 35).

### Mini challenge
Write a linked list of ints with `Push`, `Pop`, and `Len` using pointers. Then write the same thing with a slice and compare which is simpler.

### Go deeper
Learning Go chapter 6; Go Cookbook chapter 19 (profiling); Go Standard Library Cookbook chapter 10 (pooling).

***

## Chapter 7: Methods, Interfaces, and Embedding

[Back to the table of contents](#table-of-contents)

### What you will learn
- Defining methods and choosing receivers
- Implicit interfaces and why they matter
- The nil interface trap
- Embedding for composition
- Type assertions and type switches

### Start here: methods, interfaces, and composition from scratch

#### Methods: functions that belong to a type

In Chapter 3 you created your own types with structs. A **method** is a function that is attached to a type, so it can work on a value of that type. Compare these two ways to compute the area of a rectangle:

```go
package main

import "fmt"

type Rectangle struct {
	Width, Height float64
}

// an ordinary function
func area(r Rectangle) float64 { return r.Width * r.Height }

// a method: note the extra (r Rectangle) BEFORE the name
func (r Rectangle) Area() float64 { return r.Width * r.Height }

func main() {
	r := Rectangle{Width: 3, Height: 4}
	fmt.Println(area(r))  // 12
	fmt.Println(r.Area()) // 12: called with a dot, like r.Width
}
```

The part `(r Rectangle)` before the method name is the **receiver**. It names the value the method works on, here `r`. You call a method with a dot after a value: `r.Area()`.

**Why methods?** They keep behavior next to the data it belongs to. `r.Area()` reads naturally, and the type's methods show everything you can do with it. If you know object-oriented languages: Go has no classes. A struct plus methods plays the same role.

You can attach methods to any type you define yourself, not only structs: `type Celsius float64` can have a method `func (c Celsius) ToFahrenheit() float64`.

#### Value receivers and pointer receivers

Remember from Chapter 5 that arguments are copied. A receiver is copied too. That gives two kinds of method:

- A **value receiver** `(r Rectangle)` receives a copy. It can read the value but changes do not stick.
- A **pointer receiver** `(r *Rectangle)` receives a pointer (Chapter 6), so it can change the original.

```go
package main

import "fmt"

type Counter struct{ n int }

func (c Counter) IncrementCopy() { c.n++ } // changes a copy: useless
func (c *Counter) Increment()    { c.n++ } // changes the original

func main() {
	c := Counter{}
	c.IncrementCopy()
	fmt.Println(c.n) // 0
	c.Increment()
	c.Increment()
	fmt.Println(c.n) // 2
}
```

Go lets you write `c.Increment()` on a normal variable and automatically passes `&c`. **Rule of thumb:** use a pointer receiver if the method changes the value or the struct is large, and use a value receiver for small, unchanging values. If a type has any pointer receiver methods, make them all pointer receivers for consistency.

#### Interfaces: describing what something can do

Suppose you have different shapes: circles, rectangles, triangles. Each has an area, but computed differently. You want to write one function that works for any shape, such as "add up the areas of these shapes".

An **interface** solves this. An interface describes **behavior**: a list of methods. It says nothing about how the data is stored. Think of an electrical plug socket: it only cares that the plug has the right shape, not whether it belongs to a lamp or a kettle.

```go
package main

import (
	"fmt"
	"math"
)

// Shape describes anything that can report its area.
type Shape interface {
	Area() float64
}

type Rectangle struct{ Width, Height float64 }
type Circle struct{ Radius float64 }

func (r Rectangle) Area() float64 { return r.Width * r.Height }
func (c Circle) Area() float64    { return math.Pi * c.Radius * c.Radius }

// totalArea works with ANY value that has an Area method.
func totalArea(shapes []Shape) float64 {
	total := 0.0
	for _, s := range shapes {
		total += s.Area()
	}
	return total
}

func main() {
	shapes := []Shape{
		Rectangle{Width: 3, Height: 4},
		Circle{Radius: 1},
	}
	fmt.Printf("%.2f\n", totalArea(shapes)) // 15.14
}
```

The magic: `Rectangle` and `Circle` never say "I implement Shape". In Go, a type satisfies an interface **automatically** if it has all the methods the interface lists. This is called **implicit** satisfaction. Using different types through the same interface is called **polymorphism** (Greek for "many forms").

Why this is valuable:
- You write `totalArea` once, and it works for shapes that have not been invented yet.
- In tests you can pass a simple fake that has the same methods.
- A function that takes an interface says exactly what it needs from its input, and nothing more.

Interfaces in Go are usually **small**, with one or two methods. Famous ones in the standard library are `io.Reader` (anything you can read bytes from), `io.Writer` (anything you can write bytes to), `error` (anything that has an `Error() string` method), and `fmt.Stringer` (anything that can describe itself as text). `Stringer` is a good first example. If your type has a method `String() string`, then `fmt.Println` uses it automatically:

```go
type Temperature float64

func (t Temperature) String() string { return fmt.Sprintf("%.1f degrees", float64(t)) }

// fmt.Println(Temperature(21.5)) prints: 21.5 degrees
```

#### The empty interface and type assertions

The interface `any` (also written `interface{}`) lists no methods, so **every** type satisfies it. A variable of type `any` can hold anything. That is flexible, but you lose type information, and to use the value you must find out what it really is:

```go
package main

import "fmt"

func describe(v any) {
	switch x := v.(type) { // a TYPE SWITCH: branch on the real type
	case int:
		fmt.Println("an int:", x+1)
	case string:
		fmt.Println("a string of length", len(x))
	default:
		fmt.Printf("something else: %T\n", x)
	}
}

func main() {
	describe(41)
	describe("hello")
	describe(3.5)

	var thing any = "go"
	s, ok := thing.(string) // a TYPE ASSERTION: "I believe this is a string"
	fmt.Println(s, ok)      // go true
}
```

Use `any` sparingly. If you can name the behavior you need, write an interface for it, which keeps the compiler on your side.

#### Embedding: building types from other types

Languages with classes often use **inheritance** ("a Dog is an Animal"). Go prefers **composition**: you build a bigger type by including smaller ones ("a Car has an Engine"). In Go you can write a type inside a struct **without giving it a field name**. This is **embedding**, and the embedded type's fields and methods become available on the outer type directly:

```go
package main

import "fmt"

type Engine struct{ Horsepower int }

func (e Engine) Start() string { return fmt.Sprintf("engine with %d hp started", e.Horsepower) }

type Car struct {
	Engine // embedded: no field name
	Brand  string
}

func main() {
	c := Car{Engine: Engine{Horsepower: 150}, Brand: "Acme"}
	fmt.Println(c.Horsepower) // 150: promoted from Engine
	fmt.Println(c.Start())    // the Engine's method, called on the Car
}
```

This is not inheritance: a `Car` is not an `Engine`, you cannot pass a `Car` where an `Engine` is required. It is a convenient way to reuse code.

#### Summary: which tool when?
- **Struct:** group related data.
- **Method:** attach behavior to your type.
- **Interface:** accept "anything that can do X" in a function.
- **Embedding:** reuse another type's fields and methods inside a new type.

### Types and methods

You can attach methods to any named type you define in your package: structs, slices, maps, functions, and basic types.

```go
package main

import (
	"fmt"
	"math"
)

type Circle struct{ Radius float64 }

func (c Circle) Area() float64 { return math.Pi * c.Radius * c.Radius }

func (c *Circle) Grow(f float64) { c.Radius *= f }

type Celsius float64

func (c Celsius) ToF() float64 { return float64(c)*9/5 + 32 }

func main() {
	c := Circle{Radius: 2}
	c.Grow(1.5) // Go takes &c automatically because c is addressable
	fmt.Printf("%.2f\n", c.Area())
	fmt.Println(Celsius(100).ToF())
}
```

### Pointer receivers and value receivers

- Use a **pointer receiver** (`func (c *Circle)`) when the method modifies the receiver, when the type is large, or when the type contains something that must not be copied (like a mutex).
- Use a **value receiver** for small, immutable-style types.
- Do not mix both on the same type unless you have a strong reason. Pick one style per type.

The **method set** rules decide which interfaces a type satisfies:
- Type `T` has only the value-receiver methods.
- Type `*T` has both the value-receiver and the pointer-receiver methods.

So if `Grow` has a pointer receiver, only `*Circle` (not `Circle`) satisfies an interface that includes `Grow`.

Methods should handle `nil` receivers when that makes sense (for example, a nil `*Node` representing an empty tree). Document the behavior.

### Methods are just functions

A method value binds a receiver: `f := c.Area`. A method expression names the type: `g := Circle.Area` and calls it as `g(c)`. Both are legal and occasionally handy for callbacks.

### Defining a type is not inheritance

`type MyInt int` creates a new type with the same underlying type, but it does not inherit `int`'s methods and is not interchangeable with it. Go has no class inheritance. It uses composition and interfaces instead.

### Interfaces

An interface lists method signatures. A type satisfies an interface **implicitly** by having those methods. There is no `implements` keyword.

```go
package main

import "fmt"

type Shape interface {
	Area() float64
	Perimeter() float64
}

type Rect struct{ W, H float64 }

func (r Rect) Area() float64      { return r.W * r.H }
func (r Rect) Perimeter() float64 { return 2 * (r.W + r.H) }

type Square struct{ Side float64 }

func (s Square) Area() float64      { return s.Side * s.Side }
func (s Square) Perimeter() float64 { return 4 * s.Side }

// compile-time check that Rect satisfies Shape
var _ Shape = Rect{}

func describe(s Shape) {
	fmt.Printf("%T area=%.1f perimeter=%.1f\n", s, s.Area(), s.Perimeter())
}

func main() {
	for _, s := range []Shape{Rect{3, 4}, Square{2}} {
		describe(s)
	}
}
```

Why implicit interfaces are powerful:
- The package that **uses** a behavior defines the interface, not the package that provides it. A consumer can declare a tiny interface covering exactly the two methods it needs.
- This removes dependency cycles and makes substituting test doubles easy (Chapter 34).

The standard library is full of small interfaces: `io.Reader` (one `Read` method), `io.Writer`, `fmt.Stringer`, `error`, `sort.Interface`, `http.Handler`. Small interfaces compose well. Aim for one to three methods.

### Accept interfaces, return structs

A widely used guideline: functions should take interface parameters (flexible for callers) and return concrete types (clear for callers, and callers can define their own interfaces). Do not return an interface just in case.

### Interface values and the nil trap

An interface value holds two things: a dynamic type and a dynamic value. It is `nil` only when both are absent.

```go
package main

import "fmt"

type MyErr struct{}

func (*MyErr) Error() string { return "my error" }

func mayFail(fail bool) error {
	var e *MyErr // nil pointer of type *MyErr
	if fail {
		e = &MyErr{}
	}
	return e // BUG: returns a non-nil error holding a nil pointer
}

func mayFailFixed(fail bool) error {
	if fail {
		return &MyErr{}
	}
	return nil // return a literal nil
}

func main() {
	fmt.Println(mayFail(false) == nil)      // false: surprising
	fmt.Println(mayFailFixed(false) == nil) // true
}
```

Rule: when a function returns an interface type, return the literal `nil`, never a typed nil pointer variable.

Also note that comparing two interface values with `==` panics at runtime if the shared dynamic type is not comparable (for example, two interfaces both holding slices).

### The empty interface and type assertions

`any` (an alias for `interface{}`) can hold any value, but it says nothing about behavior. Use it only when you truly must, such as in generic containers written before generics or in encoders. Prefer real types or generics (Chapter 8).

To get the concrete value back, use a **type assertion** or a **type switch**:

```go
package main

import "fmt"

func kind(v any) string {
	switch x := v.(type) {
	case nil:
		return "nil"
	case int:
		return fmt.Sprintf("int %d", x)
	case string:
		return "string " + x
	case fmt.Stringer:
		return "stringer " + x.String()
	case error:
		return "error " + x.Error()
	default:
		return fmt.Sprintf("other %T", x)
	}
}

func main() {
	var v any = "hi"
	s, ok := v.(string) // comma-ok form never panics
	fmt.Println(s, ok)
	n, ok := v.(int)
	fmt.Println(n, ok) // 0 false

	fmt.Println(kind(3), kind("x"), kind(nil), kind(2.5))
}
```

A single-value assertion `v.(int)` panics if the type is wrong. Prefer the comma-ok form. Use assertions and type switches sparingly. They are most useful for optional capabilities, such as checking whether a `Writer` also implements `Flusher`.

### Function types as a bridge to interfaces

A function type can have methods. `http.HandlerFunc` turns an ordinary function into an `http.Handler`:

```go
type HandlerFunc func(w http.ResponseWriter, r *http.Request)

func (f HandlerFunc) ServeHTTP(w http.ResponseWriter, r *http.Request) { f(w, r) }
```

This pattern lets simple cases be a plain function while complex cases use a struct, and both work with the same API.

### Embedding

Embedding places one type inside another without a field name. The embedded type's fields and methods are **promoted** to the outer type.

```go
package main

import "fmt"

type Animal struct{ Name string }

func (a Animal) Speak() string { return a.Name + " makes a sound" }

type Dog struct {
	Animal // embedded
	Breed  string
}

func (d Dog) Speak() string { return d.Name + " barks" } // outer method wins

func main() {
	d := Dog{Animal{"Rex"}, "lab"}
	fmt.Println(d.Name)           // promoted field
	fmt.Println(d.Speak())        // Dog's own method
	fmt.Println(d.Animal.Speak()) // explicit access to the embedded one
}
```

Embedding is **not inheritance**. A `Dog` is not an `Animal`; you cannot pass a `Dog` where an `Animal` is required. If `Animal.Describe()` called `a.Speak()`, it would call `Animal`'s version, never `Dog`'s. Use embedding to reuse behavior; use interfaces for polymorphism.

You can embed interfaces in structs and interfaces in interfaces. For example, `io.ReadWriter` embeds `io.Reader` and `io.Writer`.

### Dependency injection with interfaces

```go
package main

import "fmt"

type Logger interface{ Log(msg string) }

type ConsoleLogger struct{}

func (ConsoleLogger) Log(msg string) { fmt.Println("LOG:", msg) }

type Service struct{ log Logger }

func NewService(l Logger) *Service { return &Service{log: l} }

func (s *Service) Run() { s.log.Log("service running") }

func main() {
	NewService(ConsoleLogger{}).Run()
}
```

In tests you pass a fake logger that records messages. No framework is needed.

### Common mistakes
- Returning a typed nil pointer as an interface and getting a non-nil error.
- Making huge interfaces that are hard to satisfy or fake.
- Defining the interface next to the implementation instead of where it is used.
- Treating embedding as inheritance.
- Using `any` when a real type or generic would do.
- Mixing pointer and value receivers on one type.

### Best practices
- Keep interfaces small and define them in the consumer package.
- Return concrete types; accept interfaces.
- Add `var _ Iface = (*Impl)(nil)` to get compile-time checks.
- Name one-method interfaces with an "-er" suffix (`Reader`, `Closer`).

### Exercises
1. [easy] Define a `Shape` interface and three implementations. Compute the total area of a slice of shapes.
2. [easy] Give a `Weekday` type a `String()` method and print it with `fmt.Println`.
3. [medium] Reproduce the nil interface trap, then write a test that catches it.
4. [medium] Write a `Stack` type with `Push`, `Pop`, and `Peek` using pointer receivers.
5. [hard] Write a `LoggingWriter` that wraps an `io.Writer`, counts bytes, and satisfies `io.Writer`.
6. [hard] Demonstrate that embedding is not inheritance with an example where the outer type overrides a method but the embedded type's other method still calls the original.

### Mini challenge
Build a plugin-style "notifier" system: an interface `Notifier` with `Notify(msg string) error`, implementations for console and file, and a `MultiNotifier` that fans out to several.

### Go deeper
Learning Go chapter 7; Go Cookbook chapter 12 (structs and interfaces).

***
## Chapter 8: Generics

[Back to the table of contents](#table-of-contents)

### What you will learn
- Why generics exist and when to use them
- Type parameters, constraints, and type inference
- Generic types such as `Stack[T]` and `Set[T]`
- What generics cannot do, and how to stay idiomatic

### Start here: generics from scratch

#### The problem generics solve

Imagine you need a function that returns the larger of two numbers. For `int` you write:

```go
func maxInt(a, b int) int {
	if a > b {
		return a
	}
	return b
}
```

Next week you need the same for `float64`, then for `string`. You would copy the function and change the type each time: `maxFloat`, `maxString`. The logic is identical, only the type differs. Copy and paste code is a bug factory, because each fix must be repeated in every copy.

Before Go 1.18 the workaround was `any` (the type that accepts everything), but then the compiler stops checking types and you must convert the value back, with a chance of a crash at runtime.

**Generics** let you write the function once with a **placeholder for the type**. The placeholder is called a **type parameter**. The compiler checks everything and creates the right version for each type you use.

```go
package main

import (
	"cmp"
	"fmt"
)

// T is a placeholder for "some type". cmp.Ordered limits T to types that can be compared with < and >.
func Max[T cmp.Ordered](a, b T) T {
	if a > b {
		return a
	}
	return b
}

func main() {
	fmt.Println(Max(3, 7))            // 7: T is int
	fmt.Println(Max(2.5, 1.5))        // 2.5: T is float64
	fmt.Println(Max("apple", "pear")) // pear: T is string
}
```

Read `func Max[T cmp.Ordered](a, b T) T` as: "Max works for any type T, as long as T can be ordered. It takes two values of type T and returns a T."

- The square brackets `[T cmp.Ordered]` are the **type parameter list**.
- `T` is the name of the placeholder (by tradition a single capital letter such as `T`, `K`, `V`).
- `cmp.Ordered` is a **constraint**: it states which types are allowed, here numbers and strings, because those are the types where `>` makes sense. You cannot use `>` on a struct, so the compiler rejects `Max(somePerson, otherPerson)` with a clear message.
- When you call `Max(3, 7)`, Go works out that `T` is `int` from the arguments. This is **type inference**. You can also write it out: `Max[int](3, 7)`.

#### Common constraints
- `any`: no restriction (T may be anything, but then you can only do things that work on every type, like storing and passing).
- `comparable`: T supports `==` and `!=`. Required for map keys.
- `cmp.Ordered`: T supports `<`, `<=`, `>`, `>=`.
- Your own: `type Number interface{ ~int | ~float64 }` means "any type whose underlying type is int or float64". The `~` includes your own types such as `type Score int`.

#### Generic types

Types can have type parameters as well. A **stack** (last in, first out, like a pile of plates) is a classic example, and it works for any element type:

```go
package main

import "fmt"

type Stack[T any] struct {
	items []T
}

func (s *Stack[T]) Push(item T) { s.items = append(s.items, item) }

func (s *Stack[T]) Pop() (T, bool) {
	var zero T // the zero value of whatever T is
	if len(s.items) == 0 {
		return zero, false
	}
	last := s.items[len(s.items)-1]
	s.items = s.items[:len(s.items)-1]
	return last, true
}

func main() {
	var numbers Stack[int]
	numbers.Push(1)
	numbers.Push(2)
	n, _ := numbers.Pop()
	fmt.Println(n) // 2

	var words Stack[string]
	words.Push("hello")
	w, _ := words.Pop()
	fmt.Println(w) // hello
}
```

`Stack[int]` and `Stack[string]` are two different types made from one definition. The compiler rejects `numbers.Push("oops")`.

#### Generic helper functions on slices

Functions like "transform every item" are natural fits:

```go
package main

import "fmt"

// Map applies f to every item and returns the new list. T is the input type, U the output type.
func Map[T, U any](items []T, f func(T) U) []U {
	result := make([]U, 0, len(items))
	for _, item := range items {
		result = append(result, f(item))
	}
	return result
}

func main() {
	nums := []int{1, 2, 3}
	doubled := Map(nums, func(n int) int { return n * 2 })
	labels := Map(nums, func(n int) string { return fmt.Sprintf("#%d", n) })
	fmt.Println(doubled, labels) // [2 4 6] [#1 #2 #3]
}
```

#### When should you use generics?

**Use them** for:
- Containers that hold any type (stack, queue, set, cache).
- Functions that work on slices or maps of any element type.
- Removing real, repeated code.

**Do not use them** when:
- You have only one concrete type. Write plain code first.
- An interface already expresses what you need (behavior, not "any type").
- It makes the code harder to read.

The standard library already offers generic helpers in `slices`, `maps`, and `cmp`, so check there before writing your own.

### The problem generics solve

Before Go 1.18, code that worked on many types either repeated itself once per type, or used `any` and lost type safety. Generics let you write one function or type that works on a family of types, while the compiler still checks everything.

### Type parameters and constraints

A type parameter list goes in square brackets after the function name. Each parameter has a **constraint** that says what operations are allowed.

```go
package main

import (
	"cmp"
	"fmt"
)

type Number interface {
	~int | ~int64 | ~float64 // a type set; ~ means "any type with this underlying type"
}

func Sum[T Number](xs []T) T {
	var total T // zero value of T
	for _, x := range xs {
		total += x
	}
	return total
}

func MaxOf[T cmp.Ordered](a, b T) T {
	if a > b {
		return a
	}
	return b
}

type Score int

func main() {
	fmt.Println(Sum([]int{1, 2, 3}))      // T inferred as int
	fmt.Println(Sum([]float64{1.5, 2.5})) // 4
	fmt.Println(Sum([]Score{10, 20}))     // works because of ~int
	fmt.Println(MaxOf("apple", "pear"))   // strings are ordered too
	fmt.Println(MaxOf[float64](3, 2.5))   // explicit instantiation
}
```

Built-in and standard constraints:
- `any`: no restriction (alias for `interface{}`).
- `comparable`: types that support `==` and `!=`. Needed for map keys.
- `cmp.Ordered`: all types that support `<`, `<=`, `>`, `>=` (integers, floats, strings).

You can build your own constraint from methods, type sets, or both.

### Generic functions that abstract algorithms

Functions such as `Map`, `Filter`, and `Reduce` are the classic examples:

```go
package main

import "fmt"

func Map[T, U any](xs []T, f func(T) U) []U {
	out := make([]U, 0, len(xs))
	for _, x := range xs {
		out = append(out, f(x))
	}
	return out
}

func Filter[T any](xs []T, keep func(T) bool) []T {
	var out []T
	for _, x := range xs {
		if keep(x) {
			out = append(out, x)
		}
	}
	return out
}

func Reduce[T, A any](xs []T, init A, f func(A, T) A) A {
	acc := init
	for _, x := range xs {
		acc = f(acc, x)
	}
	return acc
}

func main() {
	nums := []int{1, 2, 3, 4, 5, 6}
	evens := Filter(nums, func(n int) bool { return n%2 == 0 })
	squares := Map(evens, func(n int) int { return n * n })
	total := Reduce(squares, 0, func(a, n int) int { return a + n })
	fmt.Println(evens, squares, total) // [2 4 6] [4 16 36] 56
}
```

### Generic types

```go
package main

import "fmt"

type Stack[T any] struct{ items []T }

func (s *Stack[T]) Push(v T) { s.items = append(s.items, v) }

func (s *Stack[T]) Pop() (T, bool) {
	var zero T
	if len(s.items) == 0 {
		return zero, false
	}
	v := s.items[len(s.items)-1]
	s.items = s.items[:len(s.items)-1]
	return v, true
}

type Set[T comparable] map[T]struct{}

func (s Set[T]) Add(v T)      { s[v] = struct{}{} }
func (s Set[T]) Has(v T) bool { _, ok := s[v]; return ok }

type Pair[K comparable, V any] struct {
	Key K
	Val V
}

func main() {
	var st Stack[string]
	st.Push("a")
	st.Push("b")
	v, _ := st.Pop()
	fmt.Println(v)

	set := Set[int]{}
	set.Add(7)
	fmt.Println(set.Has(7), set.Has(8))

	p := Pair[string, int]{"age", 30}
	fmt.Println(p)
}
```

Methods on a generic type repeat the type parameters in the receiver (`func (s *Stack[T]) ...`). In the Go versions covered by the source books, a method could not declare additional type parameters of its own. Go 1.27 lifted this and now allows generic methods, but code that must support older toolchains should not rely on it (Chapter 37).

### Type inference

The compiler usually infers type arguments from the function arguments, so you rarely write `Sum[int](...)`. You need explicit instantiation when the type cannot be inferred, such as when the type parameter appears only in the result.

### Generics and interfaces

An interface can now describe a type set, but such an interface (one with `~int | ~string` in it) can only be used as a constraint, not as a regular variable type. A normal method-only interface works in both roles.

A generic function cannot run a type switch directly on a value of type `T`. If you need runtime inspection, convert first: `switch any(v).(type) { ... }`. If you find yourself doing this a lot, generics may be the wrong tool.

### Things that are left out
- No specialization (you cannot write a different version for one type).
- No operator overloading, and no way to add arbitrary methods to built-in types.
- Limited ability to express "this method takes a T of the same type as the receiver" without careful constraint design.

### Idiomatic use

Generics are best for:
- data structures that hold any element type (stacks, queues, sets, caches),
- functions that operate on slices, maps, and channels regardless of element type,
- small utilities where the logic does not depend on the type.

They are a poor fit for:
- code that is clearer with a plain interface,
- one-off helpers used with a single type,
- designs where you are bending the program just to use them.

The standard library now ships generic helpers: `slices`, `maps`, and `cmp`. Learn them before writing your own.

```go
package main

import (
	"cmp"
	"fmt"
	"slices"
)

type Person struct {
	Name string
	Age  int
}

func main() {
	people := []Person{{"Ana", 31}, {"Bo", 27}, {"Cy", 31}}
	slices.SortFunc(people, func(a, b Person) int {
		if c := cmp.Compare(b.Age, a.Age); c != 0 { // older first
			return c
		}
		return cmp.Compare(a.Name, b.Name)
	})
	fmt.Println(people)

	idx, found := slices.BinarySearch([]int{1, 3, 5, 7}, 5)
	fmt.Println(idx, found)
}
```

### Common mistakes
- Reaching for generics when a simple interface is enough.
- Writing a constraint that is too loose and then being unable to use an operator.
- Forgetting `~` and rejecting user-defined types such as `type Score int`.
- Using `any` where `comparable` is needed for map keys.

### Best practices
- Write the concrete version first. Generalize when you see real repetition.
- Name type parameters `T`, `K`, `V`, or something short and meaningful.
- Prefer standard `slices`, `maps`, and `cmp` over custom copies.

### Exercises
1. [easy] Write `Contains[T comparable](xs []T, v T) bool`.
2. [easy] Write a generic `Keys[K comparable, V any](m map[K]V) []K`.
3. [medium] Implement a generic `Queue[T]` with `Enqueue`, `Dequeue`, and `Len`.
4. [medium] Implement a generic `Cache[K comparable, V any]` guarded by a mutex (use Chapter 20).
5. [hard] Write a generic `Memoize[K comparable, V any](f func(K) V) func(K) V`.

### Mini challenge
Build a small generic "collection" package with `Map`, `Filter`, `Reduce`, `GroupBy`, and `Unique`, each with tests.

### Go deeper
Learning Go chapter 8.

***

## Chapter 9: Errors, Panic, and Recover

[Back to the table of contents](#table-of-contents)

### What you will learn
- Go's error values and how to handle them
- Wrapping, `errors.Is`, `errors.As`, and `errors.Join`
- Sentinel errors and custom error types
- When to use `panic` and `recover`

### Start here: errors and failure, from scratch

#### Things go wrong

Programs deal with an unpredictable world. A file may not exist. A user may type "abc" where a number is needed. The network may drop. The disk may be full. These are not bugs in your program, they are normal events that a good program must handle. We call them **errors**.

There are two broad categories:
1. **Expected failures:** things that can happen even when your code is correct (missing file, bad input, no network). Go handles these with **error values**.
2. **Programmer mistakes (bugs):** things that should never happen (using an empty pointer, reading past the end of a list). Go handles these with **panics**.

#### Errors in Go are ordinary values

Many languages use **exceptions**: when something fails, the program jumps out of the current code to a distant handler. Go chooses a plainer approach. A function that can fail **returns an error as its last result**, and the caller must look at it. Nothing jumps. You can see every possible failure point by reading the code.

The `error` type is built in. A value of type `error` is either `nil` (meaning "no error, everything fine") or something describing the problem.

```go
package main

import (
	"fmt"
	"strconv"
)

func main() {
	n, err := strconv.Atoi("42") // convert text to a number
	if err != nil {
		fmt.Println("could not convert:", err)
		return
	}
	fmt.Println("the number plus one is", n+1) // 43

	_, err = strconv.Atoi("forty-two")
	fmt.Println(err) // strconv.Atoi: parsing "forty-two": invalid syntax
}
```

This pattern is everywhere in Go:

```go
result, err := doSomething()
if err != nil {
	// handle the problem: report it, return it, retry, or use a default
	return err
}
// otherwise carry on and use result
```

It may feel repetitive at first. It is deliberate. It forces you to decide what to do about each failure, and it makes the "happy path" easy to see.

Never ignore an error by assigning it to `_` unless you are sure it does not matter. Silent failures are the hardest bugs to find.

#### Creating your own errors

Use `errors.New` for a fixed message, and `fmt.Errorf` when you want to include values:

```go
package main

import (
	"errors"
	"fmt"
)

var ErrNegative = errors.New("number must not be negative")

func squareRoot(n float64) (float64, error) {
	if n < 0 {
		return 0, ErrNegative
	}
	// (the real calculation is omitted for brevity)
	return n, nil
}

func lookupAge(name string, ages map[string]int) (int, error) {
	age, ok := ages[name]
	if !ok {
		return 0, fmt.Errorf("no age recorded for %q", name)
	}
	return age, nil
}

func main() {
	_, err := squareRoot(-4)
	fmt.Println(err)                // number must not be negative
	fmt.Println(err == ErrNegative) // true

	_, err = lookupAge("Zed", map[string]int{"Ana": 31})
	fmt.Println(err) // no age recorded for "Zed"
}
```

Error messages are written in lowercase and without a final period, because they are often joined into longer messages.

#### Passing errors up with context

Often the function that sees the error cannot fix it. It should **pass it up** to its caller, adding context about what it was doing. The verb `%w` in `fmt.Errorf` **wraps** the original error inside a new one, so nothing is lost:

```go
package main

import (
	"errors"
	"fmt"
	"os"
)

func loadConfig(path string) error {
	_, err := os.ReadFile(path)
	if err != nil {
		return fmt.Errorf("load config: %w", err) // add context, keep the original
	}
	return nil
}

func main() {
	err := loadConfig("missing.json")
	fmt.Println(err) // load config: open missing.json: no such file or directory

	// errors.Is looks through the wrapping to find a specific error
	fmt.Println(errors.Is(err, os.ErrNotExist)) // true
}
```

The final message reads like a story from the outside in: what the program tried to do, then what actually went wrong. `errors.Is(err, target)` asks "is this error, or something it wraps, the same as `target`?" That is how code reacts to specific problems without comparing text.

#### Custom error types

When callers need more than a message (for example which field was invalid), define a struct that has an `Error() string` method. Any type with that method is an `error` (this is the interface idea from Chapter 7):

```go
type ValidationError struct {
	Field string
	Reason string
}

func (e ValidationError) Error() string { return e.Field + ": " + e.Reason }
```

The caller can then use `errors.As` to pull the details out. The main part of this chapter shows how.

#### Panic: when it is a bug

A **panic** stops the normal flow, runs deferred functions, and crashes the program with a message and a **stack trace** (the list of function calls that led there). Go panics automatically for impossible situations: indexing past the end of a slice, using a `nil` map, dividing an integer by zero.

You can also call `panic("message")` yourself, but only for situations that indicate a bug or an impossible state, never for ordinary failures like a missing file.

```go
package main

import "fmt"

func main() {
	defer fmt.Println("deferred cleanup still runs")
	numbers := []int{1, 2, 3}
	index := 5
	fmt.Println(numbers[index]) // panic: runtime error: index out of range [5] with length 3
}
```

**Recover.** The built-in `recover()` stops a panic, but only inside a function that was deferred. Servers use it so one bad request does not crash everyone:

```go
func safeDivide(a, b int) (result int, err error) {
	defer func() {
		if r := recover(); r != nil {
			err = fmt.Errorf("recovered: %v", r)
		}
	}()
	return a / b, nil // dividing by zero panics, and recover catches it
}
```

#### A simple decision guide
- Something outside your control might fail (files, network, user input): **return an error**.
- A caller can fix or react to it: **return an error** (maybe a specific one they can check).
- It means your program has a bug: let it **panic** and fix the bug.
- Always **add context** when passing an error up: say what you were doing.
- Always **check** `err`.

### Errors are values

`error` is a built-in interface with one method:

```go
type error interface {
	Error() string
}
```

A function that can fail returns an `error` as its last result. `nil` means success. Callers check it immediately.

```go
f, err := os.Open(path)
if err != nil {
	return fmt.Errorf("open config: %w", err)
}
defer f.Close()
```

This style is wordy by design. Every failure path is visible, there is no hidden control flow, and you decide at each level whether to handle the error or pass it up.

### Creating errors

- `errors.New("message")` creates a simple error.
- `fmt.Errorf("context: %w", err)` creates an error that **wraps** another one.
- Error strings are lowercase and have no trailing punctuation, because they are usually combined into longer messages: `read config: open /etc/app.conf: permission denied`.

### Sentinel errors

A sentinel is a package-level error variable that callers compare against. The standard library has `io.EOF` and `fs.ErrNotExist`. By convention, names start with `Err`.

```go
var ErrNotFound = errors.New("not found")
```

Sentinels become part of your API, so create few of them. Compare using `errors.Is`, not `==`, so wrapping does not break the check.

### Custom error types

When callers need data, not just identity, define a type:

```go
package main

import (
	"errors"
	"fmt"
	"io/fs"
	"os"
)

var ErrNotFound = errors.New("not found")

type ValidationError struct {
	Field string
	Msg   string
}

func (e *ValidationError) Error() string { return e.Field + ": " + e.Msg }

func find(id int) error {
	if id < 0 {
		return &ValidationError{"id", "must not be negative"}
	}
	if id > 100 {
		return fmt.Errorf("find %d: %w", id, ErrNotFound)
	}
	return nil
}

func main() {
	err := find(500)
	fmt.Println(errors.Is(err, ErrNotFound)) // true, even though wrapped

	err = find(-1)
	var ve *ValidationError
	if errors.As(err, &ve) { // finds a *ValidationError anywhere in the chain
		fmt.Println("bad field:", ve.Field)
	}

	_, err = os.Open("missing.txt")
	fmt.Println(errors.Is(err, fs.ErrNotExist)) // true

	both := errors.Join(errors.New("first"), errors.New("second"))
	fmt.Println(both)
}
```

- `errors.Is(err, target)` walks the wrapping chain and asks "is this error, or one inside it, the same as target?"
- `errors.As(err, &target)` walks the chain looking for an error of a given type and fills `target`.
- `errors.Join` (Go 1.20) combines several errors. `fmt.Errorf` can also wrap multiple errors with several `%w` verbs.
- A type can implement `Is(target error) bool` or `Unwrap() error` to customize the matching.

### Handle an error once

Either handle an error (log it, retry, use a default) or return it with context. Doing both produces duplicate log lines and noise. A good rule: lower layers return wrapped errors, and the top layer (for example the HTTP handler or `main`) decides what to do and logs once.

### Wrapping with defer

If many return points need the same context, wrap once with a deferred function that updates a named result:

```go
func process(path string) (err error) {
	defer func() {
		if err != nil {
			err = fmt.Errorf("process %s: %w", path, err)
		}
	}()
	// many steps that may return err ...
	return step1()
}
```

### Taming repetitive error checks

When a sequence of operations all fail the same way, store the first error and skip the rest. The standard library's `bufio.Scanner` and `bufio.Writer` work this way.

```go
package main

import (
	"fmt"
	"io"
	"os"
)

type errWriter struct {
	w   io.Writer
	err error
}

func (ew *errWriter) write(s string) {
	if ew.err != nil {
		return // already failed: do nothing
	}
	_, ew.err = io.WriteString(ew.w, s)
}

func main() {
	ew := &errWriter{w: os.Stdout}
	ew.write("line one\n")
	ew.write("line two\n")
	ew.write("line three\n")
	if ew.err != nil {
		fmt.Println("write failed:", ew.err)
	}
}
```

### Panic and recover

`panic` stops normal execution, runs deferred functions as the stack unwinds, and, if nothing recovers, crashes the program with a stack trace. Runtime problems cause panics too: nil dereference, out-of-range index, integer division by zero, and writing to a nil map.

Use `panic` for programmer errors that should never happen, and for failures during start-up that make the program unusable. Do not use it for ordinary failures such as bad input or a missing file. Return an error for those.

`recover` stops a panic, but it only works inside a deferred function.

```go
package main

import "fmt"

func safeDiv(a, b int) (result int, err error) {
	defer func() {
		if r := recover(); r != nil {
			err = fmt.Errorf("recovered: %v", r)
		}
	}()
	return a / b, nil
}

func main() {
	fmt.Println(safeDiv(10, 2))
	fmt.Println(safeDiv(1, 0))
}
```

Where recover is appropriate:
- At the boundary of a server request handler, so one bad request does not take down the process. (The `net/http` server already recovers panics per request and logs them.)
- At the top of a goroutine you start yourself, to turn a panic into an error and report it (Chapter 24).

An important fact: **a panic in one goroutine that is not recovered in that goroutine crashes the whole program.** You cannot recover it from a different goroutine.

Since Go 1.21, calling `panic(nil)` produces a `*runtime.PanicNilError`, so `recover()` never returns a misleading `nil` for a real panic.

### Stack traces for debugging

Errors in Go do not carry stack traces by default. Add context with wrapping so the message tells the story. For hard bugs, `runtime/debug.Stack()` returns the current goroutine's stack, and some third-party libraries attach stack information to errors if you want it.

### Common mistakes
- Ignoring errors with `_` without a comment explaining why it is safe.
- Comparing errors with `==` after they may have been wrapped.
- Returning a typed nil pointer as an `error` (Chapter 7).
- Logging an error and also returning it.
- Using `panic` for normal control flow.
- Starting a goroutine that panics, with no recovery.

### Best practices
- Add context at each layer: say what you were trying to do.
- Use `%w` when callers might need the underlying error; use `%v` to hide it deliberately.
- Define sentinels and error types only for conditions callers truly need to branch on.
- Keep error messages lowercase, specific, and free of trailing punctuation.

### Exercises
1. [easy] Write a function that parses an integer and returns a wrapped error with context.
2. [easy] Create `ErrInsufficientFunds` and use `errors.Is` to detect it after wrapping.
3. [medium] Create a custom `HTTPError` type with a status code. Use `errors.As` to read it.
4. [medium] Write a function that runs three steps and returns all failures combined with `errors.Join`.
5. [hard] Write `Try(f func()) (err error)` that converts any panic from `f` into an error, including runtime errors.

### Mini challenge
Write a config loader that reads a file, parses JSON, and validates fields. Return rich errors so the top-level message reads like `load config: parse "port": must be between 1 and 65535`.

### Go deeper
Learning Go chapter 9; Go Cookbook chapter 3; Effective Concurrency in Go chapter 6.

***

## Chapter 10: Modules, Packages, and Project Layout

[Back to the table of contents](#table-of-contents)

### What you will learn
- Repositories, modules, and packages
- The `go.mod` and `go.sum` files and semantic versioning
- Importing, versions, replacing, vendoring, and workspaces
- Publishing a module
- Structuring a real project

### Start here: organizing code into packages and modules

#### Why split a program up?

A tiny program fits in one file. A real program may have tens of thousands of lines. Keeping everything in one file makes it impossible to find anything, and two people cannot work on it at once. So we split code into **files**, and we group related files into **packages**.

#### What is a package?

A **package** is a folder of Go files that belong together. Every file in the folder starts with the same line, `package name`, and together those files form one unit. The package name is usually the folder name. You have already used packages from the standard library: `fmt` (printing), `strings` (text tools), `math` (numbers), `os` (operating system).

There is one special package name: `main`. A `package main` that has a `func main()` becomes a program you can run. Every other package is a **library**: code meant to be used by other packages.

#### Making your own package

Suppose your project is a module named `example.com/lab` (you create that with `go mod init example.com/lab`, as in Chapter 1). Make this folder layout:

```
lab/
  go.mod
  main.go
  mathutil/
    mathutil.go
```

The file inside the `mathutil` folder:

```go
// file: mathutil/mathutil.go
package mathutil

// Double is exported because its name starts with a capital letter.
func Double(n int) int { return n * 2 }

// secret is NOT exported: only code inside the mathutil package can use it.
func secret() int { return 42 }

// DoubleSecret is exported and is allowed to use the private secret function.
func DoubleSecret() int { return Double(secret()) }
```

And the main program, which imports it by writing the module name followed by the folder:

```go
// file: main.go
package main

import (
	"fmt"

	"example.com/lab/mathutil"
)

func main() {
	fmt.Println(mathutil.Double(21))     // 42
	fmt.Println(mathutil.DoubleSecret()) // 84
	// fmt.Println(mathutil.secret())  // compile error: secret is not exported
}
```

Notice three things:
1. **The import path** is the module name plus the folder: `example.com/lab/mathutil`. Standard library packages like `fmt` have short paths, because they are built in.
2. **You call things with the package name**: `mathutil.Double`.
3. **Capital letter means exported (public).** A name that starts with a capital letter can be used from other packages. A name that starts with a lowercase letter is private to its own package. That one rule replaces the `public` and `private` keywords of other languages. Hiding details makes it safe to change them later.

#### What is a module?

A **module** is a complete project: a tree of packages with a `go.mod` file at the top. The module is the unit that gets a **version number** and that other people can download. A module can contain one package or hundreds.

#### Dependencies and versions

A **dependency** is code written by someone else that your program uses. You add one with `go get`:

```
go get github.com/google/uuid@v1.6.0
```

Go downloads that module, records it in your `go.mod` (a `require` line), and records a fingerprint in `go.sum`, so that if the code is ever changed secretly, Go notices.

Versions follow a convention called **semantic versioning**: three numbers, `MAJOR.MINOR.PATCH`, written `v1.4.2`.
- **PATCH** (the last number) increases for bug fixes. Safe to upgrade.
- **MINOR** (the middle number) increases when features are added without breaking anything. Normally safe to upgrade.
- **MAJOR** (the first number) increases when something incompatible changed. Upgrading may need code changes. For major version 2 and above, the import path ends with `/v2`, so `v1` and `v2` can even exist together.

You should know why Go cares so much: **repeatable builds**. Because `go.mod` and `go.sum` pin exact versions, your program builds the same way on your laptop, your teammate's laptop, and the server, today and next year.

#### Other ideas you will meet in this chapter
- **`internal` folders:** a package inside a folder named `internal` can only be imported by code in the parent folder's tree. It is the way to say "this is private to my project".
- **Import cycles:** package A importing B while B imports A is forbidden. It usually shows that responsibilities were mixed up, and the fix is to move shared code into a third package.
- **Naming:** package names are short and lowercase (`mathutil`, `store`). Avoid dumping grounds such as `utils`.
- **Workspaces and `replace`:** tools for working on several modules at once on your own machine.

#### Common beginner errors
- `package example.com/lab/mathutl is not in std`: you misspelled the import path.
- `undefined: mathutil.secret` or `cannot refer to unexported name`: the name starts with a lowercase letter, so it is private.
- `import cycle not allowed`: two packages import each other.
- Files in one folder with different `package` names: all files in a folder must declare the same package.

### The three levels

- A **package** is a directory of `.go` files that share a `package` name. It is the unit of code organization and of visibility.
- A **module** is a tree of packages versioned together, defined by `go.mod` at its root.
- A **repository** usually holds one module (sometimes several).

### go.mod

```
module example.com/shop

go 1.22

toolchain go1.22.3

require (
	example.com/lib v1.4.0
	example.com/other v0.9.2
)

replace example.com/lib => ../lib

retract v1.0.1 // published by mistake
```

Directives:
- `module`: the module path. It is also the import path prefix, usually a repository URL.
- `go`: the minimum Go version, and it selects some language behavior (like loop variables).
- `toolchain`: the suggested toolchain.
- `require`: dependencies and minimum versions.
- `replace`: substitute a different source (such as a local directory) for a dependency. Excellent for local development; remember to remove it before publishing.
- `exclude` and `retract`: block or warn about bad versions.

`go.sum` holds cryptographic hashes of dependencies so builds are verified and reproducible. Commit it.

### Semantic versioning and the import path

Versions look like `v1.4.2`. Go uses **minimal version selection**: if your module needs `lib v1.4.0` and another dependency needs `lib v1.6.0`, the build uses `v1.6.0`, the highest of the minimum versions asked for. It never silently picks a newer release than someone asked for, which keeps builds repeatable.

Major version 2 and above change the import path: `example.com/lib/v2`. That lets two major versions live side by side in one build. This is also the answer to "how do I use two versions of the same dependency": import them through their different major-version paths.

### Everyday module commands

```
go mod init example.com/shop       # create go.mod
go get example.com/lib@v1.4.0      # add or change a dependency
go get example.com/lib@latest      # upgrade
go list -m -versions example.com/lib   # see available versions
go list -m all                     # every module in the build
go mod tidy                        # sync go.mod with real imports
go mod why example.com/lib         # why is this needed?
go mod graph                       # dependency graph
go mod vendor                      # copy dependencies into ./vendor
go mod download                    # fetch modules into the cache
```

### Replace, workspaces, and local work

To try a local change of a dependency:

```
go mod edit -replace example.com/lib=../lib
```

For working on several modules at once without editing each `go.mod`, use a **workspace**:

```
go work init ./shop ./lib
```

This creates a `go.work` file that makes the listed modules resolve to the local directories. Do not commit a workspace file meant for personal use unless your team agrees.

### Proxies and private code

By default, modules are downloaded through the public module proxy and checked against the public checksum database. For private repositories, set `GOPRIVATE` to a pattern such as `git.mycorp.com/*` so those paths skip the proxy and checksum database. Teams often run their own proxy with `GOPROXY`.

### Packages: naming and visibility

- A name starting with a capital letter is exported; anything else is private to the package.
- Package names are short, lowercase, and have no underscores: `strings`, `http`, `user`. The package name is part of how callers use your API (`user.New`, not `user.NewUser`), so avoid repeating it in function names.
- Avoid vague names like `util`, `common`, and `helpers`. A package named for what it provides is easier to find and use.
- You can rename an import to avoid a clash: `import str "strings"`. Do not use the dot import in normal code.

### Documentation comments

Comments directly above an exported name become its documentation. Start the sentence with the name.

```go
// Parse reads a configuration from r and returns it.
// It returns an error if the input is not valid JSON.
func Parse(r io.Reader) (*Config, error) { ... }
```

Add a package comment before the `package` line in one file (often `doc.go`). Run `go doc ./...` and visit pkg.go.dev to see how the world sees your module.

### The internal directory

A directory named `internal` can only be imported by code in its parent tree. It is the compiler-enforced way to say "this is not my public API".

```
example.com/shop/
  go.mod
  cmd/
    shopd/
      main.go          # tiny: wires things together
  internal/
    order/             # business logic, not importable from outside
    storage/
  api/
    handler.go
  README.md
```

A common layout is `cmd/<binary>/main.go` for entry points, `internal/` for private code, and a few public packages at the top level only if you intend others to import them. Start simple. A small module with a few packages beats an elaborate folder tree.

### Avoid circular dependencies

Go forbids import cycles. If package `a` needs `b` and `b` needs `a`, move shared types into a third package or invert the dependency with an interface (Chapter 7). A cycle is usually a sign that responsibilities are mixed up.

### Avoid the init function

`init()` runs automatically at package load and can have hidden side effects, such as registering things or opening connections. It is acceptable for registering database drivers or codecs (that is why you see blank imports like `_ "github.com/lib/pq"`), but it makes tests and reasoning harder. Prefer explicit initialization from `main`.

### Evolving a public API

If you must rename or move an exported type, keep the old name as an alias so callers do not break at once:

```go
// Deprecated: use NewClient instead.
type OldClient = Client
```

Deprecation comments are recognized by tooling and editors.

### Publishing a module
1. Put the code in a version-control repository whose URL matches the module path.
2. Tag a release such as `v1.0.0`.
3. For v2 and above, update the module path with `/v2` and tag `v2.0.0`.
4. If you publish something broken, publish a fixed version and add a `retract` directive.

pkg.go.dev picks up public modules automatically.

### Common mistakes
- Naming the module differently from where it is hosted, causing import errors.
- Leaving a local `replace` directive in a published `go.mod`.
- Creating `utils` packages that grow into dumping grounds.
- Over-engineering folders before the code needs them.
- Forgetting to bump the path for major version 2 and above.

### Best practices
- Keep `main` tiny and put logic in importable packages.
- Use `internal` by default; export only what you must support.
- Run `go mod tidy` and commit `go.sum`.
- Pin tool and dependency versions deliberately, and scan them for vulnerabilities (Chapter 11).

### Exercises
1. [easy] Create a module with two packages, one importing the other, and call a function across them.
2. [easy] Add a dependency with `go get`, then remove its import and run `go mod tidy`.
3. [medium] Use `replace` to point a dependency at a local copy and change its behavior.
4. [medium] Create an `internal` package and confirm that another module cannot import it.
5. [hard] Make a multi-module `go.work` workspace with a library and an app and develop both together.

### Mini challenge
Design and create the folder layout for a URL-shortener service (commands, internal packages, storage, HTTP layer). Write the README explaining what lives where.

### Go deeper
Learning Go chapter 10; Go Cookbook chapter 2.

***

## Chapter 11: Go Tooling

[Back to the table of contents](#table-of-contents)

### What you will learn
- Formatting, linting, and static analysis
- Scanning dependencies for vulnerabilities
- Embedding files, code generation, and build metadata
- Cross-compiling and build tags

### Start here: what the Go tools do, and why we use them

Writing code is only part of programming. The rest is a set of **tools** that format, check, build, test, and ship your code. The Go distribution includes most of them in the single `go` command, so you do not install a pile of separate programs. This section explains the ideas before the chapter shows the commands.

#### Formatting: one style for everyone

Programmers used to argue endlessly about where to put spaces and brackets. Go ended the argument with a **formatter**, a tool that rewrites your code into one official layout. Run `go fmt ./...` (the dots mean "this folder and every folder below it"). Look at this messy, but valid, code:

```go
package main

import "fmt"

func add(a int, b int) int {
	return a + b
}
func main() {
	fmt.Println(add(1, 2))
}
```

After `gofmt` it becomes:

```go
package main

import "fmt"

func add(a int, b int) int {
	return a + b
}
func main() {
	fmt.Println(add(1, 2))
}
```

Most editors run it every time you save. Because all Go code is formatted the same way, reading someone else's code feels like reading your own.

#### Static analysis: a tool that reads your code without running it

The compiler catches code that is invalid. But some code is valid and still almost certainly wrong. A **static analysis** tool reads your code (without running it) and warns about such suspicious patterns. The one included with Go is `go vet`. Here it is catching mistakes in `Printf` format strings:

```go
name := "Ana"
age := 30
fmt.Printf("%d is the name\n", name) // %d expects a number, but name is text
fmt.Printf("age: %s\n", age)         // %s expects text, but age is a number
fmt.Printf("%d\n")                   // the format asks for a value, but none was given
```

Running `go vet ./...` prints:

```
main.go:8:14: fmt.Printf format %d has arg name of wrong type string
main.go:9:19: fmt.Printf format %s has arg age of wrong type int
main.go:10:14: fmt.Printf format %d reads arg #1, but call has 0 args
```

This is gold: these mistakes only show up as garbled output at run time, and vet finds them before you ever run the program.

A **linter** is a more opinionated static analysis tool that also complains about style and possible bugs. Popular ones are `staticcheck` and `golangci-lint` (which runs many linters together). Teams run them automatically on every change.

#### Building, installing, and running

- **`go run`** compiles and runs immediately, throwing the executable away. Best for learning.
- **`go build`** compiles and leaves an executable file in the current folder.
- **`go install`** compiles and puts the executable in a standard folder on your PATH (`$HOME/go/bin`), so you can run it from anywhere by typing its name. This is how you install Go-based tools.

#### Cross-compiling: building for another computer

An executable only runs on the kind of computer it was built for, identified by two settings: the **operating system** (`GOOS`: `linux`, `windows`, `darwin` for macOS) and the **processor architecture** (`GOARCH`: `amd64` is the common 64-bit Intel and AMD, `arm64` is Apple Silicon and many phones and servers). Go can build for any of them from any of them, by setting those two **environment variables** for one command:

```
GOOS=windows GOARCH=amd64 go build -o hello.exe
```

An **environment variable** is a named setting (`NAME=value`) that the operating system gives to every program it starts. Chapter 14 explains them fully. On Windows PowerShell you write the same thing as two lines: `$env:GOOS="linux"; $env:GOARCH="amd64"; go build`.

This is why Go is popular for tools: you can build one program and hand out Windows, Mac, and Linux versions in seconds.

#### Build tags and file names: different code for different systems

Sometimes the code must differ per system. Go can include a file only for certain targets, either by the file name (`file_linux.go` only compiles on Linux) or by a special first line called a **build constraint** (`//go:build windows`). Everything else is ignored by the compiler.

#### Embedding files

Normally a program that needs a text file (a template, a picture) must find it next to the executable at run time. With the `embed` package you can place the file's contents **inside** the executable, so you ship one self-contained file.

#### Code generation

Some code is boring and mechanical. A **generator** is a program that writes Go source for you. You mark the spot with a special comment, `//go:generate command`, and run `go generate`. The output is ordinary Go code that you commit.

#### Stamping the version into a program

When someone reports a bug, you need to know which version they ran. At build time you can set the value of a variable in your program with a flag, so the executable knows its own version:

```
go build -ldflags "-X main.version=1.2.3"
```

(`ldflags` means "linker flags". The **linker** is the last step of building, which joins all compiled pieces into one executable.)

#### Checking your dependencies for known security problems

Other people's code can contain security holes. The `govulncheck` tool compares the modules you use with a public database of known vulnerabilities and tells you whether your code actually calls the vulnerable parts. Running it regularly is a good habit.

#### The routine to remember

Before every commit, run these three:

```
go fmt ./...
go vet ./...
go test ./...
```

They take seconds and keep your code clean and correct.

### Formatting and imports

`gofmt` (run as `go fmt`) ends style arguments by defining one canonical layout. `goimports` also adds missing imports and removes unused ones, and most editors run it on save.

```
go install golang.org/x/tools/cmd/goimports@latest
```

### Static analysis

- `go vet` ships with Go. It catches bad `Printf` verbs, copied locks, unreachable code, misuse of struct tags, and more.
- **staticcheck** is a respected third-party analyzer with many extra checks.
- **revive** is a configurable linter.
- **golangci-lint** runs many linters at once with one config file (`.golangci.yml`). It is the usual choice for CI.

Use them in your editor and in your CI pipeline. Teach your team to treat findings as real work, not noise.

### Vulnerability scanning

`govulncheck` checks your code against the Go vulnerability database and reports only vulnerabilities in code paths you actually call, which cuts false alarms.

```
go install golang.org/x/vuln/cmd/govulncheck@latest
govulncheck ./...
```

For a security-focused developer this tool belongs in every project and every CI run.

### Installing tools

`go install pkg@version` builds and installs a tool into `$GOPATH/bin`. Newer Go versions also let a module track its tools in `go.mod` with a `tool` directive, so the whole team uses the same versions (Chapter 37).

### Embedding files

The `embed` package puts files into your binary, so you can ship templates, SQL, or static assets as one executable.

```go
package main

// note: needs hello.txt next to this file

import (
	_ "embed"
	"fmt"
)

//go:embed hello.txt
var greeting string

func main() { fmt.Print(greeting) }
```

Embed a whole directory with `embed.FS`:

```go
//go:embed templates/* static/*
var content embed.FS
```

By default, files starting with `.` or `_` are skipped. Use the `all:` prefix to include them.

### Code generation

`go generate` runs commands listed in special comments. It is run by hand (or in a build script), not by `go build`.

```go
//go:generate stringer -type=Weekday
```

Commit generated files so users can build without your generators.

### Build information and version stamping

Go binaries carry build metadata. Read it with `go version -m ./app` or in code with `runtime/debug.ReadBuildInfo()`. To stamp a version string at build time, use linker flags:

```go
package main

import "fmt"

var version = "dev"

func main() { fmt.Println("version", version) }
```

```
go build -ldflags "-X main.version=1.2.3 -s -w" -o app
```

`-s -w` strip symbol and debug information to make the binary smaller.

### Cross-compilation

Go cross-compiles with two environment variables and no extra toolchain.

```
GOOS=linux   GOARCH=amd64 go build -o app-linux
GOOS=darwin  GOARCH=arm64 go build -o app-mac
GOOS=windows GOARCH=amd64 go build -o app.exe
CGO_ENABLED=0 go build -o app-static
```

`go tool dist list` shows supported targets. Setting `CGO_ENABLED=0` makes a fully static binary that runs in minimal containers.

### Build tags and file suffixes

Constraints restrict which files are compiled.

```go
//go:build linux && amd64

package platform
```

File names with a suffix like `_linux.go`, `_windows.go`, or `_arm64.go` are also built only on that target. Test-only constraints are common for integration tests: `//go:build integration`, then `go test -tags=integration ./...`.

### Testing with another Go version

```
go install golang.org/dl/go1.22.0@latest
go1.22.0 download
go1.22.0 test ./...
```

### Learning more from the tool

`go help` lists topics. `go help buildconstraint`, `go help modules`, and `go help environment` are excellent references.

### Common mistakes
- Not running `go vet` and a linter in CI.
- Forgetting to commit generated code.
- Cross-compiling with cgo enabled and getting linker errors.
- Stamping versions by editing source instead of using `-ldflags`.

### Best practices
- Put `go vet`, a linter, `govulncheck`, and `go test -race` in CI.
- Use `CGO_ENABLED=0` for container images unless you need C libraries.
- Keep a Makefile or task runner so every command is one short line.

### Exercises
1. [easy] Install `goimports`, break an import on purpose, and watch it fix the file.
2. [easy] Stamp a version and build time into a binary with `-ldflags`.
3. [medium] Cross-compile a program for three platforms and compare binary sizes.
4. [medium] Use `//go:embed` to bundle a JSON file and parse it at startup.
5. [hard] Create a build tag so a program prints different text on Linux and Windows without runtime checks.

### Mini challenge
Write a `Makefile` plus a GitHub Actions workflow file (as text) that runs format check, vet, lint, tests with the race detector, and `govulncheck`.

### Go deeper
Learning Go chapter 11; Go Cookbook chapters 1, 18, and 19.

***
# Part II: The Standard Library in Practice

The standard library is one of Go's biggest strengths. Before adding a dependency, check whether the answer is already in the standard library. This part walks through the packages you will use most, using the recipe style of the two cookbooks.

## Chapter 12: Strings, Numbers, Regular Expressions, and Time

[Back to the table of contents](#table-of-contents)

### What you will learn
- The `strings`, `strconv`, and `fmt` toolkits
- Regular expressions with `regexp`
- Numbers: rounding, precision, big numbers, random values
- Time, durations, formatting, parsing, and time zones

### Start here: text, patterns, numbers, and time

#### Text: a recap of what a string really is

From Chapter 3: a Go **string** is a read-only sequence of **bytes**, usually holding UTF-8 text. A **rune** is one character (a Unicode code point). For plain English, one character is one byte. For accented letters, other alphabets, or emoji, one character may take two to four bytes. That is why `len("héllo")` is 6 while it has 5 characters.

You almost never change a string in place (you cannot). Instead you make new strings from old ones with helper functions from the `strings` package. Here are the ones to learn first, with what they do:

```go
package main

import (
	"fmt"
	"strings"
)

func main() {
	s := "  Go is fun  "

	fmt.Println(strings.TrimSpace(s))                   // "Go is fun": removes spaces at both ends
	fmt.Println(strings.ToUpper("go"))                  // GO
	fmt.Println(strings.Contains("seafood", "foo"))     // true: is the second inside the first?
	fmt.Println(strings.HasPrefix("golang", "go"))      // true: does it start with "go"?
	fmt.Println(strings.Index("chicken", "ken"))        // 4: the position where it starts (-1 if absent)
	fmt.Println(strings.Replace("a-b-c", "-", "+", -1)) // a+b+c: -1 means "replace all"

	parts := strings.Split("red,green,blue", ",")        // cut into a slice at every comma
	fmt.Println(parts, len(parts))                       // [red green blue] 3
	fmt.Println(strings.Join(parts, " | "))              // red | green | blue: the opposite of Split
	fmt.Println(strings.Fields("  many   spaces here ")) // [many spaces here]: splits on any whitespace
}
```

#### Converting between text and numbers

The text `"42"` and the number `42` are completely different things to a computer. The `strconv` package converts between them. Because text may not be a valid number, conversion functions return an **error** along with the value (Chapter 9):

```go
n, err := strconv.Atoi("123")       // text to int:  n is 123, err is nil
_, err = strconv.Atoi("12x")        // err describes the problem
text := strconv.Itoa(99)            // int to text: "99"
f, _ := strconv.ParseFloat("3.14", 64) // text to float64
```

Do not write `string(65)` expecting "65". That gives the character with code 65, which is "A".

#### Formatting values into text

`fmt.Sprintf` builds a string from a template. Each **verb** (a percent sign and a letter) is a slot to be filled by the next argument:

| Verb | Fills in | Example | Result |
|:-|:-|:-|:-|
| `%s` | a string | `Sprintf("%s", "hi")` | `hi` |
| `%d` | an integer | `Sprintf("%d", 42)` | `42` |
| `%f` | a float | `Sprintf("%.2f", 3.14159)` | `3.14` |
| `%v` | any value, default look | `Sprintf("%v", []int{1,2})` | `[1 2]` |
| `%+v` | a struct with field names | | `{Name:Ana Age:31}` |
| `%q` | a string in quotes | `Sprintf("%q", "hi")` | `"hi"` |
| `%T` | the type | `Sprintf("%T", 3.5)` | `float64` |
| `%5d` | integer, at least 5 wide | `Sprintf("%5d", 42)` | `   42` |
| `%05d` | zero-padded | `Sprintf("%05d", 42)` | `00042` |

`Println` prints values with spaces between them and a newline. `Printf` takes a template and does not add a newline unless you write `\n`. `Sprintf` returns the text instead of printing it.

#### Patterns in text: regular expressions

Sometimes you do not search for exact words but for a **pattern**: "a date like 2024-05-17", "anything that looks like an email". A **regular expression** (often shortened to **regex**) is a compact pattern language for this. The most important pieces:

| Piece | Meaning | Matches |
|:-|:-|:-|
| `.` | any one character | `a`, `7`, `-` |
| `\d` | one digit | `0` to `9` |
| `\w` | one letter, digit, or underscore | `a`, `Z`, `5`, `_` |
| `\s` | one whitespace character | space, tab |
| `+` | one or more of the previous thing | `\d+` matches `2024` |
| `*` | zero or more of the previous thing | |
| `?` | optional (zero or one) | |
| `[abc]` | any one of these characters | `a`, `b`, or `c` |
| `^` and `$` | start and end of the text | |
| `( )` | a group you can pull out | |

```go
package main

import (
	"fmt"
	"regexp"
)

func main() {
	re := regexp.MustCompile(`(\d{4})-(\d{2})-(\d{2})`) // year-month-day
	text := "Released on 2024-05-17, patched on 2024-06-01."

	fmt.Println(re.MatchString(text))                  // true
	fmt.Println(re.FindString(text))                   // 2024-05-17: the first match
	fmt.Println(re.FindAllString(text, -1))            // [2024-05-17 2024-06-01]
	fmt.Println(re.FindStringSubmatch(text))           // [2024-05-17 2024 05 17]: whole match, then each group
	fmt.Println(re.ReplaceAllString(text, "$3/$2/$1")) // reorder: day/month/year
}
```

Notes: write patterns between **backticks** (raw strings) so you do not have to double every backslash. Compile a pattern once with `regexp.MustCompile` and reuse it. Go's regex engine guarantees fast, predictable run time. Regexes are a powerful tool but easy to overuse: for simple tasks like "does it start with", the `strings` functions are clearer.

#### Time: a surprisingly tricky topic

Time handling is full of traps (time zones, daylight saving, leap years), so Go's `time` package gives you proper types:

- **`time.Time`**: one moment in time, such as "17 May 2024 at 14:30 UTC".
- **`time.Duration`**: a length of time, such as 90 minutes. Written with units: `90 * time.Minute`, `2*time.Hour + 30*time.Minute`, `250 * time.Millisecond`.
- A **time zone** is a region's local clock offset from the world's reference time, **UTC** (Coordinated Universal Time). 14:30 UTC is 20:00 in India (UTC+5:30). A good practice is to store and send times in UTC and convert to local time only when showing them to a person.
- A **Unix timestamp** is a time stored as the number of seconds since 1 January 1970 UTC. It is a common, compact way to store a time.

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	t := time.Date(2024, time.May, 17, 14, 30, 0, 0, time.UTC)
	fmt.Println(t)                                // 2024-05-17 14:30:00 +0000 UTC
	fmt.Println(t.Year(), t.Month(), t.Weekday()) // 2024 May Friday

	later := t.Add(36 * time.Hour)                // a Time plus a Duration
	fmt.Println(later.Format("2006-01-02 15:04")) // 2024-05-19 02:30
	fmt.Println(later.Sub(t))                     // 36h0m0s: the Duration between two Times
	fmt.Println(t.Before(later))                  // true

	fmt.Println(time.Unix(0, 0).UTC()) // 1970-01-01 00:00:00 +0000 UTC
	fmt.Println(t.Unix())              // 1715956200

	parsed, err := time.Parse("2006-01-02", "2024-12-25") // text to Time
	fmt.Println(parsed.Weekday(), err)                    // Wednesday <nil>
}
```

**The strange layout string.** To describe a date format, Go does not use codes like `YYYY`. You write the **example date** `Mon Jan 2 15:04:05 MST 2006` in the shape you want. The numbers 1, 2, 3, 4, 5, 6, 7 appear in order (month 1, day 2, hour 3 which is 15 on a 24-hour clock, minute 4, second 5, year 6, time zone 7), which is the easy way to remember it. So `"2006-01-02"` means "four-digit year, dash, two-digit month, dash, two-digit day".

Compare times with `Before`, `After`, and `Equal`, not `==`.

#### Random numbers

Computers cannot easily be truly random. A **pseudo-random** generator produces numbers that look random but come from a formula starting at a **seed** value. The same seed gives the same sequence. That is perfect for games and simulations (and for repeatable tests), but **never use it for passwords, tokens, or keys**, because an attacker can predict it. For secrets use the `crypto/rand` package, which draws on the operating system's secure randomness.

```go
r := rand.New(rand.NewPCG(1, 2)) // math/rand/v2, a fixed seed: same numbers every run
fmt.Println(r.IntN(100), r.IntN(100), r.IntN(100))
```

#### Big and exact numbers

`int64` tops out near 9.2 quintillion. For bigger whole numbers (cryptography, huge factorials) use `math/big`. For money, use whole cents in an `int64` or a decimal library, never `float64`.

### The strings package

Most text work is done with a handful of functions.

```go
package main

import (
	"fmt"
	"os"
	"strings"
	"text/tabwriter"
)

func main() {
	s := "  Go is fun, Go is fast  "

	fmt.Println(strings.TrimSpace(s))
	fmt.Println(strings.Contains(s, "fast"), strings.HasPrefix(s, "  Go"))
	fmt.Println(strings.Index(s, "fun"), strings.Count(s, "Go"))
	fmt.Println(strings.ToUpper("héllo"), strings.EqualFold("Go", "GO"))

	words := strings.Fields(s) // splits on any whitespace, drops empties
	fmt.Println(words, len(words))
	fmt.Println(strings.Join(words, "-"))
	fmt.Println(strings.Split("a,b,c", ","))

	before, after, found := strings.Cut("key=value", "=") // split once
	fmt.Println(before, after, found)

	fmt.Println(strings.ReplaceAll("a.b.c", ".", "/"))
	r := strings.NewReplacer("<", "&lt;", ">", "&gt;") // many replacements in one pass
	fmt.Println(r.Replace("<b>hi</b>"))

	fmt.Println(strings.TrimFunc("123abc456", func(r rune) bool { return r >= '0' && r <= '9' }))

	// aligned columns
	tw := tabwriter.NewWriter(os.Stdout, 0, 0, 2, ' ', 0)
	fmt.Fprintln(tw, "NAME\tAGE")
	fmt.Fprintln(tw, "Ana\t31")
	fmt.Fprintln(tw, "Benedict\t27")
	tw.Flush()
}
```

Reminders:
- `strings.Split` keeps empty pieces, `strings.Fields` does not.
- For many appends, use `strings.Builder`. For bytes, use `bytes.Buffer`.
- `strings.Title` is deprecated and wrong for many languages. For proper case conversion of non-English text, use `golang.org/x/text/cases`.

### fmt verbs you should know

- `%v` default format, `%+v` struct with field names, `%#v` Go syntax, `%T` type.
- `%d` integer, `%b` binary, `%x` hex, `%o` octal, `%c` character, `%U` Unicode.
- `%f`, `%.2f`, `%e`, `%g` for floats. `%8.3f` sets width and precision.
- `%s` string, `%q` quoted string, `%x` on a string gives hex bytes.
- `%p` pointer, `%t` boolean, `%%` a literal percent sign.
- `Sprintf` returns a string, `Fprintf` writes to any `io.Writer`, `Errorf` builds an error.
- `go vet` checks your format strings against their arguments.

### strconv: converting text and numbers

```go
package main

import (
	"errors"
	"fmt"
	"strconv"
)

func main() {
	n, err := strconv.Atoi("123")
	fmt.Println(n, err)

	_, err = strconv.Atoi("12x")
	var ne *strconv.NumError
	fmt.Println(errors.As(err, &ne), err)

	i64, _ := strconv.ParseInt("ff", 16, 64) // base 16, fits in 64 bits
	f, _ := strconv.ParseFloat("3.14", 64)
	b, _ := strconv.ParseBool("true")
	fmt.Println(i64, f, b)

	fmt.Println(strconv.Itoa(99), strconv.FormatInt(255, 2), strconv.Quote("hi\n"))
}
```

Never use `string(65)` to convert a number to digits. That gives the character "A". Use `strconv.Itoa` or `fmt.Sprint`.

### Regular expressions

Go's `regexp` uses the RE2 engine. It guarantees time linear in the input size, so a hostile pattern cannot cause the catastrophic backtracking seen in some other languages. It does not support backreferences or lookaheads.

```go
package main

import (
	"fmt"
	"regexp"
)

// compile once, at package level
var emailRe = regexp.MustCompile(`^[a-z0-9._%+\-]+@[a-z0-9.\-]+\.[a-z]{2,}$`)
var dateRe = regexp.MustCompile(`(?P<year>\d{4})-(?P<month>\d{2})-(?P<day>\d{2})`)

func main() {
	fmt.Println(emailRe.MatchString("ana@example.com"))

	m := dateRe.FindStringSubmatch("released on 2024-05-17.")
	for i, name := range dateRe.SubexpNames() {
		if name != "" {
			fmt.Println(name, m[i])
		}
	}

	fmt.Println(dateRe.ReplaceAllString("2024-05-17", "${day}/${month}/${year}"))
	fmt.Println(regexp.MustCompile(`\d+`).FindAllString("a1 b22 c333", -1))
}
```

Use backquoted raw strings for patterns so you do not double every backslash. Use `MustCompile` for constant patterns (it panics at start-up if the pattern is invalid) and `Compile` for user-supplied patterns. Do not use a regex to validate full email addresses in production; confirm by sending a message.

### Numbers

- Rounding: `math.Round`, `math.Floor`, `math.Ceil`, `math.Trunc`. To round to two decimals, `math.Round(x*100) / 100`, or format with `%.2f`.
- Comparing floats: use a tolerance (Chapter 2).
- Money: do not use floats. Use integer cents, or `math/big`, or a decimal library.
- `math/big` offers `big.Int`, `big.Float`, and `big.Rat` for exact or huge numbers.
- Random numbers: `math/rand/v2` (Go 1.22+) for games and simulations. For anything security-related (tokens, keys, passwords), use `crypto/rand`, which is cryptographically secure.

```go
package main

import (
	"crypto/rand"
	"fmt"
	"math/big"
	mrand "math/rand/v2"
)

func main() {
	a := new(big.Int)
	a.SetString("123456789012345678901234567890", 10)
	b := big.NewInt(987654321)
	fmt.Println(new(big.Int).Mul(a, b))

	fmt.Println(mrand.IntN(10)) // not for secrets

	token := make([]byte, 16)
	if _, err := rand.Read(token); err != nil {
		panic(err)
	}
	fmt.Printf("%x\n", token) // secure random token
}
```

### Time

The `time` package has two core types: `time.Time` (a moment) and `time.Duration` (a length of time, in nanoseconds).

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	// Go formats time using this exact reference moment:
	// Mon Jan 2 15:04:05 MST 2006  (1 2 3 4 5 6 7)
	t, err := time.Parse("2006-01-02 15:04", "2024-03-15 14:30")
	if err != nil {
		panic(err)
	}
	fmt.Println(t.Format(time.RFC3339))       // 2024-03-15T14:30:00Z
	fmt.Println(t.Format("Mon, 02 Jan 2006")) // Fri, 15 Mar 2024

	later := t.Add(36 * time.Hour)
	fmt.Println(later.Sub(t), later.After(t))            // 36h0m0s true
	fmt.Println(t.AddDate(0, 1, 0).Format("2006-01-02")) // one month later

	d := 90*time.Minute + 30*time.Second
	fmt.Println(d, d.Hours())

	loc, err := time.LoadLocation("Asia/Kolkata")
	if err == nil {
		fmt.Println(t.In(loc).Format(time.RFC1123))
	}

	start := time.Now()
	time.Sleep(10 * time.Millisecond)
	fmt.Println(time.Since(start) >= 10*time.Millisecond)

	fmt.Println(t.Truncate(24 * time.Hour).Equal(t)) // Equal compares instants
}
```

Key facts:
- The layout string is an example of the reference time `2006-01-02 15:04:05`, not codes like `YYYY`. It feels odd but becomes natural.
- Compare times with `Before`, `After`, and `Equal`. Do not use `==`, because it also compares the location and the monotonic clock reading.
- `time.Now()` includes a monotonic clock reading, so `time.Since(start)` is safe from wall-clock adjustments.
- Store and transmit times in UTC, using RFC 3339. Convert to a local zone only for display.
- `LoadLocation` needs the system time zone database. In minimal containers, import `time/tzdata` to embed it.
- For timers, tickers, and timeouts, see Chapter 24.

### Common mistakes
- Using `==` to compare `time.Time` values.
- Formatting with `YYYY-MM-DD` and getting nonsense.
- Using `float64` for money.
- Using `math/rand` for security tokens.
- Compiling a regex inside a hot loop.

### Best practices
- Compile regexes once at package scope.
- Keep time in UTC internally.
- Use `strconv` rather than `fmt.Sscanf` for simple conversions.
- Prefer `strings.Cut` for one-time splits.

### Exercises
1. [easy] Count the vowels in a string using `strings` functions only.
2. [easy] Parse "2024-12-25" and print the weekday.
3. [medium] Extract all hashtags from a tweet-like string with a regex.
4. [medium] Write `humanDuration(d time.Duration) string` that prints like "2 days 3 hours".
5. [hard] Parse a log line like `2024-05-17T10:22:01Z ERROR db: timeout after 30s` into a struct with a regex and `time.Parse`.

### Mini challenge
Build a small "uptime reporter": read timestamps from a file and print gaps longer than a threshold between consecutive entries.

### Go deeper
Learning Go chapter 13 (time); Go Cookbook chapters 6 and 11; Go Standard Library Cookbook chapters 2, 3, and 4.

***

## Chapter 13: I/O, Files, and Data Formats

[Back to the table of contents](#table-of-contents)

### What you will learn
- The `io.Reader` and `io.Writer` model
- `bufio`, files, temp files, and walking directories
- CSV and JSON handling
- The `io/fs` abstraction

### Start here: input, output, files, and data formats

#### What is input and output?

**Input** is data that comes into your program (keyboard, a file, the network). **Output** is data that goes out (the screen, a file, the network). Together: **I/O**.

Go treats all of these in a uniform way, as a **stream of bytes**. Picture a water pipe: bytes flow through, you take them as they come, and you do not need to hold the whole river at once. A file, a keyboard, a network connection, and a compressed archive all look the same: you **read** bytes from them or **write** bytes to them. This uniformity is the secret behind Go's `io.Reader` and `io.Writer` interfaces (Chapter 7). Anything you can read from is a `Reader`; anything you can write to is a `Writer`.

#### The three standard streams

Every program starts with three streams already open:
- **Standard input (stdin):** where input arrives, normally the keyboard. In Go: `os.Stdin`.
- **Standard output (stdout):** the normal output, normally the screen. `os.Stdout`. This is where `fmt.Println` writes.
- **Standard error (stderr):** a separate stream for error messages, also shown on screen. `os.Stderr`.

Keeping errors separate allows **redirection**: in a terminal, `program > out.txt` sends stdout to a file while errors still appear on screen, and `program < in.txt` feeds a file as input.

```go
fmt.Println("normal output")                // stdout
fmt.Fprintln(os.Stderr, "error: something") // stderr (Fprintln: print to any writer)
```

#### Files: open, use, close

A **file** is a named block of bytes stored on disk. Working with one takes three steps: **open** it (ask the operating system for access), **read or write**, then **close** it (give the access back). Forgetting to close leaks a limited resource (a file handle), so you use `defer file.Close()` (Chapter 5) right after opening.

For small files there are shortcuts:

```go
package main

import (
	"fmt"
	"os"
	"path/filepath"
)

func main() {
	dir, err := os.MkdirTemp("", "demo") // a throwaway folder
	if err != nil {
		panic(err)
	}
	defer os.RemoveAll(dir) // delete it when we are done

	path := filepath.Join(dir, "notes.txt") // builds a path with the right separator

	// write the whole file in one call (0o644 are the permissions, explained below)
	err = os.WriteFile(path, []byte("line one\nline two\n"), 0o644)
	if err != nil {
		panic(err)
	}

	data, err := os.ReadFile(path) // read the whole file in one call
	if err != nil {
		panic(err)
	}
	fmt.Printf("%q\n", string(data)) // "line one\nline two\n"
	fmt.Println(len(data), "bytes")  // 18 bytes
}
```

`[]byte("text")` converts a string into a slice of bytes, because files hold bytes. `os.ReadFile` loads the **entire** file into memory, which is fine for small files but not for a multi-gigabyte log. For big files you **stream**: read a little at a time.

**Reading line by line** with a `bufio.Scanner`:

```go
package main

import (
	"bufio"
	"fmt"
	"strings"
)

func main() {
	input := "alpha\nbeta\ngamma\n"
	scanner := bufio.NewScanner(strings.NewReader(input)) // any Reader works: here, text in memory
	for scanner.Scan() {                                  // Scan moves to the next line and returns false at the end
		fmt.Println("got:", scanner.Text())
	}
	if err := scanner.Err(); err != nil {
		fmt.Println("error:", err)
	}
}
```

The same loop works if you replace `strings.NewReader(input)` with an open file or `os.Stdin`. That is the power of the `Reader` idea.

**Buffering.** Talking to a disk or network one tiny piece at a time is slow, like carrying shopping one item per trip. A **buffer** collects bytes in memory and moves them in bigger chunks. The `bufio` package adds buffers. When you write through a buffered writer, call `Flush()` at the end, or the last bytes stay stuck in the buffer.

#### Permissions: the strange 0o644

On Linux and macOS every file has permissions for three groups: the **owner**, the owner's **group**, and **others**. Each group can have **r** (read = 4), **w** (write = 2), and **x** (execute = 1). Add up the numbers per group. So `0o644` means owner 6 (4+2: read and write), group 4 (read), others 4 (read). `0o755` is the usual for programs: owner can do everything, others can read and run. The `0o` prefix says "this number is written in base 8 (octal)". On Windows these permissions are mostly ignored.

#### Paths

Always build paths with `filepath.Join("folder", "file.txt")`, never by joining strings with `/`, because Windows uses `\`. Useful helpers: `filepath.Base` (the file name), `filepath.Dir` (the folder), `filepath.Ext` (the extension like `.go`).

#### Data formats: JSON and CSV

When programs exchange or store data, they need an agreed **format**. Turning a Go value into bytes or text is called **encoding** (or **marshaling** or **serializing**), and turning it back is **decoding** (**unmarshaling**, **deserializing**).

**JSON** (JavaScript Object Notation) is the most common format on the web. It is plain text built from a few pieces:
- an **object**: `{"name": "Pen", "price": 1.5}` (key-value pairs, keys in double quotes),
- an **array**: `[1, 2, 3]`,
- **strings** `"text"`, **numbers** `1.5`, **booleans** `true` and `false`, and `null`.

Go maps JSON to structs using **struct tags** (labels in backticks after a field):

```go
package main

import (
	"encoding/json"
	"fmt"
)

type Product struct {
	Name   string   `json:"name"`
	Price  float64  `json:"price"`
	Tags   []string `json:"tags"`
	Secret string   `json:"-"` // never included in JSON
}

func main() {
	p := Product{Name: "Pen", Price: 1.5, Tags: []string{"office", "blue"}, Secret: "x"}

	data, err := json.Marshal(p) // Go value to JSON bytes
	if err != nil {
		panic(err)
	}
	fmt.Println(string(data)) // {"name":"Pen","price":1.5,"tags":["office","blue"]}

	var back Product
	err = json.Unmarshal([]byte(`{"name":"Book","price":12,"tags":null}`), &back) // JSON to Go value
	fmt.Println(back.Name, back.Price, err)                                       // Book 12 <nil>
}
```

Two details: only **exported** fields (capital letter) are included, and `Unmarshal` needs a **pointer** (`&back`) so it can fill your variable in.

**CSV** (comma-separated values) is the simplest table format: one line per row, values separated by commas. Spreadsheets read and write it. The `encoding/csv` package handles awkward cases such as commas inside quoted values.

### Readers and writers

Two tiny interfaces carry almost all I/O in Go:

```go
type Reader interface{ Read(p []byte) (n int, err error) }
type Writer interface{ Write(p []byte) (n int, err error) }
```

Files, network connections, HTTP bodies, buffers, compressors, and hashers all implement them. That is why `io.Copy(dst, src)` can copy a file to a socket, or a string to a hasher, with the same code.

Rules for `Read`: it may return fewer bytes than asked, it may return data together with an error such as `io.EOF`, and callers must process `n` bytes before looking at `err`. Most of the time you let a helper handle this: `io.ReadAll`, `io.Copy`, or `bufio.Scanner`.

Useful tools from the `io` package:
- `io.Copy`, `io.CopyN`, `io.ReadAll`, `io.ReadFull`
- `io.TeeReader(r, w)`: read from `r` and also write what was read to `w`
- `io.MultiWriter(a, b)` and `io.MultiReader(a, b)`
- `io.LimitReader(r, n)`: stop after `n` bytes (protects against huge uploads)
- `io.Pipe()`: connect a writer to a reader in memory
- `io.Discard`: a writer that throws everything away

```go
package main

import (
	"crypto/sha256"
	"fmt"
	"io"
	"strings"
)

func main() {
	src := strings.NewReader("hello, readers and writers")
	h := sha256.New()
	// copy to stdout-like builder AND hash at the same time
	var sb strings.Builder
	tee := io.TeeReader(src, h)
	if _, err := io.Copy(&sb, tee); err != nil {
		panic(err)
	}
	fmt.Println(sb.String())
	fmt.Printf("%x\n", h.Sum(nil))
}
```

### bufio

`bufio` adds buffering so you make fewer system calls.

```go
package main

import (
	"bufio"
	"fmt"
	"strings"
)

func main() {
	input := "alpha\nbeta\ngamma\n"
	sc := bufio.NewScanner(strings.NewReader(input))
	// sc.Buffer(make([]byte, 0, 64*1024), 1<<20) // raise the 64 KB default line limit
	for sc.Scan() {
		fmt.Println("line:", sc.Text())
	}
	if err := sc.Err(); err != nil {
		fmt.Println("scan error:", err)
	}

	words := bufio.NewScanner(strings.NewReader("one two  three"))
	words.Split(bufio.ScanWords)
	for words.Scan() {
		fmt.Println(words.Text())
	}
}
```

A `Scanner` stops with an error on lines longer than its buffer (64 KB by default). Raise the limit with `Buffer`. For writing, wrap the destination in `bufio.NewWriter` and always call `Flush`.

### Files

```go
package main

import (
	"bufio"
	"fmt"
	"os"
	"path/filepath"
)

func main() {
	dir, err := os.MkdirTemp("", "demo")
	if err != nil {
		panic(err)
	}
	defer os.RemoveAll(dir) // clean up

	path := filepath.Join(dir, "notes.txt")

	// simplest: whole-file helpers
	if err := os.WriteFile(path, []byte("line1\nline2\n"), 0o644); err != nil {
		panic(err)
	}
	data, err := os.ReadFile(path)
	fmt.Printf("%q %v\n", data, err)

	// streaming: append
	f, err := os.OpenFile(path, os.O_APPEND|os.O_WRONLY, 0o644)
	if err != nil {
		panic(err)
	}
	w := bufio.NewWriter(f)
	fmt.Fprintln(w, "line3")
	if err := w.Flush(); err != nil {
		panic(err)
	}
	if err := f.Close(); err != nil { // writers: check Close
		panic(err)
	}

	info, _ := os.Stat(path)
	fmt.Println(info.Name(), info.Size(), info.Mode())
}
```

- `os.ReadFile` and `os.WriteFile` are the easy path for small files. Stream with `Open` and `bufio` for big ones.
- File permissions are octal (`0o644`): owner read and write, others read only. The umask may reduce them.
- `os.CreateTemp` and `os.MkdirTemp` create uniquely named temporary files and folders. Clean up with `defer`.
- Use `errors.Is(err, fs.ErrNotExist)` to test for a missing file.
- Use `filepath.Join` to build paths (it uses the right separator for the OS) and `filepath.Base`, `Dir`, `Ext`, and `Abs` to take them apart.

### Walking the filesystem

```go
package main

import (
	"fmt"
	"io/fs"
	"os"
	"path/filepath"
)

func main() {
	root := "."
	err := filepath.WalkDir(root, func(path string, d fs.DirEntry, err error) error {
		if err != nil {
			return err
		}
		if d.IsDir() && d.Name() == ".git" {
			return filepath.SkipDir
		}
		if !d.IsDir() && filepath.Ext(path) == ".go" {
			fmt.Println(path)
		}
		return nil
	})
	if err != nil {
		fmt.Fprintln(os.Stderr, err)
	}
}
```

`WalkDir` is faster than the older `Walk` because it avoids calling `Stat` on every entry.

### io/fs: filesystems as values

`fs.FS` is an interface for a read-only filesystem. `os.DirFS("dir")` serves a real directory, `embed.FS` serves embedded files, and `testing/fstest.MapFS` builds a fake one in memory for tests. Write functions that accept `fs.FS` and they work with all three.

### CSV

```go
package main

import (
	"encoding/csv"
	"fmt"
	"io"
	"os"
	"strconv"
	"strings"
)

type Row struct {
	Name string
	Qty  int
}

func main() {
	in := "name,qty\napple,3\npear,5\n"
	r := csv.NewReader(strings.NewReader(in))
	// r.Comma = ';'            // different delimiter
	// r.FieldsPerRecord = -1   // allow rows with different field counts

	if _, err := r.Read(); err != nil { // skip header
		panic(err)
	}
	var rows []Row
	for {
		rec, err := r.Read() // one row at a time: good for big files
		if err == io.EOF {
			break
		}
		if err != nil {
			panic(err)
		}
		qty, err := strconv.Atoi(rec[1])
		if err != nil {
			panic(err)
		}
		rows = append(rows, Row{rec[0], qty})
	}
	fmt.Println(rows)

	w := csv.NewWriter(os.Stdout)
	w.Write([]string{"name", "qty"})
	for _, row := range rows {
		w.Write([]string{row.Name, fmt.Sprint(row.Qty)})
	}
	w.Flush()
	if err := w.Error(); err != nil { // errors are reported here
		panic(err)
	}
}
```

The CSV package has no automatic struct mapping. Write a small conversion function, or use a third-party library for large schemas. `ReadAll` is easy but loads everything into memory.

### JSON

```go
package main

import (
	"encoding/json"
	"fmt"
	"os"
	"strings"
	"time"
)

type User struct {
	ID       int       `json:"id"`
	Name     string    `json:"name"`
	Email    string    `json:"email,omitempty"` // omit when empty
	Password string    `json:"-"`               // never encoded
	Created  time.Time `json:"created"`
	Tags     []string  `json:"tags"`
}

func main() {
	u := User{ID: 1, Name: "Ana", Password: "secret",
		Created: time.Date(2024, 1, 2, 3, 4, 5, 0, time.UTC)}
	b, err := json.MarshalIndent(u, "", "  ")
	if err != nil {
		panic(err)
	}
	fmt.Println(string(b)) // "tags": null because the slice is nil

	var back User
	if err := json.Unmarshal(b, &back); err != nil {
		panic(err)
	}
	fmt.Println(back.Name, back.Created.Year())

	// unknown shape: decode into a map
	var generic map[string]any
	json.Unmarshal([]byte(`{"a":1,"b":[true,"x"]}`), &generic)
	fmt.Printf("%T %v\n", generic["a"], generic) // numbers become float64

	// strict decoding of a stream
	dec := json.NewDecoder(strings.NewReader(`{"id":2,"name":"Bo","extra":1}`))
	dec.DisallowUnknownFields()
	var strict User
	fmt.Println(dec.Decode(&strict)) // error: unknown field "extra"

	enc := json.NewEncoder(os.Stdout)
	enc.Encode(map[string]int{"ok": 1})
}
```

JSON facts:
- Only **exported** fields are encoded. Struct tags control names and options (`omitempty`, `string`, `-`).
- A nil slice encodes as `null`. If you want `[]`, start with an empty non-nil slice.
- Decoding into `map[string]any` turns numbers into `float64`. Use `Decoder.UseNumber` to keep exact digits.
- Use `json.NewDecoder(r)` and `json.NewEncoder(w)` to work with streams (HTTP bodies, files) without loading the whole text.
- To customize a type, implement `MarshalJSON` and `UnmarshalJSON` (or the `encoding.TextMarshaler` interfaces for string-like values).
- `json.RawMessage` delays decoding of part of a document until you know its type.
- Always check the error from `Unmarshal` and `Decode`. Treat any input from outside your program as untrusted. Use `http.MaxBytesReader` or `io.LimitReader` to bound its size.
- A new, stricter JSON implementation arrives in the standard library as `encoding/json/v2`. See Chapter 37.

### Common mistakes
- Forgetting to `Flush` a `bufio.Writer` or `csv.Writer`.
- Reading entire huge files with `ReadFile` when streaming would do.
- Forgetting that unexported struct fields are silently skipped by JSON.
- Not closing files, which leaks descriptors.
- Trusting the size of an upload or response body.

### Best practices
- Accept `io.Reader` and `io.Writer` in your functions, not file names. It makes code testable.
- Defer `Close` right after a successful open.
- Use `filepath.Join`, never string concatenation, for paths.
- Validate and limit all external input.

### Exercises
1. [easy] Count lines, words, and bytes in a file like `wc`.
2. [easy] Copy a file using `io.Copy`.
3. [medium] Read a CSV of people, convert to a slice of structs, and write it as JSON.
4. [medium] Find the ten largest files under a directory with `WalkDir`.
5. [hard] Write a function that accepts `fs.FS` and returns all `.md` files, then test it with `fstest.MapFS`.
6. [hard] Implement `io.Writer` that counts bytes and lines passing through, then wrap `os.Stdout` with it.

### Mini challenge
Write a `jsonlines` tool that reads a huge file of JSON objects (one per line) and prints only those where `status == "error"`, without loading the whole file.

### Go deeper
Learning Go chapter 13 (io, json); Go Cookbook chapters 7, 8, 9; Go Standard Library Cookbook chapters 5 and 6.

***

## Chapter 14: Programs and Their Environment

[Back to the table of contents](#table-of-contents)

### What you will learn
- Command-line arguments and the `flag` package
- Environment variables
- Signals and graceful shutdown
- Running external programs safely

### Start here: how a program talks to its surroundings

A running program does not live alone. It is started by someone, it receives settings, it may be told to stop, and it reports whether it worked. This section explains those connections from scratch.

#### Processes

A **process** is a running instance of a program. If you start the same program twice, you get two processes. The operating system gives each process its own memory and a number called the **PID** (process ID). A process can start other processes, called **child processes**.

#### Command-line arguments

When you type a command in the terminal, everything after the program name is handed to the program as a list of strings called the **arguments**. In `copy a.txt b.txt`, the program `copy` receives `a.txt` and `b.txt`. In Go they arrive in the slice `os.Args`; the first item (`os.Args[0]`) is the program's own name, and the real arguments start at index 1.

```go
package main

import (
	"fmt"
	"os"
)

func main() {
	args := os.Args[1:] // skip the program name
	fmt.Println("number of arguments:", len(args))
	for i, a := range args {
		fmt.Println(i, a)
	}
}
```

Run `go run . hello world` and it prints 2 arguments: `0 hello` and `1 world`.

#### Flags

Typing positions only (`copy a.txt b.txt`) gets confusing with many options. **Flags** are named options, like `-count 3` or `-verbose`. The `flag` package defines them, gives defaults, and writes the help text for you:

```go
package main

import (
	"flag"
	"fmt"
	"strings"
)

func main() {
	name := flag.String("name", "world", "who to greet") // flag name, default value, help text
	times := flag.Int("times", 1, "how many times")
	loud := flag.Bool("loud", false, "use capital letters")
	flag.Parse() // reads os.Args and fills in the values

	msg := "Hello, " + *name + "!"
	if *loud {
		msg = strings.ToUpper(msg)
	}
	for i := 0; i < *times; i++ {
		fmt.Println(msg)
	}
}
```

The flag functions return **pointers** (Chapter 6), which is why you write `*name` to get the value after `flag.Parse()`. Run `go run . -name Ana -times 2 -loud` and you get two lines of `HELLO, ANA!`. Run it with no flags and you get `Hello, world!`. Run `go run . -h` for automatic help.

#### Environment variables

An **environment variable** is a named text setting (`NAME=value`) that the operating system passes to every process it starts. Programs read them for configuration that changes between machines: a database address, a secret key, a mode switch. They are especially popular for containers and servers, because you can change behavior without changing the program.

How to set one for a single command:
- Linux and macOS: `PORT=9090 ./myprogram`
- Windows PowerShell: `$env:PORT="9090"; .\myprogram.exe`

```go
package main

import (
	"fmt"
	"os"
)

func main() {
	os.Setenv("APP_MODE", "test") // normally set outside, here just for the demo

	mode := os.Getenv("APP_MODE") // "" if it does not exist
	fmt.Println("mode:", mode)

	value, found := os.LookupEnv("NOT_SET") // tells you whether it exists at all
	fmt.Printf("%q %v\n", value, found)     // "" false
}
```

Never print secrets such as passwords or API keys read from the environment.

#### Exit codes

When a process ends, it leaves behind a small whole number, its **exit code**. By convention **0 means success** and **any other number means failure**. Scripts and tools check this code. In Go, returning from `main` normally gives 0, and `os.Exit(1)` ends the program immediately with code 1:

```go
if err != nil {
	fmt.Fprintln(os.Stderr, "error:", err)
	os.Exit(1)
}
```

Careful: `os.Exit` stops everything immediately and skips any `defer`red cleanup.

#### Signals

A **signal** is a short message the operating system sends to a process. When you press Ctrl+C in the terminal, the process receives the **SIGINT** (interrupt) signal, and by default it stops. Servers and container platforms send **SIGTERM** to say "please shut down". A well-behaved program catches these signals, finishes what it is doing, saves its data, and then exits. This is called **graceful shutdown**, and it is the opposite of being killed in the middle of a write.

#### Running other programs

Your program can start other programs (like `git` or `ls`) with the `os/exec` package, give them input, and capture their output. One safety rule is crucial: **pass each argument separately** (`exec.Command("echo", userText)`). Never glue user input into one long string for a shell to interpret, because someone could sneak in extra commands. That attack is called **command injection**.

### Arguments and flags

`os.Args` holds the raw command line (`os.Args[0]` is the program). For anything beyond trivial, use `flag`.

```go
package main

import (
	"flag"
	"fmt"
	"os"
	"time"
)

func main() {
	host := flag.String("host", "localhost", "server host")
	port := flag.Int("port", 8080, "server port")
	verbose := flag.Bool("v", false, "verbose output")
	timeout := flag.Duration("timeout", 5*time.Second, "request timeout")
	flag.Parse()

	if flag.NArg() == 0 {
		fmt.Fprintln(os.Stderr, "usage: tool [flags] <command>")
		flag.PrintDefaults()
		os.Exit(2)
	}
	fmt.Println(*host, *port, *verbose, *timeout, flag.Args())
}
```

Notes:
- Flags go before positional arguments. `flag.Args()` returns what is left.
- Go flags accept `-port 9000`, `-port=9000`, and also double-dash forms, which the package treats the same way.
- For subcommands (`tool serve`, `tool migrate`), create one `flag.NewFlagSet` per subcommand and parse `os.Args[2:]`.
- Bigger tools often use a library such as cobra, but the standard `flag` package is enough for most programs.

### Environment variables

```go
package main

import (
	"fmt"
	"os"
)

func getenv(key, fallback string) string {
	if v, ok := os.LookupEnv(key); ok {
		return v
	}
	return fallback
}

func main() {
	fmt.Println(getenv("APP_MODE", "dev"))
	os.Setenv("TOKEN", "abc")
	fmt.Println(os.ExpandEnv("token is $TOKEN"))

	wd, _ := os.Getwd()
	host, _ := os.Hostname()
	fmt.Println(wd, host, os.Getpid())
}
```

`os.Getenv` cannot tell "unset" from "set to empty". Use `LookupEnv` when that matters. Configuration through environment variables is the standard for containers. Do not print secrets from the environment to logs.

### Signals and graceful shutdown

Servers should finish in-flight work when asked to stop (Ctrl+C sends `SIGINT`, container orchestrators send `SIGTERM`). `signal.NotifyContext` makes this short.

```go
package main

import (
	"context"
	"fmt"
	"os"
	"os/signal"
	"syscall"
	"time"
)

func main() {
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()

	ticker := time.NewTicker(500 * time.Millisecond)
	defer ticker.Stop()

	timeout := time.After(2 * time.Second) // so this demo ends by itself
	for {
		select {
		case <-ctx.Done():
			fmt.Println("shutdown requested, cleaning up")
			time.Sleep(100 * time.Millisecond) // pretend cleanup
			return
		case <-timeout:
			fmt.Println("demo finished")
			return
		case t := <-ticker.C:
			fmt.Println("working", t.Format("15:04:05"))
		}
	}
}
```

The full graceful shutdown of an HTTP server is shown in Chapter 31. Remember that `os.Exit` ends the program immediately and skips deferred calls, and `log.Fatal` calls `os.Exit(1)`.

### Running external programs

`os/exec` starts other programs.

```go
package main

import (
	"context"
	"fmt"
	"os/exec"
	"time"
)

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
	defer cancel()

	cmd := exec.CommandContext(ctx, "echo", "hello from a child process")
	out, err := cmd.Output() // captures stdout
	if err != nil {
		fmt.Println("failed:", err)
		return
	}
	fmt.Printf("%s", out)
	fmt.Println("exit code:", cmd.ProcessState.ExitCode())
}
```

Useful variants:
- `Run` runs and waits. `Start` and `Wait` let you do other things in between.
- `CombinedOutput` captures stdout and stderr together.
- `StdinPipe`, `StdoutPipe`, and `StderrPipe` let you stream to and from the child.
- `cmd.Env`, `cmd.Dir`, and `cmd.Stdout = os.Stdout` control the environment and plumbing.

**Security warning:** never build a shell command by joining user input into a string and running it through `sh -c`. That is command injection. Pass each argument separately, as shown, so the arguments are never interpreted by a shell. Validate any value that selects a program or a path. `exec.Command` does not use a shell by default.

### Runtime information

`runtime.NumCPU()`, `runtime.GOMAXPROCS(0)`, `runtime.GOOS`, `runtime.Version()`, and `runtime.NumGoroutine()` help with diagnostics and sizing worker pools.

### Common mistakes
- Using `os.Getenv` when unset and empty must be distinguished.
- Calling `os.Exit` or `log.Fatal` in code that has deferred cleanup.
- Passing user-controlled strings to a shell.
- Ignoring `SIGTERM` and getting killed mid-request in containers.

### Best practices
- Parse flags in `main` and pass settings down as values; avoid global flag variables inside libraries.
- Give every long-running program a `signal.NotifyContext`-driven shutdown path.
- Always give child processes a timeout through `CommandContext`.
- Exit with a non-zero code on failure so scripts and CI can detect it.

### Exercises
1. [easy] Write a program that prints its arguments in reverse order.
2. [easy] Add `-n` and `-upper` flags to an `echo` clone.
3. [medium] Run `ls` (or `dir` on Windows) with a timeout and print its output line by line.
4. [medium] Build a program with `serve` and `version` subcommands using `flag.FlagSet`.
5. [hard] Write a worker that processes a queue and, on `SIGINT`, finishes the current job and exits cleanly.

### Mini challenge
Write a tiny "task runner" that reads commands from a config file and runs each one with a timeout, collecting exit codes and printing a summary table.

### Go deeper
Go Standard Library Cookbook chapter 1; Go Cookbook chapter 3 (handling interrupts) and chapter 6 (command-line input); Learning Go chapter 12 (shutdown ideas).

***
## Chapter 15: Logging

[Back to the table of contents](#table-of-contents)

### What you will learn
- The classic `log` package
- Structured logging with `log/slog`
- Log levels, handlers, and good logging habits

### Start here: what logging is and why it exists

#### The problem with print statements

When something goes wrong in a program running on a server, you cannot sit next to it with a debugger. You need a **record** of what happened, written while it happened, that you can read afterwards. A record like this is called a **log**, and each line in it is a **log entry** or **log message**. Think of the flight recorder in an airplane.

You could use `fmt.Println`, but good logs need more:
- **A timestamp** on every line, so you can tell when things happened.
- **A severity level**, so you can find the important lines among thousands.
- **A place that is not your normal output.** Normal output is the program's result (a table, a file). Logs are about the program itself, so they go to a different stream, usually standard error.
- **Structure**, so a machine can search and count them.

#### Severity levels

Almost every logging system uses these levels, from least to most serious:

| Level | Use it for |
|:-|:-|
| **Debug** | very detailed information for developers, normally switched off |
| **Info** | normal events: "server started on port 8080" |
| **Warn** | something unexpected happened but the program continues: "cache is full" |
| **Error** | an operation failed: "could not save order 123" |

You choose a minimum level at run time, for example "show Info and above", so you can turn debug detail on only when investigating.

#### The simple log package

```go
package main

import "log"

func main() {
	log.SetFlags(0) // 0 removes the timestamp so the output below is predictable
	log.Println("starting up")
	log.Printf("loaded %d items", 3)
}
```

By default, the `log` package writes to standard error and adds the date and time. It has no levels. `log.Fatal(...)` prints and then exits with code 1, and `log.Panic(...)` prints and then panics.

#### Structured logging with slog

Free-form sentences are hard for programs to search ("find every login by user 42"). **Structured logging** writes a message plus labeled values (key and value pairs). The standard `log/slog` package does this:

```go
package main

import (
	"log/slog"
	"os"
)

func main() {
	// A handler decides the output format. This one removes the time so the output is predictable.
	handler := slog.NewTextHandler(os.Stdout, &slog.HandlerOptions{
		ReplaceAttr: func(groups []string, a slog.Attr) slog.Attr {
			if a.Key == slog.TimeKey {
				return slog.Attr{}
			}
			return a
		},
	})
	logger := slog.New(handler)

	logger.Info("server started", "port", 8080)
	logger.Warn("disk almost full", "percent", 93)
	logger.Error("save failed", "order", 123, "reason", "timeout")
}
```

Output:

```
level=INFO msg="server started" port=8080
level=WARN msg="disk almost full" percent=93
level=ERROR msg="save failed" order=123 reason=timeout
```

Each line is a set of `key=value` pairs. Swap `NewTextHandler` for `NewJSONHandler` and the same call produces JSON, which log collection systems love.

#### What to log, and what never to log

- **Do log:** start and stop events, errors (with context such as ids), slow operations, important decisions, and request identifiers so one user's journey can be followed.
- **Do not log secrets:** passwords, tokens, keys, full card numbers, private personal data. Logs are copied around, stored for months, and read by many people.
- **Do not log the same error at every level of the call chain.** Return errors upward and log them once where you handle them (Chapter 9).
- **Do not log inside a tight loop** that runs millions of times, or the logging becomes the bottleneck.

#### Where do logs go?

In small programs, to the terminal. On servers, the usual advice is to write logs to standard output or standard error and let the platform collect them (Docker, Kubernetes, systemd), rather than managing log files yourself.

### The log package

`log` writes timestamped lines to standard error by default.

```go
package main

import (
	"log"
	"os"
)

func main() {
	log.Println("starting")
	log.SetPrefix("app: ")
	log.SetFlags(log.Ldate | log.Ltime | log.Lshortfile) // add file:line

	f, err := os.CreateTemp("", "app*.log")
	if err != nil {
		log.Fatal(err) // prints and calls os.Exit(1)
	}
	defer os.Remove(f.Name())
	defer f.Close()

	logger := log.New(f, "worker: ", log.LstdFlags)
	logger.Printf("job %d done", 42)
}
```

`log.Fatal` ends the process without running deferred functions, and `log.Panic` panics after logging. Use them only in `main` or tiny tools.

The plain `log` package has no levels and no structure. It is fine for small programs.

### Structured logging with slog

Go 1.21 added `log/slog`. Instead of free-form text, you log a message plus key-value pairs. Machines can parse the result, and humans can still read it.

```go
package main

import (
	"log/slog"
	"os"
)

func main() {
	opts := &slog.HandlerOptions{Level: slog.LevelDebug}
	logger := slog.New(slog.NewJSONHandler(os.Stdout, opts))
	slog.SetDefault(logger)

	slog.Info("user logged in", "user_id", 42, "ip", "10.0.0.5")
	slog.Warn("slow query", "ms", 1200)
	slog.Debug("cache miss", "key", "a1")

	reqLog := logger.With("request_id", "r-123") // attach fields once
	reqLog.Error("payment failed", "reason", "card declined")

	g := logger.WithGroup("db")
	g.Info("connected", "host", "localhost", "port", 5432)
}
```

Key ideas:
- **Levels:** `Debug`, `Info`, `Warn`, `Error`. Set the minimum level in `HandlerOptions`. A `slog.LevelVar` lets you change it while the program runs.
- **Handlers:** `NewTextHandler` writes `key=value` lines (good for terminals), and `NewJSONHandler` writes JSON (good for log collectors). You can write your own handler to send logs anywhere.
- **Attributes:** pass key-value pairs as alternating arguments, or use `slog.String`, `slog.Int`, and friends with `LogAttrs` for fewer allocations.
- **Context:** `InfoContext(ctx, ...)` lets a custom handler pull a request ID or trace ID out of the context.
- `ReplaceAttr` in `HandlerOptions` can rename fields or redact secrets.

### Logging habits that pay off
- Log events, not noise. Ask what you would want to see at three in the morning during an outage.
- Include identifiers (request ID, user ID, job ID) so one request can be followed across services.
- **Never log secrets**: passwords, tokens, keys, full card numbers. Redact them.
- Do not log the same error at every layer. Return it, and log once at the boundary (Chapter 9).
- Write logs to standard output or standard error and let the platform collect them. Log files inside containers are usually a mistake.
- Avoid logging inside tight loops. It slows programs and floods storage.

### Common mistakes
- Using `log.Fatal` in library code.
- Logging sensitive data.
- Building huge message strings with `Sprintf` when key-value attributes would do.
- Forgetting to set the level and getting either too much or too little output.

### Best practices
- Create one configured logger in `main` and pass it down, or use `slog.SetDefault` once at start-up.
- Use JSON in production and text in development.
- Add the same few fields (service, version, request ID) to every line.

### Exercises
1. [easy] Log three messages at different levels and filter out debug output.
2. [medium] Write an HTTP middleware (Chapter 31) that logs method, path, status, and duration with `slog`.
3. [medium] Use `ReplaceAttr` to mask any attribute named `password`.
4. [hard] Write a custom `slog.Handler` that also counts how many errors were logged.

### Mini challenge
Make a small CLI that has `-log-level` and `-log-format` flags to choose level and text or JSON output.

### Go deeper
Learning Go chapter 13 (structured logging); Go Cookbook chapter 4; Go Standard Library Cookbook chapter 11.

***

## Chapter 16: Data Structures and Sorting

[Back to the table of contents](#table-of-contents)

### What you will learn
- Stacks, queues, sets, linked lists, heaps, and graphs in Go
- Sorting and searching with `sort` and `slices`
- An LRU cache and Dijkstra's algorithm

### Start here: data structures, algorithms, and Big-O

#### Data structures

A **data structure** is a particular way of organizing data so that certain operations are fast and easy. You already know three: the **slice** (an ordered list), the **map** (look up by key), and the **struct** (a group of named fields). Others, which the chapter builds, are shaped for other jobs. Here they are in plain words:

- **Stack:** a pile where you only add and remove at the top, like plates. **Last in, first out (LIFO)**. Used for "undo", and for tracking nested calls.
- **Queue:** a line where you add at the back and remove from the front, like people waiting. **First in, first out (FIFO)**. Used for tasks waiting to be processed.
- **Linked list:** items that each point to the next one, like a treasure hunt where each clue tells you where the next one is. Easy to insert in the middle, slow to find the 500th item.
- **Set:** a collection with no duplicates, where you ask "is this in it?". In Go: a `map` with empty values.
- **Heap (priority queue):** a collection where you can always grab the most important item quickly (for example the smallest number), no matter the order they were added.
- **Tree:** items arranged like a family tree: a root, with children, who have children. Folders on your disk form a tree.
- **Graph:** items (called **nodes**) connected by links (called **edges**), like cities and roads. Maps and social networks are graphs.

#### Algorithms

An **algorithm** is a step-by-step method for solving a problem: "to find a name in a phone book, open it in the middle; if the name comes earlier, look in the first half, otherwise the second half; repeat". Two typical families are **searching** (finding an item) and **sorting** (putting items in order).

#### How do we compare algorithms? Big-O

Two correct algorithms can differ enormously in speed once the data gets large. **Big-O notation** is a shorthand for how the work grows when the amount of data, called **n**, grows. It ignores small details and machine speed and asks only: if I double n, what happens to the number of steps?

| Notation | Name | If n doubles... | Example |
|:-|:-|:-|:-|
| O(1) | constant | same work | read `list[5]`, look up a map key |
| O(log n) | logarithmic | one more step | binary search in a sorted list |
| O(n) | linear | twice the work | look through every item |
| O(n log n) | linearithmic | a bit more than double | good sorting algorithms |
| O(n squared) | quadratic | four times the work | comparing every item with every other |

For 1,000,000 items, O(n) is about a million steps, but O(log n) is about 20, and O(n squared) is a trillion, which is hopeless. Choosing the right structure often matters more than any other optimization.

A concrete demonstration: look for a number in a **sorted** list of 1,000 items, first by checking one at a time (**linear search**), then by repeatedly halving (**binary search**).

```go
package main

import "fmt"

func linearSearch(items []int, target int) (index, steps int) {
	for i, v := range items {
		steps++
		if v == target {
			return i, steps
		}
	}
	return -1, steps
}

func binarySearch(items []int, target int) (index, steps int) {
	low, high := 0, len(items)-1
	for low <= high {
		steps++
		mid := (low + high) / 2 // look at the middle item
		switch {
		case items[mid] == target:
			return mid, steps
		case items[mid] < target:
			low = mid + 1 // the target must be in the upper half
		default:
			high = mid - 1 // the target must be in the lower half
		}
	}
	return -1, steps
}

func main() {
	items := make([]int, 1000)
	for i := range items {
		items[i] = i // sorted: 0, 1, 2, ... 999
	}
	_, linear := linearSearch(items, 999)
	_, binary := binarySearch(items, 999)
	fmt.Println("linear steps:", linear) // 1000
	fmt.Println("binary steps:", binary) // about 10
}
```

Doubling the list to 2,000 items would double the linear steps but add only **one** binary step. Binary search only works if the list is sorted, which shows a typical trade-off: sorting costs time up front and makes many later searches cheap.

**Space versus time.** Often you can make something faster by using more memory (for example a map that remembers earlier answers). Choosing between them is a core part of design.

#### How to choose in Go

- Need an ordered list? **Slice**.
- Need to look something up by a key, or to remove duplicates? **Map**.
- Need a stack? A slice, adding and removing at the end.
- Need a queue? A slice or a channel.
- Need "smallest first"? `container/heap`.
- Do not reach for an exotic structure until the simple ones prove too slow. **Measure first** (Chapter 35).

### Built-ins first

Go does not ship a rich collection library, because slices and maps cover most needs.

- **Stack:** a slice. Push with `append`, pop by shrinking the slice.
- **Queue:** a slice with a head index, or a ring buffer for long-lived queues. Pure `q = q[1:]` can leak the front elements' memory until the slice is reallocated, so for large queues clear the removed element or use a different structure.
- **Set:** `map[T]struct{}` (Chapter 3), or the generic `Set[T]` from Chapter 8.

### container/list

A doubly linked list from the standard library:

```go
package main

import (
	"container/list"
	"fmt"
)

func main() {
	l := list.New()
	e4 := l.PushBack(4)
	e1 := l.PushFront(1)
	l.InsertBefore(3, e4)
	l.InsertAfter(2, e1)
	for e := l.Front(); e != nil; e = e.Next() {
		fmt.Print(e.Value, " ")
	}
	fmt.Println()
}
```

Values are stored as `any`, so you must assert them back. Linked lists are slower than slices for most workloads because of poor memory locality. Their real strength is O(1) insertion and removal when you already hold an element, which is why they appear inside LRU caches.

### An LRU cache

An LRU (least recently used) cache keeps the most recently used items and evicts the oldest. A map gives O(1) lookup and a list gives O(1) reordering.

```go
package main

import (
	"container/list"
	"fmt"
)

type entry struct {
	key string
	val int
}

type LRU struct {
	cap   int
	ll    *list.List
	items map[string]*list.Element
}

func NewLRU(capacity int) *LRU {
	return &LRU{cap: capacity, ll: list.New(), items: map[string]*list.Element{}}
}

func (c *LRU) Get(key string) (int, bool) {
	if el, ok := c.items[key]; ok {
		c.ll.MoveToFront(el)
		return el.Value.(*entry).val, true
	}
	return 0, false
}

func (c *LRU) Put(key string, val int) {
	if el, ok := c.items[key]; ok {
		el.Value.(*entry).val = val
		c.ll.MoveToFront(el)
		return
	}
	c.items[key] = c.ll.PushFront(&entry{key, val})
	if c.ll.Len() > c.cap {
		oldest := c.ll.Back()
		c.ll.Remove(oldest)
		delete(c.items, oldest.Value.(*entry).key)
	}
}

func main() {
	c := NewLRU(2)
	c.Put("a", 1)
	c.Put("b", 2)
	c.Get("a")    // a is now most recent
	c.Put("c", 3) // evicts b
	_, okB := c.Get("b")
	_, okA := c.Get("a")
	fmt.Println(okA, okB) // true false
}
```

This cache is not safe for concurrent use. Wrap it with a `sync.Mutex` (Chapter 20) if goroutines share it.

### container/heap and priority queues

`container/heap` turns any type that implements `heap.Interface` into a priority queue. You supply `Len`, `Less`, `Swap`, `Push`, and `Pop`, then call `heap.Push` and `heap.Pop` (not your own methods directly).

### Graphs and shortest paths

A graph is easily stored as an adjacency list. Dijkstra's algorithm finds the shortest distance from one node to every other when all edge weights are non-negative.

```go
package main

import (
	"container/heap"
	"fmt"
)

type Edge struct{ To, W int }

type Item struct{ node, dist int }

type PQ []Item

func (p PQ) Len() int           { return len(p) }
func (p PQ) Less(i, j int) bool { return p[i].dist < p[j].dist }
func (p PQ) Swap(i, j int)      { p[i], p[j] = p[j], p[i] }
func (p *PQ) Push(x any)        { *p = append(*p, x.(Item)) }
func (p *PQ) Pop() any {
	old := *p
	n := len(old)
	it := old[n-1]
	*p = old[:n-1]
	return it
}

func dijkstra(g [][]Edge, src int) []int {
	const inf = int(^uint(0) >> 1)
	dist := make([]int, len(g))
	for i := range dist {
		dist[i] = inf
	}
	dist[src] = 0
	pq := &PQ{{src, 0}}
	for pq.Len() > 0 {
		cur := heap.Pop(pq).(Item)
		if cur.dist > dist[cur.node] {
			continue // stale entry
		}
		for _, e := range g[cur.node] {
			if nd := cur.dist + e.W; nd < dist[e.To] {
				dist[e.To] = nd
				heap.Push(pq, Item{e.To, nd})
			}
		}
	}
	return dist
}

func main() {
	g := make([][]Edge, 5)
	add := func(a, b, w int) {
		g[a] = append(g[a], Edge{b, w})
		g[b] = append(g[b], Edge{a, w})
	}
	add(0, 1, 4)
	add(0, 2, 1)
	add(2, 1, 2)
	add(1, 3, 1)
	add(2, 3, 5)
	fmt.Println(dijkstra(g, 0)) // [0 3 1 4 9223372036854775807]
}
```

Node 4 is not connected, so it keeps the "infinite" distance.

### Sorting and searching

Prefer the generic `slices` package. It is faster and easier than the older `sort` package.

```go
package main

import (
	"cmp"
	"fmt"
	"slices"
	"sort"
)

type Emp struct {
	Name string
	Dept string
	Pay  int
}

func main() {
	nums := []int{5, 2, 9, 1}
	slices.Sort(nums)
	fmt.Println(nums, slices.IsSorted(nums))
	i, found := slices.BinarySearch(nums, 5)
	fmt.Println(i, found)

	emps := []Emp{{"Ana", "eng", 120}, {"Bo", "ops", 90}, {"Cy", "eng", 100}}
	slices.SortStableFunc(emps, func(a, b Emp) int { // stable keeps equal items in order
		if c := cmp.Compare(a.Dept, b.Dept); c != 0 {
			return c
		}
		return cmp.Compare(b.Pay, a.Pay) // higher pay first
	})
	fmt.Println(emps)

	// older API, still common in existing code
	sort.Slice(emps, func(i, j int) bool { return emps[i].Name < emps[j].Name })
	fmt.Println(emps)
}
```

`sort.Slice` and `slices.SortFunc` are not stable. Use the `Stable` variants when equal items must keep their original order. Sorting maps means sorting their keys (Chapter 3).

### Common mistakes
- Using `container/list` when a slice would be simpler and faster.
- Calling a heap's `Push` method directly instead of `heap.Push`.
- Assuming sort is stable.
- Sharing a map-and-list cache between goroutines without a lock.

### Best practices
- Start with slices and maps; reach for specialized structures only when needed.
- Encapsulate structures behind small types with methods.
- Measure before choosing a fancy structure (Chapter 35).

### Exercises
1. [easy] Implement a stack with generics and test push, pop, and empty cases.
2. [easy] Sort a slice of words by length, then alphabetically.
3. [medium] Implement a queue with a ring buffer.
4. [medium] Add a mutex to the LRU cache and test it with `-race`.
5. [hard] Implement breadth-first search on a grid to find the shortest path through a maze.
6. [very hard] Implement a thread-safe priority job queue where jobs with equal priority run in submission order.

### Mini challenge
Build a "top K frequent words" tool: count words with a map, then use a heap of size K to keep the top results.

### Go deeper
Go Cookbook chapters 13 and 14; Go Standard Library Cookbook chapter 11 (sorting).

***

## Chapter 17: Reflection, unsafe, and cgo

[Back to the table of contents](#table-of-contents)

### What you will learn
- What reflection can and cannot do
- Reading struct tags, setting values, and the cost of reflection
- `unsafe` basics: sizes, alignment, and why it is dangerous
- When cgo is appropriate

These are the tools at the edge of the language. Most programs never need them. Knowing what they do helps you read library code and avoid misusing them.

### Start here: the advanced edge of the language

This chapter covers three tools that most programs, and almost all beginners, never need: **reflection**, **unsafe**, and **cgo**. You should know what they are so that you can read other people's code and recognize when a library uses them. If this is your first time through the book, you may skim this chapter and come back later.

#### Reflection: a program examining itself

Normally you write code for types you know in advance: you know `Person` has a `Name` field. **Reflection** lets a program look at values whose type it does not know until it runs: "what type is this? what fields does it have? what are their names and tags?". Think of a mirror: the program looks at its own structure.

Why would anyone need that? Because some libraries must handle **any** type you give them. The JSON package, for example, can convert a struct it has never seen into text, by looking at its fields. That is reflection at work.

```go
package main

import (
	"fmt"
	"reflect"
)

type Person struct {
	Name string `json:"name"`
	Age  int    `json:"age"`
}

func describe(v any) {
	t := reflect.TypeOf(v)    // the type
	val := reflect.ValueOf(v) // the value
	fmt.Println("type:", t, "| kind:", t.Kind())
	if t.Kind() == reflect.Struct {
		for i := 0; i < t.NumField(); i++ {
			field := t.Field(i)
			fmt.Printf("  field %s (%s) = %v, tag: %s\n",
				field.Name, field.Type, val.Field(i), field.Tag.Get("json"))
		}
	}
}

func main() {
	describe(42)
	describe(Person{Name: "Ana", Age: 31})
}
```

Output:

```
type: int | kind: int
type: main.Person | kind: struct
  field Name (string) = Ana, tag: name
  field Age (int) = 31, tag: age
```

New words: the **type** is the exact type (`main.Person`), and the **kind** is its category (`struct`, `int`, `slice`, and so on).

Reflection is flexible but has costs: it is slower, the compiler cannot check it (mistakes become run-time panics), and the code is harder to read. Use ordinary code, interfaces, or generics whenever they can do the job.

#### unsafe: stepping outside the safety rules

Go normally protects you: you cannot read memory that does not belong to a variable, and types cannot be mixed up. The `unsafe` package **removes those protections** for rare low-level jobs, like measuring the exact memory layout of a struct or converting between types without copying. A mistake can corrupt memory or crash with no clear message. As a beginner, treat `unsafe` as a "do not touch" sign. We use only its harmless `Sizeof` function, which reports how many bytes a type uses.

**Padding** is why struct sizes can surprise you. Processors read memory fastest when a value sits at an address that is a multiple of its size, so the compiler inserts invisible unused bytes between fields. Reordering fields from largest to smallest can shrink a struct.

#### cgo: calling C

Millions of useful libraries are written in C. **cgo** lets Go code call them. You write a special comment with C code or `#include` lines directly above `import "C"`, and then call C functions as `C.name(...)`. It is a bridge between two languages.

The bridge has a toll: calls are slower, you need a C compiler installed, cross-compiling becomes harder, and memory from C is not cleaned up by Go's garbage collector (you must free it yourself). So the advice is: prefer a pure Go library when one exists, and keep cgo code in a small, well-tested corner.

#### How to decide

Ask yourself in order: can I solve this with normal types, interfaces, and generics? If yes, do that. Only when a library, a serialization format, or a measured performance problem truly requires it, reach for reflection. Almost never reach for `unsafe` or `cgo`.

### Reflection

The `reflect` package lets a program inspect types and values at runtime. Libraries like `encoding/json` and ORMs depend on it.

Key ideas:
- `reflect.TypeOf(x)` gives a `reflect.Type`. `reflect.ValueOf(x)` gives a `reflect.Value`.
- A type's **Kind** is its category: `Int`, `String`, `Struct`, `Slice`, `Ptr`, and so on. A `type Celsius float64` has the name `Celsius` and the kind `Float64`.
- To change a value, you need a pointer: `reflect.ValueOf(&x).Elem()`, and the field must be exported and settable (`CanSet`).

```go
package main

import (
	"fmt"
	"reflect"
)

type Config struct {
	Host    string `validate:"required" env:"HOST"`
	Port    int    `validate:"required" env:"PORT"`
	Debug   bool   `env:"DEBUG"`
	private int
}

func describe(v any) {
	t := reflect.TypeOf(v)
	val := reflect.ValueOf(v)
	if t.Kind() != reflect.Struct {
		fmt.Println("not a struct:", t)
		return
	}
	for i := 0; i < t.NumField(); i++ {
		f := t.Field(i)
		if !f.IsExported() {
			continue
		}
		fmt.Printf("%-6s %-6s env=%q value=%v\n",
			f.Name, f.Type, f.Tag.Get("env"), val.Field(i).Interface())
	}
}

func setField(ptr any, name string, value any) error {
	v := reflect.ValueOf(ptr).Elem()
	f := v.FieldByName(name)
	if !f.IsValid() || !f.CanSet() {
		return fmt.Errorf("cannot set %s", name)
	}
	nv := reflect.ValueOf(value)
	if nv.Type() != f.Type() {
		return fmt.Errorf("type mismatch: %s vs %s", nv.Type(), f.Type())
	}
	f.Set(nv)
	return nil
}

func main() {
	c := Config{Host: "localhost", Port: 8080}
	describe(c)
	fmt.Println(setField(&c, "Port", 9090), c.Port)
	fmt.Println(setField(&c, "private", 1))
}
```

When reflection is worth it:
- Generic marshaling and unmarshaling, validation by struct tags, dependency injection frameworks, and test helpers.

When it is not:
- Everyday application logic. Reflection is slower than ordinary code, bypasses compile-time checks, and produces runtime panics instead of compile errors. Prefer interfaces and generics.

Other facts:
- `reflect.DeepEqual` compares almost anything, but it is slow and mostly meant for tests. For slices and maps, use `slices.Equal` and `maps.Equal`.
- Reflection can create new values (`reflect.New`, `reflect.MakeSlice`, `reflect.MakeFunc`), but it cannot add methods to a type. Building structs at runtime with reflection is possible but almost never wise.
- Checking whether an interface holds a nil pointer is one of the few quick wins: `reflect.ValueOf(x).IsNil()` (only valid for pointer-like kinds).

### unsafe

The `unsafe` package breaks Go's type and memory safety on purpose. It is used for low-level performance work and binary data handling.

```go
package main

import (
	"fmt"
	"unsafe"
)

type A struct {
	a bool  // 1 byte, then padding
	b int64 // 8 bytes
	c bool  // 1 byte, then padding
}

type B struct {
	b int64
	a bool
	c bool
}

func main() {
	fmt.Println(unsafe.Sizeof(A{}), unsafe.Sizeof(B{})) // 24 16
	fmt.Println(unsafe.Offsetof(A{}.b), unsafe.Alignof(int64(0)))
}
```

The compiler inserts padding so each field is aligned, which is why reordering fields from largest to smallest can shrink a struct. This matters only when you store millions of them.

Other `unsafe` tools:
- `unsafe.Pointer` converts between pointer types. Only a few conversion patterns are legal, and breaking them can corrupt memory or crash the program.
- `unsafe.String`, `unsafe.StringData`, `unsafe.Slice`, and `unsafe.SliceData` (Go 1.20) allow zero-copy conversions between strings and byte slices. Never modify the bytes behind a string.
- Reading unexported fields through `unsafe` can work, but it makes your code depend on another package's private layout and will break without warning.
- `go vet` checks some `unsafe.Pointer` misuse, and `go test -race` enables extra pointer checks.

Treat any use of `unsafe` as a last resort and isolate it behind a small, well-tested function.

### cgo

cgo lets Go call C code. You write a special comment before `import "C"`.

```go
package main

// note: needs a C compiler

/*
#include <stdlib.h>
#include <string.h>

static int add(int a, int b) { return a + b; }
*/
import "C"

import (
	"fmt"
	"unsafe"
)

func main() {
	fmt.Println(C.add(2, 3))

	cs := C.CString("hello")         // allocates C memory
	defer C.free(unsafe.Pointer(cs)) // you must free it
	fmt.Println(C.strlen(cs))
}
```

Remember:
- cgo is for integrating with existing C libraries, **not for speed**. Each call across the boundary costs far more than a normal Go call.
- It makes cross-compilation harder (you need a C toolchain for the target) and disables fully static builds unless you take extra care.
- Memory returned by C is not managed by the Go garbage collector.
- Setting `CGO_ENABLED=0` builds without cgo. Pure-Go alternatives exist for many common needs.

### Common mistakes
- Using reflection where an interface or generic would do.
- Forgetting that reflection cannot set unexported fields.
- Calling `reflect.Value` methods on the wrong kind and causing a panic.
- Using `unsafe` for "speed" without measuring.
- Forgetting to free C strings.

### Best practices
- Hide reflection behind a clear API and test it heavily.
- Cache reflection results (such as parsed struct tags) instead of recomputing them per call.
- Keep `unsafe` and cgo code in tiny packages with a safe public API.

### Exercises
1. [easy] Print the field names and types of any struct passed as `any`.
2. [medium] Write a tiny validator that reads `validate:"required"` tags and reports empty fields.
3. [medium] Reorder the fields of a struct to minimize its `Sizeof` and verify it.
4. [hard] Write a function that fills a struct from environment variables using `env` tags (support string, int, bool).
5. [hard] Write a safe wrapper around a small C function using cgo, including correct memory freeing.

### Mini challenge
Write a mini JSON-like encoder using reflection for structs, slices, maps, strings, ints, and bools.

### Go deeper
Learning Go chapter 16; Go Standard Library Cookbook chapter 11 (struct tags).

***
# Part III: Concurrency

Four of the six source books are mainly about concurrency or networking, so this is the largest part of the book. It starts with ideas, then tools, then patterns, then the hard part: finding and fixing the bugs.

## Chapter 18: Concurrency Foundations

[Back to the table of contents](#table-of-contents)

### What you will learn
- Concurrency versus parallelism
- Processes, threads, and goroutines, and how the Go scheduler works
- Shared memory versus message passing
- The four enemies: races, atomicity bugs, deadlocks, and starvation
- When concurrency is worth it

### Start here: doing many things at once, from scratch

#### The idea: a computer juggles many tasks

So far every program you wrote did one thing at a time: step 1, then step 2, then step 3. That is called **sequential** execution. But your computer is doing many things right now: playing music, downloading a file, and showing this page. Programs that serve many users or wait for slow things (the network, a disk) must do the same. This is the subject of the next ten chapters.

Imagine a cook preparing dinner. A **sequential** cook puts water on to boil, stands there staring at the pot until it boils, then starts chopping vegetables. A smarter cook starts the water, chops while it heats, and checks the oven in between. The second cook is not working faster with their hands; they are not wasting time waiting. That is **concurrency**: managing several tasks whose lifetimes overlap. If you hire a second cook so two people chop at the same moment, that is **parallelism**: truly doing things at the same instant.

- **Concurrency** is about **structure**: dealing with many things at once.
- **Parallelism** is about **execution**: doing many things at the same instant, which needs more than one worker.

A concurrent program can run on a single CPU core, and still be much faster, if the tasks spend a lot of time waiting (for the network, disk, or a user). Waiting is common: a network request may take 100 milliseconds, which is an eternity, millions of CPU steps, during which the processor could be doing something else.

#### Some vocabulary

- **CPU core:** one worker inside the processor chip. Modern computers have several (4, 8, 16...). Each core runs one stream of instructions at a time.
- **Process:** a running program with its own memory (Chapter 14).
- **Thread:** a path of execution **inside** a process. A process can have many threads, which share the process's memory. The operating system schedules threads onto cores, switching rapidly so that many seem to run at once. Threads are heavy: each needs a megabyte-sized reserved stack, and switching between them takes time.
- **Blocking:** when a task has to **wait** (for input, a timer, another task), it is said to be blocked. A blocked task uses no CPU, so the CPU can run something else.
- **Synchronous** code runs and waits for each step to finish. **Asynchronous** code starts something and carries on, handling the result later.

#### Goroutines: Go's lightweight tasks

Go's answer to threads is the **goroutine**. A goroutine is a function running concurrently with the rest of the program. It is much lighter than a thread: it starts with only a couple of kilobytes of memory, and the Go **runtime** (the built-in manager that comes with every Go program) multiplexes thousands or even hundreds of thousands of goroutines onto a few real threads. The part of the runtime that decides who runs next is the **scheduler**.

To start a goroutine, put the keyword `go` in front of a function call:

```go
package main

import (
	"fmt"
	"time"
)

func sayHello() {
	fmt.Println("hello from a goroutine")
}

func main() {
	go sayHello() // start it and carry on immediately
	fmt.Println("hello from main")
	time.Sleep(100 * time.Millisecond) // give the goroutine time to run (a crude trick)
}
```

Important facts the example shows:
1. `go sayHello()` returns **immediately**. The new goroutine runs on its own, at some later moment.
2. **When `main` ends, the whole program ends**, even if goroutines are still running. Without the `Sleep` you would usually see only the "main" line.
3. **The order is not guaranteed.** You cannot assume the goroutine prints before or after `main`. Programs that depend on timing luck are broken.

`time.Sleep` is only for demonstrations. The correct way to wait for goroutines is a **WaitGroup**, a counter: you add one for each goroutine you start, each calls `Done` when it finishes, and `Wait` blocks until the counter returns to zero.

```go
package main

import (
	"fmt"
	"sort"
	"sync"
)

func main() {
	var wg sync.WaitGroup
	var mu sync.Mutex // protects the results slice (explained in Chapter 20)
	var results []int

	for i := 1; i <= 5; i++ {
		wg.Add(1) // one more goroutine to wait for
		go func() {
			defer wg.Done() // tell the WaitGroup when finished
			square := i * i
			mu.Lock()
			results = append(results, square)
			mu.Unlock()
		}()
	}

	wg.Wait()            // block until all five are done
	sort.Ints(results)   // arrival order was random, so sort for a stable display
	fmt.Println(results) // [1 4 9 16 25]
}
```

#### A simulation: why waiting makes concurrency worthwhile

Suppose a task "fetches" something from a slow server and takes 100 ms. Five tasks one after another take 500 ms. Started together, they all wait at the same time and finish in about 100 ms:

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

func fetch(id int) string {
	time.Sleep(100 * time.Millisecond) // pretend the network is slow
	return fmt.Sprintf("result-%d", id)
}

func main() {
	start := time.Now()
	for i := 0; i < 5; i++ {
		fetch(i)
	}
	fmt.Println("one after another:", time.Since(start).Round(100*time.Millisecond))

	start = time.Now()
	var wg sync.WaitGroup
	for i := 0; i < 5; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			fetch(i)
		}()
	}
	wg.Wait()
	fmt.Println("all together:", time.Since(start).Round(100*time.Millisecond))
}
```

This prints about `500ms` and then about `100ms`. That is the payoff.

#### The catch

When tasks only wait, as above, concurrency is simple. The danger begins when tasks **share data**: two goroutines changing the same variable can corrupt it. That problem, and its solutions (locks and channels), fill the following chapters. The two big approaches are:

- **Shared memory with locks:** goroutines share variables, and a lock makes sure only one uses them at a time (Chapters 19 and 20).
- **Message passing with channels:** goroutines own their data and send values to each other through pipes (Chapter 21). Go's slogan sums up the preference: "Do not communicate by sharing memory; share memory by communicating." Both are valid tools.

### Concurrency is not parallelism

**Concurrency** is about structure: a program is built from independent activities that can make progress in overlapping time. **Parallelism** is about execution: two things really run at the same instant on different CPU cores.

A concurrent program can run on one core (the activities take turns) and still be useful, because most programs spend a lot of time waiting for the network, disk, or users. A concurrent design lets other work proceed during those waits. Parallelism then lets the work spread across cores when more than one is available.

### Why use concurrency

1. **Interacting with a concurrent world.** Servers handle many clients at once. User interfaces stay responsive while work runs in the background.
2. **Throughput.** Overlapping waits (many HTTP calls at once) finishes the total job sooner.
3. **Responsiveness.** Slow work moves off the path that must answer quickly.
4. **Using many cores.** CPU-heavy work splits across cores.

### The limit of parallel speedup

Not everything can be parallelized. **Amdahl's law** says that if a fraction `p` of a job can run in parallel on `n` workers, the best speedup is:

```
speedup = 1 / ((1 - p) + p / n)
```

If 90 percent of the work is parallel, even with unlimited workers the speedup cannot exceed 10. The serial 10 percent dominates. **Gustafson's law** takes the other view: with more workers you often solve a bigger problem in the same time. Both remind you to measure instead of guessing.

### Processes, threads, goroutines

- A **process** has its own memory space. The operating system isolates processes from each other.
- A **thread** lives inside a process and shares its memory with other threads. The OS schedules threads, and switching between them is fairly expensive. Each OS thread reserves a large stack (often megabytes).
- A **goroutine** is Go's lightweight unit of concurrent work. It starts with a tiny stack (a couple of kilobytes) that grows and shrinks as needed, and it is scheduled by the **Go runtime**, not the OS. It is normal to run tens or hundreds of thousands of goroutines.

### The Go scheduler in one picture

The runtime multiplexes many goroutines (G) onto a few OS threads (M) using logical processors (P):

- **G**: a goroutine, with its stack and state.
- **M**: an OS thread that actually runs code.
- **P**: a scheduling context that holds a queue of runnable goroutines. The number of Ps equals `GOMAXPROCS`, which defaults to the number of CPU cores.

Each P runs goroutines from its own queue. When a P runs dry it **steals** work from another P's queue. When a goroutine blocks on a system call, the runtime hands its P to another thread so other goroutines keep running. Network I/O uses an internal poller so that thousands of goroutines can wait on sockets without using thousands of threads. Since Go 1.14, long-running goroutines can be preempted asynchronously, so a tight loop does not freeze the others.

You almost never think about this directly. You do need to know the model to make sense of performance and stack traces.

### Starting a goroutine

```go
package main

import (
	"fmt"
	"runtime"
	"sync"
	"time"
)

func fetch(id int) string {
	time.Sleep(100 * time.Millisecond) // pretend this is a network call
	return fmt.Sprintf("result-%d", id)
}

func main() {
	fmt.Println("CPUs:", runtime.NumCPU(), "GOMAXPROCS:", runtime.GOMAXPROCS(0))

	start := time.Now()
	for i := 0; i < 5; i++ {
		fetch(i)
	}
	fmt.Println("sequential:", time.Since(start).Round(100*time.Millisecond)) // about 500ms

	start = time.Now()
	results := make([]string, 5)
	var wg sync.WaitGroup
	for i := 0; i < 5; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			results[i] = fetch(i) // each goroutine writes only its own element
		}()
	}
	wg.Wait()
	fmt.Println("concurrent:", time.Since(start).Round(100*time.Millisecond), results) // about 100ms
}
```

Important facts about `go f()`:
- It returns immediately. The new goroutine runs at some later point.
- When `main` returns, the whole program exits, even if other goroutines are still running.
- There is no handle to the goroutine. To wait for it, or to receive its result, you must use a `sync.WaitGroup`, a channel, or similar.
- The arguments to the function are evaluated when the `go` statement runs, not when the goroutine starts.
- A goroutine blocked forever is a **goroutine leak**. It uses memory for as long as the program runs.

### Shared memory versus message passing

There are two ways for concurrent activities to cooperate:

1. **Shared memory:** all activities read and write the same variables and use locks (mutexes) to avoid stepping on each other.
2. **Message passing:** activities have their own data and send values to each other. In Go, channels do this. This follows the CSP (Communicating Sequential Processes) model.

Go's well-known advice is to share memory by communicating rather than communicate by sharing memory. It is a guideline, not a law. Chapter 21 gives the practical rule: use channels to transfer ownership of data and to coordinate work, and use mutexes to protect small pieces of shared state such as a cache or a counter.

### The four enemies

1. **Race condition:** the result depends on the unpredictable timing of events. Not all race conditions are memory bugs. A bank that checks a balance and then withdraws, with another withdrawal in between, has a logic race even if every individual operation is locked.
2. **Data race:** two goroutines access the same memory at the same time, at least one is writing, and there is no synchronization between them. In Go, a data race makes program behavior undefined. Chapter 19.
3. **Deadlock:** goroutines wait for each other forever (Chapter 27).
4. **Starvation:** one goroutine never gets a chance to run or to get a resource because others always get priority. Livelock is a cousin: everyone keeps moving but nobody makes progress.

Atomicity matters too: an operation like `count++` looks like one step but is read, add, write. Another goroutine can interleave between those steps.

### When to use concurrency

Concurrency adds complexity. Use it when there is a real reason: waiting on slow external work, serving many clients, or CPU-bound work that splits cleanly. Do not add goroutines to code that is already fast enough.

Good design habit: **keep your APIs concurrency-free.** Write a function that does its job synchronously and returns a result. Let the caller decide whether to run it in a goroutine. A library that secretly starts goroutines and returns channels is harder to use and to test than one that returns a plain value.

### Common mistakes
- Assuming goroutines run in the order they were started.
- Forgetting to wait for goroutines, so `main` exits early.
- Starting goroutines with no way to stop them.
- Believing a program that passes tests once is race-free.
- Adding concurrency to fix a problem that was never measured.

### Best practices
- Every goroutine you start should have a clear way to end and a clear owner.
- Pass data into goroutines as arguments or through channels.
- Test with `go test -race` always.
- Prefer simple designs: a few well-understood patterns beat clever ones (Chapter 22).

### Exercises
1. [easy] Start 10 goroutines that each print their number. Run it several times and watch the order change.
2. [easy] Compute the sum of 1 to 1,000,000 by splitting the range across 4 goroutines.
3. [medium] Demonstrate that `main` exiting ends other goroutines, then fix it with a `WaitGroup`.
4. [medium] Use Amdahl's law to compute the speedup for p = 0.8 with 4, 8, and 64 workers.
5. [hard] Write a program that prints `runtime.NumGoroutine()` before and after starting 100,000 goroutines that wait on a channel, and measure memory use.

### Mini challenge
Write a "parallel URL checker" that takes a list of URLs and checks them concurrently, printing the status of each. Keep the function that checks one URL synchronous.

### Go deeper
Learn Concurrent Programming with Go chapters 1 and 2; Effective Concurrency in Go chapter 1; Learning Go chapter 12.

***

## Chapter 19: The Memory Model and Data Races

[Back to the table of contents](#table-of-contents)

### What you will learn
- Why unsynchronized access to shared memory is a bug
- The happens-before relationship
- Which operations synchronize goroutines
- Using the race detector

### Start here: races, and why sharing data is dangerous

#### A story about a shared bank balance

Imagine a bank account with 100 rupees (or dollars, or euros). Two cashiers each receive a request to deposit 10 at the same moment. Each does this:

1. Read the balance (100).
2. Add 10 (110).
3. Write the new balance back (110).

If the two cashiers work **truly at the same time**, both can read 100 before either writes. Both compute 110 and both write 110. The account ends at 110, although two deposits were made. Ten units vanished. Neither cashier made an error in their own steps. The problem is the **interleaving**, the way the steps of two workers mix together.

The same thing happens inside a program. Look at this innocent line:

```go
count++
```

It looks like one step, but the processor does three: **read** `count`, **add** one, **write** it back. If two goroutines run `count++` at the same time, they can mix their steps exactly like the cashiers, and one update is lost.

#### Definitions

- A **race condition** is a bug where the result depends on the unpredictable timing of events.
- A **data race** is a specific, precisely defined race: two goroutines access the **same memory location** at the same time, **at least one of them writes**, and nothing makes them wait for each other (no **synchronization**). In Go, the behavior of a program with a data race is **undefined**: it may work, it may produce wrong numbers, it may crash.
- **Synchronization** means coordinating goroutines so that accesses happen in a safe order. Tools for it: mutexes (Chapter 20), channels (Chapter 21), atomic operations (Chapter 26), and `WaitGroup`.
- A **critical section** is a piece of code that touches shared data and therefore must not run in two goroutines at once.

#### Why races are so nasty

Run this program, which starts 1,000 goroutines that each add one:

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	count := 0
	var wg sync.WaitGroup
	for i := 0; i < 1000; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			count++ // DATA RACE: many goroutines write the same variable
		}()
	}
	wg.Wait()
	fmt.Println("count:", count)
}
```

You expect 1000. On some computers you will see numbers like 987 or 954. On others you will see 1000 every time, and conclude the program is fine. **It is not.** A race may stay hidden for months, on your machine with one slow core, and then appear on a faster server under load. That intermittent, unrepeatable behavior is what makes races among the hardest bugs to find.

#### The race detector: your best friend

Go includes a tool that finds data races while the program runs. Add the `-race` flag:

```
go run -race main.go
go test -race ./...
```

For the program above, it prints a report like this (the addresses and numbers differ on your machine):

```
==================
WARNING: DATA RACE
Read at 0x00c000018108 by goroutine 779:
  main.main.func1()
      main.go:15 +0x7b

Previous write at 0x00c000018108 by goroutine 1006:
  main.main.func1()
      main.go:15 +0x8d

Goroutine 779 (running) created at:
  main.main()
      main.go:13 +0x78
...
Found 1 data race(s)
```

Read it as: "line 15 read a variable that line 15 in another goroutine had written, with no synchronization", plus where each goroutine was started. The detector never reports a false alarm: if it prints a warning, you have a real bug. It only finds races that actually happen during the run, so run your tests with `-race` often, and make tests exercise the concurrent code. It makes the program slower and hungrier for memory, so use it for testing, not for normal production runs.

#### Why can the compiler and the CPU confuse things further?

For speed, a processor keeps recent values in small private memories called **caches**, and compilers may reorder instructions that do not seem to depend on each other. In a single goroutine you never notice. But when two goroutines share data **without** synchronization, one may not see the other's change for a while, or may see changes in a surprising order. The rules for what each goroutine is guaranteed to see are called the **memory model**. The practical summary: if you synchronize properly, everything behaves in the simple way you expect. If you do not, you cannot reason about the program at all.

#### The three ways to fix a race

1. **Do not share.** Give each goroutine its own data, and combine results at the end. This is the best option when it fits.
2. **Take turns with a lock (mutex).** Only one goroutine at a time may use the data (Chapter 20).
3. **Use an atomic operation** for a single number or flag (Chapter 26).
4. **Pass the data through a channel** so only one goroutine owns it at a time (Chapter 21).

Here is fix 2, as a preview:

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	count := 0
	var mu sync.Mutex // a lock
	var wg sync.WaitGroup
	for i := 0; i < 1000; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			mu.Lock() // only one goroutine can be past this line at a time
			count++
			mu.Unlock()
		}()
	}
	wg.Wait()
	fmt.Println("count:", count) // always 1000
}
```

### The lost update

`count++` is not one step. The hardware reads the value, adds one, and writes it back. If two goroutines do this at the same time, both may read the same old value and one update is lost.

```go
// BUG: data race
var count int
for i := 0; i < 1000; i++ {
	go func() { count++ }()
}
// count is often less than 1000, and the program's behavior is undefined
```

There are three standard fixes: protect with a mutex, use an atomic, or avoid sharing by giving each goroutine its own data and combining results afterward.

```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
)

func main() {
	var wg sync.WaitGroup

	// 1. a mutex protects the shared variable
	var mu sync.Mutex
	count := 0
	for i := 0; i < 1000; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			mu.Lock()
			count++
			mu.Unlock()
		}()
	}
	wg.Wait()
	fmt.Println("mutex:", count)

	// 2. an atomic does the whole read-modify-write in one step
	var n atomic.Int64
	for i := 0; i < 1000; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			n.Add(1)
		}()
	}
	wg.Wait()
	fmt.Println("atomic:", n.Load())

	// 3. confinement: each goroutine owns its own slot, then we combine
	partial := make([]int, 10)
	for g := 0; g < 10; g++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for j := 0; j < 100; j++ {
				partial[g]++
			}
		}()
	}
	wg.Wait()
	total := 0
	for _, p := range partial {
		total += p
	}
	fmt.Println("confined:", total)
}
```

All three print 1000.

### Why "it works on my machine" is not proof

Compilers and CPUs reorder instructions and keep values in registers and caches for speed. Without synchronization, one goroutine has no guarantee about when, or whether, it sees another goroutine's writes. A program with a data race may work for a year and then fail on a new CPU or under load. There is no such thing as a harmless data race. Treat every race detector report as a real bug.

### The memory model

Go's memory model defines exactly when a read in one goroutine is guaranteed to see a write from another. The idea is the **happens-before** relationship.

- Within one goroutine, statements are **sequenced before** each other in the order the program specifies (though the compiler may reorder them as long as that goroutine cannot tell).
- Across goroutines, **synchronizing operations** create ordering. These include channel sends and receives, mutex lock and unlock, atomic operations, `sync.Once`, and `WaitGroup`.
- If a write **happens before** a read, the read is guaranteed to see that write (or a later one). If you cannot establish a happens-before relationship between a write and a read, they are concurrent, and if they touch the same memory that is a data race.

The summary rule: if your program has no data races, it behaves as if all goroutine steps were interleaved in some order. Your job is to make sure it has no data races.

### The synchronization rules

- **Goroutine creation:** the `go` statement happens before the new goroutine starts. The goroutine sees everything you set up before launching it.
- **Goroutine exit:** the end of a goroutine is **not** synchronized with anything. If you need to know it finished, use a `WaitGroup` or a channel.
- **Channels (unbuffered):** a receive completes before the matching send completes, and a send happens before the matching receive completes. The sender sees what the receiver did before receiving, and the receiver sees what the sender did before sending.
- **Channels (buffered):** a send happens before the corresponding receive completes. And the k-th receive on a channel of capacity C happens before the (k+C)-th send completes. That is the rule that makes a buffered channel work as a semaphore.
- **Channel close:** closing a channel happens before a receive that returns because the channel is closed.
- **Mutex:** the n-th `Unlock` happens before the (n+1)-th `Lock` returns. Everything done inside one critical section is visible to the next one.
- **Once:** the completion of the function passed to `once.Do` happens before any call to `Do` returns.
- **WaitGroup:** a call to `Done` happens before the `Wait` that it unblocks returns.
- **Atomics:** if an atomic read observes the value written by an atomic write, that write happens before the read. Go's atomics behave as sequentially consistent.
- **Package initialization:** all `init` functions of an imported package finish before the importing package's initialization starts, and before `main` runs.

### Examples of good and bad synchronization

Bad: busy-waiting on a plain variable.

```go
// BUG: no happens-before edge, the loop may never end, the read may see a stale value
var ready bool
var data int

go func() {
	data = 42
	ready = true
}()
for !ready { // spin
}
fmt.Println(data)
```

Good: use a channel to publish the result.

```go
package main

import "fmt"

func main() {
	var data int
	done := make(chan struct{})

	go func() {
		data = 42
		close(done) // the close happens before the receive below returns
	}()

	<-done
	fmt.Println(data) // guaranteed to print 42
}
```

Bad: check-then-act with separate locks.

```go
// BUG: each call is safe, but the pair is not
if !cache.Has(key) {   // goroutine A and B both see "missing"
	cache.Set(key, compute())   // both compute and write
}
```

Fix by making the compound operation one critical section (a `GetOrCompute` method that holds the lock for the whole check and set), or by using `sync.Once` or `singleflight` (Chapter 25).

### The race detector

Go includes a dynamic data race detector. Build or run with `-race`:

```
go run -race main.go
go test -race ./...
go build -race
```

When it sees two conflicting unsynchronized accesses, it prints both stack traces. Details to know:
- It only finds races that actually **happen during the run**. Good tests that exercise concurrent paths matter. Repeat tests (`-count=50`) and run them with different CPU counts (`-cpu=1,2,4`).
- It slows the program (often 5 to 10 times) and uses much more memory, so use it in tests and CI, and sometimes in staging, not normally in production.
- On common platforms it needs cgo support available.
- It never reports false positives. A report means a real race.

### Common mistakes
- Thinking `bool` flags and `int` counters are safe to share without synchronization.
- Using `time.Sleep` to "wait for" another goroutine.
- Protecting writes with a lock but reading without it.
- Believing that a mutex around each method makes a compound operation safe.
- Not running tests with `-race`.

### Best practices
- Prefer designs where data has a single owner at a time.
- Make shared types document their concurrency safety.
- Treat `go vet` copylocks warnings seriously: copying a mutex copies its state.
- Add `-race` to CI for every package that uses goroutines.

### Exercises
1. [easy] Write the lost-update bug, run it with `-race`, and read the report.
2. [easy] Fix it three ways (mutex, atomic, confinement).
3. [medium] Write a program where a goroutine "publishes" a struct through a channel and explain the happens-before edge.
4. [medium] Show a check-then-act race on a map-based cache with `-race -count=100` and fix it.
5. [hard] Demonstrate that unbuffered and buffered channel receives give different synchronization guarantees by writing a small program for each and explaining the difference.

### Mini challenge
Write a thread-safe "stats collector" that many goroutines update (count, sum, min, max) and a `Snapshot()` method that returns a consistent copy.

### Go deeper
Effective Concurrency in Go chapter 3 (the memory model); Learn Concurrent Programming with Go chapter 3; Go Cookbook chapter 13 (concurrent-safe slices).

***

## Chapter 20: Shared Memory: Mutexes, Cond, Semaphores, WaitGroups, Once

[Back to the table of contents](#table-of-contents)

### What you will learn
- `sync.Mutex` and `sync.RWMutex`
- Condition variables
- Semaphores, barriers, and wait groups
- `sync.Once`, `sync.Pool`, and `sync.Map`

### Start here: locks and other coordination tools, from scratch

Chapter 19 showed the need: shared data must be protected. This section introduces each tool from the `sync` package with an everyday picture, so the formal descriptions later make sense.

#### Mutex: a key to a one-person room

A **mutex** (short for **mut**ual **ex**clusion) works like the key to a single-occupant bathroom. Whoever holds the key is inside. Anyone else who wants in must wait outside until the key is returned. In Go:

- `mu.Lock()` takes the key. If someone else has it, you **block** (wait).
- `mu.Unlock()` returns the key, letting one waiting goroutine proceed.

The code between `Lock` and `Unlock` is the **critical section**. Keep it as short as possible, because everyone else waits while you are inside. Always pair every `Lock` with an `Unlock`, and the safest way is `defer mu.Unlock()` on the line right after `Lock()`, so the lock is released even if the function returns early.

A common design is to put the mutex **inside the struct it protects**:

```go
package main

import (
	"fmt"
	"sync"
)

type Account struct {
	mu      sync.Mutex // guards balance
	balance int
}

func (a *Account) Deposit(amount int) {
	a.mu.Lock()
	defer a.mu.Unlock()
	a.balance += amount
}

func (a *Account) Balance() int {
	a.mu.Lock()
	defer a.mu.Unlock()
	return a.balance
}

func main() {
	acct := &Account{}
	var wg sync.WaitGroup
	for i := 0; i < 100; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			acct.Deposit(10)
		}()
	}
	wg.Wait()
	fmt.Println(acct.Balance()) // 1000
}
```

Notice that methods use a **pointer receiver** (`*Account`, Chapter 7). A mutex must never be copied after it is first used, so a struct that holds a mutex is always passed by pointer. A mutex also cannot be locked twice by the same goroutine: it would wait for itself forever.

#### RWMutex: a library reading room

Often many goroutines only **read** the data and few **write**. Reading together is harmless. A **read-write mutex** (`sync.RWMutex`) allows any number of readers at once, **or** one writer alone. Use `RLock()` and `RUnlock()` for reading, `Lock()` and `Unlock()` for writing. Think of a museum exhibit: many visitors can look at once, but while the curators change the display, nobody may look.

#### WaitGroup: counting tasks

You met it in Chapter 18. It holds a counter. `Add(n)` raises it, `Done()` lowers it by one, and `Wait()` sleeps until it reaches zero. Call `Add` **before** starting the goroutine (not inside it), and call `Done` exactly once per goroutine.

#### Once: do it exactly one time

`sync.Once` guarantees that a function runs only one time, no matter how many goroutines ask. The usual use is lazy setup, such as "open the database connection the first time it is needed":

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var once sync.Once
	var wg sync.WaitGroup

	for i := 0; i < 5; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			once.Do(func() { fmt.Println("initialized (printed exactly once)") })
		}()
	}
	wg.Wait()
}
```

#### Semaphore: a parking lot with limited spaces

A **semaphore** limits how many goroutines may do something at once, like a car park with 3 spaces: the fourth car waits until one leaves. Go has no special type, but a **buffered channel** (Chapter 21) works as one: sending takes a space, receiving frees it.

```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
	"time"
)

func main() {
	spaces := make(chan struct{}, 3) // capacity 3 = three spaces
	var wg sync.WaitGroup
	var active, peak atomic.Int32

	for i := 0; i < 10; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			spaces <- struct{}{}        // take a space (waits if all 3 are taken)
			defer func() { <-spaces }() // give the space back when finished

			n := active.Add(1)
			for {
				p := peak.Load()
				if n <= p || peak.CompareAndSwap(p, n) {
					break
				}
			}
			time.Sleep(20 * time.Millisecond) // pretend to work
			active.Add(-1)
		}()
	}
	wg.Wait()
	fmt.Println("never more than 3 at once:", peak.Load() <= 3) // true
}
```

(The atomic counters here are a preview of Chapter 26. They only measure the peak.)

#### Cond: a waiting room with a bell

Sometimes a goroutine must wait until a **condition** becomes true ("the queue is not empty"). Checking over and over in a loop wastes CPU. A **condition variable** (`sync.Cond`) lets goroutines sleep and be woken: `Wait()` sleeps, `Signal()` wakes one sleeper, and `Broadcast()` wakes all of them. In practice, channels (next chapter) often solve the same problems more simply.

#### Pool and Map

- `sync.Pool` is a stash of reusable temporary objects, which saves the garbage collector some work. Use it only after measuring.
- `sync.Map` is a ready-made map that is safe for concurrent use, good for two special patterns. Usually a normal `map` plus a `Mutex` is simpler.

#### Which tool when?

- Protect a variable or struct: **Mutex**.
- Many readers, few writers: **RWMutex**.
- Wait for goroutines to finish: **WaitGroup**.
- Do something once: **Once**.
- Limit how many run at once: **semaphore** (buffered channel).
- Wait for a state change: **channel** or **Cond**.

### Mutex

A mutex gives mutual exclusion: only one goroutine at a time can hold it. The code between `Lock` and `Unlock` is the **critical section**.

```go
package main

import (
	"fmt"
	"sync"
)

type SafeCounter struct {
	mu sync.Mutex
	m  map[string]int
}

func NewSafeCounter() *SafeCounter { return &SafeCounter{m: map[string]int{}} }

func (c *SafeCounter) Inc(key string) {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.m[key]++
}

func (c *SafeCounter) Get(key string) int {
	c.mu.Lock()
	defer c.mu.Unlock()
	return c.m[key]
}

func main() {
	c := NewSafeCounter()
	var wg sync.WaitGroup
	for i := 0; i < 100; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			c.Inc("hits")
		}()
	}
	wg.Wait()
	fmt.Println(c.Get("hits")) // 100
}
```

Rules:
- Put the mutex next to the data it guards, and say so in a comment.
- Use `defer mu.Unlock()` right after `Lock()` so every exit path unlocks.
- Keep critical sections small. Do not hold a lock while doing network calls, disk I/O, or while waiting on a channel.
- A Go mutex is **not reentrant**. If a goroutine locks a mutex it already holds, it deadlocks.
- **Never copy a mutex** after first use. Types that contain a mutex should be used through pointers. `go vet` warns about copying.
- `TryLock` exists but is rarely the right answer; needing it often signals a design problem.

### RWMutex

`sync.RWMutex` allows many readers or one writer.

```go
type Cache[K comparable, V any] struct {
	mu sync.RWMutex
	m  map[K]V
}

func (c *Cache[K, V]) Get(k K) (V, bool) {
	c.mu.RLock()
	defer c.mu.RUnlock()
	v, ok := c.m[k]
	return v, ok
}

func (c *Cache[K, V]) Set(k K, v V) {
	c.mu.Lock()
	defer c.mu.Unlock()
	if c.m == nil {
		c.m = map[K]V{}
	}
	c.m[k] = v
}
```

An `RWMutex` only pays off when reads are much more common than writes **and** the read section is not trivial. For very short operations a plain `Mutex` is often faster because an `RWMutex` has more bookkeeping. Measure.

The Go `RWMutex` is write-preferring: once a writer is waiting, new readers wait too. This prevents **writer starvation** (a steady stream of readers keeping a writer out forever). A consequence is that a goroutine must not take a read lock while already holding one. If a writer arrives between the two `RLock` calls, you deadlock.

### Condition variables

A `sync.Cond` lets goroutines wait until some condition on shared state becomes true. It is always paired with a mutex.

Rules:
1. Hold the mutex when checking the condition and when calling `Wait`. `Wait` atomically releases the lock while waiting and reacquires it before returning.
2. Always check the condition in a `for` loop, not an `if`, because a wake-up does not guarantee the condition is still true.
3. Change the state under the lock, then call `Signal` (wake one waiter) or `Broadcast` (wake all).
4. A `Signal` or `Broadcast` with no waiter is lost. Conditions must be stored in state, not in the signals.

Here is a classic bounded blocking queue:

```go
package main

import (
	"fmt"
	"sync"
)

type BoundedQueue[T any] struct {
	mu       sync.Mutex
	notEmpty *sync.Cond
	notFull  *sync.Cond
	items    []T
	cap      int
}

func NewBoundedQueue[T any](capacity int) *BoundedQueue[T] {
	q := &BoundedQueue[T]{cap: capacity}
	q.notEmpty = sync.NewCond(&q.mu)
	q.notFull = sync.NewCond(&q.mu)
	return q
}

func (q *BoundedQueue[T]) Put(v T) {
	q.mu.Lock()
	defer q.mu.Unlock()
	for len(q.items) == q.cap {
		q.notFull.Wait()
	}
	q.items = append(q.items, v)
	q.notEmpty.Signal()
}

func (q *BoundedQueue[T]) Get() T {
	q.mu.Lock()
	defer q.mu.Unlock()
	for len(q.items) == 0 {
		q.notEmpty.Wait()
	}
	v := q.items[0]
	q.items = q.items[1:]
	q.notFull.Signal()
	return v
}

func main() {
	q := NewBoundedQueue[int](2)
	done := make(chan int)

	go func() { // consumer
		sum := 0
		for i := 0; i < 5; i++ {
			sum += q.Get()
		}
		done <- sum
	}()

	for i := 1; i <= 5; i++ { // producer: blocks when the queue is full
		q.Put(i)
	}
	fmt.Println(<-done) // 15
}
```

In everyday Go code, a buffered channel does this job with less code. Condition variables are for cases channels do not fit well, such as waking many goroutines at once with `Broadcast`, or building custom synchronization primitives.

### Semaphores

A counting semaphore limits how many goroutines may use a resource at once. The simplest Go version is a buffered channel.

```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
	"time"
)

func main() {
	const limit = 3
	sem := make(chan struct{}, limit)
	var wg sync.WaitGroup
	var running, peak atomic.Int32

	for i := 0; i < 10; i++ {
		sem <- struct{}{} // acquire: blocks while limit goroutines are active
		wg.Add(1)
		go func() {
			defer wg.Done()
			defer func() { <-sem }() // release

			now := running.Add(1)
			for {
				p := peak.Load()
				if now <= p || peak.CompareAndSwap(p, now) {
					break
				}
			}
			time.Sleep(20 * time.Millisecond) // the "work"
			running.Add(-1)
		}()
	}
	wg.Wait()
	fmt.Println("peak concurrency <= 3:", peak.Load() <= limit)
}
```

The `golang.org/x/sync/semaphore` package offers a weighted semaphore that supports context cancellation.

### WaitGroup

A `sync.WaitGroup` waits for a set of goroutines to finish.

```go
var wg sync.WaitGroup
for _, job := range jobs {
	wg.Add(1)       // before starting the goroutine, never inside it
	go func() {
		defer wg.Done()
		process(job)
	}()
}
wg.Wait()
```

Rules: call `Add` before launching the goroutine, call `Done` exactly once per `Add` (use `defer`), do not copy a `WaitGroup`, and do not reuse it until all `Wait` calls have returned. A counter that goes negative panics. Newer Go versions add a convenience method `wg.Go(f)` that does the `Add` and `Done` for you (Chapter 37).

### Barriers

A barrier makes a group of goroutines all wait until every member has reached the same point, then releases them together. It is useful for phased algorithms. Go has no built-in barrier, but one is easy to build with a mutex and a condition variable.

```go
package main

import (
	"fmt"
	"sync"
)

type Barrier struct {
	mu    sync.Mutex
	cond  *sync.Cond
	n     int // participants
	count int // how many have arrived
	gen   int // generation: makes the barrier reusable
}

func NewBarrier(n int) *Barrier {
	b := &Barrier{n: n}
	b.cond = sync.NewCond(&b.mu)
	return b
}

func (b *Barrier) Wait() {
	b.mu.Lock()
	defer b.mu.Unlock()
	gen := b.gen
	b.count++
	if b.count == b.n {
		b.count = 0
		b.gen++
		b.cond.Broadcast()
		return
	}
	for gen == b.gen {
		b.cond.Wait()
	}
}

func main() {
	const workers = 3
	b := NewBarrier(workers)
	var wg sync.WaitGroup
	var mu sync.Mutex
	order := []string{}

	for w := 0; w < workers; w++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for phase := 1; phase <= 2; phase++ {
				mu.Lock()
				order = append(order, fmt.Sprintf("p%d", phase))
				mu.Unlock()
				b.Wait() // nobody starts phase 2 before all finish phase 1
			}
		}()
	}
	wg.Wait()
	fmt.Println(order) // always three p1 before any p2
}
```

### Once

`sync.Once` runs a function exactly once, even with many goroutines calling it. Later callers wait for the first to finish. It is ideal for lazy initialization.

```go
var (
	once   sync.Once
	config *Config
)

func GetConfig() *Config {
	once.Do(func() { config = loadConfig() })
	return config
}
```

Since Go 1.21, `sync.OnceFunc`, `sync.OnceValue`, and `sync.OnceValues` wrap this for you:

```go
var getConfig = sync.OnceValue(func() *Config { return loadConfig() })
```

If the function panics, `Once` counts it as done. The helper functions repeat the panic for every caller.

### Pool

A `sync.Pool` caches temporary objects to reduce allocations and garbage collection work. You call `Get` to take one (or create a new one with the `New` function) and `Put` to give it back.

```go
var bufPool = sync.Pool{New: func() any { return new(bytes.Buffer) }}

func render(data any) string {
	buf := bufPool.Get().(*bytes.Buffer)
	buf.Reset()
	defer bufPool.Put(buf)
	fmt.Fprint(buf, data)
	return buf.String()
}
```

The pool may drop idle items at any time (for example during garbage collection), so never assume an item you put in will be there later, and never store anything in it that must persist. Reset objects before reuse. Use a pool only after profiling shows allocation pressure.

### sync.Map

`sync.Map` is a concurrent map. It fits two specific cases: keys that are written once and read many times (such as a cache that fills up and rarely changes), or goroutines that work with disjoint sets of keys. For most programs, a plain `map` guarded by a `Mutex` or `RWMutex` is simpler, type-safe, and as fast or faster. `sync.Map` stores `any` keys and values and needs type assertions.

### Choosing a tool
- Protect a small piece of shared state: **Mutex**.
- Many readers and rare writers: **RWMutex** (after measuring).
- Wait for a state change: **Cond** or a channel.
- Limit concurrency: **semaphore** (buffered channel).
- Wait for goroutines to finish: **WaitGroup**.
- Run once: **Once**.
- Reuse expensive temporary objects: **Pool**.
- Simple counters and flags: **atomic** (Chapter 26).

### Common mistakes
- Locking inside a loop for the entire loop duration when only part of the body needs the lock.
- Forgetting to unlock on an early return (use `defer`).
- Holding a lock while calling a function that tries to take the same lock.
- Calling `wg.Add` inside the goroutine (it may run after `Wait` has started).
- Using `if` instead of `for` around `cond.Wait()`.
- Copying a struct that contains a mutex.

### Best practices
- Document which mutex protects which fields.
- Provide methods that do the whole operation under one lock instead of exposing the lock.
- Keep lock ordering consistent when you need more than one lock (Chapter 27).
- Test shared types with `-race` and many goroutines.

### Exercises
1. [easy] Write a goroutine-safe counter type with `Inc`, `Dec`, and `Value`.
2. [easy] Limit a set of 20 HTTP-like tasks to 4 at a time with a channel semaphore.
3. [medium] Implement a generic `SafeMap[K, V]` with `Get`, `Set`, `Delete`, and `Len`, guarded by `RWMutex`.
4. [medium] Use `sync.OnceValue` to lazily load a configuration once.
5. [hard] Build a reusable "latch" (one-shot gate) using `sync.Cond`: goroutines call `Wait` until someone calls `Open`.
6. [very hard] Implement a readers-writer lock with `Mutex` and `Cond` that is write-preferring, then stress it with `-race`.

### Mini challenge
Build a rate-limited, concurrent-safe LRU cache by combining the LRU from Chapter 16 with a mutex, and add per-key `sync.Once`-style deduplication of concurrent loads.

### Go deeper
Learn Concurrent Programming with Go chapters 4, 5, and 6; Effective Concurrency in Go chapter 2; Go Standard Library Cookbook chapter 10; Go Cookbook chapter 13.

***
## Chapter 21: Channels and select

[Back to the table of contents](#table-of-contents)

### What you will learn
- Creating, sending, receiving, and closing channels
- Unbuffered and buffered channels
- Exactly what happens with nil and closed channels
- `select`, timeouts, non-blocking operations, and disabling cases
- Choosing between channels and mutexes

### Start here: channels, from scratch

#### The idea

A **channel** is a pipe that connects goroutines. One goroutine puts a value in at one end, and another takes it out at the other. Channels let goroutines **pass data and coordinate** without sharing variables. Picture a conveyor belt between two workers, or a mailbox.

A channel has a **type** that says what values travel through it: `chan int` carries integers, `chan string` carries strings.

Create one with `make`, send with `<-` pointing into the channel, and receive with `<-` pointing out of it (the arrow shows the direction the data flows):

```go
package main

import "fmt"

func main() {
	messages := make(chan string) // a channel of strings

	go func() {
		messages <- "ping" // SEND: put a value into the channel
	}()

	msg := <-messages // RECEIVE: take a value out
	fmt.Println(msg)  // ping
}
```

The main goroutine reaches `<-messages` and **waits**, because the channel is empty, until the other goroutine sends. So a channel also works as a **synchronization** tool: the receive cannot finish before the send. That is why this program prints `ping` reliably without any `Sleep` or `WaitGroup`.

#### Unbuffered and buffered channels

- `make(chan int)` is **unbuffered**: it has no storage. A send **blocks** until another goroutine is ready to receive, and a receive blocks until someone sends. Both goroutines must "meet" for the hand-over, like passing a baton directly from hand to hand.
- `make(chan int, 3)` is **buffered** with capacity 3: it is like a mailbox with three slots. A send only blocks when all slots are full, and a receive only blocks when it is empty.

```go
package main

import "fmt"

func main() {
	mailbox := make(chan int, 2)            // two slots
	mailbox <- 1                            // does not block: slot 1
	mailbox <- 2                            // does not block: slot 2
	fmt.Println(len(mailbox), cap(mailbox)) // 2 2: items waiting, total slots
	// mailbox <- 3              // would BLOCK forever: no space and nobody receiving

	fmt.Println(<-mailbox) // 1: first in, first out
	fmt.Println(<-mailbox) // 2
}
```

If every goroutine is stuck waiting, Go notices and stops the program with `fatal error: all goroutines are asleep - deadlock!`. That is the message you will see if you forget the receiving side.

Use unbuffered channels by default. Add a buffer when you have a reason, for example to let a fast producer run a little ahead of a slow consumer.

#### Closing a channel and ranging over it

How does the receiver know there is nothing more coming? The sender calls `close(ch)`. A receiver can then loop with `range`, which ends automatically when the channel is closed and empty:

```go
package main

import "fmt"

func producer(n int) <-chan int { // returns a channel you can only receive from
	out := make(chan int)
	go func() {
		defer close(out) // always close when done sending
		for i := 1; i <= n; i++ {
			out <- i
		}
	}()
	return out
}

func main() {
	sum := 0
	for v := range producer(5) { // loops until the channel is closed
		sum += v
	}
	fmt.Println(sum) // 15
}
```

Rules that prevent bugs:
- **Only the sender closes** a channel, never the receiver.
- Sending on a closed channel **panics**. Closing a closed channel panics.
- Receiving from a closed channel gives the zero value immediately. The two-value form `v, ok := <-ch` sets `ok` to `false` when the channel is closed and empty.

#### Channel direction in types

`chan<- int` is a channel you can only **send** to, and `<-chan int` a channel you can only **receive** from. Using them in function parameters documents intent and lets the compiler catch misuse.

#### select: waiting on several channels

`select` is like `switch`, but each case is a channel operation. It waits until **one** of them can proceed and runs that one. If several are ready, it picks one at random. A `default` case makes it non-blocking. A very common use is a **timeout**:

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	result := make(chan string, 1)
	go func() {
		time.Sleep(200 * time.Millisecond) // a slow task
		result <- "done"
	}()

	select {
	case r := <-result:
		fmt.Println(r)
	case <-time.After(50 * time.Millisecond): // fires after 50 ms
		fmt.Println("gave up waiting")
	}
}
```

This prints `gave up waiting`. (`result` has a buffer of 1 so that the slow goroutine can still finish its send later instead of being stuck forever.)

#### When to use channels, and when a lock

Use **channels** to hand over data between goroutines, to distribute work, and to signal events. Use a **mutex** to protect a variable that many goroutines read and update. If a problem feels clumsy with one, try the other.

### What a channel is

A channel is a typed conduit through which goroutines send and receive values. It is also a synchronization tool: a send and a receive are points where goroutines meet, and the memory model (Chapter 19) guarantees what each side can see.

```go
ch := make(chan int)      // unbuffered
bc := make(chan string, 3) // buffered, capacity 3

ch <- 42       // send (blocks until someone receives, for unbuffered)
v := <-ch      // receive
v, ok := <-ch  // ok is false when the channel is closed and empty
close(ch)      // only the sending side should close
```

Channel direction can be restricted in function signatures, which documents intent and lets the compiler help:

```go
func producer(out chan<- int)  // can only send
func consumer(in <-chan int)   // can only receive
```

### Unbuffered versus buffered

- An **unbuffered** channel has no storage. A send blocks until a receiver is ready, and the other way around. Both goroutines meet at the same moment, so unbuffered channels give strong synchronization.
- A **buffered** channel holds up to `cap` values. A send blocks only when the buffer is full, and a receive blocks only when it is empty. Buffers decouple speed differences between producer and consumer and smooth bursts.

Use unbuffered channels by default. Add a buffer when you have a measured reason: to absorb bursts, to make a semaphore, or so a sender never blocks when it knows the number of messages in advance (such as a result channel with exactly `n` results). A large buffer is rarely a fix for a slow consumer. It only delays the problem and uses memory. A full buffer is **backpressure**, a useful signal.

`len(ch)` and `cap(ch)` exist, but `len` is only a snapshot and is rarely useful in concurrent logic.

### The rules for close, nil, and closed channels

Memorize these, because every concurrency bug involving channels comes back to them.

- **Receive from an open, empty channel:** blocks.
- **Receive from a closed channel:** returns the buffered values first, then the zero value immediately with `ok == false`.
- **Receive from a nil channel:** blocks forever.
- **Send on an open channel:** blocks until there is room or a receiver.
- **Send on a closed channel:** **panics**.
- **Send on a nil channel:** blocks forever.
- **Close an open channel:** works.
- **Close a closed channel:** **panics**.
- **Close a nil channel:** **panics**.

Practical consequences:
1. **Only the sender closes**, and only when no more values will be sent. A receiver has no safe way to know whether someone else might still send.
2. With several senders, close the channel in one coordinating place, after a `WaitGroup` says all senders are done.
3. You do not have to close a channel to free it. The garbage collector handles that. Close is a **signal** that no more data is coming, mainly useful with `range`.
4. A closed channel acts as a broadcast: every receiver wakes up. That makes `close(done)` a handy "stop everyone" signal.

```go
package main

import "fmt"

func producer(n int) <-chan int {
	ch := make(chan int)
	go func() {
		defer close(ch) // signals "no more values" so range ends
		for i := 1; i <= n; i++ {
			ch <- i
		}
	}()
	return ch
}

func main() {
	sum := 0
	for v := range producer(5) { // range stops when the channel is closed
		sum += v
	}
	fmt.Println(sum) // 15

	c := make(chan int, 2)
	c <- 1
	c <- 2
	close(c)
	v, ok := <-c
	fmt.Println(v, ok) // 1 true
	<-c
	v, ok = <-c
	fmt.Println(v, ok)          // 0 false: closed and drained
	fmt.Println(len(c), cap(c)) // 0 2
}
```

### select

`select` waits on several channel operations at once and runs the case that becomes ready. If several are ready, it chooses one at random, which prevents starvation. With a `default` case, it never blocks.

```go
package main

import (
	"fmt"
	"sort"
	"time"
)

func gen(vals ...int) <-chan int {
	ch := make(chan int)
	go func() {
		defer close(ch)
		for _, v := range vals {
			ch <- v
		}
	}()
	return ch
}

// merge reads from two channels until BOTH are closed.
// A closed channel is set to nil so its select case is disabled.
func merge(a, b <-chan int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		for a != nil || b != nil {
			select {
			case v, ok := <-a:
				if !ok {
					a = nil
					continue
				}
				out <- v
			case v, ok := <-b:
				if !ok {
					b = nil
					continue
				}
				out <- v
			}
		}
	}()
	return out
}

func main() {
	// 1. timeout
	slow := make(chan string, 1) // buffered, so the late sender never blocks forever
	go func() {
		time.Sleep(200 * time.Millisecond)
		slow <- "late"
	}()
	select {
	case m := <-slow:
		fmt.Println(m)
	case <-time.After(50 * time.Millisecond):
		fmt.Println("timeout")
	}

	// 2. non-blocking receive and send with default
	ch := make(chan int, 1)
	select {
	case v := <-ch:
		fmt.Println(v)
	default:
		fmt.Println("empty")
	}
	ch <- 1
	select {
	case ch <- 2:
		fmt.Println("sent")
	default:
		fmt.Println("full")
	}

	// 3. merging with nil channels
	var got []int
	for v := range merge(gen(1, 3, 5), gen(2, 4, 6)) {
		got = append(got, v)
	}
	sort.Ints(got)
	fmt.Println(got)
}
```

Output: `timeout`, `empty`, `full`, `[1 2 3 4 5 6]`.

Patterns built on `select`:
- **Timeout:** `case <-time.After(d)`. For loops that run many times, prefer a reusable `time.Timer` (Chapter 24).
- **Cancellation:** `case <-ctx.Done()` or `case <-done`.
- **Non-blocking try:** a `default` case.
- **Disable a case:** set its channel to `nil` (as `merge` does).
- **Priority:** `select` has no priority, so check the high-priority channel first in its own `select` with a `default`, then fall through to the combined one.
- **Heartbeat:** a `case <-ticker.C` branch next to your work channel.

A `for { select { ... } }` loop is the classic skeleton of a long-lived goroutine. Always include an exit case.

### Goroutine leaks from channels

A goroutine blocked forever on a channel operation is a leak. Typical causes:
- A sender whose receiver gave up (for example after a timeout) and never reads.
- A receiver waiting on a channel nobody will ever close or send to.
- Forgetting to read all results from a pool.

Defenses: give every blocking operation an escape (`ctx.Done()`), make result channels big enough when the number of results is known, and close channels in the producer when finished.

### Channels or mutexes?

Both are correct tools. Use this guide:

- **Channels** when you are **passing ownership** of data from one goroutine to another, distributing units of work, communicating results, or signaling events (done, cancel). The data is touched by one goroutine at a time because it moves.
- **Mutexes** when you are **protecting shared state**, such as a cache, a counter, a registry, or a struct many goroutines read and update. Locks are simpler and faster there. A mutex is often 1 to 2 orders of magnitude cheaper than a channel round trip.
- If you find yourself building a goroutine that exists only to guard a variable and serve "get" and "set" requests over channels, a mutex is usually the cleaner design.
- Avoid mixing the two to protect the same data.

### How a channel works (a mental model)

Inside, a channel is a queue of values guarded by a lock, plus two lists of goroutines waiting: blocked senders and blocked receivers. A send to a channel with a waiting receiver hands the value over directly and wakes the receiver. Otherwise the value is placed in the buffer, or the sender joins the wait list. You could build a simple one yourself from the mutex and condition variable in Chapter 20, which is exactly what the bounded queue there does.

### Common mistakes
- Closing a channel from the receiving side, or closing it twice.
- Sending on a channel that another goroutine has closed.
- Forgetting to close the channel and having `range` block forever.
- Using a large buffer to hide a deadlock or a slow consumer.
- Leaking goroutines with timeouts that leave a sender blocked.
- Using `time.After` inside a hot loop.

### Best practices
- Make the producer responsible for closing.
- Return receive-only channels (`<-chan T`) from functions.
- Pair every send or receive that might block with a cancellation path.
- Keep channel types small and meaningful. Use `chan struct{}` for pure signals.

### Exercises
1. [easy] Write a goroutine that sends 1 to 10 on a channel and a consumer that prints them, closing properly.
2. [easy] Use `select` with `time.After` to give up on a slow function after 100 ms.
3. [medium] Write `first(chans ...<-chan string) string` that returns the first value any channel produces.
4. [medium] Show what happens when you send on a closed channel (with `recover`), and explain why.
5. [hard] Write a `Broadcaster` that delivers each message to many subscribers, and allows subscribe and unsubscribe at runtime.
6. [hard] Implement a bounded channel-like type with `sync.Cond` that supports `Close`, and compare behavior with a real channel.

### Mini challenge
Build a chat room core: a hub goroutine that receives messages from many client goroutines and broadcasts them to all connected clients, with clean disconnect handling.

### Go deeper
Learn Concurrent Programming with Go chapters 7 and 8; Learning Go chapter 12; Effective Concurrency in Go chapter 4.

***

## Chapter 22: Concurrency Patterns

[Back to the table of contents](#table-of-contents)

### What you will learn
- Generators, pipelines, and stage design
- Worker pools and bounded parallelism
- Fan-out, fan-in, ordered results, and futures
- Error-aware groups with `errgroup`
- Rate limiting
- Classic problems: producer-consumer and dining philosophers

Patterns are reusable shapes for concurrent code. Learn the shapes, and most concurrent programs become combinations of them.

### Start here: concurrency patterns, in everyday pictures

A **pattern** is a reusable solution shape for a common problem. Experienced programmers recognize them and reuse them. Each pattern in this chapter is described here with an everyday picture before the chapter shows the code.

#### Pipeline: an assembly line

In a factory, a product moves from station to station: cut, then paint, then pack. Each station does one job, and all stations work at once on different products. A **pipeline** does the same with goroutines: each stage reads from an input channel, does its job, and writes to an output channel.

```go
package main

import "fmt"

func generate(nums ...int) <-chan int { // stage 1: produce numbers
	out := make(chan int)
	go func() {
		defer close(out)
		for _, n := range nums {
			out <- n
		}
	}()
	return out
}

func square(in <-chan int) <-chan int { // stage 2: square each number
	out := make(chan int)
	go func() {
		defer close(out)
		for n := range in {
			out <- n * n
		}
	}()
	return out
}

func main() {
	for v := range square(generate(1, 2, 3, 4)) { // stage 3: the loop prints
		fmt.Println(v) // 1, 4, 9, 16
	}
}
```

Each stage owns the channel it creates and closes it when finished. That closing chain makes the `range` loops end cleanly.

#### Worker pool: the checkout lanes of a supermarket

A shop opens, say, four checkout lanes. Customers (jobs) wait in one queue, and each free cashier (worker) takes the next customer. The number of workers is fixed, so you never overload the system with a thousand simultaneous tasks. In Go: a channel of jobs, a fixed number of goroutines reading from it, and a channel of results.

```go
package main

import (
	"fmt"
	"sort"
	"sync"
)

func worker(id int, jobs <-chan int, results chan<- int, wg *sync.WaitGroup) {
	defer wg.Done()
	for job := range jobs { // take jobs until the channel closes
		results <- job * 2 // do the "work"
	}
}

func main() {
	jobs := make(chan int)
	results := make(chan int)

	var wg sync.WaitGroup
	for id := 1; id <= 3; id++ { // three workers
		wg.Add(1)
		go worker(id, jobs, results, &wg)
	}

	go func() { // the producer feeds jobs, then closes the channel
		for j := 1; j <= 6; j++ {
			jobs <- j
		}
		close(jobs)
	}()

	go func() { // when all workers finish, close the results channel
		wg.Wait()
		close(results)
	}()

	var all []int
	for r := range results {
		all = append(all, r)
	}
	sort.Ints(all)   // results arrive in unpredictable order
	fmt.Println(all) // [2 4 6 8 10 12]
}
```

Study who closes each channel: the producer closes `jobs`, and a helper goroutine closes `results` after every worker has finished. Getting this wrong is the most common beginner bug.

#### Fan-out and fan-in

- **Fan-out:** several goroutines read from the same channel, spreading the work (the worker pool above).
- **Fan-in:** several channels are merged into one, like roads joining into a highway.

#### Rate limiting: a turnstile

A turnstile lets one person through every few seconds. A **rate limiter** keeps your program from calling an API faster than it allows. A ticker (a clock that "ticks" at regular intervals) is the simplest way: wait for a tick before each call.

#### Futures: an order number

Start a task now, get a channel back, and receive the result later when you need it, like taking a restaurant buzzer and returning when it rings.

#### Errors and cancellation in patterns

Real pipelines must stop early if something fails or the user cancels. Chapter 23 introduces `context`, the standard tool for that.

### Pattern 1: generator

A function that starts a goroutine and returns a receive-only channel of values.

```go
func countTo(ctx context.Context, n int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		for i := 1; i <= n; i++ {
			select {
			case out <- i:
			case <-ctx.Done():
				return
			}
		}
	}()
	return out
}
```

Notice the `select`: every send can also be abandoned when the context ends. Without that, the goroutine would leak if the consumer stopped reading.

### Pattern 2: pipeline

A pipeline is a chain of stages. Each stage receives values on an input channel, does one job, and sends results on an output channel. Stages run concurrently, so while one handles item 3, the next handles item 2.

```go
package main

import (
	"context"
	"fmt"
)

func gen(ctx context.Context, nums ...int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		for _, n := range nums {
			select {
			case out <- n:
			case <-ctx.Done():
				return
			}
		}
	}()
	return out
}

func square(ctx context.Context, in <-chan int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		for n := range in {
			select {
			case out <- n * n:
			case <-ctx.Done():
				return
			}
		}
	}()
	return out
}

func filterEven(ctx context.Context, in <-chan int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		for n := range in {
			if n%2 != 0 {
				continue
			}
			select {
			case out <- n:
			case <-ctx.Done():
				return
			}
		}
	}()
	return out
}

func main() {
	ctx, cancel := context.WithCancel(context.Background())
	defer cancel() // stops all stages if we leave early

	for v := range filterEven(ctx, square(ctx, gen(ctx, 1, 2, 3, 4, 5, 6))) {
		fmt.Println(v) // 4, 16, 36
	}
}
```

Rules for good stages:
1. The stage **owns** its output channel: it creates it, and it closes it when done.
2. Every send is guarded by cancellation.
3. A stage ends when its input closes or the context ends.
4. Stages have the same shape (`func(ctx, <-chan A) <-chan B`), so they compose.

If one stage is slow, run several copies of it (fan-out), then merge their outputs (fan-in).

### Pattern 3: worker pool

A fixed number of workers read jobs from one channel. This bounds concurrency and reuses goroutines.

```go
package main

import (
	"fmt"
	"sort"
	"sync"
)

type result struct {
	job, out int
}

func worker(jobs <-chan int, results chan<- result, wg *sync.WaitGroup) {
	defer wg.Done()
	for j := range jobs {
		results <- result{job: j, out: j * j} // pretend this is expensive
	}
}

func main() {
	jobs := make(chan int)
	results := make(chan result)

	var wg sync.WaitGroup
	for i := 0; i < 4; i++ { // 4 workers
		wg.Add(1)
		go worker(jobs, results, &wg)
	}

	// close results after all workers are done
	go func() {
		wg.Wait()
		close(results)
	}()

	// feed jobs from another goroutine so we can read results at the same time
	go func() {
		defer close(jobs)
		for j := 1; j <= 10; j++ {
			jobs <- j
		}
	}()

	var all []result
	for r := range results {
		all = append(all, r)
	}
	sort.Slice(all, func(i, j int) bool { return all[i].job < all[j].job })
	fmt.Println(len(all), all[0], all[9]) // 10 {1 1} {10 100}
}
```

This works because three goroutines have separate duties: one **produces** jobs and closes `jobs`, the workers **consume** jobs and produce results, and one **waits** for the workers and closes `results`. If `main` tried to send every job before reading any result, with unbuffered channels it would deadlock. Knowing who closes each channel is the heart of the pattern.

How many workers? For CPU-bound work, about `runtime.NumCPU()`. For I/O-bound work (HTTP calls, disk), more, limited by what the remote system and your file descriptors allow. Measure.

### Pattern 4: fan-out and fan-in

- **Fan-out:** several goroutines read from the same input channel, so work is spread among them. A worker pool is fan-out.
- **Fan-in:** merge several channels into one. The `merge` function in Chapter 21 does it for two channels. The generic form uses a `WaitGroup`:

```go
func fanIn[T any](ctx context.Context, chans ...<-chan T) <-chan T {
	out := make(chan T)
	var wg sync.WaitGroup
	wg.Add(len(chans))
	for _, c := range chans {
		go func() {
			defer wg.Done()
			for v := range c {
				select {
				case out <- v:
				case <-ctx.Done():
					return
				}
			}
		}()
	}
	go func() {
		wg.Wait()
		close(out)
	}()
	return out
}
```

Fan-in does not preserve order. If order matters, see the next pattern.

### Pattern 5: ordered results with futures

To process items concurrently but get results **in the original order**, create one result slot per item and read them in sequence.

```go
package main

import "fmt"

func orderedMap(in []int, f func(int) int) []int {
	futures := make([]chan int, len(in))
	for i, v := range in {
		ch := make(chan int, 1) // buffered: the worker never blocks on delivery
		futures[i] = ch
		go func() { ch <- f(v) }()
	}
	out := make([]int, len(in))
	for i, ch := range futures {
		out[i] = <-ch // wait for each result, in order
	}
	return out
}

func main() {
	fmt.Println(orderedMap([]int{1, 2, 3, 4}, func(n int) int { return n * 10 }))
	// [10 20 30 40]
}
```

This version starts one goroutine per item. For large inputs, limit the number running at once with a semaphore (Chapter 20) or a worker pool whose jobs carry their index.

### Pattern 6: errgroup

`golang.org/x/sync/errgroup` runs a group of goroutines, waits for all of them, returns the **first error**, and (with `WithContext`) cancels the others on failure. It replaces a lot of hand-written `WaitGroup` and error-channel code.

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"time"

	"golang.org/x/sync/errgroup"
)

func main() {
	g, ctx := errgroup.WithContext(context.Background())
	g.SetLimit(3) // at most three goroutines at a time

	for i := 1; i <= 6; i++ {
		g.Go(func() error {
			select {
			case <-time.After(time.Duration(i) * 20 * time.Millisecond):
			case <-ctx.Done():
				return ctx.Err() // another job failed: stop early
			}
			if i == 4 {
				return errors.New("job 4 failed")
			}
			return nil
		})
	}
	fmt.Println("result:", g.Wait())
}
```

Install it with `go get golang.org/x/sync`. The same module has `singleflight` (collapse duplicate concurrent calls) and `semaphore` (weighted semaphore), both used in Chapter 25.

### Pattern 7: or-done and tee

An **or-done** wrapper lets you range over a channel that you might abandon, without writing the `select` every time:

```go
func orDone[T any](ctx context.Context, in <-chan T) <-chan T {
	out := make(chan T)
	go func() {
		defer close(out)
		for {
			select {
			case <-ctx.Done():
				return
			case v, ok := <-in:
				if !ok {
					return
				}
				select {
				case out <- v:
				case <-ctx.Done():
					return
				}
			}
		}
	}()
	return out
}
```

A **tee** copies one channel to two: read each value once and send it to both outputs. Remember to send to both in a way that one slow consumer does not corrupt the other (usually by sending in two `select` cases or goroutines).

### Pattern 8: rate limiting

A ticker gives a steady rate:

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	limiter := time.NewTicker(20 * time.Millisecond) // one request per 20 ms
	defer limiter.Stop()

	start := time.Now()
	for i := 1; i <= 5; i++ {
		<-limiter.C // wait for the next slot
		fmt.Println("request", i)
	}
	fmt.Println(time.Since(start) >= 80*time.Millisecond) // true
}
```

For bursts plus a steady rate (a **token bucket**), use `golang.org/x/time/rate`:

```go
limiter := rate.NewLimiter(rate.Every(100*time.Millisecond), 5) // 10 per second, burst of 5
if err := limiter.Wait(ctx); err != nil {
	return err // context cancelled or deadline would be exceeded
}
// do the request
```

`limiter.Allow()` is the non-blocking version, useful for rejecting excess requests with HTTP 429.

### Pattern 9: producer-consumer

One or more producers create items, one or more consumers process them, and a bounded buffer decouples them. In Go that is a buffered channel. When the buffer fills, producers block. This is natural backpressure. The channel's `close` tells consumers when the producers are done. You have already seen it in the worker pool.

### Classic problem: dining philosophers

Five philosophers sit at a round table with five forks. Each needs the two adjacent forks to eat. If everyone picks up the left fork first, all wait forever for the right one: a deadlock. The simplest fix is **lock ordering**: always take the lower-numbered fork first. That breaks the circular wait (Chapter 27).

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	const n = 5
	forks := make([]sync.Mutex, n)
	meals := make([]int, n)
	var wg sync.WaitGroup

	for p := 0; p < n; p++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			first, second := p, (p+1)%n
			if first > second { // always take the lower fork first
				first, second = second, first
			}
			for i := 0; i < 1000; i++ {
				forks[first].Lock()
				forks[second].Lock()
				meals[p]++
				forks[second].Unlock()
				forks[first].Unlock()
			}
		}()
	}
	wg.Wait()
	fmt.Println(meals) // [1000 1000 1000 1000 1000]
}
```

Another fix: allow only four philosophers at the table at once, using a semaphore. Both solutions are common interview answers.

### Design guidance
- Start simple: one goroutine, then a pool, then a pipeline. Do not build a pattern you do not need.
- Every goroutine must have an owner, a way to stop, and a way to report errors.
- Prefer passing a `context.Context` over ad-hoc `done` channels (Chapter 23).
- Keep concurrency inside your implementation. Expose synchronous functions where you can.
- Always test pipelines with `-race`, and test cancellation: cancel in the middle and check that goroutines exit (Chapter 27).

### Common mistakes
- Sending all jobs before starting to read results, causing a deadlock.
- Closing a channel before every sender has finished.
- Not draining or cancelling a pipeline when you stop early, leaking stages.
- Starting an unbounded number of goroutines for a huge input.
- Using `errgroup` without checking the returned error.

### Best practices
- Name stages and channels clearly.
- Document who closes each channel.
- Make worker count configurable.
- Put each pattern in a small, tested helper.

### Exercises
1. [easy] Build a three-stage pipeline: read numbers, double them, print them.
2. [easy] Write a worker pool that downloads (simulated) URLs with 5 workers and collects results.
3. [medium] Make the pipeline in this chapter stop early after the first 3 outputs without leaking goroutines, and prove it with `runtime.NumGoroutine()`.
4. [medium] Use `errgroup` to fetch several URLs and cancel the rest when one fails.
5. [hard] Write `ParallelMap[T, U any](ctx, in []T, workers int, f func(T) (U, error)) ([]U, error)` that preserves order and stops on the first error.
6. [hard] Solve the dining philosophers problem a second way, with a semaphore that admits four at a time.
7. [very hard] Build a pub/sub system with topics, slow-subscriber protection (drop or disconnect), and graceful shutdown.

### Mini challenge
Write a concurrent **word counter** for a folder of text files: one goroutine walks the folder, a worker pool counts words per file, and a merger combines the per-file maps into a total. Keep memory flat for large folders.

### Go deeper
Effective Concurrency in Go chapters 4 and 5; Learn Concurrent Programming with Go chapters 9 and 10; Go Standard Library Cookbook chapter 10.

***
## Chapter 23: The Context Package

[Back to the table of contents](#table-of-contents)

### What you will learn
- What a context is and the problem it solves
- Cancellation, deadlines, timeouts, and values
- How to write code that respects a context
- The rules that keep context usage clean

### Start here: cancellation and deadlines

#### The problem

You click "search", the program starts ten requests to different services, and then you close the page. Should the program keep working on those requests? Of course not: that wastes time and money. Similarly, if a request must finish within two seconds, the work should stop when the time is up.

A goroutine cannot be killed from outside in Go (that would be dangerous, because it might be in the middle of changing data). Instead you **ask** it politely to stop, and it must **check** and cooperate. The standard way to carry the "please stop" message everywhere is a **context**.

#### What is a context?

A `context.Context` is a small object passed down through function calls that carries three things:
1. A **cancellation signal**: "stop, nobody needs this anymore".
2. A **deadline** or **timeout**: "stop at this time".
3. Optional **values** attached to the request, such as a request id.

You create a root context and derive new ones from it. The contexts form a **tree**: cancelling a parent cancels all its children.

```go
ctx := context.Background()                         // the empty root, used at the very top
ctx, cancel := context.WithCancel(ctx)              // a child you can cancel by hand
ctx, cancel := context.WithTimeout(ctx, 2*time.Second) // a child that cancels itself after 2 seconds
defer cancel()                                      // ALWAYS call cancel when finished with it
```

Calling `cancel()` releases resources, so always `defer cancel()` right after creating a context.

#### How a goroutine notices cancellation

`ctx.Done()` returns a channel that is **closed** when the context is cancelled. A goroutine checks it with `select`:

```go
package main

import (
	"context"
	"fmt"
	"time"
)

func worker(ctx context.Context) {
	for i := 1; ; i++ {
		select {
		case <-ctx.Done(): // closed on cancel or timeout
			fmt.Println("worker stopping:", ctx.Err())
			return
		case <-time.After(30 * time.Millisecond):
			fmt.Println("working", i)
		}
	}
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 100*time.Millisecond)
	defer cancel()

	worker(ctx)
}
```

It prints `working 1`, `working 2`, `working 3`, and then `worker stopping: context deadline exceeded`. After cancellation, `ctx.Err()` explains why: `context.Canceled` (someone called `cancel`) or `context.DeadlineExceeded` (time ran out).

#### The conventions

- A function that may take a long time takes `ctx context.Context` as its **first parameter**.
- Pass the context along to everything you call. Standard library functions that talk to the network or a database have versions that accept one (`http.NewRequestWithContext`, `db.QueryContext`).
- Do not store a context inside a struct. Pass it as a parameter.
- Use context values only for request-scoped data like a trace id, never for optional function arguments.

#### Timeouts everywhere

Anything that waits for another computer should have a timeout. A request without one can hang forever, and a thousand hung requests can bring a server down. A context with a timeout is the standard fix.

### The problem

A request arrives at a server. It starts a database query, two calls to other services, and a goroutine to prepare a response. Then the client disconnects. Everything the request started should stop immediately, so the server does not waste CPU, memory, and connections on work nobody wants. You need one signal that travels down through every function and goroutine involved in that request.

That signal is a `context.Context`.

### The interface

```go
type Context interface {
	Deadline() (deadline time.Time, ok bool)
	Done() <-chan struct{}
	Err() error
	Value(key any) any
}
```

- `Done()` returns a channel that is **closed** when the context is cancelled or its deadline passes. Because it is closed (not sent on), any number of goroutines can wait on it.
- `Err()` is `nil` while the context is live. After `Done` closes, it returns `context.Canceled` or `context.DeadlineExceeded`.
- `Deadline()` reports when the context will expire, if it has a deadline.
- `Value(key)` looks up a request-scoped value.

### Creating contexts

Contexts form a **tree**. You start with a root and derive children. Cancelling a context cancels all its descendants, but never its parent.

- `context.Background()`: the empty root context. Use it in `main`, in tests, and at the top of incoming requests.
- `context.TODO()`: a placeholder when you have not yet decided which context to use.
- `context.WithCancel(parent)`: returns a child and a `cancel` function.
- `context.WithTimeout(parent, d)` and `context.WithDeadline(parent, t)`: cancel automatically after a duration or at a time.
- `context.WithValue(parent, key, val)`: attach a value.
- `context.WithCancelCause(parent)` (Go 1.20): `cancel(err)` records a reason that `context.Cause(ctx)` returns. Great for debugging why something stopped.
- `context.WithoutCancel(parent)` (Go 1.21): keeps the values but not the cancellation. Use it for work that must finish even if the request ends, such as writing an audit record.
- `context.AfterFunc(ctx, f)` (Go 1.21): runs `f` in its own goroutine after the context is done.

**Always call the cancel function**, usually with `defer cancel()`. Even for timeouts, calling it early releases the timer and the resources of the context as soon as you are done.

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"time"
)

type ctxKey string

const requestIDKey ctxKey = "requestID"

func WithRequestID(ctx context.Context, id string) context.Context {
	return context.WithValue(ctx, requestIDKey, id)
}

func RequestID(ctx context.Context) (string, bool) {
	id, ok := ctx.Value(requestIDKey).(string)
	return id, ok
}

func slowWork(ctx context.Context) error {
	select {
	case <-time.After(500 * time.Millisecond):
		return nil
	case <-ctx.Done():
		return ctx.Err()
	}
}

func countUntilDone(ctx context.Context) int {
	n := 0
	for {
		select {
		case <-ctx.Done():
			return n
		default:
			n++
			time.Sleep(10 * time.Millisecond)
		}
	}
}

func main() {
	// 1. a timeout
	ctx, cancel := context.WithTimeout(context.Background(), 50*time.Millisecond)
	defer cancel()
	err := slowWork(ctx)
	fmt.Println(err, errors.Is(err, context.DeadlineExceeded))

	// 2. cancel with a cause
	ctx2, cancel2 := context.WithCancelCause(context.Background())
	cancel2(errors.New("shutting down"))
	fmt.Println(ctx2.Err(), "|", context.Cause(ctx2))

	// 3. cancelling the parent cancels the child
	parent, cancelParent := context.WithCancel(context.Background())
	child, cancelChild := context.WithTimeout(parent, time.Hour)
	defer cancelChild()
	cancelParent()
	<-child.Done()
	fmt.Println("child:", child.Err())

	// 4. a request-scoped value
	id, ok := RequestID(WithRequestID(context.Background(), "req-42"))
	fmt.Println(id, ok)

	// 5. a loop that cooperates with cancellation
	ctx5, cancel5 := context.WithTimeout(context.Background(), 55*time.Millisecond)
	defer cancel5()
	fmt.Println(countUntilDone(ctx5) > 2)
}
```

### Rules of good context usage

1. **Pass the context as the first parameter**, named `ctx`: `func Fetch(ctx context.Context, id int) (*Item, error)`.
2. **Do not store a context in a struct.** A context belongs to a single call or request. (There are rare exceptions, such as a type that represents one running operation.)
3. **Never pass a nil context.** Use `context.TODO()` if unsure.
4. **Pass the same context down.** Derive children only to add a timeout, cancellation, or value.
5. **Use values only for request-scoped data that crosses API boundaries**, such as a request ID, trace ID, or authenticated user. Do **not** use them for optional function parameters, configuration, or dependencies. Values are invisible to the compiler and hide the real inputs of a function.
6. **Use an unexported key type** (like `ctxKey` above), and expose typed getter and setter functions. That prevents key collisions between packages.
7. **Check `ctx.Err()` and `ctx.Done()`** in any loop or blocking operation that could run long.
8. **Return `ctx.Err()`** (or wrap it with `%w`) so callers can tell why you stopped.

### Honoring cancellation in your own code

A function that takes a `ctx` but never looks at it is lying about its contract. There are three common ways to respect it.

**Waiting on something:**

```go
select {
case res := <-results:
	return res, nil
case <-ctx.Done():
	return zero, ctx.Err()
}
```

**Looping:**

```go
for _, item := range items {
	if err := ctx.Err(); err != nil {
		return err
	}
	process(item)
}
```

**Calling something that accepts a context:** pass it along. Most of the standard library does:
- `http.NewRequestWithContext(ctx, method, url, body)`
- `db.QueryContext(ctx, query, args...)`, `db.ExecContext`, `db.BeginTx(ctx, opts)`
- `exec.CommandContext(ctx, name, args...)`
- `net.Dialer.DialContext(ctx, network, addr)`
- `server.Shutdown(ctx)`

For a blocking operation with no context support (an old library call), run it in a goroutine and `select` on its result and `ctx.Done()`. Be aware the underlying call keeps running; you only stop waiting for it.

### Contexts in HTTP

On the server side, every request carries a context: `r.Context()`. It is cancelled when the client disconnects or the handler returns. Pass it to your database and service calls. On the client side, build requests with `NewRequestWithContext`, and set a timeout so a slow server cannot hang your program forever.

```go
ctx, cancel := context.WithTimeout(r.Context(), 2*time.Second)
defer cancel()
rows, err := db.QueryContext(ctx, "SELECT ...")
```

### Common mistakes
- Forgetting `defer cancel()` and leaking timers.
- Putting the context in a struct and reusing it across unrelated calls.
- Using `context.Value` as a bag for function arguments.
- Ignoring `ctx.Done()` in long loops.
- Using the request's context for work that must outlive the request (use `WithoutCancel`, or a fresh context with its own timeout).
- Creating a new `context.Background()` deep in a call chain and silently breaking the cancellation chain.

### Best practices
- Create contexts at the edges (`main`, handlers, job runners) and pass them down.
- Set a timeout on every call that crosses a network.
- Wrap `ctx.Err()` with context about what was being done.
- Test cancellation: start work, cancel, and assert that it returns promptly and goroutines exit.

### Exercises
1. [easy] Write a function that counts to 1,000,000 and stops early when its context is cancelled.
2. [easy] Wrap `http.Get` with a 2-second timeout using a context.
3. [medium] Add a request ID to the context in an HTTP middleware and read it in a handler and a logger.
4. [medium] Use `WithCancelCause` and print the cause when a worker pool is shut down.
5. [hard] Write a `Retry(ctx, attempts, delay, f)` function that stops waiting between retries as soon as the context ends.

### Mini challenge
Write a program that runs three simulated services concurrently under one timeout. When the timeout hits, it prints which services finished and which were cancelled, and it exits with no leaked goroutines.

### Go deeper
Learning Go chapter 14; Go Standard Library Cookbook chapter 10 (context recipes); Effective Concurrency in Go chapters 6 and 8.

***

## Chapter 24: Errors, Timers, and Tickers in Concurrent Code

[Back to the table of contents](#table-of-contents)

### What you will learn
- Reporting errors from goroutines
- Turning panics in goroutines into errors
- Timers, tickers, and their pitfalls
- Heartbeats, debouncing, and periodic jobs

### Start here: errors in goroutines, and timers

#### Where do errors go?

When you call an ordinary function, a failure comes back through its return values. A goroutine has no caller waiting for a return value, so you must decide how its error travels. The simplest reliable way: have each goroutine send a **result value that includes an error** through a channel.

```go
package main

import (
	"errors"
	"fmt"
)

type result struct {
	id  int
	err error
}

func process(id int) error {
	if id == 3 {
		return errors.New("item 3 is broken")
	}
	return nil
}

func main() {
	results := make(chan result)
	for id := 1; id <= 4; id++ {
		go func() {
			results <- result{id: id, err: process(id)}
		}()
	}

	failures := 0
	for i := 0; i < 4; i++ { // we know exactly how many results to expect
		r := <-results
		if r.err != nil {
			fmt.Println("task", r.id, "failed:", r.err)
			failures++
		}
	}
	fmt.Println("failures:", failures) // 1
}
```

Another common helper is `errgroup` (from `golang.org/x/sync`), which runs goroutines as a group and returns the first error.

#### Panics inside goroutines

A **panic** (Chapter 9) in a goroutine that nobody recovers crashes the **whole program**, not just that goroutine. If a goroutine runs code that might panic, protect it with `defer` and `recover()` and turn the panic into an error.

#### Timers and tickers: alarm clocks

- A **timer** is an alarm clock that rings **once** after a delay: `time.NewTimer(2 * time.Second)`, and you wait on its channel `timer.C`. `time.After(d)` is a shortcut that returns that channel.
- A **ticker** is an alarm that rings **repeatedly** at regular intervals: `time.NewTicker(1 * time.Second)`.
- Always `Stop()` a ticker when you are done, otherwise it keeps running.

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	ticker := time.NewTicker(50 * time.Millisecond)
	defer ticker.Stop()

	done := time.After(180 * time.Millisecond)
	ticks := 0
	for {
		select {
		case <-ticker.C:
			ticks++
			fmt.Println("tick", ticks)
		case <-done:
			fmt.Println("finished after", ticks, "ticks") // 3 ticks
			return
		}
	}
}
```

Typical uses: periodic jobs ("every minute, clean up old files"), heartbeats ("tell the server I am still alive"), timeouts, and **debouncing** (acting only after events stop arriving, such as waiting until the user stops typing).

### The problem with errors in goroutines

When you call a function, `return` carries the error to the caller. A goroutine has no caller to return to, so you have to design how its errors travel back. Options:

1. **Result structs on a channel**: `type result struct { value T; err error }`. Each goroutine sends one. This is the most flexible and the easiest to reason about.
2. **A separate error channel**: fine for pipelines where errors are rare.
3. **errgroup** (Chapter 22): returns the first error and cancels the siblings.
4. **Collect all errors** with `errors.Join` when you want a full report.
5. **Shared error variable guarded by a mutex or `sync.Once`**: workable but easy to get wrong.

Whichever you pick, answer these questions: does one failure stop everything, or do you collect all failures? Who gets the error? Does the failing goroutine cancel its peers?

### Panics inside goroutines

A panic that is not recovered **in the same goroutine** crashes the entire program, no matter how carefully `main` is written. If a goroutine runs code that might panic (third-party code, user-provided callbacks, deep parsing), wrap it so the panic becomes an ordinary error.

```go
package main

import (
	"errors"
	"fmt"
	"sync"
)

type outcome struct {
	id    int
	value int
	err   error
}

func safely(id int, f func() (int, error)) (out outcome) {
	out.id = id
	defer func() {
		if r := recover(); r != nil {
			out.err = fmt.Errorf("job %d panicked: %v", id, r)
		}
	}()
	out.value, out.err = f()
	return out
}

func main() {
	jobs := []func() (int, error){
		func() (int, error) { return 10, nil },
		func() (int, error) { return 0, errors.New("disk full") },
		func() (int, error) {
			var m map[string]int
			m["x"] = 1 // panics: assignment to entry in nil map
			return 0, nil
		},
	}

	results := make(chan outcome, len(jobs)) // buffered: workers never block
	var wg sync.WaitGroup
	for i, j := range jobs {
		wg.Add(1)
		go func() {
			defer wg.Done()
			results <- safely(i, j)
		}()
	}
	wg.Wait()
	close(results)

	sum, failures := 0, 0
	for r := range results {
		if r.err != nil {
			failures++
			continue
		}
		sum += r.value
	}
	fmt.Println("sum:", sum, "failures:", failures) // sum: 10 failures: 2
}
```

Recovering from panics should be a conscious choice at boundaries (a worker, a request, a plugin call), not sprinkled everywhere. A recovered panic usually deserves a log line with the stack trace from `runtime/debug.Stack()`.

### Timers

`time.NewTimer(d)` fires once after `d`. `time.AfterFunc(d, f)` runs `f` in its own goroutine after `d`. `time.After(d)` is a convenience that returns the timer's channel.

Key points:
- Always `Stop` a timer you no longer need, unless you are certain it has fired.
- `Reset` changes a timer's duration.
- **Older behavior (before Go 1.23, or for modules with an older `go` line):** the timer channel had a buffer of one. After `Stop` or `Reset`, a stale value might still sit in the channel, so correct code needed a "drain" dance. Also, a `time.After` inside a loop created a timer that could not be garbage collected until it fired.
- **Newer behavior (Go 1.23 and later, for modules declaring `go 1.23` or newer):** timers and tickers that are no longer referenced can be collected even if not stopped, and the channel is unbuffered, so no stale values appear after `Stop` or `Reset`. The old drain idiom is not needed.

If your code must work on both, call `Stop` anyway, and keep the code simple.

### Tickers

`time.NewTicker(d)` delivers a value every `d`. Always `defer ticker.Stop()`.

```go
package main

import (
	"context"
	"fmt"
	"time"
)

func heartbeat(ctx context.Context, interval time.Duration) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		t := time.NewTicker(interval)
		defer t.Stop()
		n := 0
		for {
			select {
			case <-ctx.Done():
				return
			case <-t.C:
				n++
				select {
				case out <- n:
				default: // never let a slow reader stall the ticker
				}
			}
		}
	}()
	return out
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 105*time.Millisecond)
	defer cancel()

	beats := 0
	for range heartbeat(ctx, 20*time.Millisecond) {
		beats++
	}
	fmt.Println("enough beats:", beats >= 4) // true
}
```

A ticker **drops ticks** if the reader is slow. It does not queue them up. That is what you want for a steady schedule: you do not want a flood of catch-up ticks after a pause.

### Debouncing with a timer

A **debounce** waits until a stream of events goes quiet before acting. Typing in a search box, saving after edits, and reloading a configuration file after several change notifications all use it.

```go
package main

import (
	"fmt"
	"sync/atomic"
	"time"
)

func debounce(events <-chan struct{}, d time.Duration, f func()) {
	timer := time.NewTimer(d)
	timer.Stop() // start idle
	for {
		select {
		case _, ok := <-events:
			if !ok {
				return
			}
			timer.Reset(d) // each event pushes the deadline back
		case <-timer.C:
			f()
		}
	}
}

func main() {
	events := make(chan struct{})
	var calls atomic.Int32
	done := make(chan struct{})

	go func() {
		defer close(done)
		debounce(events, 30*time.Millisecond, func() { calls.Add(1) })
	}()

	for i := 0; i < 3; i++ { // three rapid events
		events <- struct{}{}
		time.Sleep(10 * time.Millisecond)
	}
	time.Sleep(100 * time.Millisecond) // quiet period: the action fires once
	close(events)
	<-done
	fmt.Println("calls:", calls.Load()) // calls: 1
}
```

### Periodic jobs that shut down cleanly

```go
func runEvery(ctx context.Context, d time.Duration, job func(context.Context) error, onErr func(error)) {
	t := time.NewTicker(d)
	defer t.Stop()
	for {
		select {
		case <-ctx.Done():
			return
		case <-t.C:
			if err := job(ctx); err != nil {
				onErr(err)
			}
		}
	}
}
```

If a job can take longer than the interval, decide what should happen: skip the overlapping run (the default with a single goroutine), or start another (needs extra care to avoid pile-up). Add **jitter** (a small random delay) when many instances run the same job, so they do not all hit the database at the same second.

### Timeouts for everything that waits

Any operation that depends on another process or machine needs a timeout: HTTP calls, database queries, lock acquisition (via `TryLock` or a context-aware semaphore), channel waits. Prefer `context.WithTimeout` over bare `time.After`, because it propagates to everything below.

### Common mistakes
- Forgetting `ticker.Stop()`, leaking a goroutine-backed timer on older runtimes.
- Using `time.After` in a loop on old Go versions.
- Spawning a goroutine that panics with no recovery.
- Returning the first error but leaving other goroutines running.
- Expecting a ticker to "catch up" missed ticks.

### Best practices
- Choose an error strategy per concurrent operation and document it.
- Wrap panics at worker boundaries and log stack traces.
- Keep timer handling in small helpers (`debounce`, `runEvery`) and test them.
- Use a `context` for the shutdown path of every periodic goroutine.

### Exercises
1. [easy] Run three functions concurrently and print all of their errors with `errors.Join`.
2. [easy] Print a message every 100 ms for one second using a ticker, then stop it.
3. [medium] Write `SafeGo(f func(), onPanic func(any))` and test that a panic does not crash the program.
4. [medium] Implement a `Throttle` that allows at most one call per second, dropping extra calls.
5. [hard] Build a watchdog: a goroutine that must be "petted" every second or it logs an alert and cancels a context.

### Mini challenge
Write a **health checker** that polls five URLs every 5 seconds, each check with a 2-second timeout, prints state changes only (up to down and down to up), and exits cleanly on Ctrl+C.

### Go deeper
Effective Concurrency in Go chapters 6 and 7; Learn Concurrent Programming with Go chapter 10; Go Standard Library Cookbook chapter 10.

***

## Chapter 25: Handling Requests Concurrently

[Back to the table of contents](#table-of-contents)

### What you will learn
- The goroutine-per-request model
- Limiting concurrency and shedding load
- Caches, duplicate suppression, and fastest-answer queries
- Streaming and counters
- Timeouts at every hop

### Start here: servers, requests, and handling many at once

#### Clients and servers

In networking, a **server** is a program that waits for requests and answers them. A **client** is a program that sends requests. Your web browser is a client, and the website's computer runs a server. One server usually serves many clients at once, which is exactly where concurrency pays off.

A **request** is a message from a client ("give me the page /about"). A **response** is the server's answer. Each pair is typically independent of the others.

#### One goroutine per request

Go's standard web server starts **a new goroutine for every incoming request**. Imagine a restaurant that assigns a dedicated waiter to each table: the waiters work independently. Because goroutines are cheap, a Go server can handle tens of thousands of simultaneous requests.

The consequence you must remember: many of your handler functions run **at the same time**. Anything they **share** (a map used as a cache, a counter, a configuration) needs the protection from Chapter 20. Data that belongs to one request only (its own variables) needs no protection.

#### Why you must limit things

A restaurant has a fire-safety capacity. If you let in unlimited people, the kitchen collapses and everyone gets bad service. A server is the same. If a thousand requests arrive and each uses memory, a database connection, and CPU, the machine may run out and fail for everybody. Good servers set **limits**:

- **A concurrency limit:** at most N requests handled at once. Extra requests wait, or get a quick "server busy" answer (HTTP status 503). Refusing quickly is called **load shedding**, and it keeps the server healthy.
- **Timeouts:** a request that takes too long is stopped.
- **Size limits:** a request body must not be allowed to be gigabytes long.

#### Caching: remembering answers

A **cache** keeps the answer to an expensive question so that the next identical question is answered instantly. For example: remember the result of a slow database query for 30 seconds. Because many goroutines read and write the cache, it needs a lock:

```go
package main

import (
	"fmt"
	"sync"
)

type Cache struct {
	mu    sync.Mutex
	items map[string]string
}

func NewCache() *Cache { return &Cache{items: map[string]string{}} }

func (c *Cache) Get(key string) (string, bool) {
	c.mu.Lock()
	defer c.mu.Unlock()
	v, ok := c.items[key]
	return v, ok
}

func (c *Cache) Set(key, value string) {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.items[key] = value
}

func main() {
	cache := NewCache()
	if _, ok := cache.Get("greeting"); !ok {
		fmt.Println("cache miss: doing the slow work")
		cache.Set("greeting", "hello")
	}
	v, _ := cache.Get("greeting")
	fmt.Println("cache hit:", v)
}
```

Real caches also expire entries, because old answers become wrong, and they limit their size, because memory is finite.

#### A cache stampede

If a popular entry expires, a hundred requests may notice at once and all run the slow query together. The cure is to let the first one do the work while the others wait for its answer (the `singleflight` tool).

#### Keep reading with these terms
- **Latency:** how long one request takes.
- **Throughput:** how many requests per second the server completes.
- **Backpressure:** a slow part signaling the fast part to slow down, instead of letting work pile up without limit.
- **Graceful shutdown:** when told to stop, finish the requests already started, refuse new ones, then exit (Chapter 31 shows how).

### The server model

Go's `net/http` server starts **one goroutine per connection** (and per request on HTTP/2). Your handler runs in its own goroutine, and many handlers run at the same time. This gives simple, blocking-style code with excellent scalability, and it gives you one standing obligation: **anything your handlers share must be safe for concurrent use.** Shared maps, caches, counters, database handles, and configuration all need synchronization (Chapters 19 and 20). Per-request data is naturally safe because it lives on the handler's own stack.

### Protect the server: limit concurrency

Unlimited concurrency means unlimited memory, connections, and database load. When traffic spikes, an unprotected server slows down for everyone and then falls over. Better to serve as many requests as you can well, and quickly reject the rest.

A **semaphore** (Chapter 20) limits in-flight requests. A non-blocking `select` turns it into **load shedding**:

```go
package main

import (
	"fmt"
	"net/http"
	"net/http/httptest"
	"sync"
	"time"
)

// limit allows at most n concurrent requests and rejects the rest with 503.
func limit(n int, next http.Handler) http.Handler {
	sem := make(chan struct{}, n)
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		select {
		case sem <- struct{}{}:
			defer func() { <-sem }()
			next.ServeHTTP(w, r)
		default:
			w.Header().Set("Retry-After", "1")
			http.Error(w, "server busy", http.StatusServiceUnavailable)
		}
	})
}

func main() {
	slow := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		time.Sleep(150 * time.Millisecond)
		fmt.Fprintln(w, "done")
	})
	srv := httptest.NewServer(limit(2, slow))
	defer srv.Close()

	var wg sync.WaitGroup
	var mu sync.Mutex
	codes := map[int]int{}
	for i := 0; i < 6; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			resp, err := http.Get(srv.URL)
			if err != nil {
				return
			}
			resp.Body.Close()
			mu.Lock()
			codes[resp.StatusCode]++
			mu.Unlock()
		}()
	}
	wg.Wait()
	fmt.Println("ok:", codes[200], "busy:", codes[503]) // ok: 2 busy: 4
}
```

A blocking variant (wait for a slot, but give up when the request's context ends) queues requests briefly instead of failing them. Choose according to your service: fast rejection protects latency, while queueing smooths bursts.

Also limit what is expensive underneath: size your database connection pool (`db.SetMaxOpenConns`), cap request body sizes with `http.MaxBytesReader`, and use bounded worker pools for CPU-heavy work.

### Timeouts at every hop

Set all of these on the server:

```go
srv := &http.Server{
	Addr:              ":8080",
	Handler:           mux,
	ReadHeaderTimeout: 5 * time.Second,   // protects against slow-header attacks
	ReadTimeout:       10 * time.Second,
	WriteTimeout:      15 * time.Second,
	IdleTimeout:       60 * time.Second,
}
```

An `http.Server` with no timeouts will keep connections open forever, which is a classic denial-of-service weakness. And for each outbound call, use a context deadline and an `http.Client` with a `Timeout` or a transport with dial and response-header timeouts. Make the inner timeouts shorter than the outer ones, so a slow dependency fails first and your handler can answer with an error instead of hanging.

### Caching with expiry

A cache is shared state, so it needs a lock. `RWMutex` fits because reads dominate.

```go
type entry[V any] struct {
	value   V
	expires time.Time
}

type TTLCache[K comparable, V any] struct {
	mu    sync.RWMutex
	items map[K]entry[V]
	ttl   time.Duration
}

func NewTTLCache[K comparable, V any](ttl time.Duration) *TTLCache[K, V] {
	return &TTLCache[K, V]{items: map[K]entry[V]{}, ttl: ttl}
}

func (c *TTLCache[K, V]) Get(k K) (V, bool) {
	c.mu.RLock()
	e, ok := c.items[k]
	c.mu.RUnlock()
	if !ok || time.Now().After(e.expires) {
		var zero V
		return zero, false
	}
	return e.value, true
}

func (c *TTLCache[K, V]) Set(k K, v V) {
	c.mu.Lock()
	c.items[k] = entry[V]{v, time.Now().Add(c.ttl)}
	c.mu.Unlock()
}
```

A background goroutine can sweep expired entries periodically (with a ticker and a context for shutdown). For production use, consider a well-tested cache library, and always bound the cache's size to avoid unlimited growth.

### Duplicate suppression with singleflight

When a popular cache entry expires, a hundred requests may all notice at once and all hit the database. This is a **cache stampede**. `golang.org/x/sync/singleflight` makes concurrent calls for the same key share one execution:

```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
	"time"

	"golang.org/x/sync/singleflight"
)

func main() {
	var g singleflight.Group
	var loads atomic.Int32

	load := func() (any, error) {
		loads.Add(1)
		time.Sleep(50 * time.Millisecond) // the expensive part
		return "profile-data", nil
	}

	var wg sync.WaitGroup
	for i := 0; i < 20; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			v, _, _ := g.Do("user:42", load) // callers with the same key share one call
			_ = v
		}()
	}
	wg.Wait()
	fmt.Println("loads:", loads.Load()) // typically 1
}
```

The number of loads is usually 1, but it can be higher if some goroutines start after the first call has already finished. That is fine: the result is still "far fewer than 20".

### The fastest answer wins

Sometimes the same data is available from several sources (replicas, mirrors). Ask all, take the first success, and cancel the rest.

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"time"
)

type source func(ctx context.Context) (string, error)

func fastest(ctx context.Context, sources ...source) (string, error) {
	ctx, cancel := context.WithCancel(ctx)
	defer cancel() // cancels the losers when we return

	type res struct {
		val string
		err error
	}
	ch := make(chan res, len(sources)) // buffered: losing goroutines never block
	for _, s := range sources {
		go func() {
			v, err := s(ctx)
			ch <- res{v, err}
		}()
	}

	var errs []error
	for range sources {
		r := <-ch
		if r.err == nil {
			return r.val, nil
		}
		errs = append(errs, r.err)
	}
	return "", errors.Join(errs...)
}

func delayed(name string, d time.Duration, fail bool) source {
	return func(ctx context.Context) (string, error) {
		select {
		case <-time.After(d):
			if fail {
				return "", fmt.Errorf("%s failed", name)
			}
			return name, nil
		case <-ctx.Done():
			return "", ctx.Err()
		}
	}
}

func main() {
	got, err := fastest(context.Background(),
		delayed("a", 200*time.Millisecond, false),
		delayed("b", 30*time.Millisecond, false),
		delayed("c", 10*time.Millisecond, true), // fastest, but it fails
	)
	fmt.Println(got, err) // b <nil>
}
```

### Streaming responses

For large or live results, do not build the whole answer in memory. Write pieces and flush them:

```go
func stream(w http.ResponseWriter, r *http.Request) {
	flusher, ok := w.(http.Flusher)
	if !ok {
		http.Error(w, "streaming unsupported", http.StatusInternalServerError)
		return
	}
	w.Header().Set("Content-Type", "text/plain")
	for i := 1; i <= 5; i++ {
		select {
		case <-r.Context().Done(): // client went away: stop working
			return
		case <-time.After(200 * time.Millisecond):
		}
		fmt.Fprintf(w, "chunk %d\n", i)
		flusher.Flush()
	}
}
```

Server-sent events and chunked downloads use the same idea. Checking `r.Context().Done()` is what stops wasted work when the client disconnects.

### Counters and metrics

Requests-per-second counters are updated by every handler, so they are contended. Options, from simplest to fastest:
1. A `sync.Mutex` around an `int`. Simple and often fast enough.
2. `atomic.Int64`: lock-free, ideal for a single counter (Chapter 26).
3. **Sharded counters**: spread updates over several padded counters to avoid cache-line contention, and sum them when reading.

For real services, expose metrics with a metrics library (such as the Prometheus client) instead of hand-rolled counters, and publish them on a separate port.

### Graceful shutdown

On SIGTERM, stop accepting new connections, let in-flight requests finish within a deadline, then exit. Chapter 31 shows the complete `Shutdown` pattern.

### Common mistakes
- Accepting unlimited concurrent work.
- Creating an `http.Server` or `http.Client` without timeouts.
- Sharing a plain `map` between handlers.
- Letting the cache grow without a bound.
- Continuing to compute after the client has gone away.
- Starting a goroutine per request that outlives the request with no owner.

### Best practices
- Make every limit (workers, queue length, body size, timeout) explicit and configurable.
- Fail fast and clearly when overloaded.
- Propagate `r.Context()` into everything the handler calls.
- Expose counters for in-flight requests, rejections, and latency.

### Exercises
1. [easy] Write a middleware that counts requests with an `atomic.Int64` and exposes the count at `/stats`.
2. [easy] Add `ReadHeaderTimeout` and `WriteTimeout` to a server and confirm a slow client is cut off.
3. [medium] Extend the `limit` middleware so it waits up to 100 ms for a slot before returning 503.
4. [medium] Add a background sweeper to `TTLCache` that removes expired keys every minute and stops on context cancellation.
5. [hard] Build a rate limiter middleware keyed by client IP using `golang.org/x/time/rate`, with cleanup of idle limiters.
6. [hard] Load-test your server with a tool such as `hey` or a small Go program, and graph latency as concurrency rises.

### Mini challenge
Build a **proxy service** that forwards to three upstream servers, returns the fastest successful answer, caches results for 10 seconds with duplicate suppression, limits concurrency, and shuts down gracefully.

### Go deeper
Effective Concurrency in Go chapter 8; Go Standard Library Cookbook chapters 9 and 10; Learning Go chapter 13.

***
## Chapter 26: Atomics and Low-Level Synchronization

[Back to the table of contents](#table-of-contents)

### What you will learn
- The `sync/atomic` package and its typed atomics
- Compare-and-swap loops
- Atomic configuration swaps and lock-free structures
- How a mutex really works: spinning, queues, and futexes
- False sharing and sharded counters

### Start here: atomic operations, from scratch

#### Why `count++` needs help

From Chapter 19: `count++` is really three steps (read, add, write), and goroutines can interleave in between. A **mutex** fixes it, but locking has a cost, and for something as small as a counter it can feel heavy.

Processors offer special instructions that do a small job **as one indivisible step**: nobody can see it half done. Such a step is called **atomic** (from the Greek for "cannot be divided"). Go exposes them in the `sync/atomic` package.

```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
)

func main() {
	var count atomic.Int64 // a counter that is safe to share
	var wg sync.WaitGroup

	for i := 0; i < 1000; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			count.Add(1) // read, add, and write in ONE atomic step
		}()
	}
	wg.Wait()
	fmt.Println(count.Load()) // 1000, always
}
```

The main atomic types are `atomic.Int32`, `atomic.Int64`, `atomic.Bool`, and `atomic.Pointer[T]`. Their methods are `Load` (read), `Store` (write), `Add` (add a number), and `CompareAndSwap`.

#### Compare-and-swap

**Compare-and-swap** (CAS) is the cleverest atomic operation. It says: "set this variable to `new`, but **only if** it still has the value `old` that I read earlier, and tell me whether that worked". It lets you update a value without a lock, by retrying if someone else changed it in between:

```go
for {
	old := value.Load()      // 1. read the current value
	updated := old * 2       // 2. compute the new value from it
	if value.CompareAndSwap(old, updated) { // 3. store it only if nobody changed it meanwhile
		break
	}
	// someone else changed it: loop and try again with the fresh value
}
```

#### Atomics versus mutexes

- **Atomics** protect **one** simple value (a counter, a flag, a pointer). They never block.
- **Mutexes** protect a **group** of values that must change together, or any longer piece of code.
- If two variables must stay consistent with each other, atomics on each are **not enough**. Use a mutex.

A popular, safe use of `atomic.Pointer` is the **config swap**: build a complete new configuration object, then atomically replace the pointer. Readers always see either the whole old config or the whole new one, never a half-updated one.

#### Cache lines and false sharing (a performance detail)

Memory moves between RAM and the processor in blocks of typically 64 bytes called **cache lines**. If two goroutines on different cores update two **different** variables that happen to sit in the **same** cache line, the cores keep fighting over that line and everything slows down, even though they never touch the same variable. This is **false sharing**. You only care when profiling shows contention on a very hot counter.

### What an atomic operation is

An atomic operation completes as one indivisible step. No other goroutine can see it half-done. Modern CPUs provide special instructions for this (compare-and-swap, fetch-and-add, atomic load and store). The `sync/atomic` package exposes them.

Atomics are faster than mutexes for a single variable, and they never block. But they only protect **one value at a time**. As soon as an invariant involves two variables, you need a mutex.

### Typed atomics

Since Go 1.19, prefer the typed forms, which cannot be accidentally accessed non-atomically:

- `atomic.Int32`, `atomic.Int64`, `atomic.Uint32`, `atomic.Uint64`, `atomic.Uintptr`
- `atomic.Bool`
- `atomic.Pointer[T]`
- `atomic.Value` (holds any value, always of the same type)

Methods: `Load`, `Store`, `Add` (numbers), `Swap`, `CompareAndSwap`, and (newer Go versions) `And` and `Or` for bit operations.

The older function forms (`atomic.AddInt64(&x, 1)`) still work. In those, the variable must be accessed **only** through atomic calls everywhere. Mixing atomic and plain access is a data race.

Go's atomics are **sequentially consistent**: all goroutines agree on one global order of atomic operations, and an atomic write happens before an atomic read that sees it (Chapter 19). This makes them much easier to reason about than the weaker orderings in some other languages.

```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
)

func main() {
	var hits atomic.Int64
	var stopped atomic.Bool
	var maxSeen atomic.Int64

	var wg sync.WaitGroup
	for g := 1; g <= 4; g++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for i := 0; i < 1000; i++ {
				if stopped.Load() {
					return
				}
				hits.Add(1)

				// track a maximum with a compare-and-swap loop
				candidate := int64(g*1000 + i)
				for {
					cur := maxSeen.Load()
					if candidate <= cur || maxSeen.CompareAndSwap(cur, candidate) {
						break
					}
				}
			}
		}()
	}
	wg.Wait()
	fmt.Println(hits.Load(), maxSeen.Load()) // 4000 4999
}
```

### The CAS loop

Compare-and-swap (CAS) says: "set this to `new` only if it is still `old`; tell me whether it worked." A **CAS loop** is the basic lock-free update pattern:

1. Read the current value.
2. Compute the new value from it.
3. CAS from old to new. If it fails, someone else changed it in between. Go back to step 1.

It never blocks, and some goroutine always makes progress. Under heavy contention it can retry many times, so it is not always faster than a lock.

### Swapping configuration atomically

A common and very practical use: many goroutines read a configuration, and occasionally one goroutine replaces the whole thing. Readers must never see a half-updated config.

```go
package main

import (
	"fmt"
	"sync/atomic"
)

type Config struct {
	Limit int
	Name  string
}

var current atomic.Pointer[Config]

func main() {
	current.Store(&Config{Limit: 10, Name: "v1"})

	// readers
	c := current.Load()
	fmt.Println(c.Limit, c.Name)

	// the updater builds a NEW immutable config and swaps the pointer
	current.Store(&Config{Limit: 20, Name: "v2"})
	fmt.Println(current.Load().Name)
}
```

The rule that makes this safe: **never modify a config after publishing it.** Build a new one and swap. Readers hold a consistent snapshot for as long as they keep their pointer.

### A lock-free stack

This classic structure uses `atomic.Pointer` and CAS. It is great for learning, rarely needed in application code.

```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
)

type node[T any] struct {
	val  T
	next *node[T]
}

type Stack[T any] struct {
	head atomic.Pointer[node[T]]
}

func (s *Stack[T]) Push(v T) {
	n := &node[T]{val: v}
	for {
		old := s.head.Load()
		n.next = old
		if s.head.CompareAndSwap(old, n) {
			return
		}
	}
}

func (s *Stack[T]) Pop() (T, bool) {
	for {
		old := s.head.Load()
		if old == nil {
			var zero T
			return zero, false
		}
		if s.head.CompareAndSwap(old, old.next) {
			return old.val, true
		}
	}
}

func main() {
	var s Stack[int]
	var wg sync.WaitGroup
	for g := 0; g < 4; g++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for i := 0; i < 1000; i++ {
				s.Push(i)
			}
		}()
	}
	wg.Wait()

	count := 0
	for {
		if _, ok := s.Pop(); !ok {
			break
		}
		count++
	}
	fmt.Println(count) // 4000
}
```

In languages without garbage collection, lock-free stacks suffer from the **ABA problem**: a node is popped, freed, reused, and pushed again, so a CAS wrongly succeeds. In Go, the garbage collector will not reuse a node while any goroutine still holds a pointer to it, so this particular problem does not arise.

### A spin lock (for learning)

A **spin lock** repeatedly tries to take the lock instead of sleeping. It is built directly from CAS:

```go
package main

import (
	"fmt"
	"runtime"
	"sync"
	"sync/atomic"
)

type SpinLock struct{ state atomic.Int32 } // 0 = free, 1 = held

func (l *SpinLock) Lock() {
	for !l.state.CompareAndSwap(0, 1) {
		runtime.Gosched() // let other goroutines run instead of burning the CPU
	}
}

func (l *SpinLock) Unlock() { l.state.Store(0) }

func main() {
	var lock SpinLock
	count := 0
	var wg sync.WaitGroup
	for g := 0; g < 4; g++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for i := 0; i < 10000; i++ {
				lock.Lock()
				count++
				lock.Unlock()
			}
		}()
	}
	wg.Wait()
	fmt.Println(count) // 40000
}
```

Do **not** use a spin lock in real programs. Spinning wastes CPU while the lock holder might not even be running, and the Go scheduler cannot tell that a goroutine is merely waiting. `sync.Mutex` already spins briefly when it makes sense, and then sleeps efficiently.

### How a real mutex works

Understanding this explains many performance behaviors:

1. **Fast path:** an uncontended `Lock` is a single CAS on a state word. No kernel involved. It costs a few nanoseconds.
2. **Spinning:** under contention on a multi-core machine, a waiting goroutine spins for a very short time, hoping the holder releases soon.
3. **Sleeping:** if the lock stays busy, the goroutine parks in a queue on a runtime semaphore. The scheduler runs something else. On Linux, the operating system primitive underneath is the **futex** (fast userspace mutex): a thread asks the kernel to sleep only when it must, and the kernel wakes it when another thread signals. This is why uncontended locking is nearly free and contended locking pays for a system call only when it has to wait.
4. **Normal mode and starvation mode:** normally, a newly arriving goroutine can grab the lock ahead of sleeping waiters, which is fast but could starve old waiters. If a waiter fails to get the lock for more than about a millisecond, the mutex switches to **starvation mode**, where the lock is handed directly to the longest waiter. This guarantees fairness at some cost in throughput.

The takeaway: do not hand-roll locks. Use `sync.Mutex`, keep critical sections short, and measure.

### False sharing and sharded counters

CPUs move memory in **cache lines** (typically 64 bytes). If two goroutines on different cores update two *different* variables that happen to sit in the *same* cache line, the line bounces between the cores' caches and performance collapses. This is **false sharing**.

A high-throughput counter can avoid contention by keeping several counters, one per shard, each padded to its own cache line, and summing them on read:

```go
package main

import (
	"fmt"
	"runtime"
	"sync"
	"sync/atomic"
)

type shard struct {
	n atomic.Int64
	_ [56]byte // pad to 64 bytes so shards never share a cache line
}

type ShardedCounter struct{ shards []shard }

func NewShardedCounter() *ShardedCounter {
	return &ShardedCounter{shards: make([]shard, runtime.GOMAXPROCS(0))}
}

// Add picks a shard from a hint, such as a worker number.
func (c *ShardedCounter) Add(hint int, delta int64) {
	c.shards[hint%len(c.shards)].n.Add(delta)
}

func (c *ShardedCounter) Value() int64 {
	var total int64
	for i := range c.shards {
		total += c.shards[i].n.Load()
	}
	return total
}

func main() {
	c := NewShardedCounter()
	var wg sync.WaitGroup
	for w := 0; w < 8; w++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for i := 0; i < 100000; i++ {
				c.Add(w, 1)
			}
		}()
	}
	wg.Wait()
	fmt.Println(c.Value()) // 800000
}
```

Only use sharding after profiling shows contention on a counter. For almost every program, a plain `atomic.Int64` is plenty.

### When to choose atomics
- A single counter, flag, or pointer: **atomic**.
- A group of fields that must change together: **mutex**.
- A value read very often and replaced rarely: **atomic.Pointer** to an immutable snapshot.
- Waiting for a condition: **channel** or **Cond**, not a spin on an atomic.

### Common mistakes
- Mixing atomic and plain access to the same variable.
- Using atomics to protect two related variables.
- Reading with `Load`, computing, then writing with `Store` (a lost-update bug). Use `Add` or a CAS loop.
- Copying a struct that contains an atomic value (`go vet` warns).
- Hand-writing spin locks and busy-wait loops.

### Best practices
- Prefer typed atomics and put them in structs with clear comments about their meaning.
- Treat published snapshots as immutable.
- Reach for atomics only where profiling or a simple counter shows a clear fit.

### Exercises
1. [easy] Count requests across goroutines with `atomic.Int64`.
2. [easy] Implement a one-way "closed" flag with `atomic.Bool` and use it to stop a worker loop.
3. [medium] Implement `atomic.Int64`-based "high water mark" tracking with a CAS loop.
4. [medium] Add `Peek` to the lock-free stack.
5. [hard] Implement a lock-free queue (the Michael and Scott algorithm) and test it with `-race`.
6. [hard] Benchmark an `atomic.Int64`, a `Mutex`-guarded counter, and the sharded counter with 1, 4, and 16 goroutines (Chapter 35).

### Mini challenge
Build a **hot-reloading config** service: a goroutine watches a file, parses it on change, validates it, and swaps it into an `atomic.Pointer[Config]`. Handlers read the current config on every request.

### Go deeper
Effective Concurrency in Go chapter 9; Learn Concurrent Programming with Go chapter 12.

***

## Chapter 27: Deadlocks and Troubleshooting

[Back to the table of contents](#table-of-contents)

### What you will learn
- What deadlock, livelock, and starvation are
- The four conditions for deadlock and how to break them
- Reading goroutine stack dumps
- Finding leaks and races
- Building programs that survive failure

### Start here: deadlocks, and how to read what Go tells you

#### What is a deadlock?

A **deadlock** is a situation where two or more goroutines each wait for something that only the others can provide, so nobody ever moves. A real-life version: two cars meet on a narrow bridge from opposite sides. Neither can pass until the other backs up, and neither will.

With locks, it looks like this: goroutine A holds lock 1 and wants lock 2, while goroutine B holds lock 2 and wants lock 1. Each waits forever. With channels, the simplest deadlock is sending on a channel that nobody will ever receive from:

```go
package main

import "fmt"

func main() {
	ch := make(chan int) // unbuffered
	ch <- 1              // blocks forever: no other goroutine can receive
	fmt.Println(<-ch)
}
```

Go detects the case where **every** goroutine is stuck and stops with a message:

```
fatal error: all goroutines are asleep - deadlock!

goroutine 1 [chan send]:
main.main()
	main.go:7 +0x36
exit status 2
```

Read it like this: the first line is the diagnosis. The next block lists each goroutine (`goroutine 1`), what state it is in (`[chan send]`: it is blocked sending on a channel), and the exact function and line (`main.go:7`) where it is stuck. That is usually all you need to find the bug.

**Important:** Go only notices when the **entire** program is stuck. In a real server other goroutines are still alive (a web server is always listening), so a deadlock among a few goroutines is **silent**: those requests just hang. You find them with timeouts, monitoring, and by looking at a goroutine dump.

#### The four conditions for a deadlock

All four must hold at once. Break any one and a deadlock is impossible:
1. **Mutual exclusion:** a resource can be used by only one goroutine at a time.
2. **Hold and wait:** a goroutine holds one resource while waiting for another.
3. **No preemption:** you cannot forcibly take a resource from its holder.
4. **Circular wait:** goroutine A waits for B, and B (directly or through others) waits for A.

The most practical cure is to break circular wait with a **lock ordering rule**: every goroutine takes locks in the same order (for example always the lower account number first).

#### Related problems
- **Livelock:** goroutines keep reacting to each other and changing state, but make no progress, like two people in a corridor who both keep stepping aside in the same direction.
- **Starvation:** a goroutine never gets its turn because others keep taking the resource.
- **Goroutine leak:** a goroutine that is blocked forever and never exits, slowly eating memory. A telltale sign is a goroutine count that only grows.

#### Reading a goroutine dump

A **stack trace** is a list of the function calls that led to a point in the program, innermost first. A **goroutine dump** prints one for every goroutine. Each begins with a header such as:

```
goroutine 18 [chan receive, 5 minutes]:
```

The words in brackets are the goroutine's **state**: `running`, `chan receive` or `chan send` (waiting on a channel), `select` (waiting in a select), `sync.Mutex.Lock` (waiting for a lock), `sleep`, `IO wait` (normal for idle network connections). The time ("5 minutes") says how long it has been stuck. **Minutes is suspicious.** Many goroutines stuck on the same line is a classic leak or contention sign.

How to get a dump: press **Ctrl+backslash** in the terminal (sends SIGQUIT), or run tests with `-timeout 30s` so a hung test prints everything when it times out.

#### A debugging routine for beginners
1. Reproduce the hang. 2. Get the goroutine dump. 3. Find who waits for what, and who should have signaled. 4. Fix the cause (a missing receive, a forgotten `close`, an `Unlock` skipped by an early return, two locks in different orders). 5. Add a timeout or context so that a similar bug fails fast instead of hanging.

### Deadlock

A **deadlock** happens when goroutines are waiting for each other and none can ever proceed. In 1971 Coffman and colleagues described four conditions that must **all** hold for a deadlock. Break any one and deadlock becomes impossible.

1. **Mutual exclusion:** a resource can be held by only one goroutine at a time.
2. **Hold and wait:** a goroutine holds one resource while waiting for another.
3. **No preemption:** a held resource cannot be taken away by force.
4. **Circular wait:** there is a cycle of goroutines, each waiting for something the next one holds.

The most practical one to break is circular wait.

### Common deadlock shapes in Go

**1. Lock ordering.** Goroutine A locks `x` then `y`. Goroutine B locks `y` then `x`. Each holds one and waits for the other.

**2. Self-deadlock.** Locking a mutex you already hold (Go mutexes are not reentrant). Typically a method that locks calls another method that also locks.

**3. Unbuffered send with no receiver.**

```go
ch := make(chan int)
ch <- 1 // blocks forever: nobody is receiving
```

**4. A missing `Done` or an extra `Add`.** `wg.Wait()` waits forever.

**5. Waiting on a channel that is never closed.** `for v := range ch` blocks forever when the sender forgot `close(ch)`.

**6. Recursive read lock.** A goroutine holds `RLock`, a writer arrives and waits, then the first goroutine calls `RLock` again. The second `RLock` waits behind the writer, and the writer waits for the first `RLock`.

**7. Holding a lock while blocking on something that needs the same lock**, such as sending on a channel to a goroutine that is trying to take the lock.

### What Go detects and what it does not

When **every** goroutine is blocked, the runtime notices and crashes with:

```
fatal error: all goroutines are asleep - deadlock!
```

This only works when truly nothing can run. In a real server, other goroutines (timers, network pollers, an HTTP listener) are alive, so a partial deadlock goes **undetected**: some goroutines are stuck forever while the program looks healthy. You find these through timeouts, metrics, and goroutine dumps.

### Prevention: fix the lock order

The standard cure is a global lock order. Here, accounts are always locked in ascending ID order, no matter which direction money flows:

```go
package main

import (
	"fmt"
	"math/rand/v2"
	"sync"
)

type Account struct {
	id      int
	mu      sync.Mutex
	balance int
}

func transfer(from, to *Account, amount int) bool {
	if from == to {
		return false // locking the same mutex twice would deadlock
	}
	first, second := from, to
	if second.id < first.id {
		first, second = second, first // always lock the lower id first
	}
	first.mu.Lock()
	defer first.mu.Unlock()
	second.mu.Lock()
	defer second.mu.Unlock()

	if from.balance < amount {
		return false
	}
	from.balance -= amount
	to.balance += amount
	return true
}

func main() {
	accts := []*Account{{id: 1, balance: 1000}, {id: 2, balance: 1000}, {id: 3, balance: 1000}}

	var wg sync.WaitGroup
	for g := 0; g < 8; g++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for i := 0; i < 5000; i++ {
				transfer(accts[rand.IntN(3)], accts[rand.IntN(3)], rand.IntN(50)+1)
			}
		}()
	}
	wg.Wait()

	total := 0
	for _, a := range accts {
		total += a.balance
	}
	fmt.Println("total:", total) // always 3000: money is conserved
}
```

Other prevention techniques:
- **Lock hierarchy:** document a global order for all locks in the program.
- **Do not hold locks across calls into unknown code** (callbacks, interface methods, channel operations).
- **Keep critical sections tiny** and never block inside them.
- **Single owner:** give each piece of state to one goroutine and let others ask it through channels.
- **Timeouts:** use `context` deadlines and `TryLock`-style retries so a stuck wait turns into an error instead of a hang.
- **Break "hold and wait":** acquire everything you need up front, or release what you hold before waiting.

### Livelock and starvation

- **Livelock:** goroutines keep reacting to each other and keep changing state, but make no progress, like two people in a corridor who each step aside in the same direction forever. A fix is **randomized backoff**: wait a random short time before retrying.
- **Starvation:** a goroutine never gets a turn because others keep winning. Causes include a read-preferring lock with constant readers, an unfair priority scheme, or one greedy goroutine. Go's mutex and `RWMutex` include anti-starvation behavior, but your own designs can still starve work (for example a worker pool where one slow job type fills all workers).

### Reading a stack dump

A dump lists every goroutine with its state and where it is blocked. The state in brackets, plus how long it has been there, is the best clue.

```
goroutine 18 [chan receive, 5 minutes]:
main.worker(...)
	/app/worker.go:42 +0x...
goroutine 21 [sync.Mutex.Lock, 3 minutes]:
main.(*Cache).Get(...)
	/app/cache.go:17 +0x...
```

Common states:
- `running`, `runnable`: executing or ready to run.
- `chan receive`, `chan send`: blocked on a channel. `(nil chan)` after it means the channel is nil, so it will **never** wake up.
- `select`, or `select (no cases)`: blocked in a `select`.
- `sync.Mutex.Lock`, `sync.RWMutex.RLock` (older runtimes show `semacquire`): waiting for a lock.
- `sync.Cond.Wait`: waiting on a condition variable.
- `sync.WaitGroup.Wait`: waiting for others to finish.
- `IO wait`: waiting on the network poller (normal for idle connections).
- `sleep`, `syscall`: sleeping or in a system call.

A goroutine that has been in the same blocked state for **minutes** is suspicious. Many goroutines stuck at the **same line** are a classic leak or lock-contention signal. Trace the cycle: who is waiting for what, and who holds it?

### How to get a dump

- Send `SIGQUIT` to the process (press Ctrl+\ in a terminal). Go prints all goroutine stacks and exits. Set `GOTRACEBACK=all` (or `system`) for more detail.
- Call `runtime/pprof`: `pprof.Lookup("goroutine").WriteTo(os.Stderr, 2)`.
- In a running service, expose the pprof endpoints on an **internal-only** port: `import _ "net/http/pprof"`, then fetch `/debug/pprof/goroutine?debug=2`. **Never expose pprof to the public internet.** It leaks internals and can be used to degrade your service.
- In tests, `go test -timeout 30s` makes a hung test print all goroutines when the timeout fires.

### Finding goroutine leaks

A **leak** is a goroutine that will never exit. Symptoms: memory and goroutine count that only grow. The count is available from `runtime.NumGoroutine()` and from the metrics you export.

```go
package main

import (
	"fmt"
	"runtime"
	"time"
)

func leaky() {
	ch := make(chan int) // unbuffered
	go func() {
		ch <- 1 // no one ever receives: this goroutine is stuck forever
	}()
}

func fixed() {
	ch := make(chan int, 1) // buffered: the send completes and the goroutine exits
	go func() {
		ch <- 1
	}()
}

func main() {
	before := runtime.NumGoroutine()
	for i := 0; i < 100; i++ {
		leaky()
	}
	time.Sleep(50 * time.Millisecond)
	fmt.Println("leaked:", runtime.NumGoroutine()-before) // 100

	before = runtime.NumGoroutine()
	for i := 0; i < 100; i++ {
		fixed()
	}
	time.Sleep(50 * time.Millisecond)
	fmt.Println("leaked:", runtime.NumGoroutine()-before) // 0
}
```

Tools for catching leaks:
- The `go.uber.org/goleak` package: add `goleak.VerifyTestMain(m)` to `TestMain`, and tests fail if goroutines are left behind.
- Newer Go releases include a **goroutine leak profile** in `runtime/pprof`, experimental in Go 1.26 and generally available in Go 1.27, which reports goroutines blocked on primitives that no live goroutine can reach.
- Heap and goroutine profiles over time: if the counts grow with traffic, find the common stack.

### Hunting data races

1. Run all tests with `-race`, repeatedly (`-count=100`) and with `-cpu=1,2,4,8`.
2. Add a test that hammers the suspicious code with many goroutines.
3. Read the report: it shows the two conflicting accesses and where each goroutine was created.
4. Fix by adding synchronization, by confining data to one goroutine, or by passing copies.
5. Remember the detector is **dynamic**: it finds only races that execute. Good coverage of concurrent paths matters.

### Other debugging tools
- **`go tool pprof`**: CPU, heap, goroutine, mutex, and block profiles. The mutex and block profiles (enabled with `runtime.SetMutexProfileFraction` and `runtime.SetBlockProfileRate`) show contention directly.
- **`go tool trace`** with `runtime/trace`: a timeline of goroutine scheduling, GC, and blocking. Excellent for seeing idle cores and goroutines waiting.
- **Delve (`dlv`)**: a debugger that can list goroutines and switch between them.
- **`GODEBUG=schedtrace=1000`** prints scheduler statistics every second. `GODEBUG=gctrace=1` prints garbage collection events.
- **Logs with IDs**: log a request or job ID with every message so one flow can be followed across goroutines.

### A debugging routine

1. **Reproduce:** find the smallest case that fails. Add `-race`.
2. **Observe:** take a goroutine dump while it is stuck.
3. **Build the wait-for graph:** who waits for whom? Look for the cycle or the missing sender.
4. **Hypothesize and fix:** decide which Coffman condition to break, or which channel owner forgot to close.
5. **Add a regression test** with a timeout, so a deadlock fails fast instead of hanging CI.
6. **Add a safety net:** timeouts and cancellation, so an unknown future bug becomes an error, not an outage.

### Designing for failure

Production concurrency bugs will happen. Robust systems expect them.

- **Timeouts everywhere:** every call that waits has a deadline (Chapters 23 and 25).
- **Bulkheads:** separate pools (or semaphores) for different kinds of work, so a slow dependency can exhaust only its own pool.
- **Circuit breakers:** after repeated failures, stop calling a broken dependency for a while and fail fast.
- **Bounded queues:** unbounded queues turn slowdowns into memory exhaustion.
- **Watchdogs and health checks:** detect a stuck component and restart or alert.
- **Supervision:** wrap long-running goroutines so that a panic is logged and the goroutine is restarted with a backoff.
- **Graceful degradation:** return cached or partial data when a dependency is down.
- **Instrument:** export goroutine count, queue depths, in-flight requests, and lock wait times. Trends reveal leaks before outages do.

### Common mistakes
- Fixing a deadlock by adding `time.Sleep` or a bigger buffer.
- Taking locks in different orders in different functions.
- Locking the same mutex twice via a helper method.
- Exposing pprof publicly.
- Relying on the "all goroutines are asleep" message to catch all deadlocks.
- Debugging concurrency by adding prints, which change timing and hide the bug.

### Best practices
- Write down the lock order and the channel ownership rules in comments.
- Put timeouts on tests and on every blocking call.
- Run `-race` in CI always.
- Add goroutine-count and in-flight metrics to every service.

### Exercises
1. [easy] Write a program that deadlocks on an unbuffered channel and read the runtime message.
2. [easy] Fix a `WaitGroup` deadlock caused by calling `Add` after `Wait`.
3. [medium] Write the classic two-lock deadlock, capture it with a goroutine dump, and fix it with lock ordering.
4. [medium] Add `goleak` to a test suite and find a leak in a small pipeline you wrote earlier.
5. [hard] Make the dining philosophers deadlock on purpose (all take the left fork first, with a short sleep), then fix it two ways.
6. [hard] Build a supervisor that restarts a panicking worker with exponential backoff and a maximum retry count.

### Mini challenge
Write a **deadlock detector for tests**: a helper `RunWithTimeout(t, d, f)` that runs `f` in a goroutine and, if it does not finish within `d`, dumps all goroutine stacks to the test log and fails.

### Go deeper
Learn Concurrent Programming with Go chapter 11; Effective Concurrency in Go chapter 10; Go Cookbook chapter 19 (profiling).

***
# Part IV: Networking and the Web

Go was built for networked software. The `net` package gives you sockets with a clean, blocking style, and goroutines make it practical to serve thousands of connections. This part follows the path of the networking book: sockets, data formats, security, and then the web layers built on top.

## Chapter 28: Network Fundamentals and Sockets

[Back to the table of contents](#table-of-contents)

### What you will learn
- IP addresses, ports, DNS, and the `net` package types
- TCP clients and servers, one goroutine per connection
- Why TCP needs message framing, and how to frame
- Deadlines, timeouts, and clean shutdown
- UDP for datagrams

### Start here: how computers talk over a network

#### What is a network?

A **network** is a set of computers connected so that they can send each other data. The biggest one, the **internet**, is a network of networks. Data travels as small chunks called **packets**, each carrying a piece of the message plus the address of where it is going, like a letter broken into many postcards that are re-assembled at the other end.

#### Addresses: IP address, port, and DNS

To deliver a message, you need to know **which computer** and **which program on that computer**.

- An **IP address** identifies a computer on a network, like a street address. **IPv4** addresses are four numbers from 0 to 255 separated by dots: `192.168.1.10`. **IPv6** addresses are longer, written in hexadecimal: `2001:db8::1`. Special ones: `127.0.0.1` (and `::1`) always means "this very computer", also called **localhost**. Addresses starting with `192.168.` or `10.` are **private**, used inside homes and offices.
- A **port** is a number from 0 to 65535 that identifies a program on that computer, like an apartment number in a building. The web uses port 80 (plain HTTP) and 443 (HTTPS), email uses 25, and SSH uses 22. Ports below 1024 normally require administrator rights. Your own programs usually pick a number above 1024, such as 8080.
- An endpoint is written as `address:port`, for example `127.0.0.1:8080`. For IPv6 the address goes in square brackets: `[::1]:8080`.
- **DNS** (Domain Name System) is the internet's phone book: it turns a name like `example.com` into an IP address. When you type a website name, your computer first asks a DNS server for the address.

#### Protocols

A **protocol** is an agreed set of rules for a conversation: who speaks first, how messages look, how to end. Both sides must follow the same protocol to understand each other, like two people agreeing to speak the same language. HTTP is the protocol of the web, SMTP of email, and so on. Your own programs can invent protocols too.

Protocols are stacked in layers. For programming, the two **transport** protocols matter:

- **TCP** is like a **phone call**. First the two sides connect (a **connection**), then they talk, and everything arrives **complete and in order**. If a packet is lost, TCP quietly resends it. Slower to start, but reliable. Used by the web, email, databases, and most programs.
- **UDP** is like sending **postcards**. Each message (called a **datagram**) is sent on its own, with no connection and no promise: it may be lost, duplicated, or arrive out of order. It is fast and simple. Used for DNS lookups, video calls, and games, where speed matters more than perfection.

#### Clients and servers, and sockets

In a conversation, the **server** waits for connections at a known address and port, and the **client** reaches out to it. A **socket** is the programming handle for one end of a connection. You read from it and write to it much like a file (Chapter 13).

A server's life in Go has four steps:
1. **Listen** on a port: `net.Listen("tcp", "127.0.0.1:8080")` tells the operating system "send connections for this port to me".
2. **Accept** a connection: `listener.Accept()` waits until a client connects and returns a `net.Conn`.
3. **Handle** it, usually in its own goroutine (Chapter 18) so that other clients are not kept waiting.
4. **Close** the connection when finished.

A client does a single **Dial**: `net.Dial("tcp", "127.0.0.1:8080")`.

Here is a complete, tiny conversation inside one program. The server turns each line it receives into capital letters and sends it back. The address port `0` means "operating system, please choose any free port".

```go
package main

import (
	"bufio"
	"fmt"
	"net"
	"strings"
)

func main() {
	listener, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		panic(err)
	}
	defer listener.Close()

	go func() { // the server
		conn, err := listener.Accept() // wait for one client
		if err != nil {
			return
		}
		defer conn.Close()
		scanner := bufio.NewScanner(conn)
		for scanner.Scan() { // read one line at a time
			fmt.Fprintf(conn, "%s\n", strings.ToUpper(scanner.Text()))
		}
	}()

	conn, err := net.Dial("tcp", listener.Addr().String()) // the client
	if err != nil {
		panic(err)
	}
	defer conn.Close()

	fmt.Fprintln(conn, "hello network") // send a line
	reply, _ := bufio.NewReader(conn).ReadString('\n')
	fmt.Print("server replied: ", reply) // HELLO NETWORK
}
```

#### A very important fact: TCP is a stream with no message boundaries

TCP delivers a continuous **stream of bytes**. If a client sends "hello" and then "world" in two separate writes, the server may receive "helloworld" in one read, or "hel" and "loworld" in two. TCP does not remember where one message ended. So your protocol must mark the boundaries itself, using either a **delimiter** (for example each message ends with a newline, as above) or a **length prefix** (each message begins with a number saying how many bytes follow). The chapter shows both.

#### Byte order (endianness)

Numbers bigger than one byte must be written byte by byte, and there are two orders. The number 258 needs two bytes: 1 and 2 (because 258 = 1 times 256 plus 2). **Big endian** writes the big end first: `[1 2]`. **Little endian** writes the little end first: `[2 1]`. Network protocols conventionally use **big endian**, so it is also called "network byte order". Mixing the two up gives wrong numbers. Go's `encoding/binary` package handles it:

```go
be := make([]byte, 2)
le := make([]byte, 2)
binary.BigEndian.PutUint16(be, 258)
binary.LittleEndian.PutUint16(le, 258)
fmt.Println(be, le) // [1 2] [2 1]
```

#### Why we always add timeouts

If a client connects and then goes silent, a server waiting for its data waits forever, and each such client holds a goroutine and a connection. Setting a **deadline** on a connection (`conn.SetReadDeadline(...)`) makes a stalled read fail after a limit. Always set deadlines on connections that come from outside.

### Layers and addresses

Networks are layered. For programming you mostly care about four layers:

1. **Link:** Ethernet and Wi-Fi move frames between neighbors.
2. **Internet (IP):** addresses (IPv4 like `192.168.1.10`, IPv6 like `::1`) and routing across networks.
3. **Transport:** **TCP** (reliable, ordered byte stream, connection-based) or **UDP** (unreliable, unordered datagrams, no connection). A **port** (0 to 65535) picks the program on a host.
4. **Application:** HTTP, DNS, SMTP, SSH, and your own protocols.

An endpoint is an IP address plus a port, written `host:port`. IPv6 hosts are written in brackets: `[::1]:8080`.

The `net` package has types and helpers for all of this:

```go
package main

import (
	"fmt"
	"net"
)

func main() {
	ip := net.ParseIP("192.168.1.10")
	fmt.Println(ip, ip.To4() != nil, ip.IsPrivate(), ip.IsLoopback())

	_, network, err := net.ParseCIDR("10.0.0.0/24")
	if err != nil {
		panic(err)
	}
	fmt.Println(network, network.Contains(net.ParseIP("10.0.0.77")), network.Contains(net.ParseIP("10.0.1.1")))
	ones, bits := network.Mask.Size()
	fmt.Println(ones, bits)

	host, port, _ := net.SplitHostPort("example.com:443")
	fmt.Println(host, port, net.JoinHostPort("::1", "8080"))
}
```

Output:

```
192.168.1.10 true true false
10.0.0.0/24 true false
24 32
example.com 443 [::1]:8080
```

Always use `net.SplitHostPort` and `net.JoinHostPort` instead of string splitting, so IPv6 works.

**DNS** turns names into addresses. `net.LookupHost("example.com")`, `net.LookupAddr`, `net.LookupMX`, `net.LookupTXT`, and others do it with the system resolver. For control (a timeout, a custom server), use a `net.Resolver` with `LookupHost(ctx, name)`.

### A TCP server

The server pattern is always the same:

1. `net.Listen("tcp", addr)` returns a listener.
2. In a loop, `listener.Accept()` returns a `net.Conn` for each new client.
3. Handle each connection in its own goroutine.
4. Close connections when done.

Port `0` asks the operating system to pick a free port, which is perfect for tests: read the chosen address from `ln.Addr()`.

This program runs a server and three clients in one process, so you can run it as is:

```go
package main

import (
	"bufio"
	"errors"
	"fmt"
	"net"
	"sort"
	"strings"
	"sync"
	"time"
)

func serve(ln net.Listener, wg *sync.WaitGroup) {
	for {
		conn, err := ln.Accept()
		if err != nil {
			if errors.Is(err, net.ErrClosed) {
				return // listener closed: normal shutdown
			}
			fmt.Println("accept:", err)
			return
		}
		wg.Add(1)
		go func() {
			defer wg.Done()
			handle(conn)
		}()
	}
}

func handle(conn net.Conn) {
	defer conn.Close()
	sc := bufio.NewScanner(conn)
	for {
		conn.SetReadDeadline(time.Now().Add(5 * time.Second)) // idle timeout
		if !sc.Scan() {
			return // client closed, timeout, or error
		}
		conn.SetWriteDeadline(time.Now().Add(2 * time.Second))
		fmt.Fprintf(conn, "echo: %s\n", strings.ToUpper(sc.Text()))
	}
}

func client(addr, name string) (string, error) {
	conn, err := net.DialTimeout("tcp", addr, 2*time.Second)
	if err != nil {
		return "", err
	}
	defer conn.Close()
	fmt.Fprintf(conn, "hello from %s\n", name)
	reply, err := bufio.NewReader(conn).ReadString('\n')
	return strings.TrimSpace(reply), err
}

func main() {
	ln, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		panic(err)
	}
	var wg sync.WaitGroup
	go serve(ln, &wg)

	var mu sync.Mutex
	var replies []string
	var cwg sync.WaitGroup
	for _, name := range []string{"a", "b", "c"} {
		cwg.Add(1)
		go func() {
			defer cwg.Done()
			r, err := client(ln.Addr().String(), name)
			if err != nil {
				r = "error: " + err.Error()
			}
			mu.Lock()
			replies = append(replies, r)
			mu.Unlock()
		}()
	}
	cwg.Wait()

	ln.Close() // stop accepting
	wg.Wait()  // wait for handlers to finish

	sort.Strings(replies)
	for _, r := range replies {
		fmt.Println(r)
	}
}
```

Output:

```
echo: HELLO FROM A
echo: HELLO FROM B
echo: HELLO FROM C
```

Study the shape of `handle`. It sets a **deadline** before each read. Without deadlines, a client that connects and then goes silent holds a goroutine and a file descriptor forever. With thousands of such clients the server runs out of resources. That is a **slow client** or **slowloris** style attack, and it is one of the most common weaknesses in hand-written servers.

### Streams have no message boundaries

TCP delivers a **stream of bytes**. If a client calls `Write` three times, the server might receive the bytes in one `Read`, or in ten. A single `Read` returns "whatever has arrived", up to your buffer size. This surprises everyone once.

So your protocol must say where each message ends. The three standard ways:

1. **Delimiter:** messages end with a special byte, usually `\n`. Simple and human-readable. Use `bufio.Scanner` or `bufio.Reader.ReadString`. The text cannot contain the delimiter without escaping.
2. **Length prefix:** each message starts with its length (a fixed-size integer), then the payload. Works for binary data of any content.
3. **Fixed size:** every message has the same length. Rare.

Length-prefixed framing, with a **maximum size check** (otherwise a malicious peer can claim a 4 GB frame and exhaust your memory):

```go
package main

import (
	"bytes"
	"encoding/binary"
	"errors"
	"fmt"
	"io"
)

const maxFrame = 1 << 20 // 1 MiB

func writeFrame(w io.Writer, payload []byte) error {
	if len(payload) > maxFrame {
		return errors.New("frame too large")
	}
	var hdr [4]byte
	binary.BigEndian.PutUint32(hdr[:], uint32(len(payload)))
	if _, err := w.Write(hdr[:]); err != nil {
		return err
	}
	_, err := w.Write(payload)
	return err
}

func readFrame(r io.Reader) ([]byte, error) {
	var hdr [4]byte
	if _, err := io.ReadFull(r, hdr[:]); err != nil {
		return nil, err
	}
	n := binary.BigEndian.Uint32(hdr[:])
	if n > maxFrame {
		return nil, fmt.Errorf("frame of %d bytes exceeds the limit", n)
	}
	buf := make([]byte, n)
	if _, err := io.ReadFull(r, buf); err != nil {
		return nil, err
	}
	return buf, nil
}

func main() {
	var wire bytes.Buffer // stands in for a network connection
	writeFrame(&wire, []byte("first"))
	writeFrame(&wire, []byte("second"))

	for {
		msg, err := readFrame(&wire)
		if err == io.EOF {
			fmt.Println("end of stream")
			return
		}
		if err != nil {
			fmt.Println("error:", err)
			return
		}
		fmt.Println(string(msg))
	}
}
```

Details worth noticing:
- `io.ReadFull` keeps reading until the buffer is full, solving the "partial read" problem.
- Network byte order is **big endian** by convention.
- `io.EOF` at a frame boundary is a clean end of stream. `io.ErrUnexpectedEOF` in the middle of a frame means the peer dropped.

### Deadlines, dialing, and keep-alive

- `conn.SetDeadline(t)`, `SetReadDeadline(t)`, `SetWriteDeadline(t)` take an absolute time. After the deadline passes, operations fail with a timeout error. Check with `var ne net.Error; errors.As(err, &ne) && ne.Timeout()`.
- A deadline stays set until you change it, so a per-message timeout needs resetting before each read.
- `net.Dialer` gives you control: `Timeout`, `KeepAlive`, and `DialContext(ctx, "tcp", addr)` so a cancellation can abort a connect in progress.
- TCP keep-alive probes detect dead peers. Go enables it by default for dialed and accepted TCP connections, configurable through the `net.Dialer` and `net.ListenConfig`.
- `net.TCPConn.CloseWrite()` does a **half close**: "I am done sending, but I can still read". Useful for request and response protocols.

### Handling many connections

One goroutine per connection is fine to tens or hundreds of thousands of clients, because goroutines are cheap and the runtime uses efficient OS facilities (epoll, kqueue, IOCP) underneath. Still protect yourself:
- Limit the total number of connections (a semaphore, or `netutil.LimitListener` from `golang.org/x/net/netutil`).
- Limit message sizes and rates per connection.
- Use idle and total deadlines.
- Shut down in order: close the listener, signal handlers via context, wait for them with a timeout.

### UDP

UDP sends independent datagrams: no connection, no delivery guarantee, no ordering. It suits DNS lookups, metrics, discovery, games, and streaming where late data is useless. You must handle loss and duplication yourself.

```go
package main

import (
	"fmt"
	"net"
	"time"
)

func main() {
	pc, err := net.ListenPacket("udp", "127.0.0.1:0")
	if err != nil {
		panic(err)
	}
	defer pc.Close()

	go func() { // a one-shot UDP server
		buf := make([]byte, 1500)
		n, addr, err := pc.ReadFrom(buf)
		if err != nil {
			return
		}
		pc.WriteTo([]byte("pong: "+string(buf[:n])), addr)
	}()

	conn, err := net.Dial("udp", pc.LocalAddr().String())
	if err != nil {
		panic(err)
	}
	defer conn.Close()

	conn.Write([]byte("ping"))
	conn.SetReadDeadline(time.Now().Add(time.Second))
	buf := make([]byte, 1500)
	n, err := conn.Read(buf)
	fmt.Println(string(buf[:n]), err) // pong: ping <nil>
}
```

Keep datagrams under about 1,400 bytes to avoid IP fragmentation. A UDP server uses one socket for all clients and learns each client's address from `ReadFrom`.

### Other socket kinds
- **Unix domain sockets** (`net.Listen("unix", "/tmp/app.sock")`): fast local communication with filesystem permissions as access control.
- **Raw sockets and ICMP** (`net.ListenPacket("ip4:icmp", ...)`): ping-style tools. They usually require elevated privileges.
- **Packet capture** needs third-party libraries (gopacket) and libpcap.

### Common mistakes
- Assuming one `Write` equals one `Read`.
- No deadlines on connections.
- No upper bound on message or buffer sizes.
- Forgetting to close connections, leaking file descriptors.
- Closing a connection from two places without thinking about who owns it.
- Parsing `host:port` by hand and breaking IPv6.

### Best practices
- Define the wire protocol on paper first: framing, versioning, error replies, limits.
- Use `net.Pipe()` or loopback listeners with port 0 for fast, deterministic tests.
- Always set read and write deadlines on connections from the outside world.
- Log the remote address with every connection event.

### Exercises
1. [easy] Write a TCP server that replies to each line with its length, and test it with `nc` (netcat).
2. [easy] Use `net.LookupHost` to print the addresses of three domain names.
3. [medium] Add a `quit` command to the echo server that closes the connection politely.
4. [medium] Build a length-prefixed client and server and send a 100 KB message in one frame.
5. [hard] Build a TCP chat server: clients connect, choose a nickname, and every line is broadcast to all others. Remove clients cleanly on disconnect.
6. [hard] Build a UDP service discovery tool: a client broadcasts a request, servers answer with their name and port.

### Mini challenge
Write a concurrent **TCP port checker** that takes a host and a port range, uses a worker pool and `net.DialTimeout`, and prints the open ports in order. Run it only against machines you own or are authorized to test.

### Go deeper
Network Programming with Go chapters 2, 3, 4 (architecture, socket-level programming); Go Standard Library Cookbook chapter 7 (networking); Go Cookbook chapter 16.

***

## Chapter 29: Data Serialization and Text Encodings

[Back to the table of contents](#table-of-contents)

### What you will learn
- Choosing a serialization format
- Streaming JSON between peers
- `gob`, `encoding/binary`, XML, Protocol Buffers, and ASN.1
- Base64, hex, and compression
- Character sets and Unicode

### Start here: turning data into bytes, and text into numbers

#### The problem: memory is not portable

Inside your program, a struct or a map is a tangle of values and pointers in memory (Chapter 6). That arrangement means nothing to another program, another computer, or tomorrow's run of the same program. To **save** data to a file or **send** it over a network, you must convert it into a flat sequence of bytes that follows an agreed format. That conversion is **serialization** (also called **encoding** or **marshaling**). The reverse, rebuilding the data from bytes, is **deserialization** (**decoding**, **unmarshaling**).

Think of flat-pack furniture: the assembled wardrobe cannot be mailed, so it is taken apart into a box with instructions, and the receiver assembles it again. The instructions are the **format**.

#### Choosing a format

| Format | Human readable? | Strengths | Typical use |
|:-|:-|:-|:-|
| **JSON** | yes | simple, supported everywhere | web APIs, config files |
| **XML** | yes | strict structure, older standards | documents, legacy systems |
| **CSV** | yes | spreadsheets understand it | tables |
| **gob** | no | Go-specific, easy between Go programs | Go to Go communication |
| **Protocol Buffers** | no | compact, fast, has a schema, evolves safely | service-to-service calls |
| **Raw binary** | no | smallest, you control every byte | file formats, network protocols |

A **schema** is a written description of the data's shape ("a message has an id that is a number and a name that is text"). Formats with a schema can be checked automatically.

The same value in two formats:

```go
package main

import (
	"encoding/json"
	"encoding/xml"
	"fmt"
)

type Book struct {
	Title string `json:"title" xml:"title"`
	Year  int    `json:"year" xml:"year"`
}

func main() {
	b := Book{Title: "Go", Year: 2024}

	j, _ := json.Marshal(b)
	fmt.Println(string(j)) // {"title":"Go","year":2024}

	x, _ := xml.Marshal(b)
	fmt.Println(string(x)) // <Book><title>Go</title><year>2024</year></Book>
}
```

#### Text encodings: how characters become bytes

From Chapter 0: each character has a number (its **code point** in **Unicode**). An **encoding** decides how that number is written as bytes.

- **ASCII** is the oldest: 128 characters (English letters, digits, punctuation), one byte each.
- **UTF-8** is the modern standard. It writes ASCII characters as one byte (so ASCII text is valid UTF-8) and other characters as 2, 3, or 4 bytes. Almost the whole web uses it. Go strings are UTF-8 by convention.
- **UTF-16** uses 2 or 4 bytes per character. Used inside Windows, Java, and JavaScript.
- **Latin-1 (ISO-8859-1)** and **Windows-1252** are older one-byte encodings for Western European languages. Files in these encodings look garbled if you wrongly read them as UTF-8 (you see strange symbols where accents should be). The solution is to **know the encoding** (it should be stated in the protocol or file) and convert.

#### Making bytes safe to put in text

Some channels (JSON, email, web addresses) can carry only plain text, not arbitrary bytes. Two encodings turn any bytes into safe text:

- **Hexadecimal:** two hex characters per byte. Simple, doubles the size.
- **Base64:** uses 64 safe characters, grows the data by about a third. Common for images inside JSON, tokens, and email attachments.

```go
data := []byte("Hi!")
fmt.Println(hex.EncodeToString(data))                // 486921
fmt.Println(base64.StdEncoding.EncodeToString(data)) // SGkh
```

**Base64 and hex are NOT encryption.** Anyone can decode them instantly. They only change the alphabet.

#### Compression

**Compression** shrinks data by removing repetition (the text "go go go go" can be stored as "go, four times"). **gzip** is the common format. Only compress data that has repetition: already compressed files (photos, videos) do not shrink. Be careful decompressing data from strangers, because a tiny file can expand to gigabytes (a "zip bomb"), so limit how much you read.

#### Rules of thumb
- Never trust the length or size claimed by incoming data. Put a limit on everything.
- Include a **version** in formats that will live long, so old and new programs can still talk.
- After decoding, **validate**: a successful parse does not mean the values make sense.

### Why serialization

Programs speak in structs, maps, and slices. Wires and files carry bytes. **Serialization** (also called marshaling or encoding) converts values to bytes, and **deserialization** converts back. Choosing a format is a design decision with long consequences.

Compare along these axes:
- **Human readable?** JSON, XML, and text formats are. Binary formats are not.
- **Schema?** Protocol Buffers and ASN.1 have a formal schema. JSON usually has an informal one.
- **Size and speed:** binary formats are smaller and faster.
- **Language support:** JSON and protobuf work everywhere. `gob` is Go-only.
- **Evolution:** can old and new versions of programs still talk to each other?

### JSON between peers

JSON is the default for web APIs. For streams, use `json.Encoder` and `json.Decoder`, which write and read one value at a time.

`net.Pipe()` makes an in-memory connected pair. It is ideal for tests and demos because it needs no ports.

```go
package main

import (
	"encoding/json"
	"fmt"
	"net"
)

type Request struct {
	Op string `json:"op"`
	A  int    `json:"a"`
	B  int    `json:"b"`
}

type Response struct {
	Result int    `json:"result"`
	Error  string `json:"error,omitempty"`
}

func main() {
	client, server := net.Pipe()

	go func() {
		defer server.Close()
		dec := json.NewDecoder(server)
		enc := json.NewEncoder(server)
		for {
			var req Request
			if err := dec.Decode(&req); err != nil {
				return
			}
			var resp Response
			switch req.Op {
			case "add":
				resp.Result = req.A + req.B
			case "mul":
				resp.Result = req.A * req.B
			default:
				resp.Error = "unknown op " + req.Op
			}
			enc.Encode(resp)
		}
	}()

	enc := json.NewEncoder(client)
	dec := json.NewDecoder(client)
	for _, req := range []Request{{"add", 2, 3}, {"mul", 4, 5}, {"pow", 1, 1}} {
		enc.Encode(req)
		var resp Response
		dec.Decode(&resp)
		fmt.Printf("%+v\n", resp)
	}
	client.Close()
}
```

Output:

```
{Result:5 Error:}
{Result:20 Error:}
{Result:0 Error:unknown op pow}
```

When reading JSON from an untrusted peer, wrap the connection with `io.LimitReader` (or `http.MaxBytesReader` for HTTP) and use `DisallowUnknownFields` when you want strict input. A JSON stream like this has an implicit framing: each value ends where the JSON value ends, so no extra delimiter is needed.

### gob

`encoding/gob` is Go's own binary format. It is self-describing, compact, handles most Go types (including maps and slices), and needs no schema. It is great between two Go programs you control. It is a poor choice for public APIs or for data from untrusted sources.

```go
package main

import (
	"bytes"
	"encoding/gob"
	"fmt"
)

type Shape interface{ Area() float64 }

type Rect struct{ W, H float64 }

func (r Rect) Area() float64 { return r.W * r.H }

type Message struct {
	ID    int
	Tags  []string
	Shape Shape // an interface field needs the concrete type registered
}

func main() {
	gob.Register(Rect{})

	var buf bytes.Buffer
	in := Message{ID: 7, Tags: []string{"a", "b"}, Shape: Rect{3, 4}}
	if err := gob.NewEncoder(&buf).Encode(in); err != nil {
		panic(err)
	}

	var out Message
	if err := gob.NewDecoder(&buf).Decode(&out); err != nil {
		panic(err)
	}
	fmt.Println(out.ID, out.Tags, out.Shape.Area()) // 7 [a b] 12
}
```

Notes: only exported fields are sent, zero values are omitted, and the sender and receiver structs only need compatible field names and types, which makes adding fields easy.

### encoding/binary

For protocols with fixed layouts (file headers, network packets), `encoding/binary` reads and writes numbers with a chosen byte order.

```go
package main

import (
	"bytes"
	"encoding/binary"
	"fmt"
)

type Header struct {
	Magic   uint32
	Version uint8
	Flags   uint8
	Length  uint16
}

func main() {
	var buf bytes.Buffer
	h := Header{Magic: 0xCAFEBABE, Version: 1, Flags: 0b101, Length: 512}
	if err := binary.Write(&buf, binary.BigEndian, h); err != nil {
		panic(err)
	}
	fmt.Printf("% x (size %d)\n", buf.Bytes(), binary.Size(h)) // ca fe ba be 01 05 02 00 (size 8)

	var back Header
	if err := binary.Read(&buf, binary.BigEndian, &back); err != nil {
		panic(err)
	}
	fmt.Printf("%+v\n", back)

	// variable-length integers: small numbers take fewer bytes
	b := binary.AppendUvarint(nil, 300)
	v, n := binary.Uvarint(b)
	fmt.Println(b, v, n) // [172 2] 300 2
}
```

`binary.Write` and `Read` work with fixed-size types only (no slices of unknown length, no strings). They use reflection and are fine for headers but slow for hot paths. For speed, use `binary.BigEndian.Uint32(b)` and `PutUint32` directly on byte slices, as in the framing example.

### XML

XML is verbose but still common (SOAP, SVG, Office files, RSS, configuration). `encoding/xml` works like JSON with struct tags:

```go
package main

import (
	"encoding/xml"
	"fmt"
)

type Book struct {
	ID     string   `xml:"id,attr"`
	Title  string   `xml:"title"`
	Author []string `xml:"authors>author"`
	Note   string   `xml:",comment"`
}

func main() {
	data := `<book id="b1"><title>Go</title><authors><author>Ann</author><author>Bo</author></authors></book>`
	var b Book
	if err := xml.Unmarshal([]byte(data), &b); err != nil {
		panic(err)
	}
	fmt.Printf("%+v\n", b)

	out, _ := xml.MarshalIndent(b, "", "  ")
	fmt.Println(string(out))
}
```

Tag syntax: `attr` for attributes, `a>b` for nesting, `chardata` for text content, `comment` for comments, `omitempty`. For huge documents, use `xml.NewDecoder(r)` and `Token()` to stream. Always limit input size.

### Protocol Buffers

Protocol Buffers (protobuf) define messages in `.proto` files, and generators produce code for many languages. They are compact, fast, strongly typed, and designed for evolution: each field has a number, and you may add fields but never reuse or renumber old ones. They are the message format of **gRPC** (Chapter 32).

```proto
syntax = "proto3";
package shop.v1;
option go_package = "example.com/shop/gen/shop/v1;shopv1";

message Order {
  int64 id = 1;
  string customer = 2;
  repeated string items = 3;
}
```

Generate Go code with `protoc` and the `protoc-gen-go` plugin (or the `buf` tool), then use `google.golang.org/protobuf/proto`:

```go
data, err := proto.Marshal(&shopv1.Order{Id: 7, Customer: "ana"})
var o shopv1.Order
err = proto.Unmarshal(data, &o)
```

### ASN.1

ASN.1 is a very old schema language and binary encoding (DER) that underlies X.509 certificates, LDAP, and SNMP. In Go, `encoding/asn1` can marshal and parse it, and `crypto/x509` already uses it for you. You rarely write ASN.1 by hand, but it helps to know the name when you read certificate code (Chapter 30).

### Base64, hex, and compression

Binary data often needs to travel through text channels (JSON, URLs, email).

```go
package main

import (
	"bytes"
	"compress/gzip"
	"encoding/base64"
	"encoding/hex"
	"fmt"
	"io"
)

func main() {
	data := []byte("hello, \x00\xff binary world")

	fmt.Println(hex.EncodeToString(data))
	std := base64.StdEncoding.EncodeToString(data)    // uses + and /, padded with =
	url := base64.RawURLEncoding.EncodeToString(data) // URL and filename safe, no padding
	fmt.Println(std)
	fmt.Println(url)

	back, err := base64.StdEncoding.DecodeString(std)
	fmt.Println(bytes.Equal(back, data), err)

	// compression as a wrapper around any writer
	var buf bytes.Buffer
	zw := gzip.NewWriter(&buf)
	zw.Write(bytes.Repeat([]byte("go "), 1000))
	zw.Close() // flushes the trailer; do not forget it
	fmt.Println("compressed to", buf.Len(), "bytes")

	zr, _ := gzip.NewReader(&buf)
	plain, _ := io.ReadAll(io.LimitReader(zr, 1<<20)) // limit output: beware decompression bombs
	fmt.Println(len(plain))
}
```

**Base64 and hex are encodings, not encryption.** Anyone can reverse them. And when decompressing data from outsiders, limit how much you read, because a tiny file can expand to gigabytes (a "zip bomb").

### Text and character sets

Go source and strings are UTF-8. The concepts to keep clear:
- A **code point** is a number identifying a character (`U+4E16`). In Go it is a `rune`.
- An **encoding** maps code points to bytes. UTF-8 uses 1 to 4 bytes per code point and is ASCII compatible. UTF-16 uses 2 or 4 bytes (surrogate pairs). Legacy encodings like ISO-8859-1 (Latin-1), Windows-1252, Shift JIS, and GBK map bytes to a limited set of characters.
- A **BOM** (byte order mark) may start a UTF-16 or UTF-8 file.
- Different byte sequences can look the same (`é` as one code point or as `e` plus a combining accent). **Normalize** (`golang.org/x/text/unicode/norm`) before comparing user text.

The standard library handles UTF-8 and has `unicode/utf16`. For other character sets, use `golang.org/x/text/encoding`:

```go
package main

import (
	"fmt"
	"unicode/utf8"

	"golang.org/x/text/encoding/charmap"
	"golang.org/x/text/encoding/unicode"
)

func main() {
	// bytes from a Latin-1 file: 0xE9 is "é"
	latin1 := []byte{'c', 'a', 'f', 0xE9}
	fmt.Println(utf8.Valid(latin1)) // false: not valid UTF-8

	utf8Text, err := charmap.ISO8859_1.NewDecoder().String(string(latin1))
	fmt.Println(utf8Text, err) // café <nil>

	// encode to UTF-16 little endian
	enc := unicode.UTF16(unicode.LittleEndian, unicode.IgnoreBOM).NewEncoder()
	out, _ := enc.String("hi")
	fmt.Printf("% x\n", out) // 68 00 69 00
}
```

When a program receives text, decide the encoding explicitly (from a header, a protocol field, or a detected BOM). Treating unknown bytes as UTF-8 silently garbles other encodings. Use `utf8.Valid` and `strings.ToValidUTF8` to defend against broken input.

### Designing for change
- Include a **version** in the header or a field.
- Add new fields; never repurpose old ones.
- Ignore unknown fields where you can (forward compatibility).
- Set **size limits** on every decoder.
- Test decoding with malformed and truncated inputs. A fuzz test (Chapter 34) is perfect for this.

### Common mistakes
- Using `gob` for a public API or for untrusted input.
- Reading without size limits.
- Forgetting to close a gzip writer, producing a truncated archive.
- Treating base64 as protection for secrets.
- Assuming input text is UTF-8.
- Comparing text without normalization.

### Best practices
- Prefer JSON for public, human-facing APIs and protobuf for internal high-volume services.
- Keep wire structs separate from internal domain types, so changes inside do not break the wire format.
- Validate after decoding: a successful parse is not the same as valid data.

### Exercises
1. [easy] Encode a struct to JSON and XML and compare the sizes.
2. [easy] Base64-encode a file and decode it back, checking equality.
3. [medium] Write a binary protocol header and a function that parses it from a `net.Conn` with `io.ReadFull`.
4. [medium] Decode a Windows-1252 file into UTF-8 and write it out.
5. [hard] Write a fuzz test for your frame reader that must never panic or allocate more than the limit.
6. [hard] Define a `.proto` message, generate code, and compare its size to JSON for the same data.

### Mini challenge
Design and implement a tiny **key-value protocol** with length-prefixed binary messages (`GET`, `SET`, `DEL`), a server using the framing from Chapter 28, and a client library. Include a version byte.

### Go deeper
Network Programming with Go chapters 4, 5, 6, and 12 (serialization, application-level protocols, character sets); Go Cookbook chapters 7, 8, 9, and 11 (CSV, JSON, XML); Go Standard Library Cookbook chapters 5 and 6.

***

## Chapter 30: Security and TLS

[Back to the table of contents](#table-of-contents)

### What you will learn
- The security building blocks in the standard library
- Hashing, HMAC, password storage, and constant-time comparison
- Symmetric and public-key cryptography
- Certificates and TLS clients and servers
- Secure coding habits for Go services

### Start here: cryptography and security from scratch

#### What are we protecting?

Security work starts by naming what you want to guarantee. There are three classic goals:

1. **Confidentiality:** only the intended people can read the data. (Nobody else can read your message.)
2. **Integrity:** the data was not changed on the way. (The amount in the payment is still 100.)
3. **Authenticity:** you know who really sent it. (It really came from your bank.)

**Cryptography** is the mathematics of achieving these. The golden rule: **never invent your own cryptography.** Use the well-tested building blocks in the standard library.

#### Hash functions: fingerprints

A **hash function** takes any amount of data and produces a short fixed-size result, called a **hash** or **digest** or **fingerprint**. Three properties make it useful:
- The same input always gives the same hash.
- A tiny change in the input changes the hash **completely**.
- You cannot work backwards from the hash to the input, and you cannot find two inputs with the same hash.

```go
package main

import (
	"crypto/sha256"
	"fmt"
)

func main() {
	fmt.Printf("%x\n", sha256.Sum256([]byte("hello")))
	fmt.Printf("%x\n", sha256.Sum256([]byte("Hello"))) // only the capital H differs
}
```

Output:

```
2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824
185f8db32271fe25f561a6fc938b2e264306ec304eda518007d1764826381969
```

Changing one letter produced an unrecognizable hash. **SHA-256** is a standard modern hash function. (Old ones such as MD5 and SHA-1 are broken: do not use them for security.) Uses: checking that a downloaded file is not corrupted or tampered with, and fingerprinting data.

#### HMAC: a hash that proves who made it

A plain hash can be recomputed by anybody, so it does not prove who produced it. An **HMAC** mixes a **secret key** into the hash. Only someone who knows the key can produce the correct value. Two programs that share a secret can prove to each other that a message is genuine and unchanged:

```go
mac := hmac.New(sha256.New, []byte("secret-key"))
mac.Write([]byte("amount=100"))
tag := mac.Sum(nil) // send the message together with this tag
```

The receiver recomputes the tag and compares it using `hmac.Equal`, which compares in **constant time**. (An ordinary `==` stops at the first difference, and an attacker measuring tiny timing differences could guess the tag one byte at a time.)

#### Keys, encryption, and the two families

**Encryption** scrambles data with a **key** so that only someone with the right key can unscramble it. The original data is the **plaintext**, the scrambled one the **ciphertext**.

- **Symmetric encryption** uses **one shared secret key** for both locking and unlocking, like a house key that you copy for a friend. It is fast. The challenge: how do you safely give the key to your friend? Example: **AES-GCM**.
- **Asymmetric** (public-key) cryptography uses a **pair of keys**: a **public key** you can give to everyone, and a **private key** you keep secret. What one key locks, only the other opens. It solves the key-sharing problem, but is slower. Two uses:
  - **Encryption:** anyone encrypts with your public key, and only your private key decrypts.
  - **Digital signature:** you sign with your private key, and anyone can verify with your public key that you made it and that it was not changed. This is how software updates and websites prove their identity. Example: **Ed25519**.

In practice they are combined: public-key methods agree on a fresh secret, and fast symmetric encryption carries the actual data. That is what TLS does.

#### Randomness for security

Keys, tokens, and password salts must be **unpredictable**. Use `crypto/rand`, never `math/rand` (Chapter 12).

#### Passwords

Never store passwords as they are, and never as a plain hash such as SHA-256, because attackers can try billions of guesses per second against a leaked hash. Use a deliberately **slow** password hashing function with a built-in random **salt** (extra random data that makes every hash unique): **bcrypt** or **argon2id**.

#### Certificates, and why the padlock works

Public keys have a problem: how do you know a public key really belongs to `mybank.com` and not to an impostor? A **certificate** is a document that says "this public key belongs to this website", signed by a **certificate authority (CA)**, an organization that browsers and operating systems already trust. Your computer follows the chain of signatures up to a trusted CA and checks that the website name matches. If any step fails, you get a security warning. Never disable these checks in your programs.

#### TLS: HTTPS in a story

**TLS** (Transport Layer Security) is the protocol that protects most internet traffic. **HTTPS** is HTTP carried inside TLS. When your client connects:
1. The server sends its certificate.
2. The client verifies the certificate chain and the name.
3. They use public-key methods to agree on a fresh shared secret that no eavesdropper can learn.
4. Everything after that is encrypted and integrity-protected with that secret.

You get all of this by using `tls.Dial` or `https://` URLs. The one rule for beginners: do not set `InsecureSkipVerify: true`, which turns off the identity check.

#### Common attacks, in one line each
- **SQL injection:** attacker input becomes part of a database command (Chapter 33). Cure: placeholders.
- **Cross-site scripting (XSS):** attacker input is shown as active code on a web page. Cure: escape output (`html/template`).
- **Command injection:** attacker input becomes part of a shell command (Chapter 14). Cure: pass arguments separately.
- **Path traversal:** input like `../../etc/passwd` escapes the intended folder. Cure: clean and confine paths.
- **Server-side request forgery (SSRF):** your server is tricked into requesting internal addresses. Cure: allow-lists and blocking internal IPs.

The thread that ties them together: **treat every piece of input from outside your program as hostile until you have validated it.**

### Ground rules

1. **Do not invent cryptography.** Use the standard library and well-reviewed packages, with the highest-level API that fits.
2. **Use `crypto/rand`** for anything secret. Never `math/rand`.
3. **Prefer authenticated encryption** (AEAD) over raw ciphers.
4. **Keep keys out of source code.** Load them from the environment or a secret manager.
5. **Update dependencies** and run `govulncheck` (Chapter 11).

The packages: `crypto/sha256`, `crypto/sha512`, `crypto/hmac`, `crypto/aes`, `crypto/cipher`, `crypto/rand`, `crypto/ed25519`, `crypto/ecdsa`, `crypto/rsa`, `crypto/ecdh`, `crypto/x509`, `crypto/tls`, `crypto/subtle`, and the extended `golang.org/x/crypto` (bcrypt, argon2, scrypt, chacha20poly1305, ssh).

### Hashing and HMAC

A **hash function** maps any input to a fixed-size fingerprint. It is one-way and any change to the input changes the output completely. Use SHA-256 or SHA-512 for integrity checks. MD5 and SHA-1 are broken for security purposes.

A hash alone does not prove **who** made a message. An **HMAC** mixes in a secret key, so only someone with the key can produce a valid tag. HMACs authenticate API webhooks, cookies, and tokens.

```go
package main

import (
	"crypto/hmac"
	"crypto/sha256"
	"fmt"
)

func sign(key, msg []byte) []byte {
	m := hmac.New(sha256.New, key)
	m.Write(msg)
	return m.Sum(nil)
}

func verify(key, msg, tag []byte) bool {
	return hmac.Equal(sign(key, msg), tag) // constant-time comparison
}

func main() {
	key := []byte("a-long-random-secret-from-a-vault")
	msg := []byte("amount=100&to=ana")
	tag := sign(key, msg)

	fmt.Printf("%x\n", sha256.Sum256(msg))
	fmt.Println(verify(key, msg, tag))                         // true
	fmt.Println(verify(key, []byte("amount=900&to=ana"), tag)) // false
}
```

**Constant-time comparison** matters. A normal `==` on byte slices returns as soon as it finds a difference, so response times can leak how many leading bytes were right, letting an attacker guess a secret byte by byte. `hmac.Equal` and `subtle.ConstantTimeCompare` do not leak that way.

### Passwords

Never store passwords, and never store plain hashes of them. Use a **slow, salted, adaptive** password hash: **bcrypt**, **scrypt**, or **argon2id**. They are intentionally expensive, so brute-forcing stolen hashes is costly.

```go
package main

import (
	"fmt"

	"golang.org/x/crypto/bcrypt"
)

func main() {
	hash, err := bcrypt.GenerateFromPassword([]byte("correct horse battery staple"), bcrypt.DefaultCost)
	if err != nil {
		panic(err)
	}
	// store string(hash) in the database; the salt and cost are inside it

	fmt.Println(bcrypt.CompareHashAndPassword(hash, []byte("correct horse battery staple")) == nil) // true
	fmt.Println(bcrypt.CompareHashAndPassword(hash, []byte("wrong guess")) == nil)                  // false
}
```

Note that bcrypt only uses the first 72 bytes of the password. Plan the cost so a hash takes a noticeable fraction of a second on your servers, and raise it over time. Return the same error and take similar time whether the user or the password was wrong, so attackers cannot discover which accounts exist.

### Symmetric encryption: AES-GCM

**Symmetric** encryption uses one shared key. **AES-GCM** is an AEAD: it encrypts **and** authenticates, so tampering is detected.

```go
package main

import (
	"crypto/aes"
	"crypto/cipher"
	"crypto/rand"
	"fmt"
	"io"
)

func encrypt(key, plaintext []byte) ([]byte, error) {
	block, err := aes.NewCipher(key) // 32 bytes selects AES-256
	if err != nil {
		return nil, err
	}
	gcm, err := cipher.NewGCM(block)
	if err != nil {
		return nil, err
	}
	nonce := make([]byte, gcm.NonceSize())
	if _, err := io.ReadFull(rand.Reader, nonce); err != nil {
		return nil, err
	}
	// the nonce is not secret: prepend it to the ciphertext
	return gcm.Seal(nonce, nonce, plaintext, nil), nil
}

func decrypt(key, data []byte) ([]byte, error) {
	block, err := aes.NewCipher(key)
	if err != nil {
		return nil, err
	}
	gcm, err := cipher.NewGCM(block)
	if err != nil {
		return nil, err
	}
	if len(data) < gcm.NonceSize() {
		return nil, fmt.Errorf("ciphertext too short")
	}
	nonce, ct := data[:gcm.NonceSize()], data[gcm.NonceSize():]
	return gcm.Open(nil, nonce, ct, nil)
}

func main() {
	key := make([]byte, 32)
	if _, err := rand.Read(key); err != nil {
		panic(err)
	}

	sealed, _ := encrypt(key, []byte("secret message"))
	plain, err := decrypt(key, sealed)
	fmt.Println(string(plain), err)

	sealed[len(sealed)-1] ^= 1 // an attacker flips one bit
	_, err = decrypt(key, sealed)
	fmt.Println("tampered:", err) // cipher: message authentication failed
}
```

**Never reuse a nonce with the same key.** Random 12-byte nonces are fine for a moderate number of messages per key. Avoid ECB mode and unauthenticated modes. For very large message counts, consider `XChaCha20-Poly1305` from `x/crypto`, which has a larger nonce.

### Public-key cryptography

**Asymmetric** systems use a key pair: a private key that you keep, and a public key that you share. Two main uses:
- **Signatures:** sign with the private key, anyone verifies with the public key. This proves origin and integrity.
- **Key exchange and encryption:** agree on a shared secret over an open channel (ECDH), or encrypt to a public key (RSA-OAEP).

Prefer **Ed25519** for signatures and **X25519** (via `crypto/ecdh`) for key exchange. For RSA, use OAEP for encryption and PSS for signatures, with at least 2048-bit keys (3072 is better).

```go
package main

import (
	"crypto/ed25519"
	"crypto/rand"
	"fmt"
)

func main() {
	pub, priv, err := ed25519.GenerateKey(rand.Reader)
	if err != nil {
		panic(err)
	}
	msg := []byte("release v1.2.3")
	sig := ed25519.Sign(priv, msg)

	fmt.Println(ed25519.Verify(pub, msg, sig))                      // true
	fmt.Println(ed25519.Verify(pub, []byte("release v9.9.9"), sig)) // false
}
```

### Certificates and trust

A public key alone does not tell you **whose** key it is. A **certificate** (X.509) binds a public key to an identity (a domain name), signed by a **certificate authority** (CA) that your system trusts. A client checks the signature chain up to a trusted root and checks that the name matches. The format is ASN.1 DER, usually stored as PEM text, which wraps base64 data between a BEGIN CERTIFICATE line and an END CERTIFICATE line.

In production, get certificates from a real CA (for example through ACME and Let's Encrypt; `golang.org/x/crypto/acme/autocert` automates this). For tests, you can generate a self-signed certificate in code.

### TLS

**TLS** (Transport Layer Security) wraps a TCP connection with encryption, server authentication, and integrity. `crypto/tls` mirrors the `net` API: `tls.Listen` and `tls.Dial`.

This program creates a throwaway certificate, runs a TLS server, and connects with a client that **verifies** the certificate against a pool containing only that certificate.

```go
package main

import (
	"bufio"
	"crypto/ecdsa"
	"crypto/elliptic"
	"crypto/rand"
	"crypto/tls"
	"crypto/x509"
	"crypto/x509/pkix"
	"fmt"
	"math/big"
	"net"
	"strings"
	"time"
)

func selfSigned() (tls.Certificate, *x509.CertPool, error) {
	key, err := ecdsa.GenerateKey(elliptic.P256(), rand.Reader)
	if err != nil {
		return tls.Certificate{}, nil, err
	}
	tmpl := &x509.Certificate{
		SerialNumber:          big.NewInt(1),
		Subject:               pkix.Name{CommonName: "localhost"},
		NotBefore:             time.Now().Add(-time.Minute),
		NotAfter:              time.Now().Add(time.Hour),
		KeyUsage:              x509.KeyUsageDigitalSignature,
		ExtKeyUsage:           []x509.ExtKeyUsage{x509.ExtKeyUsageServerAuth},
		DNSNames:              []string{"localhost"},
		IPAddresses:           []net.IP{net.ParseIP("127.0.0.1")},
		BasicConstraintsValid: true,
	}
	der, err := x509.CreateCertificate(rand.Reader, tmpl, tmpl, &key.PublicKey, key)
	if err != nil {
		return tls.Certificate{}, nil, err
	}
	leaf, err := x509.ParseCertificate(der)
	if err != nil {
		return tls.Certificate{}, nil, err
	}
	pool := x509.NewCertPool()
	pool.AddCert(leaf)
	return tls.Certificate{Certificate: [][]byte{der}, PrivateKey: key, Leaf: leaf}, pool, nil
}

func main() {
	cert, pool, err := selfSigned()
	if err != nil {
		panic(err)
	}

	ln, err := tls.Listen("tcp", "127.0.0.1:0", &tls.Config{
		Certificates: []tls.Certificate{cert},
		MinVersion:   tls.VersionTLS12,
	})
	if err != nil {
		panic(err)
	}
	defer ln.Close()

	go func() { // accept in a loop: the TLS handshake only runs when the server reads
		for {
			conn, err := ln.Accept()
			if err != nil {
				return
			}
			go func() {
				defer conn.Close()
				line, _ := bufio.NewReader(conn).ReadString('\n')
				fmt.Fprintf(conn, "%s\n", strings.ToUpper(strings.TrimSpace(line)))
			}()
		}
	}()

	// a client that trusts the certificate
	conn, err := tls.Dial("tcp", ln.Addr().String(), &tls.Config{
		RootCAs:    pool,
		ServerName: "localhost",
		MinVersion: tls.VersionTLS12,
	})
	if err != nil {
		panic(err)
	}
	fmt.Fprintln(conn, "hello tls")
	reply, _ := bufio.NewReader(conn).ReadString('\n')
	fmt.Print("reply: ", reply)
	fmt.Println("tls 1.3:", conn.ConnectionState().Version == tls.VersionTLS13)
	conn.Close()

	// a client that does not trust it must refuse
	_, err = tls.Dial("tcp", ln.Addr().String(), &tls.Config{ServerName: "localhost"})
	fmt.Println("untrusted client rejected:", err != nil)
}
```

Output:

```
reply: HELLO TLS
tls 1.3: true
untrusted client rejected: true
```

TLS configuration advice:
- Set `MinVersion` to at least TLS 1.2. Go's defaults for cipher suites are already sensible. Do not hand-pick suites unless a standard requires it.
- **Never set `InsecureSkipVerify: true` in production.** It turns off certificate verification, so anyone on the network can impersonate the server. It appears in tutorials as a shortcut to "make the error go away", and that is exactly the security hole. If you must talk to a private CA, add that CA to `RootCAs`.
- **Mutual TLS (mTLS):** the server also demands a client certificate: `ClientAuth: tls.RequireAndVerifyClientCert` plus a `ClientCAs` pool. It is a strong way to authenticate services to each other.
- Set `ServerName` so the name check works (it is filled in automatically when you dial by hostname).
- Rotate certificates before they expire, and monitor expiry.

### Secure coding checklist for Go services

- **Validate all input** (length, type, range, format) at the boundary. Prefer allow-lists.
- **SQL:** always use placeholders (`db.Query("... WHERE id = ?", id)`), never string concatenation.
- **HTML output:** use `html/template`, which escapes by context. Do not use `text/template` for HTML.
- **Command execution:** pass arguments separately, never through a shell (Chapter 14).
- **Paths and files:** clean and confine paths. Reject `..` traversal. In recent Go versions, `os.Root` restricts file operations to a directory tree.
- **Outbound requests (SSRF):** when a service fetches URLs given by users, block internal addresses. A dialer `Control` hook sees the **resolved** IP, so it defeats DNS tricks:

```go
package main

import (
	"fmt"
	"net"
	"net/http"
	"syscall"
	"time"
)

func safeDialer() *net.Dialer {
	return &net.Dialer{
		Timeout: 5 * time.Second,
		Control: func(network, address string, _ syscall.RawConn) error {
			host, _, err := net.SplitHostPort(address)
			if err != nil {
				return err
			}
			ip := net.ParseIP(host)
			if ip == nil || ip.IsLoopback() || ip.IsPrivate() || ip.IsLinkLocalUnicast() || ip.IsUnspecified() {
				return fmt.Errorf("blocked address %s", host)
			}
			return nil
		},
	}
}

func main() {
	client := &http.Client{
		Timeout:   10 * time.Second,
		Transport: &http.Transport{DialContext: safeDialer().DialContext},
	}
	_, err := client.Get("http://127.0.0.1:8080/admin")
	fmt.Println(err != nil) // true: the loopback address is blocked
}
```

- **Limits:** cap request body size, header size, upload size, JSON depth, decompressed size, and concurrency.
- **Secrets:** never log them, never put them in URLs, and keep them out of error messages.
- **Cookies and sessions:** set `HttpOnly`, `Secure`, and `SameSite`. Use random session IDs from `crypto/rand`.
- **Cross-site request forgery and CORS:** protect state-changing endpoints and configure CORS narrowly.
- **Timing:** compare secrets in constant time.
- **Race conditions are security bugs** too: time-of-check to time-of-use gaps in permission checks, double-spend on balances.
- **Dependencies:** pin, review, scan with `govulncheck`, and keep the toolchain updated.

### Go for security tooling

Go is popular for security tools (scanners, proxies, recon frameworks) because of cheap concurrency, strong networking libraries, static single-file binaries, and easy cross-compilation. Everything in this book applies: worker pools for scanning (Chapter 22), deadlines on every connection (Chapter 28), careful output handling, and rate limits. Use such tools **only on systems you own or have written permission to test**, within the agreed scope. Unauthorized scanning or access is illegal in most places, and good practitioners keep notes, scope documents, and logs to prove they stayed in bounds.

### Common mistakes
- Using `math/rand` for tokens, or `==` to compare secrets.
- Storing passwords with a fast hash like SHA-256.
- Reusing an AES-GCM nonce.
- `InsecureSkipVerify: true` left on after debugging.
- Building SQL or shell commands from user input.
- Logging tokens and passwords.
- Rolling your own crypto protocol.

### Best practices
- Treat every input from outside your process as hostile until validated.
- Use high-level, misuse-resistant APIs and defaults.
- Write tests for security properties: tampering fails, expired certificates fail, wrong signatures fail.
- Review `go vet` and `govulncheck` output for every release.

### Exercises
1. [easy] Compute the SHA-256 of a file by streaming it with `io.Copy` into the hasher.
2. [easy] Generate a 32-byte random key and print it as hex.
3. [medium] Build a webhook verifier that checks an HMAC header against the request body in constant time.
4. [medium] Add a timestamp and a nonce to the HMAC scheme to prevent replay, and test replays are rejected.
5. [hard] Extend the TLS example to mutual TLS: the client presents a certificate and the server prints its name.
6. [hard] Write an HTTP fetcher with the SSRF-safe dialer and tests that confirm it blocks `127.0.0.1`, `10.0.0.5`, and `169.254.169.254`.

### Mini challenge
Build a small **encrypted notes vault**: a CLI (Cobra) that derives a key from a passphrase with argon2id, stores each note encrypted with AES-GCM in a file, and refuses to open a file that was modified.

### Go deeper
Network Programming with Go chapter 7 (security) and the TLS sections of chapter 14; Go Standard Library Cookbook chapters 5 and 9; Learning Go chapter 13 (HTTP clients and servers).

***
## Chapter 31: HTTP Clients and Servers

[Back to the table of contents](#table-of-contents)

### What you will learn
- HTTP in a nutshell
- Writing robust HTTP clients
- Servers with `net/http`, including Go 1.22 routing patterns
- Middleware, templates, forms, uploads, and cookies
- HTTPS, graceful shutdown, and testing with `httptest`

### Start here: how the web works, and what an HTTP server is

#### The web in one picture

When you type `https://example.com/about?lang=en` in a browser:

1. The browser asks DNS for the IP address of `example.com` (Chapter 28).
2. It opens a connection (TCP, then TLS for the padlock) to that address.
3. It sends an **HTTP request** over the connection.
4. The server replies with an **HTTP response** (a web page, a picture, or data).
5. The browser shows it.

**HTTP** (HyperText Transfer Protocol) is a plain-text, request-and-response protocol. The client always speaks first, and the server answers. Each exchange is independent: the server does not automatically remember you between requests (that is why cookies exist, see below).

#### Anatomy of a URL

`https://example.com:443/about?lang=en#top`

- `https` is the **scheme** (the protocol).
- `example.com` is the **host**, and `:443` the **port** (default for https, usually omitted).
- `/about` is the **path**: which resource.
- `lang=en` is the **query string**: extra parameters, in `key=value` pairs joined by `&`.
- `#top` is the **fragment**, used by the browser only and never sent to the server.

#### What a request and a response really look like

Here is a **real** request that Go's HTTP client sent (captured by a program that listened on a socket and printed what arrived):

```
GET /greet?name=Ana HTTP/1.1
Host: localhost:PORT
User-Agent: Go-http-client/1.1
Accept-Encoding: gzip
```

- The first line is the **request line**: the **method** (`GET`: "give me this"), the **path** with its query, and the protocol version.
- The following lines are **headers**: labeled extra information (`Host`, which site; `User-Agent`, which program is asking).
- A blank line ends the headers. A request may then have a **body** (for example the data of a form or JSON).

The server's response:

```
HTTP/1.1 200 OK
Content-Type: text/plain
Content-Length: 5

hello
```

- The **status line** has a **status code** (200) and a reason phrase (OK).
- Headers describe the body (`Content-Type`: what kind of data, `Content-Length`: how many bytes).
- After the blank line comes the **body**: `hello`.

**Methods** say what you want to do: `GET` (read), `POST` (create or submit), `PUT` (replace), `PATCH` (change part), `DELETE` (remove).

**Status codes** are grouped by their first digit: **2xx** success (`200 OK`, `201 Created`), **3xx** redirect, **4xx** the client made a mistake (`400 Bad Request`, `401` not logged in, `403` not allowed, `404 Not Found`), **5xx** the server failed (`500 Internal Server Error`, `503 Service Unavailable`).

**Cookies** are small pieces of data a server asks the browser to store and send back with every request. They are how a site remembers that you are logged in.

#### Your first Go web server

A server needs one thing: a **handler**, a function that receives the request and writes the response. You register handlers for **routes** (path patterns). A handler gets two parameters: `w`, where you write the response, and `r`, which describes the request.

This program starts a server and, to stay self-contained, calls itself with a client. (`httptest.NewServer` starts a real server on a free local port.)

```go
package main

import (
	"fmt"
	"io"
	"net/http"
	"net/http/httptest"
)

func main() {
	mux := http.NewServeMux() // the router: it matches paths to handlers

	mux.HandleFunc("GET /hello", func(w http.ResponseWriter, r *http.Request) {
		name := r.URL.Query().Get("name") // read ?name=...
		if name == "" {
			name = "stranger"
		}
		fmt.Fprintf(w, "Hello, %s!", name) // write the response body
	})

	mux.HandleFunc("GET /missing", func(w http.ResponseWriter, r *http.Request) {
		http.Error(w, "nothing here", http.StatusNotFound) // status 404
	})

	server := httptest.NewServer(mux)
	defer server.Close()

	for _, path := range []string{"/hello?name=Ana", "/hello", "/missing"} {
		resp, err := http.Get(server.URL + path) // the client side
		if err != nil {
			panic(err)
		}
		body, _ := io.ReadAll(resp.Body)
		resp.Body.Close() // always close the body
		fmt.Println(path, "->", resp.StatusCode, string(body))
	}
}
```

Output:

```
/hello?name=Ana -> 200 Hello, Ana!
/hello -> 200 Hello, stranger!
/missing -> 404 nothing here
```

In a real program you would call `http.ListenAndServe(":8080", mux)`, which runs forever, serving each request in its own goroutine (Chapter 25). Visit `http://localhost:8080/hello` in a browser to see it.

#### Web pages and APIs

A server can return two kinds of things:
- **HTML pages** for browsers, often produced from a **template**: HTML with placeholders that Go fills in with data (`html/template`, which also escapes the data to block XSS attacks).
- **Data** for other programs, usually **JSON**. A server that offers data this way is called an **API** (application programming interface), and a program that uses it is its client.

#### Middleware

A **middleware** is a function that wraps a handler to do something before and after it: write a log line, check a login, measure time. Because it wraps the handler like a layer of an onion, you can stack several. The chapter shows how.

#### Good habits to start with
- A client must set a **timeout** and **close** every response body.
- A server must set **timeouts** and shut down **gracefully** (Chapter 14).
- Always check `r.Method` and validate every input.

### HTTP in a nutshell

HTTP is a request and response protocol on top of TCP (and TLS for HTTPS). A request has a **method** (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, ...), a **path**, **headers**, and an optional **body**. A response has a **status code**, headers, and a body.

- Status classes: `1xx` informational, `2xx` success (`200 OK`, `201 Created`, `204 No Content`), `3xx` redirect, `4xx` client error (`400`, `401`, `403`, `404`, `409`, `429`), `5xx` server error (`500`, `502`, `503`, `504`).
- **Safe** methods (`GET`, `HEAD`) do not change state. **Idempotent** methods (`GET`, `PUT`, `DELETE`) can be repeated with the same effect, so clients may retry them. `POST` is neither, so retrying needs an idempotency key.
- Go's `net/http` speaks HTTP/1.1 and, over TLS, HTTP/2 automatically. HTTP/3 is not in the standard library.

### The client

`http.Get(url)` is fine in a script, but it uses a default client with **no timeout**. In real programs, make your own client, once, and reuse it. Its transport keeps a pool of connections.

```go
package main

import (
	"context"
	"fmt"
	"io"
	"net/http"
	"net/http/httptest"
	"sync/atomic"
	"time"
)

func getWithRetry(ctx context.Context, c *http.Client, url string, attempts int) (string, error) {
	var lastErr error
	for i := 0; i < attempts; i++ {
		if i > 0 { // exponential backoff: 20ms, 40ms, 80ms...
			backoff := time.Duration(1<<(i-1)) * 20 * time.Millisecond
			select {
			case <-time.After(backoff):
			case <-ctx.Done():
				return "", ctx.Err()
			}
		}
		req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
		if err != nil {
			return "", err
		}
		resp, err := c.Do(req)
		if err != nil {
			lastErr = err
			continue
		}
		body, readErr := io.ReadAll(io.LimitReader(resp.Body, 1<<20)) // never trust sizes
		resp.Body.Close()                                             // always close
		if readErr != nil {
			lastErr = readErr
			continue
		}
		if resp.StatusCode >= 500 {
			lastErr = fmt.Errorf("server error %d", resp.StatusCode)
			continue
		}
		if resp.StatusCode != http.StatusOK {
			return "", fmt.Errorf("unexpected status %d", resp.StatusCode)
		}
		return string(body), nil
	}
	return "", fmt.Errorf("after %d attempts: %w", attempts, lastErr)
}

func main() {
	var calls atomic.Int32
	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		if calls.Add(1) <= 2 {
			http.Error(w, "try later", http.StatusServiceUnavailable)
			return
		}
		fmt.Fprint(w, "ok")
	}))
	defer srv.Close()

	client := &http.Client{Timeout: 2 * time.Second}
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	body, err := getWithRetry(ctx, client, srv.URL, 5)
	fmt.Println(body, err, "calls:", calls.Load()) // ok <nil> calls: 3
}
```

Client rules:
- **Always set a timeout** (`Client.Timeout`, and/or a request context).
- **Always close the response body**, even if you do not read it. Read it to the end (or discard the rest with `io.Copy(io.Discard, resp.Body)`) so the connection can be reused. Leaking bodies leaks connections.
- **`Do` returns an error only for transport problems.** A `404` or `500` is a normal response with `err == nil`. Check `resp.StatusCode`.
- **Reuse one `http.Client`.** Creating a client per request defeats connection pooling.
- **Limit what you read** with `io.LimitReader`.
- **Retry carefully:** only idempotent requests, with backoff and jitter, and honor `Retry-After`.
- `http.Transport` has knobs for production: `MaxIdleConnsPerHost`, `IdleConnTimeout`, `TLSHandshakeTimeout`, `ResponseHeaderTimeout`, and `DialContext` (to set a dial timeout or apply the SSRF guard from Chapter 30).
- Redirects are followed by default (up to 10). Control with `Client.CheckRedirect`. A cookie jar (`net/http/cookiejar`) stores cookies between requests.
- Send JSON with `http.NewRequestWithContext(ctx, "POST", url, bytes.NewReader(b))` and `req.Header.Set("Content-Type", "application/json")`.

### The server

The core interface is tiny:

```go
type Handler interface {
	ServeHTTP(ResponseWriter, *Request)
}
```

`http.HandlerFunc` turns a plain function into a `Handler` (Chapter 7). A `ServeMux` is a router that picks a handler by pattern.

### Routing with Go 1.22 patterns

Since Go 1.22 the standard `ServeMux` supports methods and path wildcards, which removes the main reason many people used a router package.

- `"GET /items"` matches only GET requests (and HEAD).
- `"GET /items/{id}"` captures a path segment. Read it with `r.PathValue("id")`.
- `"GET /files/{path...}"` captures the remainder of the path.
- `"GET /{$}"` matches only the exact path `/`.
- When two patterns could match, the **more specific** one wins. Conflicting equal patterns panic at start-up.
- A pattern without a method matches all methods. If the path matches but the method does not, the mux returns `405 Method Not Allowed` for you.

### A complete small API

This program builds a JSON API with a store, routes, middleware, and tests it using `httptest`.

```go
package main

import (
	"encoding/json"
	"fmt"
	"io"
	"log/slog"
	"net/http"
	"net/http/httptest"
	"sort"
	"strconv"
	"strings"
	"sync"
	"time"
)

type Item struct {
	ID   int    `json:"id"`
	Name string `json:"name"`
}

type Store struct {
	mu    sync.RWMutex
	next  int
	items map[int]Item
}

func NewStore() *Store { return &Store{next: 1, items: map[int]Item{}} }

func (s *Store) Add(name string) Item {
	s.mu.Lock()
	defer s.mu.Unlock()
	it := Item{ID: s.next, Name: name}
	s.items[it.ID] = it
	s.next++
	return it
}

func (s *Store) Get(id int) (Item, bool) {
	s.mu.RLock()
	defer s.mu.RUnlock()
	it, ok := s.items[id]
	return it, ok
}

func (s *Store) List() []Item {
	s.mu.RLock()
	defer s.mu.RUnlock()
	out := make([]Item, 0, len(s.items))
	for _, it := range s.items {
		out = append(out, it)
	}
	sort.Slice(out, func(i, j int) bool { return out[i].ID < out[j].ID })
	return out
}

func writeJSON(w http.ResponseWriter, status int, v any) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(status)
	json.NewEncoder(w).Encode(v)
}

func newMux(s *Store) *http.ServeMux {
	mux := http.NewServeMux()

	mux.HandleFunc("GET /items", func(w http.ResponseWriter, r *http.Request) {
		writeJSON(w, http.StatusOK, s.List())
	})

	mux.HandleFunc("POST /items", func(w http.ResponseWriter, r *http.Request) {
		r.Body = http.MaxBytesReader(w, r.Body, 1<<20) // cap the body at 1 MiB
		var in struct {
			Name string `json:"name"`
		}
		dec := json.NewDecoder(r.Body)
		dec.DisallowUnknownFields()
		if err := dec.Decode(&in); err != nil || strings.TrimSpace(in.Name) == "" {
			writeJSON(w, http.StatusBadRequest, map[string]string{"error": "invalid body"})
			return
		}
		writeJSON(w, http.StatusCreated, s.Add(in.Name))
	})

	mux.HandleFunc("GET /items/{id}", func(w http.ResponseWriter, r *http.Request) {
		id, err := strconv.Atoi(r.PathValue("id"))
		if err != nil {
			writeJSON(w, http.StatusBadRequest, map[string]string{"error": "id must be a number"})
			return
		}
		it, ok := s.Get(id)
		if !ok {
			writeJSON(w, http.StatusNotFound, map[string]string{"error": "not found"})
			return
		}
		writeJSON(w, http.StatusOK, it)
	})
	return mux
}

// Middleware: a function from Handler to Handler.

type statusWriter struct {
	http.ResponseWriter
	status int
}

func (w *statusWriter) WriteHeader(code int) {
	w.status = code
	w.ResponseWriter.WriteHeader(code)
}

func logging(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		start := time.Now()
		sw := &statusWriter{ResponseWriter: w, status: http.StatusOK}
		next.ServeHTTP(sw, r)
		slog.Info("request", "method", r.Method, "path", r.URL.Path,
			"status", sw.status, "took", time.Since(start).Round(time.Microsecond))
	})
}

func recoverer(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		defer func() {
			if v := recover(); v != nil {
				slog.Error("panic in handler", "value", v)
				http.Error(w, "internal error", http.StatusInternalServerError)
			}
		}()
		next.ServeHTTP(w, r)
	})
}

// chain applies middleware so the first one listed is the outermost.
func chain(h http.Handler, mws ...func(http.Handler) http.Handler) http.Handler {
	for i := len(mws) - 1; i >= 0; i-- {
		h = mws[i](h)
	}
	return h
}

func main() {
	srv := httptest.NewServer(chain(newMux(NewStore()), logging, recoverer))
	defer srv.Close()

	do := func(method, path, body string) {
		req, _ := http.NewRequest(method, srv.URL+path, strings.NewReader(body))
		resp, err := http.DefaultClient.Do(req)
		if err != nil {
			fmt.Println("error:", err)
			return
		}
		defer resp.Body.Close()
		b, _ := io.ReadAll(resp.Body)
		fmt.Printf("%s %s -> %d %s", method, path, resp.StatusCode, b)
	}

	do("POST", "/items", `{"name":"pen"}`)
	do("POST", "/items", `{"name":"book"}`)
	do("POST", "/items", `{"nope":1}`)
	do("GET", "/items", "")
	do("GET", "/items/2", "")
	do("GET", "/items/99", "")
	do("GET", "/items/abc", "")
	do("DELETE", "/items/1", "") // no route for this method: 405
}
```

The program prints each response, for example `GET /items/2 -> 200 {"id":2,"name":"book"}`, and the last call returns `405 Method Not Allowed` automatically. The logging middleware writes one structured line per request to standard error.

### Middleware

Middleware wraps a handler to add behavior before and after it: logging, panic recovery, authentication, request IDs, CORS headers, compression, rate limiting, metrics, timeouts. The signature `func(http.Handler) http.Handler` composes cleanly, as `chain` shows. Order matters: put recovery near the outside (so it catches panics from everything inside), then logging, then authentication.

`http.TimeoutHandler(h, d, msg)` bounds how long a handler may run. `http.StripPrefix` and `http.MaxBytesHandler` are other useful standard wrappers.

### Reading requests

- **Query string:** `r.URL.Query().Get("page")`.
- **Form values:** `r.ParseForm()` then `r.FormValue("name")`.
- **JSON body:** `json.NewDecoder(r.Body)`, with `MaxBytesReader`.
- **Headers:** `r.Header.Get("Authorization")`. Header names are case-insensitive.
- **Remote address:** `r.RemoteAddr`. Behind a proxy it is the proxy's address. Read `X-Forwarded-For` only if you trust the proxy that sets it.
- **File upload:** call `r.ParseMultipartForm(maxMemory)`, then `r.FormFile("file")`. Cap the total size with `MaxBytesReader`, use only `filepath.Base` of the supplied name (or generate your own name), check the content with `http.DetectContentType`, and store uploads outside the directory you serve.

### Writing responses

Order matters: set headers, then call `WriteHeader(status)` (if not `200`), then write the body. After the first `Write`, headers are sent and cannot change. Use `http.Error(w, msg, code)` for plain errors, `http.Redirect` for redirects, `http.ServeFile` and `http.FileServer` for files, and `http.SetCookie` for cookies:

```go
http.SetCookie(w, &http.Cookie{
	Name:     "session",
	Value:    token,
	Path:     "/",
	HttpOnly: true,                 // not readable by JavaScript
	Secure:   true,                 // HTTPS only
	SameSite: http.SameSiteLaxMode, // mitigates cross-site request forgery
	MaxAge:   3600,
})
```

### Templates

`html/template` generates HTML from data and **escapes values according to where they appear** (HTML text, attribute, URL, JavaScript, CSS). That makes cross-site scripting much harder. `text/template` has the same syntax but no escaping, so never use it for HTML.

```go
package main

import (
	"html/template"
	"os"
	"strings"
)

type Item struct {
	Name string
	Qty  int
}

type Page struct {
	Title string
	Query string
	Items []Item
}

var tpl = template.Must(template.New("page").
	Funcs(template.FuncMap{"upper": strings.ToUpper}).
	Parse(`<h1>{{.Title | upper}}</h1>
<ul>
{{range .Items}}  <li>{{.Name}} x{{.Qty}}{{if gt .Qty 5}} (bulk){{end}}</li>
{{else}}  <li>nothing</li>
{{end}}</ul>
<a href="/search?q={{.Query}}">search</a>
`))

func main() {
	err := tpl.Execute(os.Stdout, Page{
		Title: "Fish & <b>Chips</b>",
		Query: "a b&c",
		Items: []Item{{"cod", 2}, {"chips", 9}},
	})
	if err != nil {
		panic(err)
	}
}
```

The title is escaped in the HTML context, and the query is escaped differently in the URL context.

Template tips:
- Actions: `{{.Field}}`, `{{range}}`, `{{if}}`, `{{with}}`, `{{template "name" .}}`, `{{define}}`, `{{block}}`, pipelines with `|`, and comparison functions `eq`, `ne`, `lt`, `gt`.
- Parse templates **once at start-up** (`template.Must(template.ParseFS(embeddedFS, "templates/*.html"))`) and reuse them. Parsing per request is slow.
- Share a base layout with `{{define "base"}}` and `{{block "content" .}}`.
- The types `template.HTML`, `template.JS`, and `template.URL` mark a string as already safe and **disable escaping**. Use them only for content you generated yourself.

### Static files

```go
mux.Handle("GET /static/", http.StripPrefix("/static/", http.FileServer(http.Dir("public"))))
```

Or serve an embedded folder: `http.FileServer(http.FS(embeddedFS))`. `http.Dir` serves whatever is in that directory (including dotfiles), so serve only a dedicated folder.

### A production server

```go
srv := &http.Server{
	Addr:              ":8080",
	Handler:           chain(mux, logging, recoverer),
	ReadHeaderTimeout: 5 * time.Second,
	ReadTimeout:       10 * time.Second,
	WriteTimeout:      15 * time.Second,
	IdleTimeout:       60 * time.Second,
	MaxHeaderBytes:    1 << 20,
}
```

### Graceful shutdown

On a stop signal, stop accepting new connections, let running requests finish within a deadline, and then exit. `srv.Shutdown(ctx)` does exactly that.

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"net"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"
)

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /{$}", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintln(w, "hello")
	})
	srv := &http.Server{Handler: mux, ReadHeaderTimeout: 5 * time.Second}

	ln, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		panic(err)
	}
	fmt.Println("listening on", ln.Addr())

	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()
	time.AfterFunc(300*time.Millisecond, stop) // demo only: simulates Ctrl+C

	serveErr := make(chan error, 1)
	go func() { serveErr <- srv.Serve(ln) }()

	select {
	case err := <-serveErr:
		fmt.Println("server failed:", err)
		return
	case <-ctx.Done():
		fmt.Println("shutting down")
	}

	shutdownCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	if err := srv.Shutdown(shutdownCtx); err != nil {
		fmt.Println("forced shutdown:", err)
	}
	if err := <-serveErr; !errors.Is(err, http.ErrServerClosed) {
		fmt.Println("unexpected:", err)
	}
	fmt.Println("bye")
}
```

`ListenAndServe` and `Serve` always return a non-nil error. After a clean `Shutdown`, that error is `http.ErrServerClosed`, which is the normal case, not a failure.

### HTTPS

`srv.ListenAndServeTLS(certFile, keyFile)` serves HTTPS and enables HTTP/2 automatically. For automatic certificates from Let's Encrypt use `golang.org/x/crypto/acme/autocert`. In many deployments TLS ends at a reverse proxy or load balancer and Go serves plain HTTP on a private network, which is fine as long as that network is trusted.

### Testing handlers

`net/http/httptest` makes tests fast and port-free:

```go
func TestGetItem(t *testing.T) {
	s := NewStore()
	s.Add("pen")
	h := newMux(s)

	req := httptest.NewRequest("GET", "/items/1", nil)
	rec := httptest.NewRecorder()
	h.ServeHTTP(rec, req)

	if rec.Code != http.StatusOK {
		t.Fatalf("status = %d", rec.Code)
	}
	if !strings.Contains(rec.Body.String(), `"pen"`) {
		t.Errorf("body = %s", rec.Body.String())
	}
}
```

Use `httptest.NewServer` when you need a real listener (for clients, redirects, TLS with `NewTLSServer`).

### Common mistakes
- Using `http.Get` or `http.DefaultClient` with no timeout.
- Not closing `resp.Body`.
- Treating a `500` response as a Go `error`.
- Running an `http.Server` without timeouts.
- Writing the body before setting headers.
- Using `text/template` for HTML.
- Trusting `X-Forwarded-For` from anyone.
- Using `http.ListenAndServe` and then calling `log.Fatal` without cleanup.

### Best practices
- Build handlers as methods on a struct that holds dependencies (store, logger), and register routes in one function.
- Return consistent JSON error bodies.
- Make handlers thin: decode, validate, call a service function, encode.
- Cap sizes, set timeouts, and shut down gracefully.

### Exercises
1. [easy] Write a server with `/hello?name=Ana` that greets by name and returns 400 if the name is missing.
2. [easy] Add `PUT` and `DELETE` routes to the items API.
3. [medium] Write a request ID middleware that sets an `X-Request-ID` header and stores the ID in the context for the logger.
4. [medium] Write a client function that uploads a file with `multipart/form-data` and a handler that saves it safely.
5. [hard] Add pagination (`?page=2&size=10`) and sorting to the list route, with tests.
6. [hard] Add token authentication middleware using HMAC-signed tokens (Chapter 30) with expiry.

### Mini challenge
Build a **URL shortener**: `POST /links` stores a URL and returns a short code, `GET /{code}` redirects (302), with an in-memory store guarded by `RWMutex`, input validation (only `http` and `https`), click counting with atomics, a request limit per IP, graceful shutdown, and tests using `httptest`.

### Go deeper
Learning Go chapter 13; Network Programming with Go chapters 8, 9, 10, and 11 (HTTP, templates); Go Cookbook chapter 17 (web); Go Standard Library Cookbook chapter 9 (server side).

***

## Chapter 32: RPC, REST, and WebSockets

[Back to the table of contents](#table-of-contents)

### What you will learn
- Designing REST APIs well
- Go's built-in `net/rpc`, and when to use gRPC instead
- WebSockets for real-time two-way messaging
- Server-Sent Events as a simpler alternative

### Start here: ways for programs to call each other

Programs on different computers need agreed ways to ask each other for things. This chapter covers three: **REST** APIs, **RPC**, and **WebSockets**. Here is the idea behind each, with a picture.

#### REST: a catalog of resources

**REST** is a style for designing web APIs around **resources** (things: users, orders, books), each with its own URL, and using HTTP methods as the verbs. Think of a library with a numbered catalog:

| Request | Meaning |
|:-|:-|
| `GET /books` | list all books |
| `GET /books/7` | show book number 7 |
| `POST /books` | add a new book (the data is in the body) |
| `PUT /books/7` | replace book 7 |
| `DELETE /books/7` | remove book 7 |

Good REST habits: use nouns (not `/getBook`), use plural names, and use proper status codes (`201 Created` after a POST, `404` when missing). The data usually travels as JSON. REST is popular because it is simple, works with any language, and you can try it from a browser or the `curl` command.

#### RPC: calling a function on another computer

**RPC** stands for **remote procedure call**. Instead of thinking in resources, you think in functions: "call `Multiply(6, 7)` on that other computer and give me the result". Your program calls what looks like a normal function, and behind the scenes the arguments are serialized (Chapter 29), sent over the network, executed on the server, and the result comes back.

The trap: a network call is not like a local call. It can be slow, fail, or time out. Always use timeouts and handle errors.

**gRPC** is a modern, popular RPC system. You describe your functions and messages in a `.proto` file, a tool generates Go code, and calls travel efficiently over HTTP/2. It is common between services inside a company. Go's old built-in `net/rpc` package works, and is a good way to learn the idea, but new systems use gRPC or REST.

```go
package main

import (
	"fmt"
	"net"
	"net/rpc"
)

type Args struct{ A, B int }

type Calc struct{}

// An RPC method has a fixed shape: it takes the arguments, fills in a reply, and returns an error.
func (Calc) Multiply(args *Args, reply *int) error {
	*reply = args.A * args.B
	return nil
}

func main() {
	server := rpc.NewServer()
	server.Register(new(Calc))

	clientSide, serverSide := net.Pipe() // an in-memory connection, so no ports are needed
	go server.ServeConn(serverSide)

	client := rpc.NewClient(clientSide)
	defer client.Close()

	var product int
	err := client.Call("Calc.Multiply", &Args{6, 7}, &product)
	fmt.Println(product, err) // 42 <nil>
}
```

#### WebSockets: an open phone line

HTTP works like sending letters: the client asks, the server answers, and the conversation ends. The server cannot send you something unless you ask first. That is awkward for live things like chat, notifications, stock prices, and multiplayer games.

A **WebSocket** starts as an ordinary HTTP request that asks to be "upgraded", and after that the connection stays **open**, and **both sides can send messages whenever they like**, like a phone call instead of letters. The messages are called **frames**.

Two related terms:
- **Polling:** the client keeps asking "anything new?" every few seconds. Simple but wasteful.
- **Server-Sent Events (SSE):** a simpler cousin of WebSockets where only the server pushes updates, over a normal HTTP response that stays open.

A typical chat server: each connected client has a goroutine that reads their messages and sends them to a central "hub" goroutine, which forwards them to everyone else, as described in Chapter 21.

#### Choosing
- Public API for many kinds of clients: **REST with JSON**.
- Fast internal calls between your own services: **gRPC**.
- Live two-way updates in a browser: **WebSockets**.
- One-way live updates: **Server-Sent Events**.

### REST and good API design

**REST** is a style, not a standard: expose **resources** (nouns) at URLs, act on them with HTTP **methods** (verbs), and use status codes and headers the way HTTP intends.

Guidelines that make APIs pleasant:
- **Nouns, plural:** `/orders`, `/orders/17`, `/orders/17/items`. Not `/getOrder`.
- **Methods:** `GET` reads, `POST` creates (returns `201` and a `Location` header), `PUT` replaces, `PATCH` updates part, `DELETE` removes (returns `204`).
- **Status codes that mean something:** `400` malformed, `401` not authenticated, `403` not allowed, `404` missing, `409` conflict, `422` valid syntax but invalid content, `429` too many requests.
- **Consistent errors:** use one shape everywhere, for example the "problem details" format (`type`, `title`, `status`, `detail`).
- **Pagination:** a `limit` with a cursor or `page`, never "return everything".
- **Idempotency:** accept an `Idempotency-Key` header on `POST` operations that must not run twice, such as payments.
- **Versioning:** put a version in the path (`/v1/`) or a header, and avoid breaking changes inside a version.
- **Describe it:** write an OpenAPI document. Tools such as `oapi-codegen` can generate server stubs and clients from it, so the spec stays the source of truth.
- **Security:** authenticate every request, authorize each resource, validate everything, rate-limit, and never trust IDs from the client without checking ownership. Broken object-level authorization (changing `/orders/17` to `/orders/18` and seeing someone else's data) is one of the most common serious API flaws.

### net/rpc: Go's built-in RPC

**RPC** (remote procedure call) makes a call to another process look like a local function call. The `net/rpc` package ships with Go. It uses `gob` encoding by default, works over any `net.Conn`, and requires methods of the form:

```go
func (t *T) Method(args ArgsType, reply *ReplyType) error
```

with exported types. The program below runs a server and client over an in-memory connection:

```go
package main

import (
	"errors"
	"fmt"
	"net"
	"net/rpc"
)

type Args struct{ A, B int }

type Quotient struct{ Quo, Rem int }

type Arith struct{}

func (Arith) Multiply(args *Args, reply *int) error {
	*reply = args.A * args.B
	return nil
}

func (Arith) Divide(args *Args, q *Quotient) error {
	if args.B == 0 {
		return errors.New("divide by zero")
	}
	q.Quo, q.Rem = args.A/args.B, args.A%args.B
	return nil
}

func main() {
	server := rpc.NewServer()
	if err := server.Register(new(Arith)); err != nil {
		panic(err)
	}

	cliConn, srvConn := net.Pipe()
	go server.ServeConn(srvConn)
	client := rpc.NewClient(cliConn)
	defer client.Close()

	var product int
	err := client.Call("Arith.Multiply", &Args{6, 7}, &product)
	fmt.Println(product, err) // 42 <nil>

	var q Quotient
	err = client.Call("Arith.Divide", &Args{17, 5}, &q)
	fmt.Println(q, err) // {3 2} <nil>

	err = client.Call("Arith.Divide", &Args{1, 0}, &q)
	fmt.Println(err) // divide by zero

	// asynchronous call
	call := client.Go("Arith.Multiply", &Args{3, 4}, &product, nil)
	<-call.Done
	fmt.Println(product, call.Error) // 12 <nil>
}
```

Facts to know:
- The `net/rpc` package is **frozen**: it works and is stable, but gets no new features. It only speaks to other Go programs (with `gob`). `net/rpc/jsonrpc` provides a JSON-RPC 1.0 codec for other languages.
- Errors cross the wire as strings.
- There are no deadlines, no streaming, and no authentication built in. For new systems, use gRPC (or a REST API).

### gRPC

**gRPC** is a modern RPC framework: you define services and messages in a `.proto` file (Chapter 29), generate Go code, and get type-safe clients and servers over HTTP/2 with TLS, deadlines, metadata, and streaming.

```proto
syntax = "proto3";
package greeter.v1;
option go_package = "example.com/app/gen/greeter/v1;greeterv1";

service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply);          // unary
  rpc Watch (WatchRequest) returns (stream Event);            // server streaming
  rpc Upload (stream Chunk) returns (UploadResult);           // client streaming
  rpc Chat (stream ChatMsg) returns (stream ChatMsg);         // bidirectional
}

message HelloRequest { string name = 1; }
message HelloReply   { string message = 1; }
```

A server implements the generated interface:

```go
type server struct {
	greeterv1.UnimplementedGreeterServer
}

func (s *server) SayHello(ctx context.Context, req *greeterv1.HelloRequest) (*greeterv1.HelloReply, error) {
	if req.GetName() == "" {
		return nil, status.Error(codes.InvalidArgument, "name is required")
	}
	return &greeterv1.HelloReply{Message: "Hello, " + req.GetName()}, nil
}

func main() {
	lis, _ := net.Listen("tcp", ":50051")
	s := grpc.NewServer()
	greeterv1.RegisterGreeterServer(s, &server{})
	log.Fatal(s.Serve(lis))
}
```

And a client uses a context for its deadline:

```go
conn, err := grpc.NewClient("localhost:50051", grpc.WithTransportCredentials(creds))
defer conn.Close()
c := greeterv1.NewGreeterClient(conn)

ctx, cancel := context.WithTimeout(context.Background(), time.Second)
defer cancel()
reply, err := c.SayHello(ctx, &greeterv1.HelloRequest{Name: "Ana"})
```

Use `credentials` from `google.golang.org/grpc/credentials` for TLS (and `insecure.NewCredentials()` only for local development). Important features: **deadlines** propagate from client to server through the context, **interceptors** are middleware for logging, auth, and metrics, **status codes** (`codes.NotFound`, `codes.DeadlineExceeded`, ...) replace HTTP codes, and **metadata** carries headers. Install the tools with `protoc` and the `protoc-gen-go` and `protoc-gen-go-grpc` plugins, or use `buf`. The **Connect** protocol (`connectrpc.com`) offers gRPC-compatible services that also work with plain HTTP/1.1 and browsers.

REST versus gRPC in one paragraph: REST with JSON is universal and easy to debug with `curl`, so it suits public APIs. gRPC is efficient, strongly typed, and has streaming, so it suits internal service-to-service traffic.

### WebSockets

HTTP is request and response: the client always speaks first. **WebSockets** upgrade an HTTP connection into a long-lived, two-way channel, so the server can push messages at any time. Chat, live dashboards, collaborative editing, and games use them.

The handshake is an HTTP request with `Upgrade: websocket`. After that, both sides send **frames**: text, binary, ping, pong, and close.

The standard library has no WebSocket server. The older `golang.org/x/net/websocket` package is limited. In practice people use `github.com/coder/websocket` (a modern, `context`-aware library) or `github.com/gorilla/websocket`. Here is an echo server and client with `coder/websocket`:

```go
package main

import (
	"context"
	"fmt"
	"net/http"
	"net/http/httptest"
	"strings"
	"time"

	"github.com/coder/websocket"
)

func echo(w http.ResponseWriter, r *http.Request) {
	c, err := websocket.Accept(w, r, nil) // checks the Origin header against the Host by default
	if err != nil {
		return // Accept already wrote an error response
	}
	defer c.CloseNow()
	c.SetReadLimit(64 << 10) // refuse huge messages

	for {
		typ, data, err := c.Read(r.Context())
		if err != nil {
			return // closed or failed
		}
		reply := strings.ToUpper(string(data))
		if err := c.Write(r.Context(), typ, []byte(reply)); err != nil {
			return
		}
	}
}

func main() {
	srv := httptest.NewServer(http.HandlerFunc(echo))
	defer srv.Close()

	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	url := "ws" + strings.TrimPrefix(srv.URL, "http")
	c, _, err := websocket.Dial(ctx, url, nil)
	if err != nil {
		panic(err)
	}
	defer c.CloseNow()

	for _, msg := range []string{"hello", "websocket"} {
		if err := c.Write(ctx, websocket.MessageText, []byte(msg)); err != nil {
			panic(err)
		}
		_, reply, err := c.Read(ctx)
		if err != nil {
			panic(err)
		}
		fmt.Println(string(reply))
	}
	c.Close(websocket.StatusNormalClosure, "done")
}
```

This prints `HELLO` and `WEBSOCKET`.

### Designing a WebSocket service: the hub pattern

A chat room or live feed is the classic use. The robust design (shown conceptually, it is the same as the chat challenge in Chapter 28):

1. A **hub** goroutine owns the set of connected clients. It receives on three channels: `register`, `unregister`, and `broadcast`. Because only the hub touches the set, no lock is needed.
2. Each client has two goroutines: a **read pump** that reads messages and forwards them to the hub, and a **write pump** that takes messages from the client's own buffered `send` channel and writes them to the socket.
3. If a client's `send` buffer is full, the client is too slow. The hub **drops or disconnects** it instead of blocking everyone else.
4. A **ping/pong heartbeat** (Chapter 24) finds dead connections. Without it, half-open connections stay forever.
5. When the read pump ends, it sends `unregister`, and the write pump ends when its channel is closed.

Rules that apply to every WebSocket library: **only one goroutine may write to a connection at a time**, and only one may read. Funnel all writes through the write pump.

WebSocket security:
- **Check the `Origin` header.** Browsers send cookies on WebSocket handshakes, so a malicious web page can connect to your socket as the logged-in user (cross-site WebSocket hijacking). Allow only known origins.
- **Authenticate** during the handshake (a cookie, or a short-lived token), and re-authorize actions per message.
- **Limit** message size, message rate, and connections per user.
- Use `wss://` (TLS) in production.
- Validate every message like any other untrusted input.

### Server-Sent Events

If data flows **one way** (server to browser), **Server-Sent Events** are simpler than WebSockets: a normal HTTP response with `Content-Type: text/event-stream` that stays open. The browser's `EventSource` reconnects automatically. In Go you write lines of the form `data: ...` followed by a blank line, and call `Flush` after each event, checking `r.Context().Done()` to stop when the client leaves (Chapter 25 shows the streaming pattern).

### Common mistakes
- Treating RPC like a local call and forgetting about timeouts and failures.
- Starting a new `net/rpc` project in a world that has moved to gRPC.
- Writing to a WebSocket from several goroutines.
- Not handling slow clients, so one stalled connection backs up the whole broadcast.
- Skipping the Origin check.
- Leaking goroutines when connections drop without a close handshake.

### Best practices
- Put deadlines on every RPC call.
- Define APIs as contracts (OpenAPI or `.proto`) before writing handlers.
- Keep message formats versioned and tolerant of unknown fields.
- Bound everything: message size, queue length, clients per room.

### Exercises
1. [easy] Add a `Subtract` method to the RPC example and call it.
2. [easy] Design the REST routes, status codes, and error bodies for a library system (books, members, loans) on paper.
3. [medium] Write an OpenAPI description for the items API in Chapter 31.
4. [medium] Extend the WebSocket echo server to broadcast messages to all connected clients.
5. [hard] Build the hub pattern with per-client send queues, ping/pong, and clean unregistration, with a test using several clients.
6. [hard] Define a `.proto` service for the items API, generate the code, and implement both unary and server-streaming calls.

### Mini challenge
Build a **live dashboard**: a Go server that samples CPU and memory statistics once per second (use `runtime.ReadMemStats`) and pushes them to browsers over WebSockets or Server-Sent Events, with a minimal HTML page embedded in the binary.

### Go deeper
Network Programming with Go chapters 13, 14, and 15 (RPC, REST, WebSockets); Go Standard Library Cookbook chapter 9; Learning Go chapter 13.

***

## Chapter 33: Databases

[Back to the table of contents](#table-of-contents)

### What you will learn
- The `database/sql` model: drivers, pool, queries
- Safe queries, scanning, NULLs, and transactions
- Context, timeouts, and connection pool tuning
- Patterns for structuring data access
- Migrations and tools beyond the standard library

### Start here: databases and SQL from scratch

#### Why a database?

A program's variables vanish when it ends. Writing data to files works for small things, but real applications need to store a lot of data, search it quickly, let many users change it at the same time without corrupting it, and survive crashes. A **database** is software that does all of that. A **database server** is a program such as PostgreSQL, MySQL, or SQLite (SQLite is a database that lives in a single file, with no separate server).

#### Tables, rows, and columns

Most databases are **relational**: they store data in **tables**, like spreadsheets.

- A **table** holds one kind of thing (for example `books`).
- A **column** is one property, with a name and type (`title` text, `year` number).
- A **row** is one item (one particular book).
- A **primary key** is a column whose value is unique in every row (an `id`), so that every row can be identified.
- A **foreign key** is a column that refers to a row in another table, which is how tables are **related**. A book row stores `author_id`, which says which author row it belongs to. This avoids storing the author's name again and again.

```
authors                      books
+----+---------+            +----+----------------------+-----------+------+
| id | name    |            | id | title                | author_id | year |
+----+---------+            +----+----------------------+-----------+------+
|  1 | Ursula  |  <------   |  1 | A Wizard of Earthsea |     1     | 1968 |
|  2 | Isaac   |  <------   |  2 | Foundation           |     2     | 1951 |
+----+---------+            +----+----------------------+-----------+------+
```

#### SQL: the language of databases

**SQL** (Structured Query Language, often said "sequel") is the language you use to talk to relational databases. You describe **what** you want, not how to get it. The five statements to learn first:

```sql
CREATE TABLE authors (id INTEGER PRIMARY KEY, name TEXT NOT NULL);   -- define a table
INSERT INTO authors (id, name) VALUES (1, 'Ursula');                 -- add a row
SELECT name FROM authors WHERE id = 1;                               -- read rows
UPDATE authors SET name = 'Ursula K.' WHERE id = 1;                  -- change rows
DELETE FROM authors WHERE id = 1;                                    -- remove rows
```

The `WHERE` part filters rows. **Forgetting the WHERE on an UPDATE or DELETE changes every row**, which is a classic costly mistake. A **JOIN** combines related tables: "list each book with its author's name". An **index** is like the index at the back of a book: it makes searching a column fast, at the cost of extra storage and slower writes.

#### Transactions: all or nothing

Moving 50 from account A to account B takes two changes: subtract from A, add to B. If the program crashes after the first, 50 has vanished. A **transaction** groups changes so that **either all of them happen, or none do**. You **begin** the transaction, make the changes, and then **commit** (make permanent) or **roll back** (undo everything). The guarantees are summarized as **ACID**: **A**tomic (all or nothing), **C**onsistent (rules always hold), **I**solated (concurrent transactions do not see each other's half-finished work), **D**urable (once committed, it survives a crash).

#### Using a database from Go

Go's `database/sql` package is a general interface. You import a **driver** for your specific database (with a blank import `_` because you only need its side effect of registering itself). `sql.Open` prepares a **connection pool**, a set of reusable connections, and does not connect yet. The real work uses `Exec` (statements that change data), `Query` (reads many rows), and `QueryRow` (reads one row).

Here is a complete example with SQLite, which needs no server. (You need `go get github.com/mattn/go-sqlite3`, and a C compiler because that driver uses cgo; a pure Go alternative is `modernc.org/sqlite`.)

```go
package main

import (
	"database/sql"
	"fmt"

	_ "github.com/mattn/go-sqlite3" // the driver registers itself under the name "sqlite3"
)

func main() {
	db, err := sql.Open("sqlite3", ":memory:") // a throwaway database held in memory
	if err != nil {
		panic(err)
	}
	defer db.Close()
	db.SetMaxOpenConns(1) // an in-memory SQLite database exists per connection, so use only one

	run := func(query string, args ...any) {
		if _, err := db.Exec(query, args...); err != nil {
			panic(err)
		}
	}

	run(`CREATE TABLE authors (id INTEGER PRIMARY KEY, name TEXT NOT NULL)`)
	run(`CREATE TABLE books (
		id INTEGER PRIMARY KEY,
		title TEXT NOT NULL,
		author_id INTEGER NOT NULL REFERENCES authors(id),
		year INTEGER)`)
	run(`INSERT INTO authors (id, name) VALUES (1, 'Ursula'), (2, 'Isaac')`)
	run(`INSERT INTO books (title, author_id, year) VALUES (?, ?, ?)`, "A Wizard of Earthsea", 1, 1968)
	run(`INSERT INTO books (title, author_id, year) VALUES (?, ?, ?)`, "Foundation", 2, 1951)
	run(`INSERT INTO books (title, author_id, year) VALUES (?, ?, ?)`, "Dune", 2, 1965)

	// a JOIN with a WHERE filter; the ? is a placeholder (see below)
	rows, err := db.Query(`
		SELECT books.title, authors.name
		FROM books JOIN authors ON authors.id = books.author_id
		WHERE books.year < ?
		ORDER BY books.title`, 1966)
	if err != nil {
		panic(err)
	}
	defer rows.Close() // frees the connection
	for rows.Next() {
		var title, author string
		if err := rows.Scan(&title, &author); err != nil { // copy the columns into variables
			panic(err)
		}
		fmt.Println(title, "by", author)
	}

	// a transaction that we cancel
	tx, _ := db.Begin()
	tx.Exec(`DELETE FROM books`)
	tx.Rollback() // undo the delete

	var count int
	db.QueryRow(`SELECT COUNT(*) FROM books`).Scan(&count)
	fmt.Println("books still stored:", count)
}
```

Output:

```
Dune by Isaac
Foundation by Isaac
books still stored: 3
```

#### SQL injection and why placeholders matter

Suppose you build a query by gluing user input into the SQL text:

```go
input := "x' OR '1'='1"
query := "SELECT * FROM users WHERE name = '" + input + "'"
// the database receives: SELECT * FROM users WHERE name = 'x' OR '1'='1'
// that condition is always true, so it returns EVERY user
```

The attacker's text became part of the **command**. This is **SQL injection**, one of the most damaging and common vulnerabilities. The cure is **placeholders** (`?` or `$1`): you send the SQL and the values **separately**, and the database never treats the values as commands: `db.Query("SELECT * FROM users WHERE name = ?", input)`. **Never build SQL with string concatenation or `fmt.Sprintf`.**

#### Other terms to know
- **NULL** means "no value" in a column. Go needs special types (`sql.NullString`) or pointers to represent it.
- A **migration** is a versioned script that changes the database structure; keep them in your project.
- An **ORM** (object-relational mapper) such as GORM turns tables into Go structs and writes SQL for you. Learn SQL first.

### The model

The `database/sql` package is a **generic interface** to SQL databases. You import a **driver** for your database (usually with a blank import, because it registers itself in `init`), then talk to it only through `database/sql`.

- PostgreSQL: `github.com/jackc/pgx/v5` (use its `stdlib` adapter for `database/sql`, or its native API)
- MySQL and MariaDB: `github.com/go-sql-driver/mysql`
- SQLite: `modernc.org/sqlite` (pure Go, no cgo) or `github.com/mattn/go-sqlite3` (cgo)
- SQL Server, Oracle, and others have drivers too.

`sql.Open` does **not** connect. It prepares a `*sql.DB`, which is a **connection pool** that is safe for concurrent use. Create one for the whole program and share it. Call `db.PingContext(ctx)` to check connectivity.

The following program shows the core operations. It compiles and is checked with `go vet`. To run it, add a driver import such as `_ "modernc.org/sqlite"` and use that driver's name in `sql.Open`.

```go
package main

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
	"time"
	// add a driver to run this, for example:
	// _ "modernc.org/sqlite"
)

type User struct {
	ID    int64
	Name  string
	Email sql.NullString // a column that may be NULL
}

func setup(ctx context.Context, db *sql.DB) error {
	_, err := db.ExecContext(ctx, `
		CREATE TABLE IF NOT EXISTS users (
			id    INTEGER PRIMARY KEY AUTOINCREMENT,
			name  TEXT NOT NULL,
			email TEXT UNIQUE
		)`)
	return err
}

func addUser(ctx context.Context, db *sql.DB, name string, email *string) (int64, error) {
	res, err := db.ExecContext(ctx, `INSERT INTO users (name, email) VALUES (?, ?)`, name, email)
	if err != nil {
		return 0, fmt.Errorf("insert user: %w", err)
	}
	return res.LastInsertId()
}

func getUser(ctx context.Context, db *sql.DB, id int64) (*User, error) {
	var u User
	err := db.QueryRowContext(ctx, `SELECT id, name, email FROM users WHERE id = ?`, id).
		Scan(&u.ID, &u.Name, &u.Email)
	if errors.Is(err, sql.ErrNoRows) {
		return nil, fmt.Errorf("user %d: not found", id)
	}
	if err != nil {
		return nil, err
	}
	return &u, nil
}

func listUsers(ctx context.Context, db *sql.DB, prefix string) ([]User, error) {
	rows, err := db.QueryContext(ctx, `SELECT id, name, email FROM users WHERE name LIKE ? ORDER BY id`, prefix+"%")
	if err != nil {
		return nil, err
	}
	defer rows.Close() // releases the connection back to the pool

	var out []User
	for rows.Next() {
		var u User
		if err := rows.Scan(&u.ID, &u.Name, &u.Email); err != nil {
			return nil, err
		}
		out = append(out, u)
	}
	return out, rows.Err() // always check the error that ended the loop
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	db, err := sql.Open("sqlite", ":memory:") // the driver name comes from the driver package
	if err != nil {
		panic(err)
	}
	defer db.Close()

	db.SetMaxOpenConns(10)
	db.SetMaxIdleConns(5)
	db.SetConnMaxLifetime(30 * time.Minute)
	db.SetConnMaxIdleTime(5 * time.Minute)

	if err := db.PingContext(ctx); err != nil {
		fmt.Println("no database available:", err)
		return
	}
	if err := setup(ctx, db); err != nil {
		panic(err)
	}
	email := "ana@example.com"
	id, _ := addUser(ctx, db, "Ana", &email)
	u, _ := getUser(ctx, db, id)
	fmt.Println(u.Name, u.Email.String)
	users, _ := listUsers(ctx, db, "A")
	fmt.Println(len(users))
}
```

Key points in that code:
- **Placeholders** (`?` for MySQL and SQLite, `$1` for PostgreSQL) keep data separate from SQL. **Never** build SQL by concatenating user input. This is the single most important database security rule (SQL injection).
- `Exec` is for statements that return no rows (`INSERT`, `UPDATE`, `DELETE`, DDL). `Query` returns many rows. `QueryRow` returns at most one and reports `sql.ErrNoRows` from `Scan` if none.
- Always `defer rows.Close()` and check `rows.Err()`. A forgotten `Close` leaks a connection from the pool until the pool runs dry and the whole service hangs.
- Use the `...Context` variants so queries are cancelled when a request ends.
- `NULL` needs care. Scan into `sql.NullString`, `sql.NullInt64`, and friends (or `sql.Null[T]` in newer Go, or a pointer such as `*string`). Passing a `*string` or `sql.NullString` as an argument writes NULL for nil.

### Scanning into structs

`database/sql` scans into individual variables. For many columns, write a small `scanUser(row interface{ Scan(...any) error }) (User, error)` helper that works for both `*sql.Row` and `*sql.Rows`, and reuse it. Libraries like `sqlx` and `scany` scan into structs by column name, and `sqlc` generates the code from your SQL.

### Transactions

A **transaction** groups statements so they all succeed or none do. The reliable shape is:

```go
func withTx(ctx context.Context, db *sql.DB, fn func(tx *sql.Tx) error) (err error) {
	tx, err := db.BeginTx(ctx, nil) // &sql.TxOptions{Isolation: sql.LevelSerializable} when needed
	if err != nil {
		return err
	}
	defer func() {
		if p := recover(); p != nil {
			_ = tx.Rollback()
			panic(p) // re-panic after cleaning up
		}
		if err != nil {
			if rbErr := tx.Rollback(); rbErr != nil {
				err = errors.Join(err, rbErr)
			}
		}
	}()
	if err = fn(tx); err != nil {
		return err
	}
	return tx.Commit()
}

// usage: move money atomically
err := withTx(ctx, db, func(tx *sql.Tx) error {
	if _, err := tx.ExecContext(ctx, `UPDATE accounts SET balance = balance - ? WHERE id = ?`, 50, 1); err != nil {
		return err
	}
	_, err := tx.ExecContext(ctx, `UPDATE accounts SET balance = balance + ? WHERE id = ?`, 50, 2)
	return err
})
```

Rules:
- Use the `tx` object for every statement inside the transaction. Using `db` runs it on a different connection, outside the transaction.
- A `Tx` holds one connection until commit or rollback. Do not hold transactions open while calling slow external services.
- **Deadlocks and serialization failures** happen in databases too. Many databases abort one transaction on conflict. Be ready to **retry** the whole transaction function.
- Isolation levels trade safety for speed. Know your database's default (PostgreSQL uses read committed) and raise it where correctness requires.

### The connection pool

A `*sql.DB` opens connections on demand and reuses them.
- `SetMaxOpenConns(n)` caps total connections. Make sure the sum across all your service instances stays below the database's limit.
- `SetMaxIdleConns(n)` keeps some warm. 
- `SetConnMaxLifetime` and `SetConnMaxIdleTime` recycle connections, which helps with load balancers and failovers that silently drop idle connections.
- `db.Stats()` reports pool usage. Export `InUse`, `Idle`, and `WaitCount` as metrics.
- If goroutines pile up waiting for a connection, either the pool is too small, queries are too slow, or something leaks connections (an unclosed `Rows`, a transaction never finished).

### Structuring data access

Hide SQL behind an interface defined where it is used (Chapter 7):

```go
type UserStore interface {
	Get(ctx context.Context, id int64) (*User, error)
	Add(ctx context.Context, name string, email *string) (int64, error)
}
```

Implement it with `*sql.DB`, and implement a fake version in tests. Handlers and services depend on the interface. Map database errors to domain errors (`ErrNotFound`, `ErrConflict`) at this boundary, so upper layers do not depend on driver-specific error types.

### Migrations

Schemas change. Keep numbered SQL files in version control (`0001_create_users.up.sql` and a matching `down`), and apply them with a tool such as `golang-migrate` or `goose`, at deploy time or start-up. Never change the schema by hand in production without a migration file.

### Testing with databases

- Unit-test logic with a **fake store**.
- Test SQL against a real database of the same kind: an in-memory SQLite is quick, but differences from PostgreSQL can hide bugs. Containers (the `testcontainers-go` library, or Docker Compose in CI) give you a real PostgreSQL for integration tests.
- Run each test in a transaction you roll back, or use a fresh schema, to keep tests independent.

### Beyond the standard library
- **pgx** (native): faster and more featureful than `database/sql` for PostgreSQL, with `pgxpool`, `COPY`, `LISTEN/NOTIFY`, and rich types.
- **sqlc**: write SQL, generate type-safe Go. Excellent.
- **sqlx**: small helpers on top of `database/sql` (struct scanning, named queries).
- **GORM, ent, bun**: ORMs and entity frameworks. Convenient, but learn SQL first so you can tell when they generate something bad.
- **Redis** (`go-redis`), **MongoDB** (official driver), and embedded stores like **bbolt** and **Badger** follow similar connect, call with context, and handle errors rules. Chapter 42 gives an overview.

### Common mistakes
- Concatenating user input into SQL.
- Forgetting `rows.Close()` or `rows.Err()`.
- Using `db` instead of `tx` inside a transaction.
- Opening a `*sql.DB` per request.
- Not setting pool limits, then overwhelming the database.
- Ignoring `sql.ErrNoRows`, or treating it as a fatal error.
- Long transactions that hold locks.

### Best practices
- One `*sql.DB` for the process, configured at start-up.
- Context with timeout on every query.
- Wrap transactions in a helper like `withTx`.
- Keep SQL in one layer, and translate errors there.
- Run migrations from files, and test them.

### Exercises
1. [easy] Create a `books` table, insert three rows, and print them.
2. [easy] Query a row that does not exist and handle `sql.ErrNoRows` with a friendly error.
3. [medium] Implement the `UserStore` interface, plus an in-memory fake, and write a service function tested against the fake.
4. [medium] Write a transfer function using `withTx` and test that an error halfway leaves balances unchanged.
5. [hard] Add retry with backoff for serialization failures in `withTx`.
6. [hard] Build a small migration runner that applies numbered `.sql` files in order, records applied versions in a table, and refuses to run twice.

### Mini challenge
Build a **bookmark manager** API: users, bookmarks, and tags (many-to-many), with SQL migrations, a store layer behind interfaces, transactions for multi-row changes, pagination, and an HTTP layer from Chapter 31.

### Go deeper
Go Standard Library Cookbook chapter 8 (databases); Go Cookbook chapters 17 and 18; Learning Go chapter 13.

***
# Part V: Quality and Performance

## Chapter 34: Testing

[Back to the table of contents](#table-of-contents)

### What you will learn
- Writing unit tests with the standard `testing` package
- Table-driven tests, subtests, and parallel tests
- Test helpers, fakes, and testing without mocking frameworks
- Examples, golden files, `TestMain`, and fuzzing
- Testing HTTP handlers, files, time, and concurrency
- Coverage and what it does and does not tell you

### Start here: why and how we test code

#### What is a test?

A **test** is a small program that runs your code with known inputs and checks that the results are what you expect. Without tests, you check your program by running it and looking, which is slow, easy to forget, and misses the cases you did not think of. With tests, a single command checks everything in a second. Tests give you **confidence to change code**: if you break something, a test fails immediately and points at it. This is called protection against **regressions** (old features that stop working).

Kinds of tests, by size:
- A **unit test** checks one small piece (one function) in isolation. Fast. You write the most of these.
- An **integration test** checks that several pieces work together, such as your code and a real database.
- An **end-to-end test** drives the whole system like a user would. Slow, so you write only a few.

#### Your first test in Go

Go has testing built in. The rules are simple:
1. Put the test in a file whose name ends in `_test.go`, in the same folder as the code.
2. A test is a function named `TestSomething` that takes `t *testing.T`.
3. If a check fails, call `t.Errorf(...)` to report it.
4. Run `go test`.

First, the code under test: a function that averages numbers.

```go
// file: stats/stats.go
package stats

// Average returns the mean of the numbers, or 0 for an empty list.
func Average(nums []float64) float64 {
	if len(nums) == 0 {
		return 0
	}
	sum := 0.0
	for _, n := range nums {
		sum += n
	}
	return sum / float64(len(nums))
}
```

And its tests:

```go
// file: stats/stats_test.go
package stats

import "testing"

func TestAverageSimple(t *testing.T) {
	got := Average([]float64{2, 4, 6})
	want := 4.0
	if got != want {
		t.Errorf("Average() = %v, want %v", got, want)
	}
}

func TestAverageCases(t *testing.T) {
	tests := []struct {
		name string
		in   []float64
		want float64
	}{
		{"one number", []float64{5}, 5},
		{"two numbers", []float64{1, 2}, 1.5},
		{"empty list", nil, 0},
		{"negatives", []float64{-2, 2}, 0},
	}
	for _, tc := range tests {
		t.Run(tc.name, func(t *testing.T) {
			if got := Average(tc.in); got != tc.want {
				t.Errorf("Average(%v) = %v, want %v", tc.in, got, tc.want)
			}
		})
	}
}
```

Run `go test ./stats -v` (the `-v` means verbose):

```
=== RUN   TestAverageSimple
--- PASS: TestAverageSimple (0.00s)
=== RUN   TestAverageCases
=== RUN   TestAverageCases/one_number
=== RUN   TestAverageCases/two_numbers
=== RUN   TestAverageCases/empty_list
=== RUN   TestAverageCases/negatives
--- PASS: TestAverageCases (0.00s)
    --- PASS: TestAverageCases/one_number (0.00s)
    --- PASS: TestAverageCases/two_numbers (0.00s)
    --- PASS: TestAverageCases/empty_list (0.00s)
    --- PASS: TestAverageCases/negatives (0.00s)
PASS
ok  	example.com/lab/stats	0.002s
```

If the code were wrong, or the expected value wrong, the output points to the exact line:

```
--- FAIL: TestAverageSimple (0.00s)
    stats_test.go:9: Average() = 4, want 5
FAIL
```

Read it as: "the test `TestAverageSimple` failed at line 9 of the test file; the function returned 4 but we expected 5". A good failure message always shows the **input, the actual result, and the expected result**.

#### Table-driven tests

The second test shows the standard Go style: a **table** (a slice of structs, Chapter 3) where each row is a test case with a name, an input, and an expected output, and a loop that runs them all as **subtests** with `t.Run`. Adding a case is one line, and each case has its own name in the output. Always test **edge cases**: empty input, one item, zero, negative numbers, very large values, and invalid input.

#### What a good test looks like
- **Fast and independent:** it does not depend on the order of other tests, the current time, or the internet.
- **Clear:** the name says what behavior is checked.
- **Focused:** one idea per test.
- **Checks behavior, not implementation:** if you rewrite the function's insides, the tests should still pass.

#### Test doubles: stand-ins for real things

When your code needs a database or a web service, tests should not depend on the real one (slow, unreliable). You replace it with a simple stand-in with the same interface (Chapter 7). Such stand-ins are called **fakes** (a simplified working version), **stubs** (return canned answers), or **mocks** (also check that they were called as expected).

#### Test-driven development

Some programmers write the test **first**: write a test that fails (red), write just enough code to pass it (green), then tidy up (refactor). It is optional, but it is a good way to think about what a function should do before writing it.

#### Other things the chapter covers
- Running tests with `-race` to catch data races (Chapter 19).
- **Fuzzing:** the computer invents thousands of strange inputs to find crashes.
- **Coverage** (`go test -cover`): the percentage of code lines that the tests ran. Useful to find untested code, but 100 percent coverage does not mean the tests are good.

### Why Go makes testing easy

Testing is built into the language toolchain. There is no framework to install: a file ending in `_test.go` that contains functions named `TestXxx(t *testing.T)` is a test, and `go test` finds and runs it. This low friction is why most Go projects have tests next to the code.

Useful flags:
- `go test ./...` runs every package.
- `-v` prints each test name. `-run 'TestMake/unicode'` runs matching tests (a regular expression, with `/` separating subtests).
- `-race` enables the race detector. `-count=1` disables result caching. `-count=50` repeats tests, great for finding flaky concurrency bugs.
- `-short` lets tests skip slow cases (check `testing.Short()`).
- `-timeout 30s` fails a hanging test and dumps goroutines.
- `-shuffle=on` randomizes test order to expose hidden dependencies between tests.
- `-cover` and `-coverprofile=c.out` measure coverage. `go tool cover -html=c.out` shows it.
- `-failfast` stops at the first failure. `-parallel n` limits parallel tests.

### Your first tests

We will test a small package that turns titles into URL slugs. Files are shown with their path in the first comment line.

```go
// file: slug/slug.go
package slug

import (
	"strings"
	"unicode"
)

// Make converts text to a URL-friendly slug: lower case words joined by hyphens.
func Make(s string) string {
	var b strings.Builder
	pending := false
	for _, r := range strings.ToLower(s) {
		if unicode.IsLetter(r) || unicode.IsDigit(r) {
			if pending && b.Len() > 0 {
				b.WriteByte('-')
			}
			pending = false
			b.WriteRune(r)
		} else {
			pending = true
		}
	}
	return b.String()
}
```

The test uses the **table-driven** style: a slice of cases, and a loop that runs each as a **subtest** with `t.Run`. Adding a case is one line, and failures name the failing case.

```go
// file: slug/slug_test.go
package slug_test

import (
	"fmt"
	"testing"
	"unicode/utf8"

	"example.com/lab/slug"
)

func TestMake(t *testing.T) {
	tests := []struct {
		name string
		in   string
		want string
	}{
		{"simple", "Hello World", "hello-world"},
		{"punctuation", "Go: the good parts!", "go-the-good-parts"},
		{"extra spaces", "  many   spaces  ", "many-spaces"},
		{"unicode", "Café Déjà Vu", "café-déjà-vu"},
		{"digits", "Top 10 tips", "top-10-tips"},
		{"empty", "", ""},
		{"only symbols", "!!!", ""},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			t.Parallel() // safe because each subtest has its own tt copy (Go 1.22+)
			if got := slug.Make(tt.in); got != tt.want {
				t.Errorf("Make(%q) = %q, want %q", tt.in, got, tt.want)
			}
		})
	}
}

// ExampleMake is run as a test, and shown in the package documentation.
func ExampleMake() {
	fmt.Println(slug.Make("Hello, Go World!"))
	// Output: hello-go-world
}

// FuzzMake checks properties that must hold for ANY input.
func FuzzMake(f *testing.F) {
	f.Add("Hello World") // seed corpus
	f.Add("")
	f.Add("  a  ")
	f.Fuzz(func(t *testing.T, in string) {
		out := slug.Make(in)
		if !utf8.ValidString(out) {
			t.Errorf("Make(%q) produced invalid UTF-8", in)
		}
		if len(out) > 0 && (out[0] == '-' || out[len(out)-1] == '-') {
			t.Errorf("Make(%q) = %q has a leading or trailing hyphen", in, out)
		}
		for i := 1; i < len(out); i++ {
			if out[i] == '-' && out[i-1] == '-' {
				t.Errorf("Make(%q) = %q has repeated hyphens", in, out)
			}
		}
		if again := slug.Make(out); again != out {
			t.Errorf("not idempotent: Make(%q) = %q, then %q", in, out, again)
		}
	})
}
```

Run them:

```
go test ./slug -v
go test ./slug -run TestMake/unicode -v
go test ./slug -fuzz=FuzzMake -fuzztime=10s
```

Habits shown above:
- **Message style:** `Make(%q) = %q, want %q`. Print the input, the actual value, and the expected value. Use `%q` for strings so invisible characters show.
- **`t.Error` versus `t.Fatal`:** `Error` records a failure and continues, `Fatal` stops the test now. Use `Fatal` when continuing makes no sense (for example setup failed).
- **Black-box tests:** a test file in package `slug_test` can only use the exported API, like a real user. A test in package `slug` can reach private details. Prefer black-box, and use white-box tests for tricky internals.
- **Parallel subtests** (`t.Parallel()`) run concurrently, speeding up suites and exposing hidden shared state. Be sure they do not share mutable data.
- **Examples** with an `// Output:` comment are verified by `go test`, so documentation never rots.

### Fuzzing

A **fuzz test** generates huge numbers of random and mutated inputs, guided by coverage, to find inputs that break your properties or crash the code. You write the **properties** (never panics, output is valid, round trips succeed, operation is idempotent), not the expected values. When it finds a failure, Go saves the input under `testdata/fuzz/FuzzName/`, and from then on the plain `go test` re-runs it as a regression test. Fuzzing is excellent for parsers, decoders, protocol readers (Chapters 28 and 29), and anything that handles hostile input, which is why security researchers love it.

Fuzz targets accept simple types: strings, byte slices, integers, floats, and booleans.

### Helpers, cleanup, and temporary files

```go
func newTestStore(t *testing.T) *Store {
	t.Helper() // failures are reported at the caller's line, not here
	dir := t.TempDir() // removed automatically after the test
	s, err := Open(filepath.Join(dir, "data.db"))
	if err != nil {
		t.Fatalf("open store: %v", err)
	}
	t.Cleanup(func() { s.Close() }) // runs after the test, even on failure
	return s
}
```

`t.Setenv("KEY", "value")` sets an environment variable for the duration of a test. `testing.TB` is the interface shared by `*testing.T` and `*testing.B`, handy for helpers used in both.

### Comparing values

- Simple values and comparable structs: `==`.
- Slices: `slices.Equal`. Maps: `maps.Equal`.
- Complex values: `reflect.DeepEqual` says whether they differ, but not how. The library `github.com/google/go-cmp/cmp` provides `cmp.Diff(want, got)`, which prints a readable difference and supports options such as `cmpopts.IgnoreFields` and `cmpopts.EquateApproxTime`.
- Assertion libraries such as `testify` (`assert`, `require`) are popular and shorten tests. Plain `if` statements are also fine and have no dependency.

### Test doubles without a mocking framework

Because interfaces are satisfied implicitly (Chapter 7), the code under test depends on a small interface, and the test supplies a simple **fake**. Here, time is injected:

```go
// file: greet/greet.go
package greet

import (
	"fmt"
	"io/fs"
	"net/http"
	"path"
	"time"
)

type Clock interface{ Now() time.Time }

type Greeter struct{ Clock Clock }

func (g Greeter) Hello(name string) string {
	switch h := g.Clock.Now().Hour(); {
	case h < 12:
		return "Good morning, " + name
	case h < 18:
		return "Good afternoon, " + name
	default:
		return "Good evening, " + name
	}
}

func (g Greeter) Handler() http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		name := r.URL.Query().Get("name")
		if name == "" {
			http.Error(w, "name is required", http.StatusBadRequest)
			return
		}
		fmt.Fprint(w, g.Hello(name))
	})
}

// CountMarkdown counts .md files in any filesystem: real, embedded, or fake.
func CountMarkdown(fsys fs.FS) (int, error) {
	n := 0
	err := fs.WalkDir(fsys, ".", func(p string, d fs.DirEntry, err error) error {
		if err != nil {
			return err
		}
		if !d.IsDir() && path.Ext(p) == ".md" {
			n++
		}
		return nil
	})
	return n, err
}
```

```go
// file: greet/greet_test.go
package greet_test

import (
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"
	"testing/fstest"
	"time"

	"example.com/lab/greet"
)

type fakeClock struct{ t time.Time }

func (f fakeClock) Now() time.Time { return f.t }

func at(hour int) fakeClock {
	return fakeClock{time.Date(2026, 1, 2, hour, 0, 0, 0, time.UTC)}
}

func TestHello(t *testing.T) {
	tests := []struct {
		hour int
		want string
	}{
		{6, "Good morning, Ana"},
		{12, "Good afternoon, Ana"},
		{20, "Good evening, Ana"},
	}
	for _, tt := range tests {
		g := greet.Greeter{Clock: at(tt.hour)}
		if got := g.Hello("Ana"); got != tt.want {
			t.Errorf("hour %d: got %q, want %q", tt.hour, got, tt.want)
		}
	}
}

func TestHandler(t *testing.T) {
	h := greet.Greeter{Clock: at(9)}.Handler()

	t.Run("ok", func(t *testing.T) {
		rec := httptest.NewRecorder()
		h.ServeHTTP(rec, httptest.NewRequest("GET", "/?name=Bo", nil))
		if rec.Code != http.StatusOK {
			t.Fatalf("status = %d, want 200", rec.Code)
		}
		if got := rec.Body.String(); got != "Good morning, Bo" {
			t.Errorf("body = %q", got)
		}
	})

	t.Run("missing name", func(t *testing.T) {
		rec := httptest.NewRecorder()
		h.ServeHTTP(rec, httptest.NewRequest("GET", "/", nil))
		if rec.Code != http.StatusBadRequest {
			t.Errorf("status = %d, want 400", rec.Code)
		}
		if !strings.Contains(rec.Body.String(), "name is required") {
			t.Errorf("body = %q", rec.Body.String())
		}
	})
}

func TestCountMarkdown(t *testing.T) {
	fsys := fstest.MapFS{ // an in-memory filesystem
		"README.md":      {Data: []byte("# hi")},
		"docs/guide.md":  {Data: []byte("guide")},
		"docs/image.png": {Data: []byte{1, 2}},
		"src/main.go":    {Data: []byte("package main")},
	}
	got, err := greet.CountMarkdown(fsys)
	if err != nil || got != 2 {
		t.Errorf("CountMarkdown = %d, %v; want 2, nil", got, err)
	}
}
```

Observe: no mocking library, no real clock, no real network, no real files. A **fake** is a working lightweight implementation (an in-memory store). A **stub** returns canned answers. A **spy** records calls so the test can inspect them. Generated mocks (`mockery`, `gomock`) exist and help for large interfaces, but a hand-written fake of a small interface is usually clearer. If a fake is hard to write, the interface is probably too big (Chapter 36).

### Testing concurrent code

- Always run with `-race`, repeatedly: `go test -race -count=100`.
- **Never use `time.Sleep` to wait for another goroutine.** It is slow and flaky. Synchronize with channels, `WaitGroup`s, or `sync.Cond`, and use `select` with a timeout so a hang fails fast.
- Make concurrency **controllable**: inject the number of workers, the clock, and the channels, so a test can drive the scenario step by step.
- Detect leaks with `goleak` (Chapter 27).
- For time-dependent concurrent code, recent Go versions offer a `testing/synctest` package that runs code in an isolated "bubble" with a fake clock, so a test of a ten-minute timeout finishes instantly and deterministically (Chapter 37).

### TestMain and golden files

`TestMain` runs once per package and wraps all tests, for one-time setup such as starting a database container:

```go
func TestMain(m *testing.M) {
	// setup
	code := m.Run()
	// teardown
	os.Exit(code)
}
```

A **golden file** test compares output to a saved file in the `testdata/` directory (which the Go tool ignores for packages). A flag regenerates the files when output intentionally changes:

```go
var update = flag.Bool("update", false, "rewrite golden files")

func TestRender(t *testing.T) {
	got := Render(input)
	golden := filepath.Join("testdata", "render.golden")
	if *update {
		os.WriteFile(golden, got, 0o644)
	}
	want, err := os.ReadFile(golden)
	if err != nil {
		t.Fatal(err)
	}
	if !bytes.Equal(got, want) {
		t.Errorf("output differs from %s (run with -update to accept)", golden)
	}
}
```

### Integration tests and build tags

Slow tests that need databases or networks can be kept apart with `-short` or a build tag:

```go
//go:build integration

package store_test
```

Run them with `go test -tags=integration ./...`. In CI, bring up dependencies with Docker Compose or `testcontainers-go`.

### What to test
- Behavior through the public API, not private details.
- Edge cases: empty input, nil, zero, maximum sizes, Unicode, negative numbers, duplicates, timeouts, cancellation.
- Error paths. Half of real bugs live there.
- Anything that once broke (a regression test).
- Security properties: invalid tokens rejected, oversized input rejected, injected characters escaped.

### Coverage

`go test -cover` reports the percentage of statements executed. High coverage does not prove good tests (a test with no assertions covers code), and chasing 100 percent leads to brittle tests. Use coverage reports to **find untested code**, not as a score.

### Common mistakes
- Tests that depend on order, the clock, the network, or shared global state.
- Using `time.Sleep` for synchronization.
- Calling `t.Fatal` from a goroutine other than the test goroutine (it only works from the test's own goroutine; use `t.Error` and a channel).
- Capturing a loop variable in a parallel subtest on Go versions before 1.22.
- Testing implementation details so every refactor breaks tests.
- Huge mocks with expectations about call order.
- Ignoring flaky tests instead of fixing them.

### Best practices
- Keep tests fast and independent.
- Name tests by behavior: `TestMake/unicode`.
- Put test data in `testdata/`.
- Run `go test -race ./...` in CI on every change.
- Fuzz anything that parses input.

### Exercises
1. [easy] Write a table-driven test for a function `IsPalindrome(s string) bool`, including Unicode cases.
2. [easy] Add an `Example` function for it with an `// Output:` comment.
3. [medium] Write a fake `Store` and test a service that uses it, including the "not found" and "store down" paths.
4. [medium] Use `httptest` to test a handler that returns JSON, checking status, headers, and body.
5. [hard] Write a fuzz test for your frame reader from Chapter 28 asserting it never panics and never allocates more than the limit.
6. [hard] Write a deterministic test for a function that retries three times with backoff, using an injected clock and sleep function.

### Mini challenge
Take any small program you wrote earlier in this book and bring it to a state where it has: a table-driven test, a test using a fake, an example, a fuzz test, a `-race` run in a Makefile target, and a coverage report that you read to find one untested branch.

### Go deeper
Learning Go chapter 15; Go Cookbook chapter 18 (testing); Learn Concurrent Programming with Go (testing concurrent code throughout); Effective Concurrency in Go chapter 10.

***

## Chapter 35: Benchmarking, Profiling, and Performance

[Back to the table of contents](#table-of-contents)

### What you will learn
- Writing and reading benchmarks
- Profiling CPU, memory, blocking, and contention
- Common optimizations and the workflow to apply them safely
- Garbage collection tuning and profile-guided optimization

### Start here: what "fast" means, and how to measure it

#### Performance in plain words

**Performance** describes how quickly and how economically a program does its work. There are several different things you might care about:

- **Speed (latency):** how long one operation takes. "The page loads in 80 milliseconds."
- **Throughput:** how much work is done per second. "The server handles 5,000 requests per second."
- **Memory:** how much RAM the program uses.
- **Startup time, binary size, battery use**, and so on, depending on the program.

Programs are limited by different things. A program is **CPU-bound** when it spends its time computing (encoding video). It is **I/O-bound** when it spends its time waiting for disks or networks (a web server fetching from a database). The cure differs: CPU-bound work needs better algorithms or more cores, I/O-bound work needs concurrency and fewer round trips.

#### The first rule: do not guess

Programmers are famously bad at guessing which part of a program is slow. Optimizing code that is not the bottleneck makes it harder to read and does not make the program faster. A famous piece of advice sums it up: *premature optimization is the root of all evil.* The correct order is:

1. Make it **correct**.
2. If it is too slow, **measure** to find where the time goes.
3. Change **one** thing.
4. Measure again. Keep the change only if it helped.

And before micro-tuning, check the **algorithm**: replacing an O(n squared) approach with an O(n) one (Chapter 16) is worth more than any trick.

#### Benchmarks: measuring one piece of code

A **benchmark** runs a piece of code many times and reports the average time. In Go, a benchmark lives in a `_test.go` file, is named `BenchmarkSomething`, and loops `b.N` times (Go picks `N` so that the measurement is stable). Here we compare two ways of joining 2,000 words into one string. First the code:

```go
// file: speed/speed.go
package speed

import "strings"

// JoinPlus builds a string by repeated addition.
func JoinPlus(words []string) string {
	s := ""
	for _, w := range words {
		s += w
	}
	return s
}

// JoinBuilder builds the same string with strings.Builder.
func JoinBuilder(words []string) string {
	var b strings.Builder
	for _, w := range words {
		b.WriteString(w)
	}
	return b.String()
}
```

```go
// file: speed/speed_test.go
package speed

import "testing"

var words = func() []string {
	w := make([]string, 2000)
	for i := range w {
		w[i] = "go"
	}
	return w
}()

var sink string // storing the result stops the compiler from deleting "useless" work

func BenchmarkJoinPlus(b *testing.B) {
	for i := 0; i < b.N; i++ {
		sink = JoinPlus(words)
	}
}

func BenchmarkJoinBuilder(b *testing.B) {
	for i := 0; i < b.N; i++ {
		sink = JoinBuilder(words)
	}
}
```

Run `go test ./speed -bench=. -benchmem`. One real result (the numbers differ on every computer, so compare only the two lines with each other):

```
BenchmarkJoinPlus     346     626685 ns/op   4275136 B/op   1999 allocs/op
BenchmarkJoinBuilder  35127     7108 ns/op     12536 B/op     12 allocs/op
```

Reading the columns: the first number is how many times the loop ran; `ns/op` is nanoseconds per operation (a nanosecond is a billionth of a second); `B/op` is bytes of memory allocated per operation; `allocs/op` is the number of separate memory allocations. Here the builder is about **90 times faster** and allocates a tiny fraction of the memory. The reason: strings cannot change (Chapter 3), so `s += w` creates a whole new string every time and copies everything, while the builder keeps adding to one growing buffer.

#### Profiling: a photo of where the time goes

A benchmark tells you **how fast**. A **profiler** tells you **where** the time or memory goes. It works by **sampling**: many times per second it looks at what function the program is currently running and writes it down. After a few seconds you get statistics such as "40 percent of the time was inside `parseLine`". Go's profiler, `pprof`, shows these as tables and as **flame graphs**, where a wide box means "lots of time spent here".

```
go test -bench=. -cpuprofile cpu.out
go tool pprof -http=:8080 cpu.out
```

#### Garbage and allocations

Every time your program creates a value on the heap (Chapter 6), the garbage collector must later clean it up. Lots of short-lived allocations mean lots of cleanup work. The usual cures: reserve space in advance (`make([]T, 0, n)`), reuse buffers, and build strings with a `strings.Builder`.

#### Latency, percentiles, and tails

An **average** hides problems. If 99 requests take 10 ms and one takes 5 seconds, the average looks fine, but one user in a hundred is miserable. So we look at **percentiles**: the **p50** (median) is the time that half the requests beat, the **p99** is the time that 99 percent beat. Good services watch p99.

#### Habits
- Keep benchmarks in your repository.
- Set a clear goal ("p99 under 100 ms") so you know when to stop.
- Write readable code first. Optimize only the measured hot spots, and write a comment about why.

### The first rule

> Measure first. Most guesses about performance are wrong.

Programs are usually slow in one or two places. Optimizing code that is not the bottleneck makes it harder to read and does nothing for speed. The workflow is always: **measure, find the bottleneck, change one thing, measure again, and keep the change only if it helps.**

Algorithm and data structure choices matter far more than micro-tricks. An O(n) lookup replaced by an O(1) map beats any amount of tuning.

### Benchmarks

A benchmark is a function `BenchmarkXxx(b *testing.B)` in a `_test.go` file. The framework calls it with increasing `b.N` until the timing is stable.

```go
// file: perf/perf.go
package perf

import "strings"

func ConcatPlus(parts []string) string {
	s := ""
	for _, p := range parts {
		s += p // copies the whole string every time
	}
	return s
}

func ConcatBuilder(parts []string) string {
	var b strings.Builder
	for _, p := range parts {
		b.WriteString(p)
	}
	return b.String()
}

func ConcatJoin(parts []string) string { return strings.Join(parts, "") }

func SquaresAppend(n int) []int {
	var out []int
	for i := 0; i < n; i++ {
		out = append(out, i*i)
	}
	return out
}

func SquaresPrealloc(n int) []int {
	out := make([]int, 0, n)
	for i := 0; i < n; i++ {
		out = append(out, i*i)
	}
	return out
}
```

```go
// file: perf/perf_test.go
package perf

import (
	"fmt"
	"testing"
)

var (
	sinkString string
	sinkInts   []int
)

func makeParts(n int) []string {
	parts := make([]string, n)
	for i := range parts {
		parts[i] = "word"
	}
	return parts
}

func BenchmarkConcat(b *testing.B) {
	for _, n := range []int{10, 1000} {
		parts := makeParts(n) // setup outside the timed loop
		b.Run(fmt.Sprintf("plus/n=%d", n), func(b *testing.B) {
			b.ReportAllocs()
			for i := 0; i < b.N; i++ {
				sinkString = ConcatPlus(parts) // store the result so the work cannot be removed
			}
		})
		b.Run(fmt.Sprintf("builder/n=%d", n), func(b *testing.B) {
			b.ReportAllocs()
			for i := 0; i < b.N; i++ {
				sinkString = ConcatBuilder(parts)
			}
		})
		b.Run(fmt.Sprintf("join/n=%d", n), func(b *testing.B) {
			b.ReportAllocs()
			for i := 0; i < b.N; i++ {
				sinkString = ConcatJoin(parts)
			}
		})
	}
}

func BenchmarkSquares(b *testing.B) {
	b.Run("append", func(b *testing.B) {
		b.ReportAllocs()
		for i := 0; i < b.N; i++ {
			sinkInts = SquaresAppend(10000)
		}
	})
	b.Run("prealloc", func(b *testing.B) {
		b.ReportAllocs()
		for i := 0; i < b.N; i++ {
			sinkInts = SquaresPrealloc(10000)
		}
	})
}
```

Run and read the results:

```
go test ./perf -bench=. -benchmem -count=6
```

The output has columns like `ns/op` (time per operation), `B/op` (bytes allocated per operation), and `allocs/op` (allocation count). On a typical machine you will see that for 1000 parts, `+` is dramatically slower and allocates far more than `Builder` or `Join`, and that preallocating the slice removes most allocations and runs several times faster for 10,000 elements. Exact numbers differ on every machine, which is why you compare **relative** results measured on the same machine.

Benchmark craft:
- Assign results to a package-level `sink` variable (or use `b.Loop()` in newer Go, Chapter 37), or the compiler may optimize the work away.
- Put setup before the loop, or call `b.ResetTimer()` after expensive setup.
- Use sub-benchmarks (`b.Run`) with different input sizes to see how cost grows.
- `b.RunParallel` measures throughput with many goroutines.
- Run each benchmark several times (`-count=6`) and compare with **benchstat** (`golang.org/x/perf/cmd/benchstat`), which tells you whether the difference is statistically real.
- Use a quiet machine. Close other programs, and watch for CPU frequency changes.
- Benchmark realistic data. A fast result on tiny input may not hold for your real workload.

### Profiling

A **profile** tells you where time or memory goes. The `pprof` tool reads profiles and shows tables and flame graphs.

Get profiles from benchmarks:

```
go test -bench=. -cpuprofile cpu.out -memprofile mem.out
go tool pprof -http=:8080 cpu.out
```

Or from a running service by importing `net/http/pprof` on an **internal-only** port (never public; see Chapter 27):

```go
import _ "net/http/pprof"

go http.ListenAndServe("127.0.0.1:6060", nil)
```

Then `go tool pprof http://127.0.0.1:6060/debug/pprof/profile?seconds=30` collects 30 seconds of CPU data.

Kinds of profile:
- **CPU:** which functions burn CPU time.
- **Heap and allocs:** where memory is held now (`inuse_space`) and where it is allocated (`alloc_space`, `alloc_objects`). Allocation counts often explain slowness through GC pressure.
- **Goroutine:** how many, and where they are stuck (leaks).
- **Block:** where goroutines wait on channels and locks. Enable with `runtime.SetBlockProfileRate`.
- **Mutex:** where lock contention happens. Enable with `runtime.SetMutexProfileFraction`.
- **Trace** (`runtime/trace` and `go tool trace`): a timeline showing the scheduler, GC, network, and goroutine states. Best for latency puzzles and idle cores.

Reading pprof: `top` lists the heaviest functions. **flat** is time spent in the function itself, **cum** includes everything it calls. `list FuncName` shows source lines with costs. The **flame graph** view shows wide boxes where time goes. Start at the widest box on top and ask whether that work is necessary.

### Typical optimizations (after profiling says they matter)

1. **Better algorithm or data structure.** Index with a map, sort once and binary search, avoid nested loops over big sets.
2. **Reduce allocations.** Preallocate (`make([]T, 0, n)`, `make(map, n)`), reuse buffers, use `strings.Builder`, avoid converting between `string` and `[]byte` in loops, use `sync.Pool` for temporary objects (Chapter 20), and avoid boxing small values in interfaces in hot code.
3. **Reduce work.** Cache results, skip unneeded conversions, stop early, batch operations (one database round trip for many rows).
4. **I/O:** wrap files and sockets in `bufio`, avoid many tiny writes, compress large payloads, and keep connections alive.
5. **Concurrency:** parallelize independent work with a bounded worker pool. Do not add goroutines to tiny tasks, since the overhead exceeds the gain. Reduce lock contention by shrinking critical sections, sharding, or using immutable snapshots (Chapter 26).
6. **Avoid reflection** and `fmt.Sprintf` in hot paths. Encode with `strconv.AppendInt` and similar.
7. **Struct layout and cache locality.** Slices of structs beat slices of pointers. Order fields to reduce padding when you store millions of values (Chapter 17).
8. **Regular expressions:** compile once, and prefer plain string functions for simple matching.
9. **JSON:** for hot paths, consider generated or alternative encoders after measuring, or the newer standard `encoding/json/v2` (Chapter 37).

### Escape analysis and inlining

`go build -gcflags='-m'` prints what the compiler decided: which values escape to the heap, and which functions are inlined (`-m -m` for reasons). A hot function that unexpectedly allocates is often escaping a pointer. The fix may be returning a value instead of a pointer, or passing a buffer in.

### The garbage collector

- Allocation rate drives GC cost. Cut allocations first.
- `GOGC` (default 100) trades memory for CPU. `GOGC=200` runs the GC half as often with about twice the heap headroom.
- `GOMEMLIMIT` sets a soft memory cap. In containers, set it somewhat below the container limit, so the collector works harder before the system kills the process.
- `GODEBUG=gctrace=1` prints one line per GC cycle: heap sizes and pause times.
- Newer Go releases have improved the collector further (Chapter 37), so upgrading the toolchain is itself a cheap performance win.

### Profile-guided optimization (PGO)

Since Go 1.21, the compiler can use a real CPU profile of your program to make better inlining and layout decisions. Collect a representative profile from production, save it as `default.pgo` in the directory of your `main` package, and rebuild. Typical gains are a few percent up to about 10 percent for free. Refresh the profile from time to time.

### Latency and load

For services, averages hide pain. Track **percentiles** (p50, p95, p99): the slowest one percent of requests often matter most. Load test with tools such as `hey`, `vegeta`, `wrk`, or `k6`, and take care to measure at a constant arrival rate (a real load generator keeps sending requests even when the server is slow, instead of waiting politely, otherwise it hides the delays). Watch CPU, memory, GC pauses, goroutine count, open connections, and database pool waits together.

### Memory leaks in Go

A garbage-collected language still leaks memory when something keeps references alive:
- goroutines blocked forever (each holds a stack and references),
- global maps and caches that only grow,
- a small slice referencing a huge backing array,
- timers and tickers never stopped (on older runtimes),
- `context.WithCancel` without calling `cancel`,
- appended-to slices that are never trimmed.

Compare two heap profiles taken some time apart (`go tool pprof -base old.pb.gz new.pb.gz`) to see what grew.

### Common mistakes
- Optimizing without a profile.
- Benchmarking with the work optimized away, or with setup inside the timed loop.
- Comparing benchmarks run on different machines or while the machine was busy.
- Using pointers everywhere "for speed".
- Adding goroutines for tiny jobs.
- Exposing pprof publicly.

### Best practices
- Keep benchmarks in the repository, and run them before and after a performance change.
- Set a performance goal (for example, p99 under 100 ms at 500 requests per second) so you know when to stop.
- Optimize for readability first. Make it fast only where it measurably matters.
- Record why a non-obvious optimization exists, in a comment with the benchmark result.

### Exercises
1. [easy] Run the benchmarks in this chapter and write down the `ns/op` and `allocs/op` for each variant.
2. [easy] Write a benchmark comparing a `map[string]int` lookup to a linear search in a slice for sizes 10, 100, and 10,000.
3. [medium] Profile a program that parses a large CSV and find the top three functions by CPU.
4. [medium] Compare `sync.Mutex` and `atomic.Int64` counters under 1, 4, and 16 goroutines with `RunParallel`.
5. [hard] Take a slow function, remove half its allocations using `-memprofile`, and prove the improvement with `benchstat`.
6. [hard] Build a small HTTP service, load test it, and use a CPU profile plus a trace to find and fix its bottleneck.

### Mini challenge
Write a **log analyzer** that processes a 1 GB access log (generate one) to count requests per status code and the 10 slowest paths. Make a sequential version, measure it, then make a concurrent version with a worker pool, and report the speedup and what limited it.

### Go deeper
Go Cookbook chapter 19 (benchmarking and profiling); Effective Concurrency in Go chapters 9 and 10; Learning Go chapter 6 (memory and the GC) and chapter 15.

***

## Chapter 36: Idiomatic Go and Design

[Back to the table of contents](#table-of-contents)

### What you will learn
- What "idiomatic Go" means and why it matters
- Naming, package design, and API design
- How to structure applications
- A review checklist and a list of anti-patterns

### Start here: what "good Go code" looks like

#### Why style matters

Code is read far more often than it is written, by teammates and by you in six months. **Idiomatic** Go means code that follows the conventions other Go programmers expect, the way an idiom in a spoken language is the natural way to say something. The more your code looks like the standard library, the easier it is to read, review, and maintain. Go makes this easier than most languages, because the community agreed on one style and the tools enforce it.

#### The beginner's checklist

**Formatting:** run `go fmt` always. Never argue about layout.

**Naming:**
- Use short names in small scopes (`i` for a loop counter, `n` for a count, `err` for an error) and descriptive names for bigger scopes (`totalPrice`).
- Do not repeat the package name: `user.New`, not `user.NewUser`.
- Use `camelCase`, and a capital first letter only for names other packages need (Chapter 2).
- Do not start getters with `Get`: `user.Name()`, not `user.GetName()`.
- A type with one method is often named after it: `Reader` has `Read`, `Writer` has `Write`.

**Structure:**
- Keep functions short and focused on one job (Chapter 5).
- Return early on errors so that the main path of the function stays on the left edge:

```go
// harder to read: the "good" path is buried in nesting
func load(path string) error {
	f, err := os.Open(path)
	if err == nil {
		defer f.Close()
		// ... lots of code nested inside ...
	} else {
		return err
	}
	return nil
}

// easier to read: handle the failure first, then continue straight down
func load(path string) error {
	f, err := os.Open(path)
	if err != nil {
		return err
	}
	defer f.Close()
	// ... the rest at the same level ...
	return nil
}
```

**Errors:** always check them, and add context when passing them up (Chapter 9).

**Comments:** explain **why**, not **what**. The code already says what. Start the comment on an exported name with that name: `// Average returns the mean of ...`.

**Simplicity:** prefer boring, obvious code. Do not create an interface, a generic function, or a new package until you actually need it. The Go community's saying: *a little copying is better than a little dependency*, and *clear is better than clever*.

**Zero values:** design your types so that their zero value is already useful (Chapter 2), for example a `sync.Mutex` works without any setup.

#### How to read Go code written by others

1. Start at `main` and see which packages it creates and calls.
2. Read the types (structs and interfaces) first, since they show what the program is about.
3. Read the function signatures (names, parameters, return values) before the bodies.
4. Use `go doc package.Name` or your editor's "go to definition".
5. Read the standard library. It is a large collection of good examples.

#### A tiny before and after

The two programs below do the same thing. The second is idiomatic.

```go
package main

import "fmt"

func CalcTheTotalPriceOfAllItems(Items []float64) float64 {
	var TotalPrice float64 = 0
	for i := 0; i < len(Items); i = i + 1 {
		TotalPrice = TotalPrice + Items[i]
	}
	return TotalPrice
}

func main() {
	fmt.Println(CalcTheTotalPriceOfAllItems([]float64{1.5, 2.5, 3}))
}
```

```go
package main

import "fmt"

// total returns the sum of the prices.
func total(prices []float64) float64 {
	sum := 0.0
	for _, p := range prices {
		sum += p
	}
	return sum
}

func main() {
	fmt.Println(total([]float64{1.5, 2.5, 3})) // 7
}
```

The improvements: a short clear name, `range` instead of index arithmetic, `+=`, no redundant `var` with an explicit type, and a doc comment. Both print 7. Small differences like these, applied everywhere, make a big difference in readability.

#### A word on project structure for beginners

Start simple. One folder with `main.go` is fine. When a file gets long, split it into several files in the same package. When a group of code has a clear purpose (storage, web handlers), move it to its own package. Do not create ten folders on day one: structure should follow need.

### What idiomatic means

Idiomatic Go is code that follows the conventions other Go programmers expect. Go is a small language that deliberately offers few ways to do each thing, and the community values **clarity over cleverness**. Code that looks like standard library code is code your teammates can read, review, and maintain. Tools help: `gofmt` fixes layout, `go vet` and linters catch suspicious code, and the official "Effective Go" document and the Go Code Review Comments remain excellent reading.

### Naming

- **Short names in small scopes, descriptive names in large ones.** `i`, `n`, `r`, `err`, `ctx` are standard. A package-level variable deserves a clear name.
- **Exported names read with the package name:** `http.Client`, `bytes.Buffer`, `json.Marshal`. Do not repeat the package name: `user.New`, not `user.NewUser`.
- **MixedCaps, never underscores:** `userID`, `ServeHTTP`, `HTTPClient` (initialisms keep their case).
- **Getters have no `Get` prefix:** `u.Name()`, not `u.GetName()`. Setters use `SetName`.
- **Interfaces:** one-method interfaces are named after the method with `-er`: `Reader`, `Writer`, `Stringer`.
- **Receiver names are short and consistent:** one or two letters from the type name (`c` for `Client`). Never `this` or `self`.
- **Packages:** short, lowercase, single word, no `util` or `common` dumping grounds.
- **Errors:** variables `ErrNotFound`, types `NotFoundError`. Messages are lowercase without punctuation.
- **Constants:** `MaxRetries`, not `MAX_RETRIES`.

### Code shape

- **Handle errors first and return early.** Keep the successful path along the left edge, unindented.

```go
// harder to read: the happy path is buried
func process(path string) error {
	f, err := os.Open(path)
	if err == nil {
		defer f.Close()
		data, err := io.ReadAll(f)
		if err == nil {
			if len(data) > 0 {
				return handle(data)
			} else {
				return errors.New("empty file")
			}
		} else {
			return err
		}
	} else {
		return err
	}
}

// idiomatic: guard clauses, flat structure
func process(path string) error {
	f, err := os.Open(path)
	if err != nil {
		return fmt.Errorf("open %s: %w", path, err)
	}
	defer f.Close()

	data, err := io.ReadAll(f)
	if err != nil {
		return fmt.Errorf("read %s: %w", path, err)
	}
	if len(data) == 0 {
		return fmt.Errorf("%s: file is empty", path)
	}
	return handle(data)
}
```

- **Make the zero value useful.** `sync.Mutex`, `bytes.Buffer`, and `strings.Builder` work immediately. Design your types the same way, so callers need no constructor for simple cases.
- **Use constructors named `NewX`** when setup is needed, and return the concrete type.
- **Accept interfaces, return structs** (Chapter 7).
- **Keep interfaces small**, and define them where they are used.
- **Prefer composition and embedding** to deep hierarchies, with the caveat that embedding exports the embedded type's methods.
- **Avoid package-level mutable state.** Globals make code hard to test and unsafe under concurrency. Pass dependencies explicitly through struct fields or constructor arguments.
- **Pass `context.Context` as the first parameter** for anything that blocks or does I/O.
- **Do not use `panic` for normal errors.**
- **Do not ignore errors silently.** If you really mean to, write `_ = f.Close()` and say why.
- **Comments explain why, not what.** Document every exported name with a sentence starting with its name.
- **Avoid premature abstraction.** Write the concrete code, then extract an interface or generic when you have two real uses. A little copying is better than the wrong abstraction.

### Designing packages

A good package has one clear purpose, a small exported surface, and a name that makes call sites read well.

- Group by **what the code is about** (`order`, `payment`, `storage`), not by technical kind (`models`, `controllers`, `helpers`).
- Hide details in `internal/` until you intend to support them publicly.
- Avoid import cycles by keeping dependencies one-directional: high-level packages depend on low-level ones, or on interfaces they define themselves.
- Use **package-level documentation** (`doc.go`) and runnable `Example` functions.

### A sensible application structure

For a typical service, three layers are enough:

```
cmd/shopd/main.go       # wiring: read config, build dependencies, start server
internal/
  order/                # domain types and business rules (no HTTP, no SQL)
  storage/              # database access implementing interfaces that order defines
  httpapi/              # handlers, routing, JSON conversion, middleware
```

`main` creates the real store, passes it into the service, passes the service into the HTTP layer, and starts the server. Every dependency flows in through constructors, so tests build the same graph with fakes. Resist heavy frameworks and "clean architecture" templates with many layers until your problem demands them. Start with a flat package and split when it hurts.

### Designing APIs for others

- **Small surface:** every exported name is a promise you have to keep.
- **Hard to misuse:** use types (`type UserID int64`) instead of bare ints, return errors instead of panicking, and give safe defaults.
- **Context and cancellation** for blocking calls.
- **Synchronous by default.** Let callers add concurrency (Chapter 18).
- **Document concurrency:** state clearly whether a type is safe for concurrent use.
- **Evolve compatibly:** add methods and fields, never change meaning. Use the functional options pattern (Chapter 5) for configuration that will grow. Deprecate with a `// Deprecated:` comment before removing anything.
- **Return errors callers can act on**: sentinels or types for conditions they must distinguish (Chapter 9).

### A code review checklist

1. Is the code formatted, vetted, and linted?
2. Are all errors handled or deliberately ignored with a reason?
3. Are errors wrapped with useful context and `%w`?
4. Does every goroutine have an owner, a stop condition, and error handling?
5. Are shared variables protected, and does `-race` pass?
6. Are there timeouts on every network or I/O call?
7. Are resources closed (files, bodies, rows, listeners)?
8. Are inputs validated and bounded?
9. Are names clear, and do exported names have doc comments?
10. Do the tests cover the edge cases and error paths?
11. Is any abstraction speculative?
12. Would a newcomer understand this in five minutes?

### Anti-patterns to avoid
- **Goroutine leaks** from unbounded goroutines or missing cancellation.
- **`time.Sleep` for synchronization.**
- **Returning interfaces** from constructors "for flexibility".
- **Giant interfaces** with ten methods.
- **Packages named `util`, `common`, `base`, or `helpers`.**
- **`init()` with side effects**, and global singletons.
- **Using `interface{}` or `any` as a catch-all** when a concrete type or generic would do.
- **Reflection-heavy designs** where plain code works.
- **Deep nesting** instead of early returns.
- **Shadowed `err`** hiding failures (Chapter 4).
- **Copying a struct that contains a mutex.**
- **Logging and returning the same error.**
- **Mocking everything**, so tests prove only that the mocks work.
- **Optimizing before measuring.**

### Go proverbs worth remembering
- Clear is better than clever.
- A little copying is better than a little dependency.
- The bigger the interface, the weaker the abstraction.
- Make the zero value useful.
- Errors are values: program with them.
- Don't just check errors, handle them gracefully.
- Concurrency is not parallelism.
- Channels orchestrate, mutexes serialize.
- Don't panic.
- Documentation is for users.

### Refactoring habits
- Make the change easy, then make the easy change. Move code under tests first.
- Prefer small commits that keep tests green.
- Delete dead code and unused parameters.
- Read the standard library for style. Packages like `bufio`, `net/http`, `sort`, `strings`, and `errors` are small masterclasses.

### Common mistakes
- Copying designs from Java or Python (deep inheritance, factories, getters and setters).
- Creating an interface for every struct "in case we need a mock".
- Splitting code into many tiny packages too early.
- Fighting the language instead of using its grain.

### Best practices
- Read other people's good Go code every week.
- Run formatters and linters in your editor.
- Keep functions short and focused, and types small.
- Write the README and examples as you write the code.

### Exercises
1. [easy] Take any function with three levels of nesting and flatten it with guard clauses.
2. [easy] Rename ten identifiers in some old code to follow the naming rules above.
3. [medium] Review a small open source Go package using the checklist, and write five concrete suggestions.
4. [medium] Replace a global variable in one of your programs with an injected dependency, and show how it simplifies a test.
5. [hard] Split a 500-line `main.go` into `cmd/` and `internal/` packages with one-directional dependencies.
6. [hard] Design the public API (types, functions, errors, options) of an HTTP client library for a service you use, in a single page, before writing any code.

### Mini challenge
Choose one project from earlier chapters (for example the URL shortener) and perform a **full idiomatic review**: the checklist, a list of anti-patterns found, fixes applied, and before and after metrics (lines of code, test coverage, number of exported names).

### Go deeper
Learning Go chapters 1, 7, 10, and 13 (the idioms run through the whole book); Go Cookbook chapters 1 to 3.

***
# Part VI: Modern Go and the Ecosystem

The six source books describe Go up to about version 1.22. Go keeps shipping every six months (February and August), and the language and standard library have grown since then. This part starts with a tour of what changed, then moves to the most useful third-party modules.

## Chapter 37: Modern Go: Versions 1.21 to 1.27

[Back to the table of contents](#table-of-contents)

### What you will learn
- Which features arrived in each release
- Iterators and range-over-function loops
- New language features: `new(expr)` and generic methods
- Testing, tooling, runtime, and security improvements
- How to modernize an existing codebase safely

### Start here: how Go changes over time, and iterators from scratch

#### Go keeps growing, carefully

Go is released twice a year, in February and August. Versions are numbered `1.21`, `1.22`, and so on (the first `1` has stayed the same since 2012). Go makes a strong promise: **programs written for Go 1 keep working with later Go 1.x versions.** New releases add features, but they almost never break old code. That is why a tutorial from years ago usually still runs.

Some words you will see in release notes:
- **Release notes:** the official list of what changed in a version. Find them at `go.dev/doc/go1.N` (replace N with the number). They are short and well written.
- **Experimental:** a feature that is available but may still change. Do not depend on it in important code.
- **Deprecated:** still works, but you are encouraged to stop using it.
- **The `go` line in `go.mod`:** it states the minimum Go version your project needs (Chapter 1). Some new language behaviors turn on only when this line is high enough, so upgrading it is a deliberate step.
- **Toolchain:** the set of programs (compiler, formatter, and so on) that come with a Go version.

The simplest way to stay current as a beginner: install the latest Go, and when you create a module with `go mod init`, you automatically get a recent version. When you upgrade an older project, read the release notes of each version you skip, run `go vet` and your tests, and fix what they report.

#### Iteration: visiting items one at a time

**Iteration** means going through a collection one item at a time. You have done it with `for ... range` over slices, maps, and strings. Since Go 1.23, you can also `range` over your own **iterator**: a function that produces values one after another.

To understand how, you first need the idea of a **callback**: a function that you hand to another function, so that it can call yours later. Consider this:

```go
func countdownCallback(n int, visit func(int)) {
	for i := n; i > 0; i-- {
		visit(i) // call the function we were given, once per number
	}
}
```

You use it like this: `countdownCallback(3, func(v int) { fmt.Println(v) })`. It works, but it has two limitations: you cannot use `break` to stop early, and it does not look like a normal loop.

The Go 1.23 solution keeps the callback but makes `range` do the plumbing. The callback is named **`yield`**, and it returns a `bool`: `true` means "keep going", `false` means "the loop wants to stop". An iterator is a function that receives `yield` and calls it for each value, and **must stop as soon as `yield` returns false**:

```go
package main

import (
	"fmt"
	"iter"
)

func countdownCallback(n int, visit func(int)) {
	for i := n; i > 0; i-- {
		visit(i)
	}
}

// countdown returns an iterator: a function that accepts yield and calls it per value.
func countdown(n int) iter.Seq[int] { // iter.Seq[int] means "a sequence of ints"
	return func(yield func(int) bool) {
		for i := n; i > 0; i-- {
			if !yield(i) { // the loop body asked to stop (for example with break)
				return
			}
		}
	}
}

func main() {
	countdownCallback(3, func(v int) { fmt.Println("callback:", v) })

	for v := range countdown(3) { // looks like a normal loop!
		fmt.Println("range:", v)
	}

	for v := range countdown(10) {
		if v < 8 {
			break // makes yield return false, so countdown stops
		}
		fmt.Println("early stop:", v)
	}
}
```

Output:

```
callback: 3
callback: 2
callback: 1
range: 3
range: 2
range: 1
early stop: 10
early stop: 9
early stop: 8
```

**Why iterators?** They are **lazy**: they produce each value only when the loop asks for it. You can describe a huge or even endless sequence without building a giant slice in memory. Many standard library functions now return iterators: `maps.Keys(m)`, `slices.Values(s)`, `strings.SplitSeq(text, ",")`, and `slices.Collect(...)` turns an iterator back into a slice.

#### The other additions, in one sentence each (details in the chapter)
- `new(expr)` (Go 1.26): create a pointer to a value in one step, e.g. `new(30)` gives a `*int` pointing to 30. Handy for optional fields.
- `errors.AsType[T]` (Go 1.26): a type-safe way to ask "is there an error of this type in the chain?" (builds on Chapter 9).
- **Generic methods** (Go 1.27): methods that have their own type parameters (builds on Chapter 8).
- `sync.WaitGroup.Go` (Go 1.25): starts a goroutine and does the counting for you (builds on Chapter 20).
- `testing/synctest`: tests that use a fake clock, so a ten-minute timeout is tested in a blink (builds on Chapters 23 and 34).
- `os.Root`: file access confined to one folder, to block path tricks.
- `encoding/json/v2`: a new, stricter and faster JSON package (builds on Chapter 13).
- `go fix`: a tool that rewrites old-style code into modern style automatically.

### How Go versions work

- A new major release (1.N) appears every six months. The Go project supports the **two most recent** releases with security fixes, so plan to upgrade at least yearly.
- The **Go 1 compatibility promise** means your old code keeps compiling. New behavior that could change results is usually tied to the `go` line in `go.mod`, so upgrading the toolchain does not silently change your program, but raising the `go` line may.
- `GODEBUG` settings let you turn a changed behavior back to its old form for a while. Eventually the old setting is removed.
- Release notes live at `go.dev/doc/go1.N`. Read them for every release you adopt.

At the time of writing (December 2026) the newest release is **Go 1.27**, published in August 2026. The details below for Go 1.26 and 1.27 come from their official release notes.

### Go 1.21 (August 2023): the foundation

- Built-in functions `min`, `max`, and `clear` (clear empties a map or zeroes a slice).
- New standard packages `slices`, `maps`, and `cmp`, and structured logging with `log/slog` (Chapter 15).
- `sync.OnceFunc`, `OnceValue`, and `OnceValues`. `context.WithoutCancel` and `context.AfterFunc`.
- **Toolchain management:** the `go` command can download the toolchain a module needs.
- Profile-guided optimization became generally available (Chapter 35).
- `panic(nil)` now panics with a `*runtime.PanicNilError`.

### Go 1.22 (February 2024)

- **Per-iteration loop variables** (Chapter 4) and **range over integers**: `for i := range 10`.
- **Enhanced `ServeMux`** patterns with methods and wildcards (Chapter 31).
- `math/rand/v2`, `slices.Concat`, `cmp.Or`, `sql.Null[T]`.

### Go 1.23 (August 2024): iterators

The headline feature is **range over function**: `for` can loop over a function that produces values. This standardizes how collections and streams are iterated.

An iterator is a function that receives a `yield` callback. The types come from the `iter` package: `iter.Seq[V]` yields single values, `iter.Seq2[K, V]` yields pairs.

```go
package main

import (
	"fmt"
	"iter"
	"maps"
	"slices"
	"strings"
)

// Countdown is an iterator: a function that calls yield for each value.
func Countdown(n int) iter.Seq[int] {
	return func(yield func(int) bool) {
		for i := n; i > 0; i-- {
			if !yield(i) {
				return // the loop body executed break: stop producing
			}
		}
	}
}

func Filter[T any](seq iter.Seq[T], keep func(T) bool) iter.Seq[T] {
	return func(yield func(T) bool) {
		for v := range seq {
			if keep(v) && !yield(v) {
				return
			}
		}
	}
}

func Map[T, U any](seq iter.Seq[T], f func(T) U) iter.Seq[U] {
	return func(yield func(U) bool) {
		for v := range seq {
			if !yield(f(v)) {
				return
			}
		}
	}
}

func main() {
	for n := range Countdown(3) {
		fmt.Print(n, " ")
	}
	fmt.Println() // 3 2 1

	evens := Filter(Countdown(10), func(n int) bool { return n%2 == 0 })
	squares := Map(evens, func(n int) int { return n * n })
	fmt.Println(slices.Collect(squares)) // [100 64 36 16 4]

	m := map[string]int{"b": 2, "a": 1, "c": 3}
	fmt.Println(slices.Sorted(maps.Keys(m))) // [a b c]

	for part := range strings.SplitSeq("a,b,c", ",") {
		fmt.Print(part, ";")
	}
	fmt.Println()

	// iter.Pull converts a push-style iterator into a pull-style next function
	next, stop := iter.Pull(Countdown(3))
	defer stop()
	a, _ := next()
	b, _ := next()
	fmt.Println(a, b) // 3 2

	for chunk := range slices.Chunk([]int{1, 2, 3, 4, 5}, 2) {
		fmt.Print(chunk)
	}
	fmt.Println() // [1 2][3 4][5]
}
```

Key points:
- The compiler turns the body of the `for` loop into the `yield` function. A `break` makes `yield` return `false`, so the iterator **must stop** when `yield` returns false. Ignoring that is a bug that panics.
- Iterators are **lazy**: nothing runs until a loop pulls values. They compose without building intermediate slices.
- The `slices` and `maps` packages gained iterator functions: `slices.All`, `slices.Values`, `slices.Collect`, `slices.Sorted`, `slices.Chunk`, `maps.Keys`, `maps.Values`, `maps.All`, `maps.Collect`. This is why `slices.Sorted(maps.Keys(m))` is the new idiom for sorted keys (Chapter 3).
- Use `iter.Pull` when you need to advance two iterators in step or want a classic `next()` call. Always call `stop`.
- Iterators run on the caller's goroutine. They are not concurrent by themselves.

Also in Go 1.23:
- **Timers and tickers** are garbage collected even when not stopped, and their channels are unbuffered, so no stale values appear after `Stop` or `Reset` (Chapter 24). In Go 1.27 the old behavior setting has been removed entirely.
- The `unique` package canonicalizes ("interns") values so equal values share one copy.
- `structs.HostLayout` marks structs whose layout must match the host platform, for interoperability.

### Go 1.24 (February 2025)

- **Generic type aliases** are fully supported.
- A new built-in **map implementation based on Swiss tables** makes many map operations faster and uses less memory, with no code changes.
- **`os.Root`**: file operations confined to a directory tree. They refuse `..` escapes and symlinks that point outside, which blocks a whole class of path traversal bugs.
- **`testing.B.Loop`**: a cleaner benchmark loop, and `testing.T.Context` and `T.Chdir`.
- **`tool` directives in `go.mod`**: track developer tools (linters, generators) as part of the module with `go get -tool`, and run them with `go tool name`, so everyone uses the same versions.
- The JSON `omitzero` struct tag option omits fields that are the zero value of their type, which finally handles `time.Time` properly.
- `strings.Lines`, `strings.SplitSeq`, `strings.FieldsSeq`, and `bytes` equivalents return iterators.
- `weak` pointers and `runtime.AddCleanup` (a better replacement for finalizers).
- FIPS 140-3 compliance work in the cryptography packages.

### Go 1.25 (August 2025)

- **`testing/synctest`** became stable: tests of concurrent and time-dependent code run in a "bubble" with a fake clock.
- **`sync.WaitGroup.Go(f)`**: starts a goroutine and does the `Add` and `Done` bookkeeping for you.
- **Container-aware `GOMAXPROCS`**: on Linux, the runtime respects the container's CPU limit instead of the host core count, and adjusts if limits change. This removes a common cause of throttling in Kubernetes.
- Experimental **Green Tea garbage collector** and an experimental **`encoding/json/v2`** (behind `GOEXPERIMENT` flags), and a runtime **flight recorder** that keeps a rolling in-memory execution trace so you can capture the seconds before a problem.
- New `go vet` checks, including one that finds misuse of `WaitGroup.Add`.
- `net/http.CrossOriginProtection` helps defend against cross-site request forgery.

### Go 1.26 (February 2026)

- **`new` accepts an expression**: `new(30)` creates an `*int` pointing to 30. This is handy for optional fields that use pointers (JSON, protobuf).
- Generic types may now **refer to themselves in their type parameter lists**, enabling constraints such as "a type that can add itself to another of its own type".
- **`errors.AsType[T]`**: a generic, type-safe, faster version of `errors.As`.
- The **Green Tea garbage collector is on by default**, with the release notes expecting a 10 to 40 percent reduction in GC overhead for programs that lean heavily on the collector.
- **`go fix` was rebuilt** into the home of **modernizers**: it rewrites old idioms to current ones.
- `go mod init` now writes a `go` line one release behind the toolchain, to encourage compatibility with supported versions.
- An experimental **goroutine leak profile** (`GOEXPERIMENT=goroutineleakprofile`).
- Faster `io.ReadAll`, faster cgo calls, `slog.NewMultiHandler`, new `reflect` iterator methods (`Type.Fields`, `Value.Methods`, and others), `testing.T.ArtifactDir` for test output files, `signal.NotifyContext` reporting which signal arrived as the cancellation cause, and `B.Loop` that no longer blocks inlining.
- Post-quantum hybrid key exchanges are enabled by default in TLS, and a new `crypto/hpke` package.
- `ServeMux` trailing-slash redirects now use status 307.

```go
package main

import (
	"errors"
	"fmt"
	"io/fs"
	"os"
)

type Person struct {
	Name string
	Age  *int // nil means unknown
}

type NotFoundError struct{ Key string }

func (e *NotFoundError) Error() string { return "not found: " + e.Key }

func find(key string) error {
	return fmt.Errorf("lookup failed: %w", &NotFoundError{Key: key})
}

func main() {
	p := Person{Name: "Ana", Age: new(30)} // new with an expression (Go 1.26)
	fmt.Println(p.Name, *p.Age)

	err := find("user:7")
	if nf, ok := errors.AsType[*NotFoundError](err); ok { // no pointer-to-pointer dance
		fmt.Println("missing key:", nf.Key)
	}
	_, err = os.Open("definitely-missing.txt")
	_, isPathErr := errors.AsType[*fs.PathError](err)
	fmt.Println(isPathErr) // true
}
```

### Go 1.27 (August 2026)

- **Generic methods:** a method may now declare its own type parameters. Before, such helpers had to be package-level functions.

```go
// note: needs Go 1.27
type Set[T comparable] map[T]struct{}

// Map is a generic method: it has its own type parameter U besides the receiver's T.
func (s Set[T]) Map[U comparable](f func(T) U) Set[U] {
	out := make(Set[U], len(s))
	for v := range s {
		out[f(v)] = struct{}{}
	}
	return out
}
```

Interface methods still cannot declare type parameters, and a generic method cannot satisfy an interface method.
- **Function type inference** is generalized, and struct literal keys may be any valid field selector for the type.
- **`encoding/json/v2` and `encoding/json/jsontext`** are now standard packages, and `encoding/json` itself is backed by the v2 engine, with the same behavior but notably faster unmarshaling. v2 has stricter defaults (it rejects invalid UTF-8 and duplicate object member names) and takes options for marshal and unmarshal behavior. Set `GOEXPERIMENT=nojsonv2` at build time to fall back to the old implementation if you hit a compatibility problem.

```go
// note: needs Go 1.27 (or GOEXPERIMENT=jsonv2 on Go 1.25 and 1.26)
package main

import (
	"fmt"

	jsonv2 "encoding/json/v2"
)

type User struct {
	Name  string `json:"name"`
	Email string `json:"email,omitzero"`
}

func main() {
	b, err := jsonv2.Marshal(User{Name: "Ana"})
	fmt.Println(string(b), err) // {"name":"Ana"} <nil>

	var u User
	err = jsonv2.Unmarshal([]byte(`{"name":"Bo","name":"Cy"}`), &u)
	fmt.Println(err != nil) // true: duplicate names are rejected
}
```

- The **goroutine leak profile** (`goroutineleak`) is generally available in `runtime/pprof` and at the `/debug/pprof/goroutineleak` endpoint (Chapter 27). It finds goroutines blocked on a channel, mutex, or condition that nothing reachable can ever release. It misses leaks that hang off global variables, so it complements `goleak` rather than replacing it.
- Faster allocation of small objects, and faster `compress/flate`.
- `go test` now runs the **`stdversion` vet check** by default, which reports use of standard library symbols that are too new for the Go version declared in your `go.mod`.
- `go doc` accepts `package@version` and can list examples with `-ex`.
- New `go fix` modernizers, and `go mod tidy` merges duplicate `require` blocks for modules declaring `go 1.27`.
- A **`uuid` package** in the standard library, `strings.CutLast` and `bytes.CutLast`, `url.URL.Clone`, a `Divide` method on `big.Int`, and a generic `N` method on `rand.Rand`.
- Post-quantum signatures: the new `crypto/mldsa` package (ML-DSA, FIPS 204), supported in X.509 and TLS 1.3.
- HTTP: the HTTP/2 server honors client priority signals, `Response.Body` on HTTP/1 drains a limited amount of unread data when closed so connections can be reused, and `Server.MaxHeaderValueCount` limits header values.
- `testing/synctest.Sleep`, and `httptest.NewTestServer` for HTTP tests inside a synctest bubble.
- The `vet` printf check now reports `fmt.Errorf("...: %w", p)` when `p` is a pointer to a type that itself implements `error`, which is usually a latent bug.
- Experimental portable SIMD (`GOEXPERIMENT=simd`), Unicode 17 support, and macOS 13 or later required.

### Test with a fake clock: testing/synctest

Concurrent code with timeouts is slow and flaky to test with real time. Inside a `synctest` **bubble**, goroutines run on a fake clock that jumps forward instantly whenever every goroutine in the bubble is blocked, so a ten-minute timeout takes microseconds and is fully deterministic.

```go
// file: modern/modern_test.go
package modern

import (
	"sync"
	"testing"
	"testing/synctest"
	"time"
)

func TestFakeClock(t *testing.T) {
	synctest.Test(t, func(t *testing.T) {
		start := time.Now()
		done := make(chan struct{})
		go func() {
			time.Sleep(10 * time.Minute)
			close(done)
		}()
		select {
		case <-done:
			t.Fatal("finished too early")
		case <-time.After(5 * time.Minute):
		}
		if got := time.Since(start); got != 5*time.Minute {
			t.Fatalf("elapsed %v, want 5m", got)
		}
		<-done // fake time jumps ahead instantly
	})
}

func TestContext(t *testing.T) {
	ctx := t.Context() // cancelled just before cleanup functions run
	var wg sync.WaitGroup
	wg.Go(func() { <-ctx.Done() })
	t.Cleanup(wg.Wait)
}

func BenchmarkLoop(b *testing.B) {
	for b.Loop() { // the modern benchmark loop
		_ = fib(20)
	}
}

func fib(n int) int {
	if n < 2 {
		return n
	}
	return fib(n-1) + fib(n-2)
}
```

The test sleeps for ten fake minutes and finishes in milliseconds of real time. `synctest.Wait()` blocks until every other goroutine in the bubble is durably blocked, which lets you assert on the state "after everything settled". Bubbles have rules: goroutines blocked on real I/O outside the bubble are not "durably blocked", so use in-memory fakes (`net.Pipe`, or `httptest.NewTestServer` in Go 1.27) inside bubbles.

### Several features working together

```go
package main

import (
	"encoding/json"
	"fmt"
	"os"
	"path/filepath"
	"strings"
	"sync"
	"time"
)

type Event struct {
	Name    string    `json:"name"`
	When    time.Time `json:"when,omitzero"` // omitted when it is the zero time
	Retries int       `json:"retries,omitzero"`
}

func main() {
	b, _ := json.Marshal(Event{Name: "boot"})
	fmt.Println(string(b)) // {"name":"boot"}

	// sync.WaitGroup.Go: no Add and Done bookkeeping
	results := make([]int, 5)
	var wg sync.WaitGroup
	for i := range 5 {
		wg.Go(func() { results[i] = i * i })
	}
	wg.Wait()
	fmt.Println(results) // [0 1 4 9 16]

	// os.Root: file access confined to one directory
	dir, _ := os.MkdirTemp("", "root")
	defer os.RemoveAll(dir)
	os.WriteFile(filepath.Join(dir, "ok.txt"), []byte("hello"), 0o644)

	root, err := os.OpenRoot(dir)
	if err != nil {
		panic(err)
	}
	defer root.Close()

	f, err := root.Open("ok.txt")
	fmt.Println("inside ok:", err == nil)
	if f != nil {
		f.Close()
	}
	_, err = root.Open("../escape.txt")
	fmt.Println("escape blocked:", err != nil)

	// strings.Lines: iterate lines without building a slice
	for line := range strings.Lines("one\ntwo\n") {
		fmt.Printf("%q ", line)
	}
	fmt.Println()
}
```

### Modernizing your code with `go fix`

`go fix` (rebuilt in Go 1.26) applies **modernizers**: automated, behavior-preserving rewrites to current idioms. Preview first with `-diff`, then apply:

```
go fix -diff ./...
go fix ./...
```

On a small file written in the old style, the Go 1.26 tool proposed these changes:

| Before | After |
|:-|:-|
| `for _, x := range xs { if x == want { return true } }; return false` | `return slices.Contains(xs, want)` |
| `func describe(v interface{})` | `func describe(v any)` |
| `for i := 0; i < 3; i++ { ... }` | `for i := range 3 { ... }` |
| `wg.Add(1); go func() { defer wg.Done(); ... }()` | `wg.Go(func() { ... })` |
| `for _, p := range strings.Split(s, ",") { ... }` | `for p := range strings.SplitSeq(s, ",") { ... }` |

These rewrites are applied to the code only when the module's `go` line allows the newer features, so raise the `go` directive first. Commit before running it, review the diff, and run your tests.

### An upgrade checklist

1. Read the release notes for each release between your version and the target.
2. Update the toolchain, then `go.mod`'s `go` line (`go get go@1.27.0`), then run `go mod tidy`.
3. Run `go vet ./...`, `go test -race ./...`, and `govulncheck ./...`.
4. Look for behavior changes tied to the `go` line: loop variables (1.22), timers (1.23), and so on. The `GODEBUG` documentation lists every one.
5. Run `go fix -diff ./...` and apply what you agree with.
6. Update CI images, linters, and editor tooling.
7. Benchmark critical paths. Recent releases (Swiss maps, Green Tea GC, faster allocation) often improve performance without code changes, but measure.

### Common mistakes
- Using a feature newer than the `go` line in `go.mod` (the compiler or the vet check will complain, which is what you want).
- Writing an iterator that ignores the result of `yield`.
- Raising the `go` line and forgetting that it changes loop and timer semantics.
- Treating experimental packages (`simd`, `runtime/secret`) as stable.
- Staying on an unsupported Go release.

### Best practices
- Upgrade at least once a year, and prefer the latest release for new services.
- Use modern idioms (`range` over integers, `slices` and `maps`, `errors.AsType`, `wg.Go`), but write the version requirement in the README of libraries you publish.
- Use `synctest` for tests involving time.
- Keep a short "what we adopted" note in your repository for each upgrade.

### Exercises
1. [easy] Write an iterator `Fibonacci(n int) iter.Seq[int]` and print its values with `range`.
2. [easy] Replace three old-style loops in some code of yours with `range` over an integer.
3. [medium] Write `Zip[A, B any](a iter.Seq[A], b iter.Seq[B]) iter.Seq2[A, B]` using `iter.Pull`.
4. [medium] Run `go fix -diff ./...` on a project and categorize each suggested change.
5. [hard] Write a `synctest` test for a retry function with exponential backoff, asserting the exact fake time between attempts.
6. [hard] Build a small iterator library (`Take`, `Skip`, `Zip`, `Chunk`, `Reduce`) with tests, and benchmark it against slice-based versions.

### Mini challenge
Take the web API from Chapter 31 and **modernize** it: upgrade the `go` line, run `go fix`, replace manual `WaitGroup` code with `wg.Go`, switch tests of timeouts to `synctest`, and write a short report of what changed in lines of code and benchmark results.

### Go deeper
The official release notes for each version (`go.dev/doc/go1.21` through `go.dev/doc/go1.27`) are the primary source and are short. This chapter goes beyond the six source books, which stop at about Go 1.22.

***
## Chapter 38: Building Command-Line Tools with Cobra and Viper

[Back to the table of contents](#table-of-contents)

### What you will learn
- When the standard `flag` package is enough and when to use Cobra
- Commands, subcommands, arguments, and flags in Cobra
- Layering configuration with Viper: defaults, files, environment, and flags
- Testing a command-line tool without touching the real terminal

### Start here: command-line programs and their configuration

#### What is a CLI?

A **CLI** (command-line interface) program is one you run by typing its name in the terminal, followed by arguments, such as `git commit -m "fix bug"`. Such programs are popular for developers and servers because they are scriptable (a program can run another program), fast to build, and easy to combine.

#### The pieces of a command line

Take `git commit -m "fix bug"`:
- `git` is the **program**.
- `commit` is a **subcommand**: a program can offer several actions (`git add`, `git push`, `git log`).
- `-m "fix bug"` is a **flag** (also called an **option**) with a value. Flags are named settings that usually start with a dash. Many have a **short** form (one dash and one letter, like `-m`) and a **long** form (two dashes followed by a whole word, such as the word message after two dashes).
- Anything left over is a plain **argument**, such as a file name.

The standard `flag` package (Chapter 14) handles flags for simple programs. It does not support subcommands well and its help is basic. **Cobra** is the most popular Go library for real command-line tools. It is used by tools like Kubernetes' `kubectl`, Hugo, and the GitHub CLI. It gives you subcommands, flags attached to the right command, automatic help text, wrong-argument errors, and shell auto-completion.

#### A small Cobra program

```go
package main

import (
	"fmt"
	"os"
	"strings"

	"github.com/spf13/cobra"
)

func main() {
	var shout bool

	root := &cobra.Command{Use: "greeter", Short: "Greets people"}

	hello := &cobra.Command{
		Use:   "hello NAME",
		Short: "Say hello to NAME",
		Args:  cobra.ExactArgs(1), // exactly one argument is required
		RunE: func(cmd *cobra.Command, args []string) error {
			msg := "Hello, " + args[0] + "!"
			if shout {
				msg = strings.ToUpper(msg)
			}
			fmt.Fprintln(cmd.OutOrStdout(), msg)
			return nil
		},
	}
	hello.Flags().BoolVarP(&shout, "shout", "s", false, "use capital letters")
	root.AddCommand(hello)

	if err := root.Execute(); err != nil {
		os.Exit(1)
	}
}
```

What each part does:
- A `cobra.Command` is a struct (Chapter 3). **`Use`** is the command's name and usage, **`Short`** its one-line description, **`Args`** a rule about arguments, and **`RunE`** the function that runs. It returns an `error`, so failures flow back to `main`.
- `AddCommand` attaches a subcommand to its parent. This builds a **tree** of commands.
- `BoolVarP(&shout, "shout", "s", false, "...")` defines a flag: it stores into the variable `shout`, has the long name `shout` and the short name `s`, a default of `false`, and help text. (The P stands for "with a short name".)

Trying it:

| You type | What happens |
|:-|:-|
| `greeter hello Ana` | prints `Hello, Ana!` |
| `greeter hello Ana -s` | prints `HELLO, ANA!` |
| `greeter hello` | prints `Error: accepts 1 arg(s), received 0` and the usage help, and exits with code 1 |
| `greeter help` | lists the available commands |

You did not write any of the error handling or help text: Cobra generated it.

#### Configuration: where do settings come from?

A real tool has many settings (server address, log level, credentials). They can come from several places:

1. **Defaults** written in the code.
2. A **configuration file**, so that users do not retype settings each time.
3. **Environment variables** (Chapter 14), handy for containers and secrets.
4. **Flags** typed on the command line.

A common convention: more specific beats more general, so **flags override environment variables, which override the config file, which overrides defaults**. **Viper** is a Go library that merges all of these in that order for you.

**Configuration file formats.** You will meet three:
- **JSON**, which you know from Chapter 13.
- **YAML**: a human-friendly format that uses indentation (spaces, never tabs) for structure. Lines of `key: value`, with dashes for list items. Comments start with `#`.
- **TOML**: another friendly format with `key = "value"` lines and `[section]` headers.

The same settings in YAML:

```yaml
host: localhost
port: 8080
debug: true
allowed_users:
  - ana
  - bo
database:
  name: shop
  timeout: 5s
```

The words **parse** (read and understand a format) and **unmarshal** (copy the parsed data into your Go struct) apply here too.

#### Good command-line manners
- Print normal results to **stdout** and errors to **stderr** (Chapter 13).
- Exit with code **0** for success and non-zero for failure (Chapter 14).
- Give helpful messages when arguments are wrong.
- Never print secrets.

### A note on third-party modules

Everything before this chapter used only the standard library. From here on, the book uses third-party modules. Library APIs change, so always check `pkg.go.dev` for the version you install, and pin versions in `go.mod`. The complete programs for Cobra, Viper, the Charm libraries, and several others in Chapters 38 to 44 were compiled, vetted, and run against the current sources of those libraries while this book was written. Fragments shown without a `main` function (for example the pgx, sqlc, GORM, Redis, gRPC, Gin, and colly snippets) use stable, well-known APIs but were not compiled, so check them against the version you install.

### Standard flag or Cobra?

The `flag` package (Chapter 14) is perfect for a tool with a handful of flags. Reach for Cobra when you need:
- **subcommands** like `tool add`, `tool list`, `tool serve`,
- flags that belong to one command, and flags shared by a whole tree of commands,
- generated help text, usage errors, and shell completion,
- a familiar feel (the `kubectl`, `hugo`, and GitHub `gh` tools are built with Cobra).

Alternatives worth knowing: `urfave/cli`, `kong` (struct-tag based), and `ff`. The ideas below carry over.

### Installing

```
go get github.com/spf13/cobra@latest
```

There is also a generator, `cobra-cli`, installed with `go install github.com/spf13/cobra-cli@latest`. It scaffolds a project (`cobra-cli init`) and new commands (`cobra-cli add serve`). It is handy to learn the layout, but many teams prefer writing the few files by hand.

### Project layout

```
gtool/
  go.mod
  main.go            # tiny: calls cmd.Execute()
  cmd/
    root.go          # the root command and shared flags
    greet.go         # one file per subcommand
    sum.go
```

For the examples in this book everything fits in one `main.go` so you can run it quickly. The structure is the same.

### Commands

A `cobra.Command` is a plain struct. The fields you use most:

- `Use`: the command name followed by argument hints, such as `greet NAME`.
- `Short` and `Long`: help text. `Example` shows usage samples.
- `Args`: argument validation. Built-ins include `cobra.NoArgs`, `cobra.ExactArgs(n)`, `cobra.MinimumNArgs(n)`, `cobra.MaximumNArgs(n)`, and `cobra.RangeArgs(min, max)`.
- `RunE`: the function to run. It returns an `error`. Prefer it over `Run`, so errors flow to one place.
- `PersistentPreRunE`, `PreRunE`, `PostRunE`: hooks that run before and after.
- `SilenceUsage` and `SilenceErrors`: stop Cobra from printing the usage text and the error itself, so your `main` controls the output.
- `Version`: adds a version flag automatically.
- `Aliases`, `Hidden`, `Deprecated`: for evolving a tool without breaking users.

### Flags

Cobra's flag library, `pflag`, supports the familiar short (`-v`) and long forms, and also grouped short flags (`-abc`). Every flag has a long name written with two leading hyphens, and many also have a one-letter shorthand. In this book's examples we use the shorthand forms.

- **Local flags** belong to one command: `cmd.Flags()`.
- **Persistent flags** are inherited by every subcommand below: `cmd.PersistentFlags()`.
- Helpers: `BoolVarP`, `StringVarP`, `IntVarP`, `DurationVarP`, `StringSliceVarP`, and more. The `P` means "with a shorthand letter".
- `cmd.MarkFlagRequired("name")` makes a flag mandatory.
- `cmd.MarkFlagsMutuallyExclusive(...)` and `cmd.MarkFlagsRequiredTogether(...)` express rules between flags.
- `cmd.Flags().Changed("name")` tells you whether the user set a flag, which is different from its value being non-zero.

### A complete example

This tool has a root command, a persistent verbose flag, and two subcommands. Notice the style: commands are built by functions, not by package-level variables, so tests can create fresh copies.

```go
package main

import (
	"fmt"
	"os"
	"strconv"
	"strings"

	"github.com/spf13/cobra"
)

func newRootCmd() *cobra.Command {
	var verbose bool

	root := &cobra.Command{
		Use:           "gtool",
		Short:         "A small demonstration tool",
		Version:       "0.1.0",
		SilenceUsage:  true, // do not dump usage for ordinary runtime errors
		SilenceErrors: true, // main prints errors itself
	}
	root.PersistentFlags().BoolVarP(&verbose, "verbose", "v", false, "print extra detail")

	root.AddCommand(newGreetCmd(&verbose), newSumCmd())
	return root
}

func newGreetCmd(verbose *bool) *cobra.Command {
	var shout bool
	var times int

	cmd := &cobra.Command{
		Use:   "greet NAME",
		Short: "Greet someone",
		Args:  cobra.ExactArgs(1),
		RunE: func(cmd *cobra.Command, args []string) error {
			if times < 1 {
				return fmt.Errorf("times must be at least 1, got %d", times)
			}
			msg := "Hello, " + args[0] + "!"
			if shout {
				msg = strings.ToUpper(msg)
			}
			out := cmd.OutOrStdout() // lets tests capture the output
			for i := 0; i < times; i++ {
				fmt.Fprintln(out, msg)
			}
			if *verbose {
				fmt.Fprintf(cmd.ErrOrStderr(), "greeted %s %d time(s)\n", args[0], times)
			}
			return nil
		},
	}
	cmd.Flags().BoolVarP(&shout, "shout", "s", false, "use capital letters")
	cmd.Flags().IntVarP(&times, "times", "t", 1, "how many times to greet")
	return cmd
}

func newSumCmd() *cobra.Command {
	return &cobra.Command{
		Use:   "sum NUMBER...",
		Short: "Add whole numbers together",
		Args:  cobra.MinimumNArgs(1),
		RunE: func(cmd *cobra.Command, args []string) error {
			total := 0
			for _, a := range args {
				n, err := strconv.Atoi(a)
				if err != nil {
					return fmt.Errorf("argument %q is not a whole number", a)
				}
				total += n
			}
			fmt.Fprintln(cmd.OutOrStdout(), total)
			return nil
		},
	}
}

func main() {
	if err := newRootCmd().Execute(); err != nil {
		fmt.Fprintln(os.Stderr, "error:", err)
		os.Exit(1)
	}
}
```

Try it:

```
go run . greet -s -t 2 Ana
go run . sum 4 5 6
go run . -v greet Bo
go run . completion bash
```

Cobra adds `help`, a `completion` command that prints shell completion scripts for bash, zsh, fish, and PowerShell, and the version flag, all for free.

### Good habits for Cobra programs
- Use `RunE` and return errors. Print them once in `main`, and set the exit code there.
- Write to `cmd.OutOrStdout()` and `cmd.ErrOrStderr()` instead of `os.Stdout`. Then tests can capture output.
- Build the command tree in a function (`newRootCmd`) so each test gets a fresh tree and flag state.
- Pass a context: `root.ExecuteContext(ctx)`, and read it with `cmd.Context()` inside `RunE`. Combine it with `signal.NotifyContext` (Chapter 14) for clean shutdown.
- Keep the real logic in ordinary packages. A command's `RunE` should parse input, call your code, and print the result. This keeps your logic testable without Cobra.
- Offer completion for arguments with `ValidArgsFunction` and for flags with `RegisterFlagCompletionFunc`.
- The `cobra/doc` package can generate man pages and Markdown reference pages from your command tree.

### Testing a command

```go
func TestSum(t *testing.T) {
	root := newRootCmd()
	var out bytes.Buffer
	root.SetOut(&out)
	root.SetErr(&out)
	root.SetArgs([]string{"sum", "1", "2", "3"})

	if err := root.Execute(); err != nil {
		t.Fatal(err)
	}
	if got := strings.TrimSpace(out.String()); got != "6" {
		t.Errorf("got %q, want 6", got)
	}
}

func TestSumRejectsText(t *testing.T) {
	root := newRootCmd()
	root.SetArgs([]string{"sum", "1", "x"})
	if err := root.Execute(); err == nil {
		t.Fatal("expected an error")
	}
}
```

`SetArgs` replaces `os.Args`, so no process is spawned.

### Viper: configuration in layers

Real tools get settings from several places. **Viper** merges them in a fixed order of priority, from highest to lowest:

1. explicit calls to `Set`,
2. command-line flags,
3. environment variables,
4. a configuration file (YAML, JSON, TOML, and others),
5. remote key-value stores,
6. defaults.

So a flag beats an environment variable, which beats the file, which beats the default. This is exactly what users expect.

```
go get github.com/spf13/viper@latest
```

The example below builds a `Config` from all layers. It uses a Viper **instance** (`viper.New()`) instead of the global one, which keeps tests independent.

```go
package main

import (
	"errors"
	"fmt"
	"os"
	"strings"
	"time"

	"github.com/spf13/cobra"
	"github.com/spf13/viper"
)

type Config struct {
	Host    string        `mapstructure:"host"`
	Port    int           `mapstructure:"port"`
	Timeout time.Duration `mapstructure:"timeout"`
	Debug   bool          `mapstructure:"debug"`
}

func loadConfig(cmd *cobra.Command) (*Config, error) {
	v := viper.New()

	// 6. defaults (lowest priority)
	v.SetDefault("host", "localhost")
	v.SetDefault("port", 8080)
	v.SetDefault("timeout", "5s")

	// 4. config file: gtool.yaml in the current directory or ~/.config/gtool
	v.SetConfigName("gtool")
	v.SetConfigType("yaml")
	v.AddConfigPath(".")
	v.AddConfigPath("$HOME/.config/gtool")
	if err := v.ReadInConfig(); err != nil {
		var notFound viper.ConfigFileNotFoundError
		if !errors.As(err, &notFound) { // a missing file is fine, a broken one is not
			return nil, fmt.Errorf("read config: %w", err)
		}
	}

	// 3. environment: GTOOL_HOST, GTOOL_PORT, and so on
	v.SetEnvPrefix("GTOOL")
	v.SetEnvKeyReplacer(strings.NewReplacer(".", "_"))
	v.AutomaticEnv()

	// 2. flags (only flags the user actually set override the layers below)
	if err := v.BindPFlags(cmd.Flags()); err != nil {
		return nil, fmt.Errorf("bind flags: %w", err)
	}

	var cfg Config
	if err := v.Unmarshal(&cfg); err != nil {
		return nil, fmt.Errorf("decode config: %w", err)
	}
	return &cfg, nil
}

func main() {
	cmd := &cobra.Command{
		Use:          "serve",
		Short:        "Show the effective configuration",
		SilenceUsage: true,
		RunE: func(cmd *cobra.Command, args []string) error {
			cfg, err := loadConfig(cmd)
			if err != nil {
				return err
			}
			fmt.Fprintf(cmd.OutOrStdout(), "%+v\n", *cfg)
			return nil
		},
	}
	cmd.Flags().StringP("host", "H", "localhost", "listen host")
	cmd.Flags().IntP("port", "p", 8080, "listen port")
	cmd.Flags().BoolP("debug", "d", false, "enable debug mode")

	if err := cmd.Execute(); err != nil {
		fmt.Fprintln(os.Stderr, "error:", err)
		os.Exit(1)
	}
}
```

Run it:

```
go run .                       # {Host:localhost Port:8080 Timeout:5s Debug:false}
GTOOL_PORT=9000 go run .       # the environment beats the default
GTOOL_PORT=9000 go run . -p 7000   # the flag beats the environment
```

Viper facts to remember:
- Keys are **case-insensitive**. That surprises people who use them as map keys.
- Use `mapstructure` struct tags (not `json` or `yaml` tags) when calling `Unmarshal`. The default decoding already knows how to turn strings like `5s` into a `time.Duration`.
- `v.ReadConfig(reader)` reads a configuration from memory, which is perfect for tests: set a type with `SetConfigType("yaml")` first.
- `v.WatchConfig()` and `v.OnConfigChange(...)` reload a file when it changes. Guard the live config with a lock or an atomic pointer (Chapter 26).
- Do not put secrets in files that go into version control. Read secrets from environment variables or a secret manager.
- For small programs, Viper can be more machinery than you need. Plain `os.LookupEnv` plus `flag` is often enough.

### Common mistakes
- Using package-level command variables and global flag state, which makes tests interfere with each other.
- Printing errors twice: once inside `RunE` and again in `main`.
- Forgetting `SilenceUsage`, so a simple "file not found" error prints a screen of usage text.
- Writing to `os.Stdout` directly, which makes output impossible to capture in tests.
- Assuming a flag's zero value means "not set". Use `Changed`.
- Reading configuration inside `init()` before flags are parsed.

### Best practices
- Make the layering order (defaults, file, environment, flags) explicit in your documentation.
- Validate the final configuration in one place and return a clear error.
- Print the effective configuration with a debug command to help users and yourself.
- Keep command files small, and keep the business logic in packages that know nothing about Cobra.

### Exercises
1. [easy] Add a `version` subcommand to `gtool` that prints the version injected with `-ldflags` (Chapter 11).
2. [easy] Add a `-n` flag to `sum` that rounds the result to a multiple of `n`.
3. [medium] Add a `repeat` subcommand with `MarkFlagRequired`, and write a test for the error case.
4. [medium] Add `MarkFlagsMutuallyExclusive` for two flags and test that it fails when both are set.
5. [hard] Build a `notes` tool with `add`, `list`, and `delete` subcommands that stores notes in a JSON file whose path comes from Viper.
6. [hard] Add shell completion for note IDs in `delete` using `ValidArgsFunction`.

### Mini challenge
Build `portcheck`, a Cobra tool with a `scan` subcommand that takes a host and a list of ports, checks them concurrently with a worker pool (Chapter 22), and prints open ports. Make timeouts and concurrency flags, and test the command with a local listener you start in the test. Only scan systems you own or have written permission to test.

### Go deeper
Go Cookbook chapter 6 (command-line input) and chapter 3 (handling interrupts); Go Standard Library Cookbook chapter 1 (flag package and environment); Learning Go chapter 11 (build-time metadata).

***
## Chapter 39: Terminal UIs with the Charm Stack

[Back to the table of contents](#table-of-contents)

### What you will learn
- The Charm family: Bubble Tea, Lip Gloss, Bubbles, and friends
- The Elm architecture: model, update, view
- Commands, messages, and doing slow work without freezing the screen
- Styling and layout with Lip Gloss
- Ready-made components from Bubbles
- Testing a terminal UI and mixing it with Cobra

### Start here: terminal interfaces, from scratch

#### Three kinds of interfaces

- A **CLI** takes one command, prints the result, and exits (Chapter 38).
- A **GUI** (graphical user interface) uses windows, mouse, and buttons.
- A **TUI** (text user interface) is in between: it lives **inside the terminal**, takes over the screen, redraws it as things change, and reacts to the keyboard. Think of `vim`, `htop`, or the `git` log viewer. TUIs run over SSH, need no graphics, and are quick to use.

#### How can text color and move around?

A terminal is a text display with a few secret abilities. If the program prints certain special character sequences, the terminal does not show them but **obeys** them. These are **ANSI escape sequences**. They start with the escape character (code 27, written `\x1b` in Go) followed by `[` and a code. For example:

- `\x1b[31m` : switch the text color to red.
- `\x1b[1m` : bold.
- `\x1b[0m` : reset to normal.
- `\x1b[2J` : clear the screen. `\x1b[H` : move the cursor to the top left.

```go
package main

import "fmt"

func main() {
	fmt.Printf("%q\n", "\x1b[31mred text\x1b[0m")              // show the raw bytes
	fmt.Println("\x1b[1mbold\x1b[0m and \x1b[32mgreen\x1b[0m") // your terminal renders them
}
```

The first line prints the characters literally (`"\x1b[31mred text\x1b[0m"`), and the second line shows real bold and green text in most terminals. Writing these codes by hand quickly becomes painful, so libraries do it for you.

A TUI also switches the terminal into **raw mode**: normally the terminal waits for you to press Enter and shows what you type. In raw mode the program receives every key press immediately and decides what to show.

#### The event loop and the Elm architecture

A TUI is an **event-driven** program: it sits in a loop, **waits** for an **event** (a key press, a timer tick, the terminal being resized, a network reply), **updates** its data, and **redraws** the screen. Round and round.

Bubble Tea organizes this with a design called the **Elm architecture**, named after the language that made it popular. It uses three parts:

1. **Model:** all the program's state in one value (usually a struct).
2. **Update:** a function that takes the current model and one event (called a **message**), and returns the new model.
3. **View:** a function that takes the model and returns the text to show.

A vending machine is a good picture: the **model** is what it holds and how much money is inserted. A **message** is "coin inserted" or "button B3 pressed". The **update** rule says how the state changes. The **view** is the display. Nothing else changes state.

You can write the idea in plain Go without any library. Here the "events" are just strings in a list:

```go
package main

import "fmt"

type model struct{ count int } // 1. the state

func update(m model, event string) model { // 2. state + event = new state
	switch event {
	case "up":
		m.count++
	case "down":
		m.count--
	}
	return m
}

func view(m model) string { // 3. state to text
	return fmt.Sprintf("count = %d", m.count)
}

func main() {
	m := model{}
	for _, event := range []string{"up", "up", "down", "up"} {
		m = update(m, event)
		fmt.Println("after", event, "->", view(m))
	}
}
```

Output:

```
after up -> count = 1
after up -> count = 2
after down -> count = 1
after up -> count = 2
```

Bubble Tea does exactly this, except that the events come from the real keyboard and the view is drawn on the terminal. Because `update` is a plain function, you can **test** your interface without any terminal: just call `update` with fake events.

**Commands.** If `update` needs to do something slow (read a file, call a web service), it must not wait, or the screen would freeze. Instead it returns a **command**: a function that runs in the background and later sends its result back as a new message. The loop never blocks.

#### Styling with Lip Gloss

Lip Gloss lets you describe how text looks using ideas from web design: **foreground** and **background** colors, **padding** (space inside a box, between text and border), **margin** (space outside), **border**, **width**, and **alignment**. You build a **style**, then call `Render` on text. It also joins blocks side by side or on top of each other.

**Bubbles** provides ready-made parts: a **spinner** (the rotating "loading" symbol), a **text input** (a line where the user types), a **list**, a **table**, a **progress bar**, and a **viewport** (a scrollable area). You hold each component in your model and pass it the messages it needs.

#### When not to build a TUI

If your tool just takes input and prints output, a plain CLI is simpler and works in scripts. Build a TUI for interactive tasks: browsing, filtering, monitoring. A good tool offers both, and falls back to plain output when its output is not a terminal (for example when it is piped into another program).

### The Charm family

Charm publishes a set of Go libraries that work together to build modern terminal programs.

- **Bubble Tea** is the framework. It runs your program's event loop and draws the screen.
- **Lip Gloss** is the styling and layout library. Think of it as CSS for the terminal: colors, borders, padding, alignment.
- **Bubbles** is a set of ready-made components: spinners, text inputs, text areas, tables, lists, progress bars, viewports, help bars, and more.
- **Huh** builds forms and prompts. **Glamour** renders Markdown. **Log** is a colorful structured logger. These are covered in Chapter 40.

### Versions and import paths

The Charm libraries reached version 2 in February 2026. The v2 modules use a vanity domain instead of GitHub paths:

```
go get charm.land/bubbletea/v2@latest
go get charm.land/lipgloss/v2@latest
go get charm.land/bubbles/v2@latest
```

and in code:

```go
import (
	tea "charm.land/bubbletea/v2"
	"charm.land/lipgloss/v2"
	"charm.land/bubbles/v2/spinner"
)
```

This matters because **most tutorials on the internet still show version 1**, with the paths `github.com/charmbracelet/bubbletea` and friends. Version 1 code does not compile against version 2 without changes. The main differences, so you can translate tutorials:

- `View()` now returns a `tea.View`, built with `tea.NewView(text)`, instead of a plain string.
- Key presses arrive as `tea.KeyPressMsg` instead of `tea.KeyMsg`. The space bar reports as `"space"`.
- Terminal features such as the alternate screen and mouse support are **fields on the view** (`v.AltScreen = true`), not program options or commands.
- Lip Gloss is "pure": `Render` always produces full-color output, and Bubble Tea handles color downsampling. If you use Lip Gloss on its own, print with `lipgloss.Println` so colors adapt to the terminal.
- `lipgloss.Color` is now a function returning a standard `color.Color`. The old `AdaptiveColor` type is replaced by `lipgloss.LightDark(isDark)`.
- Many Bubbles components replaced exported `Width` and `Height` fields with `SetWidth` and `Width()` style methods.

Pin exact versions in `go.mod`, and read the upgrade guide in each repository when you move between releases.

### The Elm architecture

A Bubble Tea program is built from three parts:

1. A **model**: a value that holds all state.
2. An **Update** function: it receives a **message** (a key press, a timer tick, the result of a network call) and returns the new model plus an optional **command**.
3. A **View** function: it turns the model into what appears on screen.

```go
type Model interface {
	Init() tea.Cmd
	Update(tea.Msg) (tea.Model, tea.Cmd)
	View() tea.View
}
```

Data flows in one direction: message in, new model out, screen redrawn. There is no shared mutable state and no callbacks, which makes TUIs far easier to reason about than event handlers that change widgets directly.

A **command** (`tea.Cmd`) is a function that does some work, possibly slow, and returns a message. Bubble Tea runs commands in their own goroutines, then feeds the resulting message back into `Update`. That is how you do I/O without freezing the interface.

The golden rule: **never block inside `Update` or `View`.** Anything slow goes into a command.

### A first program

This counter reacts to keys and shows the whole cycle.

```go
package main

import (
	"fmt"
	"os"

	tea "charm.land/bubbletea/v2"
)

type model struct {
	count int
}

func (m model) Init() tea.Cmd { return nil }

func (m model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
	switch msg := msg.(type) {
	case tea.KeyPressMsg:
		switch msg.String() {
		case "up", "k":
			m.count++
		case "down", "j":
			m.count--
		case "q", "ctrl+c":
			return m, tea.Quit
		}
	}
	return m, nil
}

func (m model) View() tea.View {
	s := fmt.Sprintf("Count: %d\n\nup/down to change, q to quit\n", m.count)
	return tea.NewView(s)
}

func main() {
	if _, err := tea.NewProgram(model{}).Run(); err != nil {
		fmt.Fprintln(os.Stderr, "error:", err)
		os.Exit(1)
	}
}
```

Because `Update` has a value receiver and returns the changed copy, the model behaves like an immutable value. The standard `tea.Quit` command ends the program.

Useful built-in commands and messages:
- `tea.Quit` ends the program.
- `tea.Batch(cmds...)` runs several commands at once. `tea.Sequence(cmds...)` runs them one after another.
- `tea.Tick(d, fn)` fires a message after a duration. Chain another tick from `Update` to build a repeating timer.
- `tea.WindowSizeMsg` arrives at start-up and whenever the terminal is resized, carrying `Width` and `Height`.
- `tea.RequestBackgroundColor` asks the terminal whether it is dark or light. The answer comes back as a `tea.BackgroundColorMsg`, which has an `IsDark()` method.

For the alternate screen, set the view field:

```go
func (m model) View() tea.View {
	v := tea.NewView("full-screen app")
	v.AltScreen = true
	return v
}
```

### Debugging a TUI

You cannot print to the screen without corrupting the display. Send debug output to a file instead, and watch it with `tail -f` in another terminal. Bubble Tea offers `tea.LogToFile(path, prefix)` for this, and the standard `log` package then writes there.

### Lip Gloss: styling and layout

A Lip Gloss `Style` is a plain value. You chain methods to describe a look, then call `Render`.

```go
package main

import (
	"charm.land/lipgloss/v2"
	"charm.land/lipgloss/v2/table"
	"charm.land/lipgloss/v2/tree"
)

func main() {
	title := lipgloss.NewStyle().
		Bold(true).
		Foreground(lipgloss.Color("#FAFAFA")).
		Background(lipgloss.Color("#7D56F4")).
		Padding(0, 2)

	card := lipgloss.NewStyle().
		Border(lipgloss.RoundedBorder()).
		BorderForeground(lipgloss.Color("63")).
		Padding(1, 2).
		Width(28)

	left := card.Render(title.Render("Build") + "\n\nstatus: passing\ntime: 42s")
	right := card.Render(title.Render("Deploy") + "\n\nstatus: waiting\ntime: none")
	lipgloss.Println(lipgloss.JoinHorizontal(lipgloss.Top, left, right))

	lipgloss.Println(lipgloss.Place(60, 3, lipgloss.Center, lipgloss.Center, "centered text"))

	t := table.New().
		Border(lipgloss.NormalBorder()).
		Headers("NAME", "ROLE").
		Row("Ana", "admin").
		Row("Bo", "viewer")
	lipgloss.Println(t.String())

	files := tree.Root("project").
		Child("main.go", tree.Root("internal").Child("store.go", "api.go"))
	lipgloss.Println(files.String())
}
```

What to remember:
- **Colors:** `lipgloss.Color("63")` is an ANSI 256-color number, `lipgloss.Color("#7D56F4")` is a hex color, and named constants such as `lipgloss.Red` exist for the 16 basic colors.
- **Box model:** `Padding`, `Margin`, `Border`, `Width`, `Height`, and `MaxWidth` work like CSS. `Align(lipgloss.Center)` aligns text.
- **Layout helpers:** `JoinHorizontal` and `JoinVertical` glue blocks together, `Place` positions a block inside a bigger area, and `lipgloss.Width(s)` and `lipgloss.Height(s)` measure rendered text correctly even when it contains color codes or wide characters.
- **Standalone output:** use `lipgloss.Println` (or `Sprint`, `Fprintln`) so colors are reduced for terminals that cannot show them, and removed when output is piped to a file.
- **Dark and light terminals:** choose colors with `lipgloss.LightDark(isDark)(lightColor, darkColor)`. In Bubble Tea, get `isDark` from `tea.BackgroundColorMsg`.
- Subpackages `table`, `list`, and `tree` render structured data.
- Keep your styles in one place (package-level variables or a `styles` struct) so the whole program has a consistent look.

### Slow work: commands and a spinner

This build-runner shows commands, a spinner from Bubbles, and styling. Each step is a command that sleeps (pretending to work), then reports back with a message.

```go
package main

import (
	"fmt"
	"os"
	"strings"
	"time"

	"charm.land/bubbles/v2/spinner"
	tea "charm.land/bubbletea/v2"
	"charm.land/lipgloss/v2"
)

type step struct {
	name string
	work time.Duration
}

type stepDoneMsg struct{ index int }

type model struct {
	steps   []step
	current int
	done    bool
	spinner spinner.Model
}

var (
	titleStyle = lipgloss.NewStyle().Bold(true).Foreground(lipgloss.Color("212"))
	okStyle    = lipgloss.NewStyle().Foreground(lipgloss.Color("42"))
	dimStyle   = lipgloss.NewStyle().Foreground(lipgloss.Color("241"))
)

func newModel() model {
	s := spinner.New()
	s.Spinner = spinner.Dot
	s.Style = lipgloss.NewStyle().Foreground(lipgloss.Color("205"))
	return model{
		spinner: s,
		steps: []step{
			{"Download dependencies", 700 * time.Millisecond},
			{"Compile", 1200 * time.Millisecond},
			{"Run tests", 900 * time.Millisecond},
			{"Package", 500 * time.Millisecond},
		},
	}
}

// runStep is a command: slow work that runs off the update loop and reports back.
func runStep(i int, d time.Duration) tea.Cmd {
	return func() tea.Msg {
		time.Sleep(d)
		return stepDoneMsg{index: i}
	}
}

func (m model) Init() tea.Cmd {
	return tea.Batch(m.spinner.Tick, runStep(0, m.steps[0].work))
}

func (m model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
	switch msg := msg.(type) {
	case tea.KeyPressMsg:
		if s := msg.String(); s == "q" || s == "ctrl+c" {
			return m, tea.Quit
		}
	case stepDoneMsg:
		m.current = msg.index + 1
		if m.current >= len(m.steps) {
			m.done = true
			return m, tea.Quit
		}
		return m, runStep(m.current, m.steps[m.current].work)
	default:
		var cmd tea.Cmd
		m.spinner, cmd = m.spinner.Update(msg) // keeps the spinner animating
		return m, cmd
	}
	return m, nil
}

func (m model) View() tea.View {
	var b strings.Builder
	b.WriteString(titleStyle.Render("Building project") + "\n\n")
	for i, s := range m.steps {
		switch {
		case i < m.current:
			b.WriteString(okStyle.Render("done ") + s.name + "\n")
		case i == m.current && !m.done:
			b.WriteString(m.spinner.View() + " " + s.name + "\n")
		default:
			b.WriteString(dimStyle.Render("wait ") + s.name + "\n")
		}
	}
	if m.done {
		b.WriteString("\n" + okStyle.Render("All steps finished.") + "\n")
	} else {
		b.WriteString(dimStyle.Render("\npress q to quit") + "\n")
	}
	return tea.NewView(b.String())
}

func main() {
	if _, err := tea.NewProgram(newModel()).Run(); err != nil {
		fmt.Fprintln(os.Stderr, "error:", err)
		os.Exit(1)
	}
}
```

How it works: `Init` starts the spinner's tick (a command that fires repeatedly) and the first step. Each finished step returns a `stepDoneMsg`; `Update` moves on to the next one. Any other message, including the spinner's own tick messages, is forwarded to the spinner's `Update`, which returns the next tick command. This **forwarding** of messages to child components is the core pattern of composing Bubble Tea programs.

### Testing Update directly

Because `Update` is just a function from `(model, message)` to `(model, command)`, you can test your UI logic with no terminal at all:

```go
func TestStepsFinish(t *testing.T) {
	var mod tea.Model = newModel()
	var cmd tea.Cmd
	for i := 0; i < 4; i++ {
		mod, cmd = mod.Update(stepDoneMsg{index: i})
	}
	if !mod.(model).done {
		t.Fatal("expected the model to be done")
	}
	if _, ok := cmd().(tea.QuitMsg); !ok {
		t.Fatal("expected a quit command")
	}
}
```

For whole-program tests (typing keys and checking the final screen), Charm provides a test helper. Check its current import path in the Bubble Tea repository, since it has moved between releases.

### A to-do list with Bubbles

Bubbles gives you ready-made pieces. This program combines a text input, key bindings, and an automatic help bar.

```go
package main

import (
	"fmt"
	"os"
	"strings"

	"charm.land/bubbles/v2/help"
	"charm.land/bubbles/v2/key"
	"charm.land/bubbles/v2/textinput"
	tea "charm.land/bubbletea/v2"
	"charm.land/lipgloss/v2"
)

type item struct {
	text string
	done bool
}

type keyMap struct {
	Up, Down, Toggle, Add, Delete, Quit key.Binding
}

func newKeyMap() keyMap {
	return keyMap{
		Up:     key.NewBinding(key.WithKeys("up", "k"), key.WithHelp("up/k", "move up")),
		Down:   key.NewBinding(key.WithKeys("down", "j"), key.WithHelp("down/j", "move down")),
		Toggle: key.NewBinding(key.WithKeys("space", "x"), key.WithHelp("space", "toggle done")),
		Add:    key.NewBinding(key.WithKeys("a"), key.WithHelp("a", "add item")),
		Delete: key.NewBinding(key.WithKeys("d"), key.WithHelp("d", "delete")),
		Quit:   key.NewBinding(key.WithKeys("q", "ctrl+c"), key.WithHelp("q", "quit")),
	}
}

// ShortHelp and FullHelp make keyMap satisfy help.KeyMap.
func (k keyMap) ShortHelp() []key.Binding {
	return []key.Binding{k.Up, k.Down, k.Toggle, k.Add, k.Quit}
}

func (k keyMap) FullHelp() [][]key.Binding {
	return [][]key.Binding{{k.Up, k.Down, k.Toggle}, {k.Add, k.Delete, k.Quit}}
}

type model struct {
	items  []item
	cursor int
	adding bool
	input  textinput.Model
	keys   keyMap
	help   help.Model
}

func newModel() model {
	ti := textinput.New()
	ti.Placeholder = "what needs doing?"
	return model{
		items: []item{{"learn Bubble Tea", false}, {"write a TUI", false}},
		input: ti,
		keys:  newKeyMap(),
		help:  help.New(),
	}
}

func (m model) Init() tea.Cmd { return tea.RequestBackgroundColor }

func (m model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
	switch msg := msg.(type) {
	case tea.BackgroundColorMsg:
		m.help.Styles = help.DefaultStyles(msg.IsDark())
		return m, nil

	case tea.WindowSizeMsg:
		m.help.SetWidth(msg.Width)
		return m, nil

	case tea.KeyPressMsg:
		if m.adding {
			return m.updateAdding(msg)
		}
		switch {
		case key.Matches(msg, m.keys.Quit):
			return m, tea.Quit
		case key.Matches(msg, m.keys.Up):
			if m.cursor > 0 {
				m.cursor--
			}
		case key.Matches(msg, m.keys.Down):
			if m.cursor < len(m.items)-1 {
				m.cursor++
			}
		case key.Matches(msg, m.keys.Toggle):
			if len(m.items) > 0 {
				m.items[m.cursor].done = !m.items[m.cursor].done
			}
		case key.Matches(msg, m.keys.Delete):
			if len(m.items) > 0 {
				m.items = append(m.items[:m.cursor], m.items[m.cursor+1:]...)
				if m.cursor >= len(m.items) && m.cursor > 0 {
					m.cursor--
				}
			}
		case key.Matches(msg, m.keys.Add):
			m.adding = true
			m.input.SetValue("")
			return m, m.input.Focus()
		}
	}
	return m, nil
}

func (m model) updateAdding(msg tea.KeyPressMsg) (tea.Model, tea.Cmd) {
	switch msg.String() {
	case "enter":
		if text := strings.TrimSpace(m.input.Value()); text != "" {
			m.items = append(m.items, item{text: text})
			m.cursor = len(m.items) - 1
		}
		m.adding = false
		m.input.Blur()
		return m, nil
	case "esc":
		m.adding = false
		m.input.Blur()
		return m, nil
	}
	var cmd tea.Cmd
	m.input, cmd = m.input.Update(msg) // everything else is typed text
	return m, cmd
}

var (
	titleStyle  = lipgloss.NewStyle().Bold(true).Foreground(lipgloss.Color("212"))
	cursorStyle = lipgloss.NewStyle().Foreground(lipgloss.Color("205")).Bold(true)
	doneStyle   = lipgloss.NewStyle().Foreground(lipgloss.Color("241")).Strikethrough(true)
)

func (m model) View() tea.View {
	var b strings.Builder
	b.WriteString(titleStyle.Render("My tasks") + "\n\n")
	for i, it := range m.items {
		line := it.text
		if it.done {
			line = doneStyle.Render(line)
		}
		prefix := "  "
		if i == m.cursor && !m.adding {
			prefix = cursorStyle.Render("> ")
		}
		b.WriteString(prefix + line + "\n")
	}
	if len(m.items) == 0 {
		b.WriteString("  nothing to do\n")
	}
	b.WriteString("\n")
	if m.adding {
		b.WriteString(m.input.View() + "\n\nenter to save, esc to cancel\n")
	} else {
		b.WriteString(m.help.View(m.keys) + "\n")
	}
	return tea.NewView(b.String())
}

func main() {
	if _, err := tea.NewProgram(newModel()).Run(); err != nil {
		fmt.Fprintln(os.Stderr, "error:", err)
		os.Exit(1)
	}
}
```

Patterns to notice:
- **Modes** are plain fields (`adding`). `Update` routes keys to different handlers depending on the mode.
- **Key bindings** are data (`key.Binding`), and the same data drives both matching (`key.Matches`) and the help bar. Adding a binding automatically updates the help text.
- **Child components** (`textinput`, `help`) are fields of the model. Forward the messages they care about to their own `Update` and store the result.
- **Dark or light terminal:** the model asks for the background color in `Init`, then applies matching help styles when the answer arrives.

Other useful Bubbles components: `list` (filterable lists with paging), `table`, `viewport` (scrolling text), `textarea` (multi-line input), `progress`, `paginator`, `timer`, `stopwatch`, and `filepicker`.

### Architecture for bigger programs

- **One model per screen.** A parent model holds the active screen and forwards messages to it. Screens return messages (such as "go to settings") that the parent interprets.
- **Messages are your event vocabulary.** Define small types for each event (`loadedMsg`, `errMsg`) and handle them in `Update`.
- **Return errors as messages.** A command that fails returns an `errMsg`, and `Update` stores it so `View` can show it.
- **Handle `tea.WindowSizeMsg`** and compute layout from the width and height, so resizing works.
- **Keep `View` cheap.** It runs after every message. Precompute or cache anything expensive in `Update`.
- **Cancel or ignore stale results.** If the user types fast and each key triggers a search command, tag each command with a request number and ignore responses that are out of date. A debounce (wait a short moment before searching) helps too.
- **Respect non-interactive use.** If output is piped or the program runs in CI, do not start the TUI.

### Mixing a TUI with Cobra

A good command-line tool offers both a human-friendly interface and plain output for scripts. This pattern checks whether standard output is a real terminal:

```go
package main

import (
	"fmt"
	"os"

	tea "charm.land/bubbletea/v2"
	"github.com/spf13/cobra"
)

var tasks = []string{"write tests", "fix the build", "ship it"}

type listModel struct{ items []string }

func (m listModel) Init() tea.Cmd { return nil }

func (m listModel) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
	if k, ok := msg.(tea.KeyPressMsg); ok && (k.String() == "q" || k.String() == "ctrl+c") {
		return m, tea.Quit
	}
	return m, nil
}

func (m listModel) View() tea.View {
	s := "Tasks\n\n"
	for _, t := range m.items {
		s += "  " + t + "\n"
	}
	return tea.NewView(s + "\nq to quit\n")
}

func isTerminal(f *os.File) bool {
	fi, err := f.Stat()
	return err == nil && fi.Mode()&os.ModeCharDevice != 0
}

func newRootCmd() *cobra.Command {
	var plain bool
	cmd := &cobra.Command{
		Use:          "tasks",
		Short:        "Show tasks",
		SilenceUsage: true,
		RunE: func(cmd *cobra.Command, args []string) error {
			if plain || !isTerminal(os.Stdout) {
				for _, t := range tasks {
					fmt.Fprintln(cmd.OutOrStdout(), t)
				}
				return nil
			}
			_, err := tea.NewProgram(listModel{items: tasks}).Run()
			return err
		},
	}
	cmd.Flags().BoolVarP(&plain, "plain", "p", false, "print plain text, no interface")
	return cmd
}

func main() {
	if err := newRootCmd().Execute(); err != nil {
		fmt.Fprintln(os.Stderr, "error:", err)
		os.Exit(1)
	}
}
```

Run it in a terminal for the interface, run it as `tasks | cat` for plain lines, or use the `-p` flag.

### Other terminal libraries
- **tview** and **tcell**: a widget-based approach (tables, forms, panels) with an event-callback style instead of the Elm architecture.
- **promptui** and similar prompt libraries: single-question prompts. Huh (next chapter) is the Charm equivalent.
- **Wish**, also from Charm, serves Bubble Tea programs over SSH.

### Common mistakes
- Following a version 1 tutorial against version 2 modules, and hitting compile errors for `View`, `KeyMsg`, and `AdaptiveColor`.
- Blocking inside `Update` with `time.Sleep` or a network call instead of using a command.
- Printing with `fmt.Println` while the program owns the screen.
- Forgetting to forward messages (including tick messages) to child components, so spinners freeze.
- Doing layout math with `len(s)` instead of `lipgloss.Width(s)`.
- Starting a TUI when output is not a terminal.

### Best practices
- Keep state in the model and logic in `Update`. Keep `View` a pure rendering function.
- Define one small message type per event.
- Test `Update` directly with synthetic messages.
- Provide a plain-text mode for scripts.
- Pin library versions and record why in your README.

### Exercises
1. [easy] Change the counter so `r` resets it to zero and the title color changes when the count is negative.
2. [easy] Add an `esc` key to the build runner that quits and prints which step was running.
3. [medium] Add a progress bar (`charm.land/bubbles/v2/progress`) to the build runner showing completed steps out of total.
4. [medium] Save and load the to-do items from a JSON file so they persist between runs.
5. [hard] Build a `pomodoro` timer using `tea.Tick`, with start, pause, and reset keys and a Lip Gloss layout that adapts to the terminal width.
6. [hard] Write tests for the to-do model that type a new item and check the resulting slice (build key messages such as `tea.KeyPressMsg{Code: 'a', Text: "a"}`).
7. [very hard] Build a two-screen app (a list of items and a detail view) with a parent model that switches screens by receiving messages.

### Mini challenge
Build a **log viewer**: a Cobra command that tails a file, shows lines in a `viewport` with soft wrapping, colors lines by level with Lip Gloss, and supports `/` to search. Make a command-line flag that prints plain text when not on a terminal.

### Go deeper
The Bubble Tea repository ships dozens of runnable examples (spinner, textinput, list, table, http, progress, split editors, and more). Read them next. This ecosystem is not covered in the six source books, so these examples and the upgrade guides are your main references. For the concurrency ideas behind commands and messages, see Chapters 21 and 22.

***
## Chapter 40: Forms, Markdown, and Logs in the Terminal: Huh, Glamour, and Charm Log

[Back to the table of contents](#table-of-contents)

### What you will learn
- Interactive forms and prompts with Huh
- Showing a spinner around slow work
- Rendering Markdown in the terminal with Glamour
- Colorful structured logging with Charm Log
- Putting them together in an installer-style wizard

All three libraries are part of the Charm family from Chapter 39 and use the version 2 import paths under `charm.land`.

```
go get charm.land/huh/v2@latest
go get charm.land/glamour/v2@latest
go get charm.land/log/v2@latest
```

### Start here: forms, Markdown, and friendly logs

#### Prompts and forms

Sometimes a program just needs to **ask the user a few questions**: "What is the project name? Which template? Continue?". Building that from scratch with a full TUI is a lot of work. **Huh** provides ready-made **fields**:
- an **input** for one line of text,
- a **select** to choose one option from a list (like a radio button),
- a **multi-select** to choose several (like checkboxes),
- a **confirm** for yes or no,
- a **text** area for several lines,
- a **note** that just displays information.

Fields are grouped into **groups** (one screen of questions each), and groups into a **form**. Each field writes the answer straight into a variable you give it with `Value(&variable)`. A field can have a **validation function**: if it returns an error, the form shows the message and does not let the user continue. If the user presses Ctrl+C, the form returns a special error (`huh.ErrUserAborted`) that you should handle without treating it as a crash.

#### Markdown, from nothing

**Markdown** is a simple way to write formatted text using plain characters. It is used for README files, notes, and chat messages, and this book itself is written in Markdown. The basics:

| You type | You get |
|:-|:-|
| `# Title` | a big heading (more `#` means smaller headings) |
| `**bold**` | **bold** text |
| `*italic*` | italic text |
| `` `code` `` | `code` in a fixed-width font |
| `- item` | a bullet list item |
| `1. step` | a numbered list item |
| `[text](https://example.com)` | a link |
| a line starting with `>` | a quotation |

A block of code is wrapped between lines made of three backticks. **Glamour** takes Markdown text and turns it into nicely colored, indented, wrapped text for the terminal, so you can show help pages, release notes, or README files inside your tool.

#### Friendly logging

Chapter 15 explained log levels (Debug, Info, Warn, Error) and structured logs (message plus `key=value` pairs). **Charm Log** is a logger with the same ideas whose output is colored and easy to scan when a human reads the terminal, and which can switch to JSON or logfmt when a machine reads it.

A good rule: pretty for people, structured for machines. A tool can offer both through a flag.

#### Why these small libraries?

They save you from writing the same tedious code (reading keys, drawing menus, handling resize) so that you can concentrate on what your program does. Look at them as examples of how a small, well-designed library hides a lot of difficulty behind a few friendly functions.

### Huh: forms and prompts

Bubble Tea gives you total control, but sometimes you just need to ask the user a few questions. **Huh** builds forms from ready-made fields:

- `huh.NewInput()`: a single line of text.
- `huh.NewText()`: multi-line text.
- `huh.NewSelect[T]()`: pick one option.
- `huh.NewMultiSelect[T]()`: pick several.
- `huh.NewConfirm()`: a yes or no question.
- `huh.NewNote()`: a paragraph of information, with no input.
- `huh.NewFilePicker()`: choose a file.

Fields are collected into **groups** (each group is one page of the form), and groups into a **form**. Each field stores its answer straight into a variable through `Value(&variable)`, so there is no result map to unpack. Fields can have a `Title`, a `Description`, a `Placeholder`, and a `Validate` function that rejects bad input and shows your error message.

`form.Run()` shows the form and returns an error. Pressing Ctrl+C aborts it, and the returned error is `huh.ErrUserAborted`. Forms also offer an accessible mode (`WithAccessible(true)`) that uses plain prompts, which works better with screen readers.

### A spinner for slow work

The `charm.land/huh/v2/spinner` package shows a spinner while a function runs:

```go
err := spinner.New().
	Title("Creating files").
	Action(func() { doWork() }).
	Run()
```

There is also `ActionWithErr`, which takes a function that receives a context and returns an error. That form lets the spinner stop work if the user presses Ctrl+C.

### Glamour: Markdown in the terminal

**Glamour** turns Markdown into styled terminal text: headings, bold, lists, code blocks, tables, and links. This is how the GitHub CLI shows README files and release notes.

- `glamour.Render(markdown, "dark")` renders with a built-in style (`"dark"`, `"light"`, `"notty"`, and others) and returns the text plus an error.
- `glamour.NewTermRenderer(glamour.WithWordWrap(80))` builds a renderer you can customize and reuse.
- Glamour only produces a string. To print it with colors adapted to the terminal, use `lipgloss.Print`.

### Charm Log: structured logging that looks good

The Charm logger has the same key-value style as `log/slog` (Chapter 15) but with readable colors for people at a terminal. It can also emit JSON or logfmt for machines.

```go
logger := log.NewWithOptions(os.Stderr, log.Options{
	ReportTimestamp: true,
	Level:           log.DebugLevel,
	Prefix:          "installer",
})
logger.Info("starting", "version", "1.2.3")
logger.Error("failed", "err", err)
child := logger.With("project", "demo") // attach fields once
```

Choose a formatter with the `Formatter` option: `log.TextFormatter` (default), `log.JSONFormatter`, or `log.LogfmtFormatter`. The package also has global functions such as `log.Info`, `log.Warn`, `log.Error`, and `log.Fatal`.

A sensible rule is: colorful text when a human is watching, JSON when a machine is collecting. Make it a flag or choose based on whether standard error is a terminal.

### An installer-style wizard

This program asks questions, shows a spinner while it "works", prints a Markdown summary, and logs what it did.

```go
package main

import (
	"errors"
	"fmt"
	"os"
	"strings"
	"time"

	"charm.land/glamour/v2"
	"charm.land/huh/v2"
	"charm.land/huh/v2/spinner"
	"charm.land/lipgloss/v2"
	"charm.land/log/v2"
)

type answers struct {
	Name     string
	Template string
	Features []string
	Create   bool
}

func ask() (answers, error) {
	var a answers
	form := huh.NewForm(
		huh.NewGroup(
			huh.NewNote().
				Title("Project wizard").
				Description("Answer a few questions and we will set things up."),
			huh.NewInput().
				Title("Project name").
				Placeholder("my-service").
				Validate(func(s string) error {
					if strings.TrimSpace(s) == "" {
						return errors.New("a name is required")
					}
					if strings.ContainsAny(s, " /\\") {
						return errors.New("no spaces or slashes, please")
					}
					return nil
				}).
				Value(&a.Name),
			huh.NewSelect[string]().
				Title("Template").
				Options(huh.NewOptions("cli", "http-api", "worker")...).
				Value(&a.Template),
		),
		huh.NewGroup(
			huh.NewMultiSelect[string]().
				Title("Extras").
				Options(huh.NewOptions("Dockerfile", "CI workflow", "Makefile")...).
				Value(&a.Features),
			huh.NewConfirm().
				Title("Create the project now?").
				Affirmative("Yes, create it").
				Negative("Cancel").
				Value(&a.Create),
		),
	)
	return a, form.Run()
}

func main() {
	logger := log.NewWithOptions(os.Stderr, log.Options{
		ReportTimestamp: true,
		Level:           log.InfoLevel,
		Prefix:          "wizard",
	})

	a, err := ask()
	if errors.Is(err, huh.ErrUserAborted) {
		logger.Warn("cancelled by user")
		return
	}
	if err != nil {
		logger.Error("form failed", "err", err)
		os.Exit(1)
	}
	if !a.Create {
		logger.Info("nothing created")
		return
	}

	err = spinner.New().
		Title("Creating " + a.Name + "...").
		Action(func() { time.Sleep(1500 * time.Millisecond) }). // pretend to scaffold files
		Run()
	if err != nil {
		logger.Error("scaffold failed", "err", err)
		os.Exit(1)
	}
	logger.Info("project created", "name", a.Name, "template", a.Template, "extras", len(a.Features))

	extras := "none"
	if len(a.Features) > 0 {
		extras = strings.Join(a.Features, ", ")
	}
	md := fmt.Sprintf("# %s\n\nA new **%s** project is ready.\n\n- extras: %s\n\nNext steps:\n\n1. `cd %s`\n2. `go run .`\n",
		a.Name, a.Template, extras, a.Name)

	out, err := glamour.Render(md, "dark")
	if err != nil {
		logger.Error("render failed", "err", err)
		os.Exit(1)
	}
	lipgloss.Print(out)
}
```

### Using forms inside a Bubble Tea program

A `huh.Form` can also be embedded as a component inside a larger Bubble Tea model, so you can mix forms with your own screens. Treat it like the Bubbles components: forward messages to it and check whether it has completed. See the examples folder in the Huh repository for the current pattern.

### Other tools in the Charm family
- **Gum** brings the same prompts and spinners to shell scripts, with no Go required.
- **VHS** records terminal sessions into GIFs from a script, which is perfect for README demos of your tool.
- **Wish** serves Bubble Tea programs over SSH.

### Common mistakes
- Forgetting to handle `huh.ErrUserAborted`, so Ctrl+C looks like a crash.
- Writing a validator that panics on empty input.
- Printing Glamour output with `fmt.Print` and getting the wrong colors in a limited terminal. Use `lipgloss.Print` instead.
- Mixing log output and a full-screen TUI on the same stream.
- Using forms in non-interactive environments such as CI. Offer flags for every answer so scripts can skip the form.

### Best practices
- Provide a flag or environment variable for every question, and show the form only for what is missing.
- Validate input as the user types, and write the error text for humans.
- Log to standard error so standard output stays clean for results.
- Keep a plain mode for scripts and CI.

### Exercises
1. [easy] Add a `Text` field for a project description and include it in the Markdown summary.
2. [easy] Add a `-q` flag to the wizard that disables the spinner and prints plain lines.
3. [medium] Make the second group appear only when the template is `http-api` (look at the conditional example in the Huh repository).
4. [medium] Add a JSON log mode chosen by an environment variable.
5. [hard] Turn the wizard into a Cobra command where each answer can come from a flag, and the form asks only for missing values.

### Mini challenge
Build **`newsvc`**, a project generator: a Cobra command with the wizard from this chapter that writes a real folder with `go.mod`, `main.go`, a Makefile, and optionally a Dockerfile, using `embed` and `text/template` (Chapters 11 and 31) for the file templates.

### Go deeper
The Huh, Glamour, and Log repositories each include an examples folder and an upgrade guide. They are not covered in the six source books. For the structured logging ideas, compare with `log/slog` in Chapter 15.

***
## Chapter 41: Web and API Libraries

[Back to the table of contents](#table-of-contents)

### What you will learn
- When to stay with the standard library and when to add a router or framework
- Routing and middleware with chi
- Token authentication with JWT, and its classic pitfalls
- Validation, CORS, and other common helpers
- A map of the wider web ecosystem

### Start here: web libraries, tokens, and the browser's rules

#### Routers

Chapter 31 used the standard `ServeMux` to match a URL to a handler. A **router** is exactly that matching component. Third-party routers such as **chi** add conveniences: **route groups** ("everything under `/api` needs a login"), **path parameters** (`/users/{id}` where `id` is extracted), and a library of ready-made **middleware**.

Recall **middleware** from Chapter 31: a function that wraps a handler and runs before and after it, like the layers of an onion. A request passes through each layer inwards (log it, check the login, limit the rate) before reaching the handler, and the response passes outwards again.

A **framework** is a bigger library that also decides how your whole application is shaped (Gin, Echo, Fiber). A **library** is a tool you call when you want. Go culture leans toward small libraries and the standard library.

#### Authentication and tokens

**Authentication** answers "who are you?" (logging in). **Authorization** answers "what are you allowed to do?". Since HTTP forgets you between requests (Chapter 31), after login the server gives you something to **show on every later request**: a **session** id stored in a cookie, or a **token**.

A **JWT** (JSON Web Token, pronounced "jot") is a popular kind of token. It is a text made of three parts joined by dots: `header.payload.signature`.
- The **header** says which signing method was used.
- The **payload** holds **claims**: facts such as who the user is (`sub`), who issued the token (`iss`), and when it expires (`exp`).
- The **signature** is a cryptographic seal (an HMAC, Chapter 30) made with a secret key that only the server knows.

The payload is only **encoded** with base64 (Chapter 29), **not encrypted**: anyone who has the token can read it. The signature makes it **tamper-proof**: if somebody edits the payload (say, changes `sub` to `admin`), the signature no longer matches and the server rejects the token. This program shows all of that:

```go
package main

import (
	"encoding/base64"
	"fmt"
	"strings"
	"time"

	"github.com/golang-jwt/jwt/v5"
)

func main() {
	secret := []byte("a-long-random-secret")
	claims := jwt.RegisteredClaims{
		Subject:   "ana",
		Issuer:    "demo",
		ExpiresAt: jwt.NewNumericDate(time.Unix(4000000000, 0)), // far in the future
	}
	token, _ := jwt.NewWithClaims(jwt.SigningMethodHS256, claims).SignedString(secret)

	parts := strings.Split(token, ".")
	fmt.Println("number of parts:", len(parts))
	header, _ := base64.RawURLEncoding.DecodeString(parts[0])
	payload, _ := base64.RawURLEncoding.DecodeString(parts[1])
	fmt.Println(string(header))  // anyone can read this
	fmt.Println(string(payload)) // and this

	keyFunc := func(t *jwt.Token) (any, error) { return secret, nil }
	_, err := jwt.Parse(token, keyFunc, jwt.WithValidMethods([]string{"HS256"}))
	fmt.Println("genuine token accepted:", err == nil)

	// an attacker swaps in a different payload but cannot recompute the signature
	forged := base64.RawURLEncoding.EncodeToString([]byte(`{"sub":"admin","iss":"demo","exp":4000000000}`))
	tampered := parts[0] + "." + forged + "." + parts[2]
	_, err = jwt.Parse(tampered, keyFunc, jwt.WithValidMethods([]string{"HS256"}))
	fmt.Println("tampered token accepted:", err == nil)
}
```

Safety rules: always say which signing method you accept, always check the expiry, keep lifetimes short, and keep the secret secret.

#### The browser's same-origin rule and CORS

A browser protects you with the **same-origin policy**: a web page loaded from `https://shop.example` may not read responses from a different **origin** (a different scheme, host, or port), so a malicious page cannot read your bank's data using your logged-in browser. **CORS** (cross-origin resource sharing) is the controlled exception: a server adds headers that say "pages from this other origin may use my API". Configure it narrowly. Note that CORS is enforced **by browsers**, so it does not protect an API from `curl` or other programs. Authentication does that.

#### Validation

The data your API receives comes from strangers. **Validation** means checking it against your rules (the email looks like an email, the age is between 18 and 120, the text is not absurdly long) and answering with a clear `400` or `422` status when it is wrong. A validation library lets you write the rules as struct tags. Validate at the edge, before the data goes deeper into your program.

### Standard library first

Since Go 1.22, `net/http` has method and wildcard routing (Chapter 31). For many services the standard library plus a few small helpers is all you need, and it will still compile in ten years. Add a dependency when it saves real work.

Common reasons to add one:
- **Route groups and per-group middleware** (everything under `/api` needs authentication).
- **A larger middleware catalogue** (request IDs, timeouts, compression, throttling).
- **Binding and validation helpers** that decode a request into a struct and check it.
- **Generated OpenAPI documentation** from handlers.

### The router landscape

- **chi** (`github.com/go-chi/chi/v5`): a small, fast router that stays 100 percent compatible with `net/http`. Handlers are ordinary `http.Handler` values, middleware are ordinary `func(http.Handler) http.Handler`. This is the usual recommendation for teams that want to keep standard-library idioms.
- **Gin** (`github.com/gin-gonic/gin`): very popular, with its own `gin.Context`, built-in JSON binding and validation, and a big middleware set. Handlers are not plain `http.Handler`, so mixing with standard middleware needs adapters.
- **Echo** (`github.com/labstack/echo/v4`): similar in spirit to Gin, with an `echo.Context` and handlers that return `error`.
- **Fiber**: Express-style API built on `fasthttp`, which is **not** `net/http` compatible. Many standard library packages and middleware will not work with it, so choose it knowingly.
- **huma**, **chi with oapi-codegen**, and **ConnectRPC**: API-first tools that generate documentation or code from a specification.

### chi in practice

This program builds a router with nested routes, request IDs, panic recovery, a timeout, and an authentication middleware that checks a JWT. It runs against an in-process test server.

```go
package main

import (
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"net/http/httptest"
	"time"

	"github.com/go-chi/chi/v5"
	"github.com/go-chi/chi/v5/middleware"
	"github.com/golang-jwt/jwt/v5"
)

var secret = []byte("change-me-use-a-long-random-secret-from-a-vault")

func issueToken(user string) (string, error) {
	claims := jwt.RegisteredClaims{
		Issuer:    "demo",
		Subject:   user,
		ExpiresAt: jwt.NewNumericDate(time.Now().Add(15 * time.Minute)),
		IssuedAt:  jwt.NewNumericDate(time.Now()),
	}
	return jwt.NewWithClaims(jwt.SigningMethodHS256, claims).SignedString(secret)
}

func auth(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		raw := r.Header.Get("Authorization")
		const prefix = "Bearer "
		if len(raw) <= len(prefix) || raw[:len(prefix)] != prefix {
			http.Error(w, "missing token", http.StatusUnauthorized)
			return
		}
		var claims jwt.RegisteredClaims
		_, err := jwt.ParseWithClaims(raw[len(prefix):], &claims,
			func(t *jwt.Token) (any, error) { return secret, nil },
			jwt.WithValidMethods([]string{"HS256"}), // never trust the algorithm named in the token
			jwt.WithIssuer("demo"),
			jwt.WithExpirationRequired(),
		)
		if err != nil {
			http.Error(w, "invalid token", http.StatusUnauthorized)
			return
		}
		w.Header().Set("X-User", claims.Subject)
		next.ServeHTTP(w, r)
	})
}

func newRouter() http.Handler {
	r := chi.NewRouter()
	r.Use(middleware.RequestID, middleware.Recoverer, middleware.Timeout(5*time.Second))

	r.Get("/health", func(w http.ResponseWriter, r *http.Request) { io.WriteString(w, "ok") })

	r.Route("/api", func(r chi.Router) {
		r.Use(auth) // applies to everything under /api
		r.Get("/users/{id}", func(w http.ResponseWriter, r *http.Request) {
			json.NewEncoder(w).Encode(map[string]string{"id": chi.URLParam(r, "id")})
		})
	})
	return r
}

func main() {
	srv := httptest.NewServer(newRouter())
	defer srv.Close()

	get := func(path, token string) {
		req, _ := http.NewRequest("GET", srv.URL+path, nil)
		if token != "" {
			req.Header.Set("Authorization", "Bearer "+token)
		}
		resp, err := http.DefaultClient.Do(req)
		if err != nil {
			fmt.Println(err)
			return
		}
		defer resp.Body.Close()
		b, _ := io.ReadAll(resp.Body)
		fmt.Printf("%s -> %d %s", path, resp.StatusCode, b)
		if len(b) == 0 || b[len(b)-1] != '\n' {
			fmt.Println()
		}
	}

	tok, _ := issueToken("ana")
	get("/health", "")
	get("/api/users/7", "")
	get("/api/users/7", tok)
	get("/api/users/7", "garbage")
}
```

Output:

```
/health -> 200 ok
/api/users/7 -> 401 missing token
/api/users/7 -> 200 {"id":"7"}
/api/users/7 -> 401 invalid token
```

Compare with the standard library version of Chapter 31: the handler bodies are the same. Only routing and grouping changed. That is the point of choosing a router that stays compatible with `net/http`.

### JWT: useful, and easy to get wrong

A **JSON Web Token** is a signed, base64-encoded bundle of claims: who the user is, who issued the token, when it expires. The server can verify it with no database lookup. `github.com/golang-jwt/jwt/v5` is the common Go library.

Rules for using JWTs safely:
1. **Restrict the signing method** (`WithValidMethods`). Attacks have worked by changing the token header to `none` or by switching from an asymmetric algorithm to HMAC. Never let the token decide how it is verified.
2. **Always require and check expiry**, and keep lifetimes short (minutes). Use a refresh token, stored and revocable on the server, for longer sessions.
3. **Check issuer and audience** when more than one service issues tokens.
4. **Protect the key.** For HMAC, use a long random secret. For several services, prefer an asymmetric algorithm (EdDSA or ES256), so only the issuer holds the private key.
5. **Do not put sensitive data in the payload.** It is only encoded, not encrypted. Anyone can read it.
6. **Plan for revocation.** A stolen token is valid until it expires. Short lifetimes, a deny list of token IDs, or server-side sessions address this.
7. For browser applications, a plain **server-side session** with a secure cookie is often simpler and safer than JWTs. Use JWTs when you need stateless verification across services.

### Request validation

Decoding JSON only checks the shape. You must still check the **content**. The popular `github.com/go-playground/validator/v10` library validates structs through tags:

```go
type SignUp struct {
	Email    string `json:"email"    validate:"required,email"`
	Password string `json:"password" validate:"required,min=12,max=72"`
	Age      int    `json:"age"      validate:"gte=18,lte=120"`
}

var validate = validator.New()

func (s SignUp) Check() error {
	if err := validate.Struct(s); err != nil {
		var verrs validator.ValidationErrors
		if errors.As(err, &verrs) {
			for _, fe := range verrs {
				// fe.Field() is the field name, fe.Tag() the failed rule
				return fmt.Errorf("field %s failed rule %s", fe.Field(), fe.Tag())
			}
		}
		return err
	}
	return nil
}
```

For simple cases, a hand-written `Validate() error` method is clear and has no dependency. Validate at the edge, and return `422 Unprocessable Entity` or `400` with a field-by-field error body.

### Gin and Echo, side by side

Gin:

```go
r := gin.Default() // logger and recovery middleware included
r.GET("/users/:id", func(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"id": c.Param("id")})
})
r.POST("/users", func(c *gin.Context) {
	var in SignUp
	if err := c.ShouldBindJSON(&in); err != nil { // decodes and validates using struct tags
		c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
		return
	}
	c.JSON(http.StatusCreated, in)
})
r.Run(":8080")
```

Echo:

```go
e := echo.New()
e.Use(middleware.Recover(), middleware.RequestID())
e.GET("/users/:id", func(c echo.Context) error {
	return c.JSON(http.StatusOK, map[string]string{"id": c.Param("id")})
})
e.Logger.Fatal(e.Start(":8080"))
```

Both are productive. The costs are lock-in to their context type and their own idioms. If you value the long-term stability of standard `net/http`, prefer chi or the standard mux.

### Other everyday web libraries

- **CORS:** `github.com/rs/cors` configures cross-origin access narrowly. Never use a wildcard origin for APIs with credentials.
- **Rate limiting:** `golang.org/x/time/rate` as middleware keyed by client (Chapter 43).
- **Sessions:** `github.com/alexedwards/scs` or `gorilla/sessions`, with secure cookie attributes (Chapter 31).
- **CSRF:** the standard library's cross-origin protection in recent releases, or `gorilla/csrf`.
- **HTML:** the standard `html/template`, or **templ** (`a-h/templ`), which gives type-checked HTML components in Go. Combine with **htmx** for interactive pages without a JavaScript framework.
- **HTTP clients:** `hashicorp/go-retryablehttp` adds retries with backoff, and `go-resty` offers a fluent API. The standard client plus your own retry helper (Chapter 31) is enough for many programs.
- **OpenAPI:** `oapi-codegen` generates server interfaces and clients from a spec.
- **WebSockets:** Chapter 32.
- **Reverse proxy and load balancing:** `net/http/httputil.ReverseProxy` with the `Rewrite` hook (not the older `Director`).
- **Metrics and tracing:** the Prometheus client library and OpenTelemetry.

### Choosing without regret
1. Start with the standard library.
2. Add chi when you need route groups.
3. Keep business logic in packages that know nothing about the web framework. Then swapping the HTTP layer is a small job.
4. Pin versions and read changelogs before upgrading.

### Common mistakes
- Accepting any JWT algorithm, or never checking expiry.
- Using a wildcard CORS origin together with cookies.
- Leaking framework types (`*gin.Context`) into business logic.
- Choosing a framework for features you will never use.
- Putting validation only in the front end.

### Best practices
- Keep middleware order deliberate: recovery, request ID, logging, timeout, authentication.
- Return one consistent error format.
- Write handler tests with `httptest` (Chapter 34), so a router swap does not break behavior.

### Exercises
1. [easy] Re-implement the items API from Chapter 31 with chi, with identical tests.
2. [easy] Add an `/api/me` route that returns the authenticated user's name from the token.
3. [medium] Add a refresh-token endpoint: a long-lived opaque token stored on the server that issues a new short access token.
4. [medium] Write a per-IP rate limit middleware using `x/time/rate` and a map with cleanup.
5. [hard] Switch the token signing to Ed25519 (EdDSA), with the private key in one service and the public key in another.
6. [hard] Generate a server interface from an OpenAPI file with `oapi-codegen` and implement it.

### Mini challenge
Build a **notes API** with sign-up, login (bcrypt, Chapter 30), JWT access tokens, per-user notes, validation, rate limiting, request IDs, structured logs, and tests for every status code you return.

### Go deeper
Go Cookbook chapter 17; Learning Go chapter 13; Network Programming with Go chapters 9 to 11.

***

## Chapter 42: Data Libraries

[Back to the table of contents](#table-of-contents)

### What you will learn
- A sensible way to choose between `database/sql`, pgx, sqlc, and ORMs
- PostgreSQL with pgx
- Type-safe SQL with sqlc
- GORM basics
- Redis and embedded key-value stores
- Migrations

These libraries build on Chapter 33. The snippets show the idiomatic core of each. Check the library documentation for the version you install.

### Start here: working with data stores through libraries

#### The layers between your code and a database

In Chapter 33 you used `database/sql` with SQL text. Libraries add other layers. From the lowest to the highest:

1. **Driver:** the code that speaks one database's network protocol (PostgreSQL, MySQL, SQLite). `database/sql` is the common front, drivers are plug-ins. **pgx** is the leading driver for PostgreSQL and also has its own more powerful interface.
2. **Query helpers:** small tools that remove repetition, such as copying rows into structs (`sqlx`).
3. **Code generators:** you write real SQL in `.sql` files, and a tool like **sqlc** generates type-checked Go functions from it. If the SQL does not match your table definitions, the generation fails at build time instead of crashing in production.
4. **ORM** (**o**bject-**r**elational **m**apper): a library such as **GORM** that maps tables to structs and builds the SQL from method calls like `db.First(&user, 1)`. It is fast to start with. The risks are hidden queries and a harder time when you need something unusual, so learn SQL first.

None is "best". A sensible beginner path: `database/sql` to learn, then sqlc or pgx for real projects.

#### Other kinds of data stores

- **Key-value store:** like one giant map from keys to values, with no tables. Very fast. **Redis** is the best known: it runs as a separate server, keeps data in memory (and can save it to disk), and is used as a **cache**, for **sessions**, and for counters.
- **Embedded store:** a database that lives inside your program's own file, with no server: **SQLite** (SQL), **bbolt** and **Badger** (key-value).
- **Document store:** stores JSON-like documents, such as MongoDB.

#### A cache with an expiry time (TTL)

Caches (Chapter 25) forget old answers. A **TTL** (time to live) is how long an entry may be used before it expires. Here is the idea in a tiny key-value store, with a clock that we control so that the output is predictable:

```go
package main

import (
	"fmt"
	"time"
)

type entry struct {
	value   string
	expires time.Time
}

type Store struct {
	items map[string]entry
	now   func() time.Time // lets us fake the clock
}

func (s *Store) Set(key, value string, ttl time.Duration) {
	s.items[key] = entry{value: value, expires: s.now().Add(ttl)}
}

func (s *Store) Get(key string) (string, bool) {
	e, ok := s.items[key]
	if !ok || s.now().After(e.expires) {
		return "", false // missing or expired
	}
	return e.value, true
}

func main() {
	clock := time.Date(2026, 1, 1, 12, 0, 0, 0, time.UTC)
	store := &Store{items: map[string]entry{}, now: func() time.Time { return clock }}

	store.Set("session:42", "ana", 10*time.Minute)

	v, ok := store.Get("session:42")
	fmt.Println(v, ok) // ana true

	clock = clock.Add(11 * time.Minute) // time passes
	v, ok = store.Get("session:42")
	fmt.Printf("%q %v\n", v, ok) // "" false: it expired
}
```

Redis does this for you, and for many programs at once, over the network.

#### Migrations and connection pools, again

- A **migration** is a numbered script that changes the database structure (add a table, add a column). Keep them in version control and apply them with a tool such as `golang-migrate`, so that every environment ends up with the same structure.
- A **connection pool** keeps a limited number of connections open and reuses them, because opening one is slow. Set its size to match what the database can handle.

#### Choosing, in short
- Learning: `database/sql` with SQLite.
- A PostgreSQL service: sqlc with pgx.
- Caching and counters: Redis.
- A small local tool: SQLite or bbolt.

### How to choose

- **Plain `database/sql`** with a driver: universal, no magic, a little repetitive.
- **pgx**: the best choice for PostgreSQL. A native interface with a connection pool, richer types, batch queries, `COPY`, and `LISTEN` and `NOTIFY`. It can also act as a `database/sql` driver.
- **sqlc**: you write SQL, it generates type-safe Go functions. You keep full SQL power and compile-time checking of queries against your schema. Many teams consider it the best default for new services.
- **sqlx**: tiny helpers over `database/sql` (named parameters, scanning into structs).
- **GORM, ent, bun**: object-relational mappers. They speed up simple CRUD but can hide slow queries. Learn SQL first, and log the queries they generate.
- **Query builders** like Squirrel: compose dynamic SQL safely (filters that vary at runtime).

### pgx for PostgreSQL

```go
import (
	"context"
	"errors"

	"github.com/jackc/pgx/v5"
	"github.com/jackc/pgx/v5/pgxpool"
)

type User struct {
	ID    int64  `db:"id"`
	Name  string `db:"name"`
	Email string `db:"email"`
}

func run(ctx context.Context, dsn string) error {
	pool, err := pgxpool.New(ctx, dsn) // dsn from the environment, never hard-coded
	if err != nil {
		return err
	}
	defer pool.Close()

	// one row
	var name string
	err = pool.QueryRow(ctx, "SELECT name FROM users WHERE id = $1", 42).Scan(&name)
	if errors.Is(err, pgx.ErrNoRows) {
		return errors.New("user not found")
	}

	// many rows into structs
	rows, err := pool.Query(ctx, "SELECT id, name, email FROM users WHERE name LIKE $1", "A%")
	if err != nil {
		return err
	}
	users, err := pgx.CollectRows(rows, pgx.RowToStructByName[User])
	if err != nil {
		return err
	}
	_ = users

	// a transaction
	tx, err := pool.Begin(ctx)
	if err != nil {
		return err
	}
	defer tx.Rollback(ctx) // harmless after a successful commit
	if _, err := tx.Exec(ctx, "UPDATE accounts SET balance = balance - $1 WHERE id = $2", 50, 1); err != nil {
		return err
	}
	return tx.Commit(ctx)
}
```

Notes:
- PostgreSQL placeholders are `$1`, `$2`, and so on.
- `pgxpool` is safe for concurrent use. Share one pool per process, and tune `MaxConns` against the database limit.
- `pgx.ErrNoRows` is the "not found" signal, like `sql.ErrNoRows`.
- The `defer tx.Rollback(ctx)` after `Begin` is a common and safe pattern, because rolling back an already committed transaction is a no-op error you can ignore.

### sqlc: SQL in, Go out

With sqlc, SQL is the source of truth. You provide three things:

`sqlc.yaml`:

```yaml
version: "2"
sql:
  - engine: "postgresql"
    queries: "queries.sql"
    schema: "schema.sql"
    gen:
      go:
        package: "db"
        out: "db"
        sql_package: "pgx/v5"
```

`schema.sql`:

```sql
CREATE TABLE users (
  id    BIGSERIAL PRIMARY KEY,
  name  TEXT NOT NULL,
  email TEXT NOT NULL UNIQUE
);
```

`queries.sql`:

```sql
-- name: GetUser :one
SELECT * FROM users WHERE id = $1;

-- name: ListUsers :many
SELECT * FROM users ORDER BY name;

-- name: CreateUser :one
INSERT INTO users (name, email) VALUES ($1, $2) RETURNING *;
```

Run `sqlc generate`. You get a `db` package with a `User` struct and methods you call like normal Go functions:

```go
queries := db.New(pool)

u, err := queries.CreateUser(ctx, db.CreateUserParams{Name: "Ana", Email: "ana@example.com"})
got, err := queries.GetUser(ctx, u.ID)
all, err := queries.ListUsers(ctx)
```

If a query does not match your schema (a misspelled column, a wrong parameter type), generation fails at build time instead of crashing in production. Use `queries.WithTx(tx)` to run the same methods inside a transaction.

### GORM

GORM maps structs to tables and builds queries from method chains:

```go
import (
	"gorm.io/driver/sqlite"
	"gorm.io/gorm"
)

type Product struct {
	gorm.Model // ID, CreatedAt, UpdatedAt, DeletedAt
	Code       string
	Price      uint
}

db, err := gorm.Open(sqlite.Open("test.db"), &gorm.Config{})
if err != nil {
	panic(err)
}

db.AutoMigrate(&Product{})                 // create or update the table
db.Create(&Product{Code: "D42", Price: 100})

var p Product
db.First(&p, "code = ?", "D42")            // always use placeholders
db.Model(&p).Update("Price", 200)
db.Delete(&p)                              // soft delete when gorm.Model is embedded
```

Cautions: `AutoMigrate` is convenient for prototypes, but use explicit migration files for production. Soft deletes and implicit hooks can surprise you. Pass `db.WithContext(ctx)` so queries honor cancellation. Check `result.Error` on every call, because GORM reports errors on the result object.

### Redis

`github.com/redis/go-redis/v9` is the standard client:

```go
rdb := redis.NewClient(&redis.Options{Addr: "localhost:6379"})
defer rdb.Close()

if err := rdb.Set(ctx, "session:42", "ana", 15*time.Minute).Err(); err != nil {
	return err
}
val, err := rdb.Get(ctx, "session:42").Result()
if errors.Is(err, redis.Nil) {
	// the key does not exist or has expired
}
```

Typical uses are caches, sessions, rate limits (atomic `INCR` with expiry), distributed locks (use a vetted library, since naive locks are subtle), and pub/sub or streams for light messaging.

### Embedded stores

When you want persistence with no server, use an embedded key-value store:

- **bbolt** (`go.etcd.io/bbolt`): a transactional, B+tree store in a single file. One writer at a time, many readers.
- **Badger**: an LSM-tree store tuned for write-heavy workloads.
- **SQLite** through `modernc.org/sqlite` (no cgo) or `mattn/go-sqlite3` (cgo), which is often the best embedded choice, because you get SQL.

```go
db, err := bolt.Open("app.db", 0o600, &bolt.Options{Timeout: time.Second})
if err != nil {
	return err
}
defer db.Close()

err = db.Update(func(tx *bolt.Tx) error { // read-write transaction
	b, err := tx.CreateBucketIfNotExists([]byte("settings"))
	if err != nil {
		return err
	}
	return b.Put([]byte("theme"), []byte("dark"))
})

err = db.View(func(tx *bolt.Tx) error { // read-only transaction
	v := tx.Bucket([]byte("settings")).Get([]byte("theme"))
	fmt.Println(string(v))
	return nil
})
```

### Migrations

Use a migration tool so schema changes are versioned and repeatable.

- **golang-migrate**: numbered `up` and `down` SQL files, a command-line tool and a library.
- **goose**: similar, with the option to write migrations in Go.
- **Atlas**: declarative schema management with diff and lint features.

A typical workflow with golang-migrate:

```
migrate create -ext sql -dir migrations -seq create_users
migrate -path migrations -database "$DATABASE_URL" up
```

Run migrations as a separate step in deployment (a job that finishes before the new version starts), not from many application instances at once.

### Other databases
- **MongoDB:** the official `go.mongodb.org/mongo-driver` package.
- **Elasticsearch and OpenSearch:** official clients.
- **Cassandra and ScyllaDB:** `gocql`.
- **ClickHouse, DuckDB, and others:** each has a Go driver, often with a `database/sql` adapter.

### Common mistakes
- Using an ORM to avoid learning SQL, then being unable to debug slow queries.
- Auto-migrating production schemas from application start-up.
- Building SQL with `fmt.Sprintf` and user input, even "just once".
- Forgetting to close rows, or to roll back transactions.
- Sharing one embedded database file between several writer processes.

### Best practices
- Prefer sqlc or pgx for PostgreSQL services.
- Log slow queries and measure pool wait times.
- Keep SQL migrations in version control and review them like code.
- Put the data access layer behind an interface and test with a real database in CI.

### Exercises
1. [easy] Create the users schema above in a local PostgreSQL (Docker is easiest) and query it with pgx.
2. [easy] Generate a sqlc package for a `books` table with `GetBook`, `ListBooks`, and `CreateBook`.
3. [medium] Add a unique-violation case to `CreateUser` and map the PostgreSQL error to a domain error `ErrEmailTaken`.
4. [medium] Implement a Redis-backed rate limiter that allows 10 requests per minute per user.
5. [hard] Build a transactional outbox: write a row and an event row in one transaction, and a worker that publishes events and marks them sent.
6. [hard] Compare the same read-heavy endpoint implemented with GORM and with sqlc: lines of code, query count, and latency under load.

### Mini challenge
Build a **bookmark service** backed by PostgreSQL with sqlc, migrations, and a Redis cache for popular reads with invalidation on writes.

### Go deeper
Go Standard Library Cookbook chapter 8; Go Cookbook chapters 17 and 18; Chapter 33 of this book.

***

## Chapter 43: Testing, Logging, and Utility Libraries

[Back to the table of contents](#table-of-contents)

### What you will learn
- Assertions and diffs with testify and go-cmp
- Structured loggers: zerolog and zap
- Rate limiting, UUIDs, configuration files, and file watching
- Worker pool and helper libraries worth knowing

### Start here: helper libraries for testing, logging, and everyday tasks

#### Assertion libraries

In Chapter 34 you checked results with plain `if got != want { t.Errorf(...) }`. An **assertion library** such as **testify** gives short helpers: `assert.Equal(t, want, got)` reports the difference for you. `require.NoError(t, err)` stops the test immediately when it fails, which avoids a cascade of confusing follow-up errors. A comparison library such as **go-cmp** prints a clear difference between two complicated values. They are conveniences, not necessities.

A **mock** is a test stand-in that also records or checks how it was called. Tools like `mockery` and `gomock` **generate** mocks from interfaces. For small interfaces, writing your own tiny fake is usually clearer.

**goleak** checks at the end of a test that no goroutines were left running (Chapter 27).

#### Faster loggers

`log/slog` (Chapter 15) is enough for most programs. **zerolog** and **zap** are popular alternatives that focus on speed and avoiding memory allocation, useful in programs that log very heavily.

#### Rate limiting: the token bucket

To protect a service from being flooded, you limit how often something may happen. The classic method is the **token bucket**. Picture a bucket that holds tokens. Every action must take one token. Tokens are added at a steady rate, up to a maximum (the **burst**). If the bucket is empty, the action is refused or has to wait. So you allow short bursts (use the stored tokens) but keep the long-term rate under control.

```go
package main

import (
	"fmt"
	"time"

	"golang.org/x/time/rate"
)

func main() {
	// refill 1 token per second, hold at most 2
	limiter := rate.NewLimiter(rate.Every(time.Second), 2)

	for i := 1; i <= 3; i++ {
		fmt.Println("request", i, "allowed:", limiter.Allow())
	}
}
```

Output: requests 1 and 2 are allowed (the bucket started with 2 tokens), and request 3 is refused because no time has passed to refill. `limiter.Wait(ctx)` waits instead of refusing.

#### UUIDs: identifiers that do not need coordination

A **UUID** (universally unique identifier) is a 128-bit number, written as 36 characters like `3f2504e0-4f89-41d3-9a0c-0305e82c3301`. You can create them anywhere, with no central counter, and the chance of two being equal is astronomically small. Versions differ in how they are made: **version 4** is random, **version 7** starts with the current time, so new ones sort after older ones, which is gentler on database indexes.

```go
id := uuid.New()          // random (version 4)
fmt.Println(len(id.String())) // 36
```

A UUID is an **identifier**, not a secret: do not use it as a password.

#### Environment files

A `.env` file holds `KEY=value` lines for local development. The **godotenv** library loads them into the environment (Chapter 14). Never commit a `.env` file containing real secrets to version control.

#### Watching files

**fsnotify** tells your program when files change, using facilities of the operating system, so that you do not have to check repeatedly. It is how "reload on save" works. Editors often save by writing a new file and renaming it, so watch the **folder**, and expect several events for one save.

#### Cron: schedules written as five fields

**Cron** is a long-standing way to describe schedules: five fields for minute, hour, day of month, month, and day of week, where `*` means "every". For example `30 2 * * *` means "at 02:30 every day" and `*/15 * * * *` means "every 15 minutes". The `robfig/cron` library runs Go functions on such schedules.

#### Before you add any library: a checklist
1. Do you really need it? Could 20 lines of your own code do it?
2. Is it maintained (recent releases, answered issues)?
3. Who else uses it?
4. How many other libraries does it bring along? (`go mod graph` shows).
5. What is its license?
6. Does `govulncheck` report problems?

Every dependency is code you did not write, and responsibility for it becomes yours.

### testify and go-cmp

The standard `testing` package has no assertions. Many teams add **testify**, which shortens test code, and **go-cmp**, which shows a readable diff for complex values.

```go
// file: calc/calc.go
package calc

import "errors"

var ErrNegative = errors.New("negative input")

type User struct {
	ID    int
	Name  string
	Tags  []string
	Admin bool
}

func Double(n int) (int, error) {
	if n < 0 {
		return 0, ErrNegative
	}
	return n * 2, nil
}

func NewUser(name string) User {
	return User{ID: 7, Name: name, Tags: []string{"new"}}
}
```

```go
// file: calc/calc_test.go
package calc_test

import (
	"testing"

	"github.com/google/go-cmp/cmp"
	"github.com/google/go-cmp/cmp/cmpopts"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"

	"example.com/lab/calc"
)

func TestDouble(t *testing.T) {
	got, err := calc.Double(21)
	require.NoError(t, err)  // require stops the test on failure
	assert.Equal(t, 42, got) // assert records the failure and continues

	_, err = calc.Double(-1)
	assert.ErrorIs(t, err, calc.ErrNegative)
}

func TestCollections(t *testing.T) {
	assert.Len(t, []int{1, 2, 3}, 3)
	assert.Contains(t, "hello world", "world")
	assert.ElementsMatch(t, []int{3, 1, 2}, []int{1, 2, 3}) // same items, any order
}

func TestUserDiff(t *testing.T) {
	want := calc.User{Name: "ana", Tags: []string{"new"}}
	got := calc.NewUser("ana")

	// ignore a field we do not care about, and get a readable diff on failure
	if diff := cmp.Diff(want, got, cmpopts.IgnoreFields(calc.User{}, "ID")); diff != "" {
		t.Errorf("mismatch (-want +got):\n%s", diff)
	}
}
```

Which to use:
- `assert` versus `require`: `require` ends the test at the first failure, which avoids a cascade of confusing follow-up errors (for example nil pointer panics after a failed setup).
- testify's `mock` package and `suite` package exist, but plain fakes (Chapter 34) are usually simpler than mock expectations.
- `go-cmp` is stricter than `reflect.DeepEqual` (it panics on unexported fields unless you provide options, which prevents silent mistakes) and its diff output makes failures obvious.

### Mocks and generators

For large interfaces, generators write the fakes for you: `mockery` (works with testify) and `go.uber.org/mock` (the maintained fork of gomock). Use them when an interface has many methods and you only care about a few calls. For small interfaces, write the fake by hand.

### Goroutine leak checks

`go.uber.org/goleak` fails tests that finish with extra goroutines still running:

```go
func TestMain(m *testing.M) {
	goleak.VerifyTestMain(m)
}
```

### Structured logging: zerolog and zap

You already have `log/slog` (Chapter 15). Two popular alternatives emphasize speed and low allocation.

**zerolog** has a chaining API and writes JSON:

```go
package main

import (
	"errors"
	"os"

	"github.com/rs/zerolog"
)

func main() {
	logger := zerolog.New(os.Stdout).With().Str("service", "api").Logger()

	logger.Info().Str("user", "ana").Int("attempt", 2).Msg("login")
	logger.Error().Err(errors.New("disk full")).Msg("write failed")
	logger.Debug().Msg("hidden: the default level is debug, so this prints too")

	zerolog.SetGlobalLevel(zerolog.InfoLevel)
	logger.Debug().Msg("now suppressed")
}
```

Output (no timestamp, because we did not ask for one with `.Timestamp()`):

```
{"level":"info","service":"api","user":"ana","attempt":2,"message":"login"}
{"level":"error","service":"api","error":"disk full","message":"write failed"}
{"level":"debug","service":"api","message":"hidden: the default level is debug, so this prints too"}
```

**zap** (`go.uber.org/zap`) offers a fast `Logger` and a friendlier `SugaredLogger`:

```go
logger, _ := zap.NewProduction() // JSON, info level
defer logger.Sync()
logger.Info("login", zap.String("user", "ana"), zap.Int("attempt", 2))
```

Since Go 1.21, `slog` covers most needs with no dependency. Choose zerolog or zap when you need their performance profile or already use them. You can also plug third-party engines in behind the `slog.Handler` interface.

### Rate limiting with x/time/rate

`golang.org/x/time/rate` implements a **token bucket**. A limiter has a refill rate and a burst size.

```go
package main

import (
	"fmt"
	"time"

	"golang.org/x/time/rate"
)

func main() {
	// refill one token every 50 ms, hold at most 2 tokens
	lim := rate.NewLimiter(rate.Every(50*time.Millisecond), 2)

	for i := 1; i <= 3; i++ {
		fmt.Println("request", i, "allowed:", lim.Allow()) // true, true, false
	}

	time.Sleep(60 * time.Millisecond)
	fmt.Println("after a pause:", lim.Allow()) // true: a token was refilled
}
```

Use `Allow()` to reject (HTTP 429), `Wait(ctx)` to delay until a token is available, and `Reserve()` for custom scheduling. For per-client limits, keep a map from client key to limiter, protect it with a mutex, and remove idle entries.

### UUIDs

`github.com/google/uuid` creates and parses UUIDs. (A UUID package was added to the standard library in Go 1.27, so new code may prefer it, but this module is widely used.)

```go
package main

import (
	"fmt"

	"github.com/google/uuid"
)

func main() {
	id := uuid.New() // random (version 4)
	parsed, err := uuid.Parse(id.String())
	fmt.Println(parsed == id, err) // true <nil>

	ordered, err := uuid.NewV7()        // time-ordered: better for database index locality
	fmt.Println(ordered.Version(), err) // VERSION_7 <nil>
}
```

Version 7 UUIDs start with a timestamp, so new rows land near each other in an index. Random version 4 values spread inserts everywhere, which can slow large tables. Never rely on a UUID being unguessable unless it is random (version 4 or the random part of version 7), and never use it as a password or secret.

### Configuration helpers

- **Viper** (Chapter 38) for layered configuration.
- **godotenv** (`github.com/joho/godotenv`) loads `KEY=value` lines from a `.env` file into the environment for local development. Never commit real secrets in `.env` files.

```go
package main

import (
	"fmt"
	"strings"

	"github.com/joho/godotenv"
)

func main() {
	env, err := godotenv.Parse(strings.NewReader("PORT=8080\nDEBUG=true\n# a comment\nNAME=\"my app\""))
	fmt.Println(env["PORT"], env["DEBUG"], env["NAME"], err) // 8080 true my app <nil>
	// godotenv.Load() would instead set these in the process environment for you
}
```

- **envconfig** and **env** libraries decode environment variables into structs.

### Watching files

`github.com/fsnotify/fsnotify` reports file and directory changes using the operating system's facilities. Combine it with the debounce pattern (Chapter 24) and the atomic config swap (Chapter 26) for hot reload:

```go
package main

import (
	"fmt"
	"os"
	"path/filepath"
	"time"

	"github.com/fsnotify/fsnotify"
)

func main() {
	dir, _ := os.MkdirTemp("", "watch")
	defer os.RemoveAll(dir)

	w, err := fsnotify.NewWatcher()
	if err != nil {
		panic(err)
	}
	defer w.Close()
	if err := w.Add(dir); err != nil { // watch the directory, not individual files
		panic(err)
	}

	os.WriteFile(filepath.Join(dir, "a.txt"), []byte("hi"), 0o644)

	select {
	case ev := <-w.Events:
		fmt.Println(ev.Op, filepath.Base(ev.Name)) // CREATE a.txt
	case err := <-w.Errors:
		fmt.Println("error:", err)
	case <-time.After(2 * time.Second):
		fmt.Println("no event")
	}
}
```

Editors often save by writing a temporary file and renaming it, so watch the **directory** and expect several events (create, write, rename, chmod) for one save.

### Scheduling, pools, and helpers
- **Cron-style schedules:** `github.com/robfig/cron/v3` runs functions on cron expressions. For simple cases, a ticker (Chapter 24) is enough.
- **Worker pools:** `github.com/panjf2000/ants` and `github.com/sourcegraph/conc` provide pools and structured concurrency helpers. The standard `errgroup` with `SetLimit` covers most needs.
- **Filesystem abstraction:** `github.com/spf13/afero` gives an in-memory filesystem for tests (the standard `fstest.MapFS` is read-only).
- **Generic helpers:** `github.com/samber/lo` offers Lodash-like functions. With the standard `slices` and `maps` packages you rarely need it.
- **Retry and circuit breaking:** `github.com/cenkalti/backoff` and `github.com/sony/gobreaker`.
- **Time:** `github.com/jonboulle/clockwork` provides a fake clock for tests, though `testing/synctest` (Chapter 37) is now often better.
- **Pretty printing and debugging:** `github.com/davecgh/go-spew`, `github.com/k0kubun/pp`.

### Evaluating a dependency

Before adding any module, check:
1. **Maintenance:** recent commits and releases, responsive issues.
2. **Popularity and real use:** who depends on it?
3. **Size of its dependency tree:** `go mod graph` shows what you inherit.
4. **License** compatibility.
5. **Security record:** `govulncheck`, and the advisories on GitHub.
6. **Could 50 lines of your own code do it?** A little copying is better than a little dependency.

### Common mistakes
- Adding testify only to use `assert.Equal` on simple values, when `==` works.
- Comparing complex values with `reflect.DeepEqual` and getting unreadable failure output.
- Treating UUIDs as secrets.
- Watching single files with fsnotify and missing editor save patterns.
- Letting an `.env` file with real secrets reach version control.

### Best practices
- Use `require` for setup steps and `assert` for the checks that follow.
- Prefer `slog` unless you have a measured reason.
- Wrap third-party types behind your own small interfaces at the boundaries.
- Keep your dependency list short and reviewed.

### Exercises
1. [easy] Convert one of your table-driven tests to testify and compare readability.
2. [easy] Generate five version 7 UUIDs and print them to see they sort in creation order.
3. [medium] Write a per-IP rate limiter middleware using `x/time/rate`, with idle limiter cleanup.
4. [medium] Add fsnotify hot reload to a configuration loader using the atomic pointer swap from Chapter 26.
5. [hard] Write a small benchmark comparing `slog`, `zerolog`, and `zap` writing to `io.Discard`, with allocations reported.
6. [hard] Build a custom `slog.Handler` that forwards to zerolog.

### Mini challenge
Write a **test toolkit** package for your team: helpers for temp directories, fake clocks (using `synctest` or an interface), HTTP test servers, and golden files, with its own tests and documentation examples.

### Go deeper
Go Cookbook chapters 4 and 18; Go Standard Library Cookbook chapters 1 and 11.

***

## Chapter 44: Security and Network Tooling Libraries

[Back to the table of contents](#table-of-contents)

### What you will learn
- The extended cryptography and networking modules
- Parsing HTML and scraping responsibly
- Writing and querying DNS servers
- SSH clients
- Packet capture and browser automation
- The ethics and law around security tools

### Start here: security tooling basics, and the rules of the game

#### A short, necessary warning

The techniques and libraries in this chapter are used by security professionals to **test and defend** systems. Using them against systems you do not own or have **written permission** to test is illegal in most countries and harms real people. Always work on your own lab machines, or within the **scope** of a signed agreement or a bug bounty program (scope means the exact list of systems and actions you are allowed). Keep notes of what you did, and stay inside the rules. Rate limits and politeness are part of the rules.

#### Terms from the world of security work

- **Reconnaissance (recon):** gathering information about a target, such as which hosts and services exist.
- **Port scanning:** trying to connect to many ports on a host to learn which ones have a service listening. A port that accepts a connection is **open**.
- **Banner:** a greeting a service sends when you connect, often naming the software and version.
- **Fingerprinting:** working out what software a server runs from its behavior.
- **Enumeration:** listing things: subdomains, users, files, services.
- **Vulnerability:** a weakness that could be exploited. **Exploit:** the technique that takes advantage of it.
- **Defense:** hardening, monitoring, and patching so that attacks fail.

#### DNS records, a closer look

Chapter 28 introduced DNS as a phone book. Its entries are **records** of different **types**:

| Type | Meaning | Example |
|:-|:-|:-|
| `A` | name to IPv4 address | `example.com` is `93.184.216.34` |
| `AAAA` | name to IPv6 address | |
| `CNAME` | alias to another name | `www.example.com` is an alias of `example.com` |
| `MX` | where to deliver email for the domain | |
| `TXT` | free text, used for verification and email security | |
| `NS` | which servers are authoritative for the domain | |

A **zone** is the set of records one authority manages. Security people read DNS records to learn how an organization is set up. The library `miekg/dns` lets you build and read raw DNS messages, query a chosen server, and even run a DNS server.

#### HTML is a tree

A web page is HTML: text with **tags** that mark structure, such as `<h1>Title</h1>` or `<a href="/page">link</a>`. Tags nest inside each other, so the whole page forms a **tree**, called the **DOM** (Document Object Model). **Parsing** HTML means turning the text into that tree so that your program can walk through it. Never try to parse HTML with regular expressions: use a parser.

```go
package main

import (
	"fmt"
	"strings"

	"golang.org/x/net/html"
)

func walk(n *html.Node, depth int) {
	if n.Type == html.ElementNode {
		fmt.Printf("%s<%s>\n", strings.Repeat("  ", depth), n.Data) // indent by depth
		depth++
	}
	for c := n.FirstChild; c != nil; c = c.NextSibling {
		walk(c, depth) // recursion (Chapter 5): visit the children
	}
}

func main() {
	page := `<html><body><h1>Title</h1><p>Hi <a href="/x">link</a></p></body></html>`
	doc, err := html.Parse(strings.NewReader(page))
	if err != nil {
		panic(err)
	}
	walk(doc, 0)
}
```

Output (the parser adds the `head` that the page omitted, because real browsers do too):

```
<html>
  <head>
  <body>
    <h1>
    <p>
      <a>
```

The `walk` function is a **recursive** function that visits each node and then its children, which is the natural way to handle tree data.

**Scraping** means extracting data from web pages automatically, and **crawling** means following links from page to page. Be courteous: read the site's `robots.txt` (a file that states what automated visitors may do), limit your request rate, identify your program, and prefer an official API when one exists.

#### SSH, briefly

**SSH** (Secure Shell) lets you log in to another computer and run commands over an encrypted connection. It authenticates with a password or, better, with a **key pair** (Chapter 30). The first time you connect to a server, SSH remembers its **host key** in a file called `known_hosts`. On later connections it checks that the key is the same, which stops an impostor from pretending to be the server. This protection is called **host key verification**, and a program that skips it is exposed to a **man-in-the-middle attack**, where someone sits between you and the server.

#### Packets and capture

A **packet** is one chunk of network traffic (Chapter 28). **Packet capture** records packets as they cross a network interface, to analyze what happens on the wire. Tools such as Wireshark do it graphically, and the Go library `gopacket` lets you do it in code. Capturing traffic that is not yours is a privacy and legal matter: do it only on your own network or with permission.

#### The shape of a well-behaved tool
- It **refuses to run** without an explicit list of targets.
- It has **low default concurrency** and a **rate limit**.
- It sets **timeouts** on everything.
- It **logs** what it did.
- It **reports** its findings in a clear format.
- It is **tested** against servers you create yourself, never against someone else's.

### Why Go for security tooling

Many well-known security tools are written in Go. The reasons match the book: goroutines make scanning, crawling, and brute-force-style workloads easy to parallelize, the `net` package and its ecosystem cover protocols from DNS to SSH, a program compiles to one static binary that runs anywhere without installing a runtime, and cross-compilation is a single command. The code you wrote in Chapters 22 and 28 (worker pools, deadlines) is the same code used inside such tools.

### Responsible use comes first

Tools that scan, crawl, or probe can harm systems and break laws. Follow these rules every time:

1. **Only target systems you own or have written permission to test**, within an agreed scope (hosts, time windows, techniques). Bug bounty programs and penetration test contracts define scope. Stay inside it.
2. **Limit your load.** Use rate limits and concurrency caps (Chapters 22 and 25). A scanner that knocks a service over is an attack.
3. **Respect rules** such as `robots.txt` for crawlers and the terms of the program you test.
4. **Identify yourself** with a clear `User-Agent` when appropriate, and keep logs of what you ran and when.
5. **Handle data carefully.** Store findings and any personal data you encounter securely, and delete what you do not need.
6. **Report responsibly** and give the owner time to fix problems.

### golang.org/x/crypto and golang.org/x/net

These two modules are the "extended standard library".

- **`x/crypto`:** `bcrypt`, `argon2`, `scrypt`, `chacha20poly1305`, `nacl`, `ssh`, `acme/autocert`, `ocsp`, and more.
- **`x/net`:** `html` (a standards-compliant HTML parser), `http2`, `proxy` (SOCKS5 and HTTP proxies), `publicsuffix`, `websocket`, `netutil` (such as `LimitListener`), and `idna`.

### Parsing HTML

Do not parse HTML with regular expressions. Use a real parser. `golang.org/x/net/html` turns markup into a tree, even when the HTML is broken.

```go
package main

import (
	"fmt"
	"strings"

	"golang.org/x/net/html"
)

func links(src string) ([]string, error) {
	doc, err := html.Parse(strings.NewReader(src))
	if err != nil {
		return nil, err
	}
	var out []string
	var walk func(*html.Node)
	walk = func(n *html.Node) {
		if n.Type == html.ElementNode && n.Data == "a" {
			for _, attr := range n.Attr {
				if attr.Key == "href" {
					out = append(out, attr.Val)
				}
			}
		}
		for c := n.FirstChild; c != nil; c = c.NextSibling {
			walk(c)
		}
	}
	walk(doc)
	return out, nil
}

func main() {
	page := `<html><body>
		<a href="/docs">Docs</a>
		<p>text <a href="https://example.com/x?a=1">external</a></p>
		<a>no href</a>
	</body></html>`
	l, err := links(page)
	fmt.Println(l, err) // [/docs https://example.com/x?a=1] <nil>
}
```

For CSS-selector style queries, `github.com/PuerkitoBio/goquery` wraps this parser with a jQuery-like API:

```go
doc, err := goquery.NewDocumentFromReader(resp.Body)
doc.Find("a[href]").Each(func(i int, s *goquery.Selection) {
	href, _ := s.Attr("href")
	fmt.Println(href, s.Text())
})
```

When you turn relative links into absolute ones, use `url.Parse` and `base.ResolveReference(ref)`, and restrict which hosts you follow.

### Crawling: colly and chromedp

- **colly** (`github.com/gocolly/colly/v2`) is a crawling framework with callbacks, domain filters, depth limits, and rate limiting:

```go
c := colly.NewCollector(
	colly.AllowedDomains("example.com"),
	colly.MaxDepth(2),
	colly.UserAgent("my-research-bot/1.0 (contact: me@example.com)"),
)
c.Limit(&colly.LimitRule{DomainGlob: "*", Parallelism: 2, Delay: time.Second})

c.OnHTML("a[href]", func(e *colly.HTMLElement) {
	e.Request.Visit(e.Attr("href")) // colly resolves relative URLs for you
})
c.OnError(func(r *colly.Response, err error) { log.Println("failed:", r.Request.URL, err) })
c.Visit("https://example.com/")
```

- **chromedp** (`github.com/chromedp/chromedp`) drives a real Chrome browser through the DevTools protocol, for pages that need JavaScript to render:

```go
ctx, cancel := chromedp.NewContext(context.Background())
defer cancel()
ctx, cancel = context.WithTimeout(ctx, 30*time.Second)
defer cancel()

var title string
err := chromedp.Run(ctx,
	chromedp.Navigate("https://example.com"),
	chromedp.Text("h1", &title),
)
```

Prefer an official API over scraping whenever one exists.

### DNS with miekg/dns

DNS is everywhere in security work: reconnaissance, resolvers, sinkholes, tunneling detection. `github.com/miekg/dns` is a complete DNS library used by large projects. This program runs a tiny authoritative DNS server on localhost and queries it, with no internet needed.

```go
package main

import (
	"fmt"
	"net"
	"time"

	"github.com/miekg/dns"
)

func main() {
	mux := dns.NewServeMux()
	mux.HandleFunc("example.test.", func(w dns.ResponseWriter, r *dns.Msg) {
		m := new(dns.Msg)
		m.SetReply(r)
		rr, err := dns.NewRR("example.test. 60 IN A 192.0.2.10")
		if err == nil {
			m.Answer = append(m.Answer, rr)
		}
		w.WriteMsg(m)
	})

	pc, err := net.ListenPacket("udp", "127.0.0.1:0")
	if err != nil {
		panic(err)
	}
	started := make(chan struct{})
	server := &dns.Server{PacketConn: pc, Handler: mux, NotifyStartedFunc: func() { close(started) }}
	go server.ActivateAndServe()
	<-started
	defer server.Shutdown()

	client := &dns.Client{Timeout: 2 * time.Second}
	q := new(dns.Msg)
	q.SetQuestion("example.test.", dns.TypeA)
	in, _, err := client.Exchange(q, pc.LocalAddr().String())
	if err != nil {
		panic(err)
	}
	for _, ans := range in.Answer {
		if a, ok := ans.(*dns.A); ok {
			fmt.Println("example.test ->", a.A) // 192.0.2.10
		}
	}
}
```

Standard-library lookups (`net.LookupHost`, `net.Resolver`) are enough for ordinary needs. `miekg/dns` is for when you must build or inspect raw DNS messages, query a specific server, request zone data you are authorized to transfer, or write a server.

### SSH with x/crypto/ssh

`golang.org/x/crypto/ssh` implements SSH clients and servers. The most important rule is the **host key check**. A client that skips it is open to man-in-the-middle attacks.

```go
package main

import (
	"fmt"
	"os"
	"path/filepath"
	"time"

	"golang.org/x/crypto/ssh"
	"golang.org/x/crypto/ssh/knownhosts"
)

func run(addr, user, command string) (string, error) {
	home, err := os.UserHomeDir()
	if err != nil {
		return "", err
	}
	// verify the server against the user's known_hosts file
	hostKeyCallback, err := knownhosts.New(filepath.Join(home, ".ssh", "known_hosts"))
	if err != nil {
		return "", err
	}

	cfg := &ssh.ClientConfig{
		User:            user,
		Auth:            []ssh.AuthMethod{ssh.Password(os.Getenv("SSH_PASSWORD"))},
		HostKeyCallback: hostKeyCallback, // never ssh.InsecureIgnoreHostKey() outside throwaway tests
		Timeout:         5 * time.Second,
	}
	client, err := ssh.Dial("tcp", addr, cfg)
	if err != nil {
		return "", err
	}
	defer client.Close()

	session, err := client.NewSession()
	if err != nil {
		return "", err
	}
	defer session.Close()

	out, err := session.CombinedOutput(command)
	return string(out), err
}

func main() {
	if len(os.Args) < 4 {
		fmt.Println("usage: sshrun host:port user command")
		return
	}
	out, err := run(os.Args[1], os.Args[2], os.Args[3])
	fmt.Print(out)
	if err != nil {
		fmt.Println("error:", err)
	}
}
```

Prefer key-based authentication (`ssh.PublicKeys(signer)`) over passwords, load keys from files with restricted permissions, and never hard-code credentials.

### Packet capture

`github.com/google/gopacket` decodes network packets and can capture live traffic through libpcap (with cgo), or read `pcap` files. It is the foundation for sniffers, intrusion detection experiments, and protocol analyzers. Capturing traffic usually needs elevated privileges and, again, explicit permission on the network you monitor.

### Other useful modules
- **`github.com/projectdiscovery/*`** libraries power popular open source security tools written in Go. They are a good source of real-world code to study.
- **`github.com/google/gopacket`**, **`github.com/mdlayher/*`** (raw sockets, netlink, ICMP), and **`github.com/vishvananda/netlink`** for low-level network control on Linux.
- **`github.com/hashicorp/go-getter`**, **`github.com/go-git/go-git`**: fetching sources and working with Git repositories in pure Go.
- **`github.com/fatih/color`** and the Charm libraries (Chapters 39 and 40) for readable terminal output.
- **`github.com/spf13/cobra`** (Chapter 38) for the command line interface of any tool.

### Putting it together: a tool skeleton

A well-built tool has the same bones every time:

1. **A Cobra CLI** with subcommands, flags, and a plain-text or JSON output mode.
2. **A scope check**: refuse to run without an explicit target list, and optionally a confirmation that you have permission.
3. **A worker pool** with configurable concurrency and a rate limiter.
4. **Deadlines** on every connection and a global context for Ctrl+C.
5. **Structured logs** and a results file in a stable format (JSON lines).
6. **Tests** with local fake servers (Chapter 34), so the tool can be verified without touching real systems.

### Common mistakes
- Disabling TLS or SSH host verification "temporarily" and shipping it.
- Scanning or crawling without rate limits.
- Parsing HTML with regexes.
- Ignoring `robots.txt` and terms of service.
- Running tools against targets outside the agreed scope.
- Keeping scan results with personal data forever.

### Best practices
- Build safe defaults: low concurrency, short timeouts, polite delays.
- Make every network call cancellable.
- Test your tools against servers you create in the test itself.
- Keep notes: scope, dates, commands, findings.

### Exercises
1. [easy] Extract all `<img src>` values from an HTML string using `x/net/html`.
2. [easy] Resolve relative links against a base URL and print the absolute URLs.
3. [medium] Extend the DNS example to answer `AAAA` and `TXT` queries and return `NXDOMAIN` for unknown names.
4. [medium] Write a concurrent TCP connect checker with a worker pool, rate limit, and per-connection timeout, and test it against listeners you open in the test.
5. [hard] Build a polite crawler for a site you own: same-host only, depth limit, rate limit, a `User-Agent`, and a sitemap report of status codes.
6. [hard] Build an SSH command runner for a fleet of lab machines you own, with concurrency limits, per-host timeouts, and a results table.

### Mini challenge
Build **`labscan`**, a command-line tool for your own home lab: it reads a list of hosts from a file, resolves them, checks a set of common ports with a worker pool and rate limit, grabs TLS certificate expiry dates for HTTPS ports, and prints a table (Chapter 39 style) or JSON. Include a required `-scope` file and tests against local fake services. Use it only on machines you own.

### Go deeper
Network Programming with Go chapters 3 to 7 and 14 (sockets, security, TLS); Go Standard Library Cookbook chapters 7 and 9; the modules' own documentation on `pkg.go.dev`.

***
# Part VII: Capstone Projects and Study Plans

## Chapter 45: Capstone Projects

[Back to the table of contents](#table-of-contents)

### How to use this chapter

Reading teaches you what Go can do. **Building** teaches you Go. This chapter gives you ten projects, from small to large. Each one lists what you will practice, a design outline, milestones, requirements, tests, and stretch goals. They are specifications, not step-by-step tutorials. The struggle of designing and debugging is where the learning happens.

For every project:
1. Create a new module and a Git repository on day one.
2. Write a short `README.md` first: what it does, how to run it, what is out of scope.
3. Build the smallest working version, then add features in small steps.
4. Write tests as you go (Chapter 34). Run `go vet`, a linter, and `go test -race` before every commit.
5. Finish each project with a short retrospective: what was hard, what you would change, what you learned.

A good rule is to complete at least one project from each of these groups: **command line**, **network**, **web service**, and **concurrency or performance**.

### Start here: how to turn an idea into a working program

Beginners often know the syntax but freeze in front of a blank file. The skill that fixes this is not a language feature. It is a **process** for breaking a problem down. Follow it for every project in this chapter.

#### Step 1: say what it should do, in plain words

Write a few sentences without any code: "A program that keeps a to-do list. I can add a task, list all tasks, and mark a task as done." These are your **requirements**. Also write what it will **not** do for now (no sync, no web page). Keeping the first version small is how projects get finished. The smallest working version is sometimes called the **MVP** (minimum viable product).

#### Step 2: describe the data

Ask: what things does the program know about? For the to-do list: tasks. What does a task have? An id, a title, a done flag. That is a struct (Chapter 3):

```go
type Task struct {
	ID    int
	Title string
	Done  bool
}
```

#### Step 3: list the operations

Each action becomes a function with clear inputs and outputs (Chapter 5): `add(title)`, `list()`, `done(id)`. If you cannot describe a function in one short sentence, it is probably two functions.

#### Step 4: build the smallest slice first, and run it

Write the data type and one operation, run it, see it work, then add the next. Do not write 500 lines before running anything. Small steps make errors easy to locate, because the bug is in the last thing you changed. This tiny to-do program is built that way. It handles "commands" as lists of words, as a real command-line tool would:

```go
package main

import (
	"fmt"
	"strconv"
	"strings"
)

type Task struct {
	ID    int
	Title string
	Done  bool
}

type TodoList struct {
	tasks  []Task
	nextID int
}

func (l *TodoList) Add(title string) {
	l.nextID++
	l.tasks = append(l.tasks, Task{ID: l.nextID, Title: title})
}

func (l *TodoList) Complete(id int) error {
	for i := range l.tasks {
		if l.tasks[i].ID == id {
			l.tasks[i].Done = true
			return nil
		}
	}
	return fmt.Errorf("no task with id %d", id)
}

func (l *TodoList) Print() {
	for _, t := range l.tasks {
		mark := "[ ]"
		if t.Done {
			mark = "[x]"
		}
		fmt.Println(mark, t.ID, t.Title)
	}
}

// run interprets one command given as a list of words.
func run(l *TodoList, words []string) {
	switch words[0] {
	case "add":
		l.Add(strings.Join(words[1:], " "))
	case "done":
		id, err := strconv.Atoi(words[1])
		if err != nil {
			fmt.Println("error: id must be a number")
			return
		}
		if err := l.Complete(id); err != nil {
			fmt.Println("error:", err)
		}
	case "list":
		l.Print()
	default:
		fmt.Println("unknown command:", words[0])
	}
}

func main() {
	list := &TodoList{}
	script := []string{"add buy milk", "add write code", "list", "done 1", "done 9", "list"}
	for _, line := range script {
		fmt.Println(">", line)
		run(list, strings.Fields(line))
	}
}
```

Output:

```
> add buy milk
> add write code
> list
[ ] 1 buy milk
[ ] 2 write code
> done 1
> done 9
error: no task with id 9
> list
[x] 1 buy milk
[ ] 2 write code
```

Notice how the problem split itself: data (`Task`), behavior (`TodoList` methods), and the interpretation of input (`run`). Later you could replace `run`'s script with real command-line arguments, add file storage, or put an HTTP layer in front. The core would not change.

#### Step 5: handle the unhappy paths

Ask of every function: what if the input is empty, wrong, huge, or missing? What if the file does not exist? Add checks and clear error messages (Chapter 9).

#### Step 6: test it

Write tests for the core functions (Chapter 34). They protect you when you change things later.

#### Step 7: use version control (Git)

**Git** is a tool that records the history of your project so that you can go back, compare versions, and work with other people. The commands you need first:

```
git init                  # start tracking this folder
git add .                 # choose the changed files for the next snapshot
git commit -m "message"   # save the snapshot, with a short description
git status                # what has changed?
git log                   # the history
```

A **repository** (repo) is the project plus its history. A **commit** is one snapshot. A **branch** is a separate line of work you can merge back later. **GitHub** and similar sites host repositories online. Commit small and often, with clear messages like "add done command". Create a file named `.gitignore` listing files that must not be tracked (compiled programs, secrets).

#### Step 8: write a README

A `README.md` explains what the project is, how to install and run it, and gives one example. If you cannot explain it, you may not understand it yet. Writing it forces clarity.

#### When you are stuck
1. Re-read the error message, slowly.
2. Print the values of variables just before the failing line (`fmt.Printf("%+v\n", x)`).
3. Shrink the problem: the smallest program that shows the bug.
4. Explain the problem aloud to someone, or to a rubber duck on your desk. Saying it often reveals the mistake.
5. Take a short break. Fresh eyes find bugs fast.
6. Search the error text, check the documentation, and ask with a small example.

### Warm-up: 30 small programs (katas)

Do these in a few evenings. Each should take 15 to 45 minutes.

**Language (Chapters 2 to 9):**
1. Temperature converter that reads from arguments.
2. FizzBuzz without `if` chains, using a `switch`.
3. Word frequency counter for a text file, top ten words.
4. Palindrome and anagram checkers that handle Unicode.
5. Matrix multiplication with slices of slices.
6. A `Stack`, `Queue`, and `Set` with generics.
7. Roman numeral converter in both directions, with tests.
8. A bank account type with methods and custom errors.
9. A shape interface with area and perimeter, and a sorted report.
10. A tiny expression evaluator for `1 + 2 * 3` using a stack.

**Standard library (Chapters 12 to 17):**
11. A `wc` clone (lines, words, bytes).
12. A CSV to JSON converter.
13. A recursive directory size calculator.
14. A log line parser with regular expressions.
15. A countdown timer that prints remaining time.
16. A duplicate file finder using SHA-256.
17. A JSON pretty-printer reading from standard input.
18. An LRU cache with a test.
19. A priority-queue task scheduler.
20. A struct tag validator using reflection.

**Concurrency (Chapters 18 to 27):**
21. Sum a huge slice with a worker pool.
22. A concurrent prime sieve using a chain of goroutines.
23. A pipeline: read lines, transform, write results.
24. Download several URLs with a limit of three at a time.
25. A rate-limited API caller.
26. A pub/sub broker with unsubscribe.
27. Dining philosophers, deadlock-free.
28. A cache with expiry and a cleanup goroutine.
29. A ticker-based health checker.
30. A parallel merge sort that stops spawning goroutines below a size threshold.

***

### Project 1: `taskctl`, a command-line task manager

**Practice:** Cobra and Viper (Chapter 38), JSON storage (Chapter 13), testing commands (Chapter 34), optional TUI (Chapter 39).

**Outline:**
- Commands: `add`, `list`, `done`, `delete`, `edit`, `export`.
- Storage: a JSON file whose path comes from a flag, an environment variable, or the config file.
- Layers: a `task` package (types and rules), a `store` package (an interface and a file-backed implementation), and `cmd/` (Cobra commands that only parse and print).

**Milestones:**
1. Domain types and an in-memory store with tests.
2. File-backed store with atomic writes (write a temp file, then rename).
3. Cobra commands with output captured in tests.
4. Tags, due dates, priorities, and filtering.
5. A `tui` command using Bubble Tea, with a plain text fallback when not on a terminal.

**Requirements:** exit codes are meaningful, errors are wrapped, concurrent runs do not corrupt the file (use a lock file or `flock` through a library).

**Stretch:** sync with a remote HTTP API, shell completion for task IDs, a Markdown export rendered with Glamour.

### Project 2: concurrent link checker and crawler

**Practice:** worker pools, context, rate limiting, HTML parsing (Chapters 22, 23, 31, 44).

**Outline:** given a start URL, crawl pages of the same host, extract links, check each one with an HTTP `HEAD` (falling back to `GET`), and report broken links.

**Milestones:**
1. Fetch and parse a single page, listing its links.
2. Resolve relative links and normalize URLs (strip fragments).
3. A queue plus a `visited` set protected by a mutex.
4. A worker pool with a configurable number of workers.
5. A per-host rate limit and `Retry-After` handling.
6. A report: broken links with the page they were found on, written as JSON and a human table.

**Requirements:** a depth limit, timeouts on every request, respect for `robots.txt`, a clear `User-Agent`, a clean stop on Ctrl+C, and no goroutine leaks (check with `goleak`). Test against an `httptest` server that serves a small fake site, including cycles and a slow page.

**Stretch:** sitemap parsing, conditional requests with `ETag`, a live progress display with Bubble Tea.

### Project 3: TCP chat server

**Practice:** sockets, the hub pattern, deadlines, framing, TLS (Chapters 21, 28, 30).

**Outline:** clients connect over TCP, pick a nickname, join rooms, and send messages. A hub goroutine owns all room state.

**Milestones:**
1. Echo server with graceful shutdown.
2. Line-based protocol: `/nick`, `/join`, `/msg`, `/quit`, and broadcast.
3. Hub with register, unregister, and broadcast channels.
4. Per-client write queue and disconnection of slow clients.
5. Idle timeouts, maximum line length, and maximum clients.
6. TLS support with a generated certificate.

**Requirements:** no data races (`-race`), no unbounded buffers, and tests that connect several fake clients through `net.Pipe` or loopback sockets.

**Stretch:** a WebSocket gateway so a browser can join, message history in a database, mutual TLS for authentication.

### Project 4: URL shortener service

**Practice:** HTTP API, SQL, caching, middleware, graceful shutdown (Chapters 25, 31, 33, 41, 42).

**Outline:** `POST /links` creates a short code, `GET /{code}` redirects, `GET /links/{code}/stats` returns click counts.

**Milestones:**
1. In-memory store behind an interface, with handler tests using `httptest`.
2. PostgreSQL or SQLite store (sqlc or `database/sql`) with migrations.
3. Code generation: random base62, collision handling, optional custom aliases.
4. Request validation (scheme allow-list, length limits) and consistent JSON errors.
5. A cache (in memory with TTL, or Redis), and singleflight for popular misses.
6. Rate limiting per IP, structured logging, request IDs, metrics endpoint.
7. A `Dockerfile` and a CI workflow running vet, lint, tests with `-race`, and `govulncheck`.

**Requirements:** open redirect and SSRF thinking (never fetch user URLs from the server without limits), idempotent creation, click counting that does not become a hot spot (use batching or atomics).

**Stretch:** expiry dates, analytics by country and referrer, an admin interface.

### Project 5: log analyzer pipeline

**Practice:** streaming I/O, pipelines, profiling, benchmarks (Chapters 13, 22, 35).

**Outline:** process very large web server logs (generate a gigabyte of fake data first) and answer: requests per status code, slowest paths, top clients, and a per-minute histogram.

**Milestones:**
1. A sequential version with `bufio.Scanner`. Record the time and memory.
2. A fast line parser without regular expressions (use `strings.Cut` and manual splitting).
3. Split the file into chunks, parse in parallel with a worker pool, and merge partial results.
4. Profile with `pprof`, remove the top two bottlenecks, and re-measure.
5. Add a `benchstat` comparison to the README showing before and after.

**Requirements:** memory stays flat as the file grows, results are identical across all versions (test this), and the worker count is configurable.

**Stretch:** memory-mapped input, a streaming JSON output mode, live tailing with `fsnotify`.

### Project 6: lab network scanner (`labscan`)

**Practice:** sockets, concurrency control, TLS, Cobra, terminal output (Chapters 28, 30, 38, 39, 44).

**Outline:** a tool for **your own** lab network that discovers hosts and checks services.

**Milestones:**
1. Parse targets: single IPs, CIDR ranges, and hostnames. Require a `-scope` file and refuse targets outside it.
2. A TCP connect checker with a worker pool, a global rate limit, and per-connection timeouts.
3. Banner grabbing with a short read deadline, for plain text protocols.
4. TLS inspection: protocol version, cipher suite, certificate subject, issuer, and expiry date.
5. Output formats: a Lip Gloss table for people, JSON lines for scripts.
6. A progress display and clean cancellation on Ctrl+C.

**Requirements:** safe defaults (low concurrency, polite rate), a prominent usage warning about authorization, and tests that start local listeners (plain and TLS) so no real network is touched.

**Stretch:** a DNS enumeration mode (against domains you own) using `miekg/dns`, HTTP security header checks, diffing two scan results to find changes.

### Project 7: job queue with workers

**Practice:** reliable concurrency, databases, retries, observability (Chapters 22, 24, 27, 33, 42).

**Outline:** a service where clients enqueue jobs (HTTP), and workers execute them with retries, using PostgreSQL (with `SELECT ... FOR UPDATE SKIP LOCKED`) or Redis as the queue.

**Milestones:**
1. A jobs table: id, type, payload, state, attempts, run-at, last error.
2. An enqueue API and a worker loop that claims jobs atomically.
3. Handlers registered by job type, run with a per-job timeout and panic recovery.
4. Retries with exponential backoff and jitter, and a dead-letter state after a limit.
5. Graceful shutdown that finishes or releases in-flight jobs.
6. Idempotency keys so duplicate enqueues are safe.
7. Metrics: queue depth, run time, failures, retries.

**Requirements:** no job runs twice at the same moment, a crashed worker's jobs become available again (visibility timeout), and tests with several workers and injected failures.

**Stretch:** scheduled and recurring jobs, priorities, a small web UI with Server-Sent Events.

### Project 8: API gateway and reverse proxy

**Practice:** `httputil.ReverseProxy`, middleware, resilience (Chapters 25, 27, 31).

**Outline:** a gateway that routes requests to backend services by path or host.

**Milestones:**
1. Static routing with `ReverseProxy` and its `Rewrite` hook.
2. Round-robin load balancing with active health checks.
3. Authentication (API keys or JWT) and per-client rate limits.
4. Response caching for safe `GET` requests honoring `Cache-Control`.
5. A circuit breaker and timeouts per upstream.
6. Structured access logs and metrics.

**Requirements:** hop-by-hop headers are handled correctly, `X-Forwarded-For` is set safely, request and response sizes are limited, and tests run fake upstream servers that fail on command.

**Stretch:** least-connections balancing, hot reload of routes with an atomic config swap (Chapter 26), HTTP/2 to upstreams, TLS termination.

### Project 9: an in-memory key-value server

**Practice:** protocols, persistence, concurrency, design (Chapters 26 to 29).

**Outline:** a Redis-like server with a text or binary protocol over TCP.

**Milestones:**
1. A line protocol: `SET`, `GET`, `DEL`, `EXISTS`, `KEYS`.
2. A sharded map with a lock per shard for concurrency.
3. Expiry with `EXPIRE` and `TTL`, using lazy deletion plus a background sweeper.
4. Persistence: an append-only log of write commands, replayed at start-up, with periodic compaction.
5. A framed binary protocol with a version byte, plus fuzz tests for the parser (Chapter 34).
6. `SUBSCRIBE` and `PUBLISH` for pub/sub.
7. A benchmark client that measures operations per second.

**Requirements:** a crash during a write never corrupts the log (checksum each record), and the server survives malformed input and slow clients.

**Stretch:** snapshots, replication to a follower, transactions with `MULTI` and `EXEC`.

### Project 10: terminal dashboard

**Practice:** Bubble Tea, Lip Gloss, concurrency, networking (Chapters 22, 39, 40).

**Outline:** a full-screen dashboard that shows live data from several sources: system metrics, the health of a list of URLs, and a log tail, each in a panel.

**Milestones:**
1. A layout with panels that adapts to terminal size.
2. A data collector goroutine per source, sending messages to the program.
3. Keyboard navigation between panels, scrolling with `viewport`, and a help bar.
4. Alerts: colors change on failure, and a status line shows the last error.
5. A config file for sources and refresh intervals.
6. A plain-text mode and a JSON mode for scripts.

**Requirements:** the interface never freezes (all I/O in commands), data sources stop cleanly on exit, and `Update` is covered by tests.

**Stretch:** historical charts, mouse support, remote mode served over SSH.

### How to review your own project

Before calling a project finished, check it against this rubric:

- **Correctness:** tests pass, including `-race` and `-count=20`. Edge cases have tests.
- **Concurrency safety:** every goroutine has an owner and a stop path. No leaks.
- **Resilience:** timeouts everywhere, bounded queues, graceful shutdown.
- **Security:** inputs validated and limited, secrets outside the code, TLS verified, dependencies scanned.
- **Design:** small packages, small interfaces, no globals, errors wrapped.
- **Operations:** logs, metrics, health checks, configuration from the environment.
- **Docs:** a README with run instructions, an architecture note, examples.
- **Performance:** at least one benchmark and one profile, with a note about what you found.

***

## Chapter 46: Study Plans

[Back to the table of contents](#table-of-contents)

### What you will learn
- How to pace this book across 30 days, 90 days, or 6 months
- A daily routine that actually builds skill
- How to read the six source books alongside this one
- How to test yourself
- Learning paths for different goals

### Start here: learning how to learn programming

Knowing the right way to study matters as much as the material. This section collects practices that work.

#### Learn by doing, not by watching

Reading or watching a tutorial feels like progress but fades quickly. What sticks is **building**. A common trap is called **tutorial hell**: following tutorial after tutorial, never making anything of your own. The fix is the rule "after every chapter, build something small without looking". If you cannot, you found a gap, and that is good news.

#### Active recall and spaced repetition

Memory improves when you **retrieve** information instead of just rereading it. Close the book and write from memory what a slice is, or how a mutex works. Then check. Do it again after a day, a week, and a month: this is **spaced repetition**. A deck of short flashcards (a tool such as Anki works well) or your own notes can hold the questions.

#### Keep a notebook

Write short notes in your own words: concepts, errors you met and their causes, snippets you like. Use any tool (paper, a notes app, a folder of Markdown files). The act of writing consolidates memory, and the notes become your personal reference.

#### How to read documentation

- **Go's package pages** at `pkg.go.dev` show, for every package: an overview, an **Index** listing every function and type, and details for each, often with a runnable **Example**. Start with the overview and the examples.
- In the terminal, `go doc strings.Split` prints the documentation of a function, and `go doc -src` shows its source.
- Learn to read a **function signature**: `func Split(s, sep string) []string` tells you the name, the two inputs, and the output, before you read a word of explanation.
- When a doc comment starts with a function's name and a sentence, read that sentence first.

#### How to ask for help well

People help faster when your question is easy to answer. Include: what you are trying to do, the **smallest** code that shows the problem, what you expected, what happened instead (paste the exact error text), your Go version, and what you already tried. Many problems solve themselves while you write a good question.

#### Debugging is a skill to practice

Treat a bug as a puzzle. Form a hypothesis ("the loop never ends because `i` is never increased"), test it (print `i`), and learn from the result. Change one thing at a time. Do not guess randomly, and do not stack a second fix on top of an unconfirmed first one.

#### Habits for steady progress

- **Short, regular sessions** beat rare marathons. Thirty to sixty minutes a day is excellent.
- **Take breaks** (for example 25 minutes of focus and 5 of rest) and sleep: memory is stored while you sleep.
- **Use the tools early:** formatter, `go vet`, tests, version control.
- **Read other people's code** every week, starting with the standard library.
- **Share your work:** put projects on GitHub with a README. Employers and teammates trust what they can see.
- **Be patient with confusion.** Everyone finds pointers, concurrency, and interfaces hard at first. Re-reading a section after sleeping on it often makes it click.

#### A suggested weekly rhythm

- **Monday to Thursday:** one section of the book (read, type, run), plus exercises.
- **Friday:** review notes and redo a program from memory.
- **Weekend:** work on your project, or do the mini challenge, and write a three-line retrospective: what worked, what was hard, what next.

Remember that the goal is not to finish the book. It is to become someone who can **build things** and **keep learning** on their own. This book gives you the map. Your projects give you the experience.

### Principles that work

1. **Code every day.** Thirty focused minutes daily beats one eight-hour weekend. Keep a streak, but do not let a missed day become a missed week.
2. **Type, do not paste.** Muscle memory matters.
3. **Read the error.** Go's compiler messages are good. Read them slowly before searching.
4. **Build, then read.** Try the exercise first, then read the hint, then read the solution.
5. **Review old material.** On day N, spend ten minutes redoing something from day N-7.
6. **Teach it.** Explain each chapter in your own words, in a note or to a friend. If you cannot explain it, you have not learned it.
7. **Use the tools from the start:** `gofmt`, `go vet`, `-race`, and a linter.
8. **Ship small projects** and put them in a public repository.

### A daily routine (60 to 90 minutes)

- **10 min:** review yesterday's notes and rerun a small program from memory.
- **25 min:** read one section of the day's chapter, typing every example.
- **30 min:** do exercises or work on the current project.
- **10 min:** write three lines of notes: what I learned, what confused me, what I will try next.
- **Weekly:** a longer session for the mini challenge, and a retrospective on Sunday.

### The 30-day crash plan (you know another language)

You should already program. The goal is fluent Go basics, concurrency, and one real project.

- **Days 1 to 3:** Chapters 1 to 4. Set up tools. Do katas 1 to 5.
- **Days 4 to 6:** Chapters 5 to 7. Pointers, methods, interfaces. Katas 6 to 9.
- **Days 7 to 9:** Chapters 8 to 10. Generics, errors, modules. Build a small module with two packages.
- **Days 10 to 12:** Chapters 12 to 14 and 15. Standard library tour. Katas 11 to 17.
- **Days 13 to 16:** Chapters 18 to 21. Goroutines, races, mutexes, channels. Katas 21 to 24.
- **Days 17 to 19:** Chapters 22 to 24. Patterns, context, timers. Katas 25 to 29.
- **Days 20 to 22:** Chapters 28 and 31. TCP basics and HTTP. Build the echo server and the items API.
- **Days 23 to 25:** Chapters 33 and 34. Databases and testing. Add tests and a database to your API.
- **Days 26 to 29:** Capstone Project 4 (URL shortener), minimal version.
- **Day 30:** Chapter 36 review checklist applied to your project. Write the retrospective.

### The 90-day plan (programming beginner to confident Go developer)

**Weeks 1 to 2: the language core.** Chapters 0 to 5. Daily katas. Goal: write small programs without looking things up for basic syntax.

**Weeks 3 to 4: types and design.** Chapters 6 to 9. Pointers, methods, interfaces, generics, errors. Build Project warm-up katas 6 to 10 as proper packages with tests.

**Weeks 5 to 6: packages, tooling, standard library.** Chapters 10 to 17. Build `taskctl` (Project 1) in its basic form.

**Weeks 7 to 9: concurrency.** Chapters 18 to 27. This is the longest block on purpose. Do every concurrency kata. Build the concurrent link checker (Project 2).

**Weeks 10 to 11: networking and web.** Chapters 28 to 33. Build the chat server (Project 3) or the URL shortener (Project 4).

**Week 12: quality, then polish.** Chapters 34 to 37. Add tests, benchmarks, and profiles to everything you built. Read Chapter 36 and refactor one project. Write retrospectives.

**Weekly checkpoint questions:**
1. Can I explain this week's main ideas without notes?
2. Did I write at least one program from a blank file, without copying?
3. Do all my programs pass `go vet` and `go test -race`?
4. What bug cost me the most time this week, and what would have prevented it?

### The 6-month mastery plan

**Month 1: foundations (Chapters 0 to 11).** Daily practice, 30 katas, and one finished command-line project. Read Learning Go chapters 1 to 11 in parallel.

**Month 2: standard library and design (Chapters 12 to 17, 33, 34, 36).** Build the log analyzer (Project 5) and the key-value server (Project 9, first four milestones). Read the standard library source for `bufio`, `sort`, and `net/http`.

**Month 3: concurrency in depth (Chapters 18 to 27).** Read Learn Concurrent Programming with Go and Effective Concurrency in Go alongside. Re-implement a mutex, a semaphore, a barrier, and a channel from the primitives in Chapter 20. Practice deadlock hunting. Build the job queue (Project 7).

**Month 4: networking and security (Chapters 28 to 32, 44).** Read Network Programming with Go alongside. Build the chat server (Project 3) with TLS, then `labscan` (Project 6). Practice fuzzing every parser you write.

**Month 5: production skills (Chapters 35, 37 to 43).** Profile and tune two of your projects with real numbers. Learn Cobra, the Charm stack, chi, sqlc, and pgx by building the dashboard (Project 10) and the URL shortener (Project 4) properly, with CI.

**Month 6: depth and portfolio.** Build the API gateway (Project 8). Contribute to an open source Go project: start by fixing documentation, then small bugs. Read Appendix B and practice the questions aloud. Polish three repositories with READMEs, tests, and CI.

### Reading the six source books alongside this one

Use this book as the spine and the source books as deep dives. Each chapter ends with a "Go deeper" list.

- **Learning Go (Bodner):** read it for the "why" behind idioms, in parallel with Chapters 1 to 16, then chapters 12 to 15 of that book with Chapters 21 to 23 and 34 here.
- **Go Cookbook (Chang) and Go Standard Library Cookbook (Sohlich):** treat them as lookup books. When you start a task in Chapters 12 to 17 or 28 to 33, read the matching recipes first, then write your own version.
- **Learn Concurrent Programming with Go (Cutajar):** read it slowly during the concurrency block, and do its theory exercises. It explains mechanisms (mutexes, condition variables, deadlock) more patiently than any other source here.
- **Effective Concurrency in Go (Serdar):** read it after you have written some concurrent programs, because its patterns and troubleshooting advice make more sense with scars.
- **Network Programming with Go (Newmarch):** read it with Chapters 28 to 30. Its code is older (it predates `io.ReadAll` and many modern APIs), so translate the examples to current Go, as this book does.

### Self-assessment: what "mastery" looks like

You are in good shape when you can:

- Explain value versus pointer semantics, slices, maps, and interfaces (including the nil interface trap) without notes.
- Write a concurrent pipeline with cancellation and no leaks, and prove it with a test.
- Diagnose a deadlock and a data race from a stack dump and a race report.
- Build an HTTP service with timeouts, graceful shutdown, tests, and structured logs in an afternoon.
- Profile a slow program and make it measurably faster, with benchmark evidence.
- Design a small package API, defend its choices, and write its documentation.
- Read the standard library source to answer your own questions.
- Review someone else's Go code with the checklist in Chapter 36.

### Learning paths by goal

- **Backend services:** Chapters 1 to 11, 18 to 27, 31 to 36, 41, 42. Projects 4, 7, 8.
- **Cloud and DevOps tooling:** Chapters 1 to 17, 28, 31, 35, 38 to 40. Projects 1, 6, 9, 10.
- **Security tooling (authorized, defensive and offensive testing):** Chapters 1 to 11, 18 to 24, 28 to 30, 38, 39, 44. Projects 2, 3, 6, 9. Practice on your own lab, with written scope for anything else.
- **Systems and performance:** Chapters 6, 17, 19, 20, 26, 27, 35. Projects 5, 9.
- **Developer tools and CLIs:** Chapters 11, 14, 15, 38 to 40, 43. Projects 1, 10.

### When you get stuck
1. Reduce the problem to the smallest program that shows it.
2. Read the compiler or runtime message again, line by line.
3. Use `go vet`, `-race`, and a goroutine dump.
4. Read the documentation: `go doc pkg.Name` and `pkg.go.dev`.
5. Read the standard library implementation.
6. Ask for help with a minimal reproducible example, the Go version, and the exact error. Searching and asking are skills, practice them.

### A note on motivation

Plateaus are normal. Concurrency feels hard until suddenly it does not. Keep a "wins" file where you write down each thing you built, each bug you diagnosed, and each concept that clicked. Read it when you feel stuck. Consistent small effort over months produces real expertise.

***
# Appendices

## Appendix A: Cheat Sheets

[Back to the table of contents](#table-of-contents)

### A.1 Syntax at a glance

```go
package main

import (
	"fmt"
	"os"
)

const Pi = 3.14159

var global = 42

type Shape interface{ Area() float64 }

type Rect struct{ W, H float64 }

func (r Rect) Area() float64 { return r.W * r.H }

func divide(a, b float64) (float64, error) {
	if b == 0 {
		return 0, fmt.Errorf("divide by zero")
	}
	return a / b, nil
}

func main() {
	x := 10                     // short declaration
	var y int                   // zero value
	nums := []int{1, 2, 3}      // slice
	m := map[string]int{"a": 1} // map
	for i, v := range nums {    // range
		fmt.Println(i, v)
	}
	if v, ok := m["a"]; ok { // comma ok
		fmt.Println(v)
	}
	switch { // no fallthrough by default
	case x > 5:
		fmt.Println("big")
	default:
		fmt.Println("small")
	}
	defer fmt.Println("done")      // runs when main returns
	go func() { fmt.Println(y) }() // goroutine
	if _, err := divide(1, 0); err != nil {
		fmt.Fprintln(os.Stderr, err)
	}
}
```

### A.2 Basic types and zero values

| Type | Examples | Zero value |
|:-|:-|:-|
| bool | `true`, `false` | `false` |
| int, int8 to int64, uint, uint8 to uint64 | `42`, `0xFF`, `1_000` | `0` |
| float32, float64 | `3.14`, `1e9` | `0` |
| complex64, complex128 | `1 + 2i` | `0` |
| string | `"go"`, `` `raw` `` | `""` |
| byte (uint8), rune (int32) | `'a'`, `'世'` | `0` |
| pointer, slice, map, chan, func, interface | `&x`, `[]int{}` | `nil` |
| struct | `Point{1, 2}` | every field zero |
| array | `[3]int{1, 2, 3}` | every element zero |

### A.3 Channel behavior

| Operation | nil channel | open channel | closed channel |
|:-|:-|:-|:-|
| send | blocks forever | sends or blocks | **panic** |
| receive | blocks forever | receives or blocks | zero value, `ok` is false (after buffer drains) |
| close | **panic** | closes | **panic** |
| len and cap | 0, 0 | count, capacity | remaining, capacity |

Rules: only the sender closes. A nil channel disables a `select` case. Closing is a broadcast. `range` ends when the channel is closed and empty.

### A.4 Choosing a synchronization tool

| Need | Use |
|:-|:-|
| Protect shared state | `sync.Mutex` |
| Many readers, few writers | `sync.RWMutex` (measure first) |
| Wait for goroutines to finish | `sync.WaitGroup`, or `errgroup` for errors |
| Run something once | `sync.Once`, `sync.OnceValue` |
| Limit concurrency | buffered channel semaphore, `x/sync/semaphore` |
| Wait for a state change | channel or `sync.Cond` |
| Counter or flag | `atomic.Int64`, `atomic.Bool` |
| Swap a config atomically | `atomic.Pointer[T]` |
| Reuse temporary objects | `sync.Pool` |
| Cancel work, set deadlines | `context.Context` |
| Collapse duplicate calls | `singleflight` |
| Pass ownership of data, pipelines | channels |

### A.5 The go command

| Command | Purpose |
|:-|:-|
| `go run .` | build and run |
| `go build ./...` | compile everything |
| `go install pkg@version` | install a tool |
| `go test ./... -race -cover` | test with race detector and coverage |
| `go test -run X -v` | run selected tests verbosely |
| `go test -bench . -benchmem` | benchmarks with allocations |
| `go test -fuzz FuzzX -fuzztime 30s` | fuzzing |
| `go vet ./...` | static checks |
| `go fmt ./...` | format |
| `go fix -diff ./...` | preview modernizing rewrites |
| `go mod init`, `tidy`, `vendor`, `why`, `graph` | modules |
| `go get pkg@v1.2.3` | add or change a dependency |
| `go list -m all` | list module versions |
| `go doc pkg.Name` | documentation |
| `go env` | show environment |
| `go tool pprof file` | profiling |
| `go tool trace file` | execution trace |
| `go generate ./...` | run generators |
| `go work init` | multi-module workspace |

### A.6 Important environment variables

| Variable | Meaning |
|:-|:-|
| `GOOS`, `GOARCH` | target platform for cross-compiling |
| `CGO_ENABLED` | 0 builds without cgo (static binaries) |
| `GOFLAGS` | default flags for go commands |
| `GOPROXY`, `GOPRIVATE`, `GONOSUMDB` | module download and privacy |
| `GOTOOLCHAIN` | which Go toolchain to use |
| `GOMAXPROCS` | number of OS threads running Go code |
| `GOGC` | GC aggressiveness (default 100) |
| `GOMEMLIMIT` | soft memory limit for the runtime |
| `GODEBUG` | runtime and compatibility switches |
| `GOTRACEBACK` | how much detail in crash dumps |
| `GOEXPERIMENT` | enable experimental features at build time |

### A.7 fmt verbs

| Verb | Meaning |
|:-|:-|
| `%v` `%+v` `%#v` | value, with field names, Go syntax |
| `%T` | type |
| `%d` `%b` `%o` `%x` `%X` | integer in base 10, 2, 8, 16 |
| `%f` `%.2f` `%e` `%g` | floating point |
| `%s` `%q` | string, quoted string |
| `%c` `%U` | character, Unicode code point |
| `%t` | boolean |
| `%p` | pointer |
| `%w` | wrapped error (in `fmt.Errorf`) |
| `%5d` `%-5d` `%05d` | width, left-justify, zero pad |

### A.8 Time layout reference

The reference time is `Mon Jan 2 15:04:05 MST 2006`. Remember it as `1 2 3 4 5 6 7`: month 1, day 2, hour 3 (15 in 24 hour), minute 4, second 5, year 6, zone 7 (-0700).

| Layout | Example output |
|:-|:-|
| `2006-01-02` | `2024-03-15` |
| `15:04:05` | `14:30:00` |
| `2006-01-02T15:04:05Z07:00` (RFC 3339) | `2024-03-15T14:30:00Z` |
| `Mon, 02 Jan 2006` | `Fri, 15 Mar 2024` |
| `3:04PM` | `2:30PM` |

### A.9 Profiling and testing quick reference

```
go test -bench . -benchmem -count 6 > old.txt
benchstat old.txt new.txt
go test -cpuprofile cpu.out -memprofile mem.out -bench .
go tool pprof -http=:8080 cpu.out
go test -race -count 100 -cpu 1,2,4 ./...
go test -timeout 30s ./...
go test -coverprofile c.out ./... && go tool cover -html c.out
go build -gcflags='-m' ./...
GODEBUG=gctrace=1 ./app
```

### A.10 Standard library map

| Task | Packages |
|:-|:-|
| Text | `strings`, `bytes`, `strconv`, `unicode`, `unicode/utf8`, `regexp`, `text/template`, `html/template` |
| Collections | `slices`, `maps`, `sort`, `container/list`, `container/heap`, `iter` |
| I/O and files | `io`, `bufio`, `os`, `io/fs`, `path/filepath`, `embed`, `compress/gzip` |
| Data formats | `encoding/json`, `encoding/csv`, `encoding/xml`, `encoding/gob`, `encoding/binary`, `encoding/base64`, `encoding/hex` |
| Concurrency | `sync`, `sync/atomic`, `context`, `time`, `errgroup` (x/sync) |
| Network | `net`, `net/http`, `net/rpc`, `net/url`, `net/netip`, `crypto/tls` |
| Crypto | `crypto/sha256`, `crypto/hmac`, `crypto/aes`, `crypto/cipher`, `crypto/rand`, `crypto/ed25519`, `crypto/x509` |
| Programs | `flag`, `os/exec`, `os/signal`, `log/slog`, `runtime`, `runtime/pprof`, `runtime/trace` |
| Testing | `testing`, `testing/fstest`, `testing/synctest`, `net/http/httptest`, `testing/iotest` |
| Databases | `database/sql`, `database/sql/driver` |
| Reflection and low level | `reflect`, `unsafe`, `runtime/debug` |

### A.11 HTTP status codes worth memorizing

`200` OK, `201` Created, `204` No Content, `301` and `308` permanent redirect, `302` and `307` temporary redirect, `304` Not Modified, `400` Bad Request, `401` Unauthorized (really "unauthenticated"), `403` Forbidden, `404` Not Found, `405` Method Not Allowed, `409` Conflict, `413` Payload Too Large, `415` Unsupported Media Type, `422` Unprocessable Content, `429` Too Many Requests, `500` Internal Server Error, `502` Bad Gateway, `503` Service Unavailable, `504` Gateway Timeout.

### A.12 One-line rules to remember

- Handle errors; wrap with `%w`; check with `errors.Is` and `errors.AsType`.
- `defer` right after acquiring a resource.
- Pass `ctx` first; call `cancel`.
- Only the sender closes a channel.
- Never copy a mutex.
- Accept interfaces, return structs.
- Make the zero value useful.
- Set timeouts on everything that waits.
- Measure before optimizing.
- Run `go vet` and `go test -race` always.

***

## Appendix B: Exam Questions

[Back to the table of contents](#table-of-contents)

### B.1 Predict the output

Try each one without running it. The answers are in the next section. All of them were run on Go 1.26.

**Puzzle 1**

```go
a := []int{1, 2, 3, 4}
b := a[:2]
b = append(b, 99)
fmt.Println(a, b)
```

**Puzzle 2**

```go
for i := 0; i < 3; i++ {
	defer fmt.Print(i, " ")
}
x := 10
defer fmt.Println("deferred x:", x)
x = 20
```

**Puzzle 3**

```go
var fs []func() int
for i := 0; i < 3; i++ {
	fs = append(fs, func() int { return i })
}
for _, f := range fs {
	fmt.Print(f(), " ")
}
```

(Assume the module says `go 1.22` or later.)

**Puzzle 4**

```go
type MyErr struct{}

func (*MyErr) Error() string { return "boom" }

func mayFail() error {
	var e *MyErr
	return e
}

fmt.Println(mayFail() == nil)
```

**Puzzle 5**

```go
s := "héllo"
fmt.Println(len(s), len([]rune(s)), s[1])
```

**Puzzle 6**

```go
switch 2 {
case 2:
	fmt.Print("two ")
	fallthrough
case 3:
	fmt.Print("three ")
default:
	fmt.Print("default")
}
```

**Puzzle 7**

```go
ch := make(chan int, 1)
ch <- 1
close(ch)
v, ok := <-ch
v2, ok2 := <-ch
fmt.Println(v, ok, v2, ok2)
```

**Puzzle 8**

```go
type P struct{ X int }

p := P{1}
q := p
q.X = 2
pp := &p
pp.X = 5
fmt.Println(p, q)
```

**Puzzle 9**

```go
type C struct{ n int }

func (c C) Val() int { return c.n }
func (c *C) Inc()    { c.n++ }

c := C{1}
val := c.Val
c.Inc()
fmt.Println(val(), c.Val())
```

**Puzzle 10**

```go
sl := make([]int, 0, 2)
sl = append(sl, 1, 2, 3)
fmt.Println(len(sl), cap(sl))
```

**Puzzle 11**

```go
var u uint8 = 250
u += 10
fmt.Println(u)
```

**Puzzle 12**

```go
func f() (x int) {
	defer func() { x *= 2 }()
	return 5
}

fmt.Println(f())
```

**Puzzle 13**

```go
m := map[string][]int{}
m["a"] = append(m["a"], 1)
m["a"] = append(m["a"], 2)
fmt.Println(m, len(m["zzz"]))
```

**Puzzle 14**

```go
arr := [3]int{1, 2, 3}
arr2 := arr
arr2[0] = 99
sl2 := arr[:]
sl2[1] = 77
fmt.Println(arr, arr2)
```

**Puzzle 15**

```go
fmt.Println(1<<40/1024, 7/2, -7/2, 7%3, -7%3)
```

**Puzzle 16**

```go
var e1 error
var iface interface{} = e1
fmt.Println(iface == nil)
```

**Puzzle 17**

```go
a, b := 0.1, 0.2
fmt.Println(a+b == 0.3, 0.1+0.2 == 0.3)
```

### B.2 Puzzle answers

1. `[1 2 99 4] [1 2 99]`. The slice `b` has spare capacity, so `append` wrote into the shared array and overwrote `a[2]`.
2. The deferred `Println` runs first because defers run last in, first out, and it uses the value of `x` when the `defer` statement ran: `deferred x: 10`. Then the loop defers print `2 1 0 `.
3. `0 1 2 ` on Go 1.22 and later. Each iteration has its own `i`. (On older semantics it would print `3 3 3`.)
4. `false`. The interface holds a nil `*MyErr`, so it has a type and is not nil.
5. `6 5 195`. Six bytes (`é` takes two), five runes, and `s[1]` is the first byte of `é` (195).
6. `two three `. `fallthrough` runs the next case body without testing its condition, and `default` is not reached.
7. `1 true 0 false`. A closed channel still delivers buffered values, then zero values with `ok` false.
8. `{5} {2}`. `q` is a copy. `pp` points at `p`, so `p.X` changed to 5.
9. `1 2`. The method value `c.Val` bound a **copy** of `c` (value receiver) when it was evaluated, so later changes are not seen.
10. `3 4`. The capacity of 2 was too small for three elements, so `append` allocated a new array with capacity 4.
11. `4`. The `uint8` wrapped: 260 modulo 256.
12. `10`. The deferred closure runs after `return 5` set `x` to 5, and doubles the named result.
13. `map[a:[1 2]] 0`. Reading a missing key returns the zero value, a nil slice with length 0.
14. `[1 77 3] [99 2 3]`. Arrays are values: `arr2` is a copy. The slice `sl2` shares `arr`'s memory.
15. `1073741824 3 -3 1 -1`. Integer division truncates toward zero, and the remainder takes the sign of the dividend.
16. `true`. `e1` is a nil interface, and converting it to another interface keeps it nil (unlike Puzzle 4, where a typed nil pointer was stored).
17. `false true`. With variables the computation uses inexact binary floating point, but constant expressions are evaluated exactly.

### B.3 Concept questions with answers

**Language**
1. *What is the zero value of a slice, map, and pointer?* `nil` for all. A nil slice is usable (length 0, can `append`). A nil map can be read but writing panics.
2. *What is the difference between `var x int` and `x := 0`?* They declare the same variable. `:=` only works inside functions and infers the type.
3. *How is a slice represented?* A header with a pointer to an array, a length, and a capacity. Copying a slice copies the header, not the elements.
4. *Why is map iteration order random?* The language deliberately randomizes it so programs do not depend on an unspecified order.
5. *How does `append` behave when capacity is exceeded?* It allocates a larger array, copies the elements, and returns a slice pointing to the new array. Always use the returned value.
6. *What does `defer` do and when are its arguments evaluated?* It schedules a call to run when the function returns, last in first out. Arguments are evaluated when the `defer` statement executes.
7. *Value versus pointer receivers?* Use pointers when the method mutates, the struct is large, or it contains a mutex. Pick one kind per type. The method set of `T` has only value methods, `*T` has both.
8. *How do interfaces work?* They are satisfied implicitly. An interface value holds a dynamic type and value, and is nil only when both are nil.
9. *When should you use `any`?* Rarely: for truly heterogeneous data. Prefer concrete types or generics.
10. *What is embedding and how is it different from inheritance?* The embedded type's fields and methods are promoted, but there is no polymorphism through the embedded type: a `Dog` is not an `Animal`.
11. *What are generics good for?* Algorithms and containers that work across types with compile-time safety: `slices`, `maps`, `Stack[T]`. Not for every function.
12. *What does `~int` mean in a constraint?* Any type whose underlying type is `int`, including user-defined types like `type Score int`.
13. *How do you handle errors in Go?* Return them as values, check immediately, wrap with `%w`, and test with `errors.Is` and `errors.As`.
14. *When is `panic` appropriate?* For programmer errors and unrecoverable startup failures. Not for ordinary failures.
15. *Why can a deferred function recover a panic only when called directly by the panicking goroutine's deferred call?* `recover` only works inside a deferred function of the panicking goroutine. A panic in another goroutine cannot be recovered from outside it.
16. *What changed with loop variables in Go 1.22?* Each iteration has its own copy of the loop variable, which fixes closure and goroutine capture bugs.

**Concurrency**
17. *Concurrency versus parallelism?* Concurrency is structure (many tasks in progress). Parallelism is simultaneous execution on multiple cores.
18. *What is a goroutine?* A lightweight function execution managed by the Go runtime scheduler, starting with a small growable stack.
19. *Explain the G, M, and P of the scheduler.* G is a goroutine, M an OS thread, P a processor context holding a run queue. `GOMAXPROCS` sets the number of Ps. Idle Ps steal work.
20. *What is a data race?* Two goroutines access the same memory concurrently, at least one writes, with no synchronization. It is undefined behavior. Detect with `-race`.
21. *What does happens-before mean?* A guarantee that effects of one operation are visible to another. Channel operations, mutexes, `Once`, `WaitGroup`, and atomics create such edges.
22. *Buffered versus unbuffered channels?* Unbuffered channels synchronize sender and receiver. Buffered ones decouple them up to the capacity.
23. *Who should close a channel?* The sender, when no more values will be sent. Closing twice or sending after close panics.
24. *What does `select` do?* Waits on several channel operations and runs one that is ready, choosing randomly among ready cases. `default` makes it non-blocking.
25. *How do you stop a goroutine?* Pass a `context` or a done channel and check it in loops and blocking operations.
26. *What is a goroutine leak and how do you find one?* A goroutine blocked forever. Find with goroutine counts, pprof, `goleak`, and the goroutine leak profile in newer Go.
27. *Mutex or channel?* Mutex for protecting shared state, channels for transferring ownership and coordinating work.
28. *Why is `RWMutex` not always faster?* It has more overhead. It only helps with many readers and non-trivial read sections.
29. *Why check a condition in a `for` loop around `cond.Wait()`?* A wake-up does not guarantee the condition still holds.
30. *Name the four Coffman conditions for deadlock.* Mutual exclusion, hold and wait, no preemption, circular wait. Breaking any one prevents deadlock; consistent lock ordering breaks circular wait.
31. *What is the worker pool pattern?* A fixed number of goroutines consume jobs from a channel, limiting concurrency and reusing goroutines.
32. *What does `errgroup` provide?* Running goroutines as a group, collecting the first error, and optionally cancelling the rest through a context.
33. *What is `sync.Once` for?* Running initialization exactly once across goroutines.
34. *Atomics versus mutexes?* Atomics protect one value without blocking. Mutexes protect multi-field invariants.
35. *What is false sharing?* Different variables on the same cache line updated by different cores, causing slowdowns. Fix by padding or sharding.
36. *How does `context` cancellation propagate?* Cancelling a context cancels all contexts derived from it, but never its parent.
37. *What should go into `context.Value`?* Request-scoped data crossing API boundaries, such as a request ID. Not optional parameters or dependencies.

**Networking and web**
38. *Why can one `Read` return half a message on TCP?* TCP is a byte stream with no message boundaries. Protocols need delimiters or length prefixes, and `io.ReadFull` for exact reads.
39. *Why set deadlines on connections?* To stop slow or dead peers from holding goroutines and file descriptors forever.
40. *What happens if you forget `resp.Body.Close()`?* The connection cannot be reused and resources leak.
41. *Does `http.Client.Do` return an error for a 500 response?* No. Only transport failures are errors. Check `StatusCode`.
42. *Which server timeouts should you set?* At least `ReadHeaderTimeout`, plus `ReadTimeout`, `WriteTimeout`, and `IdleTimeout`.
43. *How do you shut down an HTTP server gracefully?* Catch SIGINT and SIGTERM, call `srv.Shutdown(ctx)` with a timeout, and treat `http.ErrServerClosed` as normal.
44. *`html/template` versus `text/template`?* `html/template` escapes output by context. Use it for HTML.
45. *How does TLS verification fail safely?* The client checks the chain to a trusted root and the name. Never use `InsecureSkipVerify` in production.
46. *Why use `crypto/rand` instead of `math/rand`?* `math/rand` is predictable and not suitable for secrets.
47. *How should passwords be stored?* With a slow, salted password hash such as bcrypt or argon2id, never a plain fast hash.
48. *What prevents SQL injection?* Parameterized queries with placeholders, never string concatenation.
49. *What is SSRF and how do you mitigate it?* A server fetching attacker-chosen URLs reaching internal services. Mitigate with allow-lists and a dialer that blocks internal addresses after DNS resolution.
50. *What is the risk of WebSockets and cookies?* Cross-site WebSocket hijacking. Check the `Origin` header and authenticate the handshake.

**Quality and performance**
51. *What is a table-driven test?* A slice of cases looped over with `t.Run`, so adding a case is one line.
52. *What is fuzzing good for?* Finding inputs that violate properties or crash parsers and decoders.
53. *Why avoid `time.Sleep` in tests?* It is slow and flaky. Synchronize with channels or use a fake clock like `synctest`.
54. *How do you stop the compiler removing benchmarked code?* Assign results to a package-level variable, or use `b.Loop`.
55. *What does `-benchmem` add?* Bytes allocated and allocations per operation.
56. *How do you find a memory leak?* Compare heap profiles over time with `pprof -base`, and check goroutine counts.
57. *What do GOGC and GOMEMLIMIT do?* GOGC sets how much the heap may grow between collections. GOMEMLIMIT sets a soft overall memory limit.
58. *What is PGO?* Profile-guided optimization: the compiler uses a real CPU profile (`default.pgo`) to optimize hot paths.

### B.4 Design and interview scenarios

Practice answering each in five minutes, out loud, with a diagram.

1. Design a rate limiter for an API: per user, distributed across several servers. Discuss token bucket, Redis, clock issues, and what happens when Redis is down.
2. Design a URL shortener handling 10,000 reads per second. Discuss ID generation, caching, database choice, and abuse prevention.
3. A service's memory grows until it is killed. List your diagnostic steps in order.
4. A request occasionally takes 30 seconds instead of 30 milliseconds. How do you find out why?
5. Design a job queue with retries and exactly-once semantics. Explain why exactly-once is impossible and how idempotency fixes it.
6. You see "all goroutines are asleep" in a test. Walk through finding the cause.
7. Design a crawler that respects politeness and handles billions of URLs.
8. Design a chat system supporting millions of connections. Discuss WebSockets, fan-out, and slow consumers.
9. How would you migrate a large service from `encoding/json` to a faster format safely?
10. Review this code: a handler that starts a goroutine per request, writes to a shared map, ignores errors, and has no timeouts. List ten problems.

***

## Appendix C: Hints and Answer Sketches

[Back to the table of contents](#table-of-contents)

Try every exercise before you read the matching hint. Hints are short on purpose.

### Hints for Part I: The language

**Chapter 1.** 3: set `GOOS` and `GOARCH` before `go build`. 4: do not forget the tab characters in a Makefile. Mini challenge: `runtime/debug.ReadBuildInfo()` returns the Go version and module info.

**Chapter 2.** 3: use `type Level int`, a `const` block with `iota`, and a `String` method using a slice or `switch`. 4: run a loop that increments a `uint8`. 5: constants like `KB = 1 << (10 * iota)`.

**Chapter 3.** 1: a map from word to count and `strings.Fields`. 3 and 4: see the model solutions below. 5: show that `append` on a sub-slice overwrites; fix with the full slice expression, `slices.Clone`, or `copy`. 6: `map[string][]T`.

**Chapter 4.** 3: for each `n`, test divisors up to the square root. 4: label the outer loop. 5: use `=` instead of `:=`, or declare the variable before the block.

**Chapter 5.** 1: with no arguments return a documented zero value or an error. 3 and 5: model solutions below. Mini challenge: a `[]func(string) string` loop.

**Chapter 6.** 3: run `go build -gcflags='-m'` and look for "moved to heap". 5: benchmark two functions taking a large struct by value and by pointer.

**Chapter 7.** 3: return a nil `*MyErr` in a function with return type `error`, then compare to `nil`. 5: wrap an `io.Writer`, count bytes in `Write`. 6: embedded `Animal.Describe` calls `Animal.Speak`, not `Dog.Speak`.

**Chapter 8.** 2 and 5: model solutions below. 4: guard the map with a mutex (Chapter 20).

**Chapter 9.** 5: model solution below. 3: a type with `StatusCode int` and an `Error` method, then `errors.As`.

**Chapter 10.** 3: `go mod edit -replace`. 4: a package under `internal/` cannot be imported from a different module.

**Chapter 11.** 2: `-ldflags "-X main.version=..."`. 5: two files `hello_linux.go` and `hello_windows.go`, or a `//go:build` line.

### Hints for Part II: The standard library

**Chapter 12.** 3: `regexp.MustCompile("#\\w+")` and `FindAllString`. 5: use named groups or `FindStringSubmatch`, then `time.Parse(time.RFC3339, ...)`.

**Chapter 13.** 1: `bufio.Scanner` with `ScanWords` and `ScanLines`. 5: write `func(fsys fs.FS) ([]string, error)` using `fs.WalkDir`.

**Chapter 14.** 3: `exec.CommandContext` and `bufio.Scanner` over `StdoutPipe`. 5: `signal.NotifyContext`, and let the worker check `ctx.Done()` only between jobs.

**Chapter 15.** 3: `ReplaceAttr` receives each attribute. Return a replaced value when `a.Key == "password"`.

**Chapter 16.** 3: ring buffer with head index and count. 5: BFS with a queue of coordinates and a `visited` grid.

**Chapter 17.** 2: read `field.Tag.Get("validate")` and compare `Value.IsZero()`. 3: sort fields by size, largest first.

### Hints for Part III: Concurrency

**Chapter 18.** 2: split the range into four chunks, each goroutine writes to its own slot in a results slice. 4: speedup is `1 / ((1-p) + p/n)`, so 3.33, 4.44, and 4.92.

**Chapter 19.** 3: use a channel send and receive as the synchronization edge. 4: make the check and the set one critical section.

**Chapter 20.** 3, 5: model solutions below. 6: a counter of active readers, a flag for writer waiting, and `Cond`s for each side.

**Chapter 21.** 3, 5: model solutions below. 5: give each subscriber a buffered channel and drop or disconnect on a full buffer.

**Chapter 22.** 3: pass a context to the pipeline, `cancel()` after the third value, then wait briefly and compare `runtime.NumGoroutine()`. 5: model solution below. 6: a channel of capacity 4 used as a semaphore around the eating section.

**Chapter 23.** 5: model solution below. 3: store the request ID with a private key type and a getter.

**Chapter 24.** 3, 4: model solutions below. 5: a goroutine with a timer reset by every "pet" and an alert when it fires.

**Chapter 25.** 3: `select` on `sem <- struct{}{}`, `time.After(100ms)`, and `r.Context().Done()`. 5: a map of `*rate.Limiter` with last-seen times and a sweeper.

**Chapter 26.** 3: a CAS loop that raises the maximum. 5: study the Michael and Scott queue with a dummy node.

**Chapter 27.** 2: call `wg.Add(n)` before starting goroutines, never inside them. 3: goroutine A locks x then y, goroutine B y then x, sleep a moment between the locks. 6: restart with exponential backoff and a maximum retry count, resetting the counter after a long healthy run.

### Hints for Part IV: Networking and the web

**Chapter 28.** 3: handle the `quit` line by returning from the handler (the deferred `Close` does the rest). 4: write `writeFrame`, then `readFrame` with `io.ReadFull`. 6: set `SO_BROADCAST` is not needed in Go: dial the broadcast address with `net.Dial("udp", ...)` and test on a lab network.

**Chapter 29.** 2: `base64.StdEncoding` round trip and `bytes.Equal`. 3: read a fixed-size header with `io.ReadFull` then `binary.BigEndian`. 5: the fuzz function calls `readFrame` on arbitrary bytes and checks for no panic.

**Chapter 30.** 1: `io.Copy(hash, file)` then `hash.Sum(nil)`. 3: compute `hmac.New(sha256.New, key)` over the body and compare with `hmac.Equal`. 5: set `ClientAuth: tls.RequireAndVerifyClientCert`, add `ClientCAs`, and give the client a certificate with the client auth extended key usage.

**Chapter 31.** 3: a middleware that stores the ID in the request context with a private key type. 4: client uses `mime/multipart.Writer`, server uses `r.FormFile`.

**Chapter 32.** 4: the hub owns a map of clients and ranges over it for each broadcast.

**Chapter 33.** 4: begin a transaction, subtract, force an error, and verify the rollback restored balances. 5: loop on a retryable error with backoff and a retry limit. 6: read the `.sql` files in sorted order and record versions in a `schema_migrations` table inside the same transaction as each file.

### Hints for Part V: Quality and performance

**Chapter 34.** 3: define a small interface in the service package and a struct fake with fields to control errors. 6: inject a `sleep func(time.Duration)` and record the delays it receives.

**Chapter 35.** 4: `b.RunParallel(func(pb *testing.PB) { for pb.Next() { ... } })`. 5: run `benchstat old.txt new.txt`.

**Chapter 36.** 1: return early on errors, remove `else` blocks. 5: move code to `internal/` packages and make `main` build the dependency graph.

### Hints for Parts VI and VII

**Chapter 37.** 1: the iterator calls `yield(a)` in a loop, updating two variables. 3: start `iter.Pull` for both sequences and stop both. 5: use `synctest.Test`, `time.Now()` differences, and a recorded slice of attempt times.

**Chapters 38 to 44.** The exercises build directly on the chapter programs. Start by copying the sample, make it pass its tests, and then change one thing at a time.

### Model solutions

These programs were compiled and run with the race detector. The first covers language exercises.

```go
package main

import (
	"errors"
	"fmt"
	"sync"
	"time"
)

// Chapter 3: keep the first occurrence of each string, in order.
func dedupe(in []string) []string {
	seen := make(map[string]struct{}, len(in))
	out := make([]string, 0, len(in))
	for _, s := range in {
		if _, ok := seen[s]; ok {
			continue
		}
		seen[s] = struct{}{}
		out = append(out, s)
	}
	return out
}

// Chapter 3: reverse by code points. (Combining accents are separate runes, so a
// fully correct "reverse by user-perceived character" needs a grapheme library.)
func reverseString(s string) string {
	r := []rune(s)
	for i, j := 0, len(r)-1; i < j; i, j = i+1, j-1 {
		r[i], r[j] = r[j], r[i]
	}
	return string(r)
}

// Chapter 5: memoize a one-argument function. The mutex makes it safe for goroutines.
func memoize(f func(int) int) func(int) int {
	var mu sync.Mutex
	cache := map[int]int{}
	return func(n int) int {
		mu.Lock()
		if v, ok := cache[n]; ok {
			mu.Unlock()
			return v
		}
		mu.Unlock()
		v := f(n) // computed outside the lock, so slow work does not block others
		mu.Lock()
		cache[n] = v
		mu.Unlock()
		return v
	}
}

// Chapter 5: retry with a fixed delay.
func retry(attempts int, delay time.Duration, f func() error) error {
	var err error
	for i := 0; i < attempts; i++ {
		if err = f(); err == nil {
			return nil
		}
		if i < attempts-1 {
			time.Sleep(delay)
		}
	}
	return fmt.Errorf("after %d attempts: %w", attempts, err)
}

// Chapter 8: generic helpers.
func Keys[K comparable, V any](m map[K]V) []K {
	out := make([]K, 0, len(m))
	for k := range m {
		out = append(out, k)
	}
	return out
}

func Contains[T comparable](xs []T, v T) bool {
	for _, x := range xs {
		if x == v {
			return true
		}
	}
	return false
}

// Chapter 9: turn any panic into an error.
func Try(f func()) (err error) {
	defer func() {
		if r := recover(); r != nil {
			if e, ok := r.(error); ok {
				err = fmt.Errorf("panic: %w", e)
			} else {
				err = fmt.Errorf("panic: %v", r)
			}
		}
	}()
	f()
	return nil
}

func main() {
	fmt.Println(dedupe([]string{"a", "b", "a", "c", "b"}))
	fmt.Println(reverseString("héllo, 世界"))

	calls := 0
	slowSquare := memoize(func(n int) int { calls++; return n * n })
	fmt.Println(slowSquare(9), slowSquare(9), "calls:", calls)

	n := 0
	err := retry(3, time.Millisecond, func() error {
		n++
		if n < 3 {
			return errors.New("not yet")
		}
		return nil
	})
	fmt.Println("retry:", err, "tries:", n)

	fmt.Println(len(Keys(map[string]int{"a": 1, "b": 2})), Contains([]int{1, 2, 3}, 2))

	fmt.Println(Try(func() { var m map[string]int; m["x"] = 1 }))
	fmt.Println(Try(func() { panic("custom") }))
	fmt.Println(Try(func() {}))
}
```

Output:

```
[a b c]
界世 ,olléh
81 81 calls: 1
retry: <nil> tries: 3
2 true
panic: assignment to entry in nil map
panic: custom
<nil>
```

The second program covers concurrency exercises: `first`, an order-preserving `ParallelMap` that stops at the first error, a generic `SafeMap`, a `Latch` built with `sync.Cond`, a context-aware `Retry`, and `SafeGo`.

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"sync"
	"time"
)

// Chapter 21: the first value from any channel.
func first[T any](chans ...<-chan T) T {
	out := make(chan T, len(chans)) // buffered: losing forwarders never block
	for _, c := range chans {
		go func() {
			if v, ok := <-c; ok {
				out <- v
			}
		}()
	}
	return <-out
}

// Chapter 22: order-preserving parallel map that stops at the first error.
func ParallelMap[T, U any](ctx context.Context, in []T, workers int, f func(context.Context, T) (U, error)) ([]U, error) {
	ctx, cancel := context.WithCancel(ctx)
	defer cancel()

	out := make([]U, len(in))
	jobs := make(chan int)
	var (
		wg       sync.WaitGroup
		errOnce  sync.Once
		firstErr error
	)
	for w := 0; w < workers; w++ {
		wg.Go(func() {
			for i := range jobs {
				v, err := f(ctx, in[i])
				if err != nil {
					errOnce.Do(func() { firstErr = err; cancel() })
					return
				}
				out[i] = v // each index is written by exactly one worker
			}
		})
	}
feed:
	for i := range in {
		select {
		case jobs <- i:
		case <-ctx.Done():
			break feed
		}
	}
	close(jobs)
	wg.Wait()
	if firstErr != nil {
		return nil, firstErr
	}
	return out, ctx.Err()
}

// Chapter 20: a concurrent-safe generic map.
type SafeMap[K comparable, V any] struct {
	mu sync.RWMutex
	m  map[K]V
}

func (s *SafeMap[K, V]) Get(k K) (V, bool) {
	s.mu.RLock()
	defer s.mu.RUnlock()
	v, ok := s.m[k]
	return v, ok
}

func (s *SafeMap[K, V]) Set(k K, v V) {
	s.mu.Lock()
	defer s.mu.Unlock()
	if s.m == nil {
		s.m = make(map[K]V)
	}
	s.m[k] = v
}

func (s *SafeMap[K, V]) Delete(k K) {
	s.mu.Lock()
	defer s.mu.Unlock()
	delete(s.m, k)
}

func (s *SafeMap[K, V]) Len() int {
	s.mu.RLock()
	defer s.mu.RUnlock()
	return len(s.m)
}

// Chapter 20: a one-shot latch built from a condition variable.
type Latch struct {
	mu   sync.Mutex
	cond *sync.Cond
	open bool
}

func NewLatch() *Latch {
	l := &Latch{}
	l.cond = sync.NewCond(&l.mu)
	return l
}

func (l *Latch) Wait() {
	l.mu.Lock()
	defer l.mu.Unlock()
	for !l.open {
		l.cond.Wait()
	}
}

func (l *Latch) Open() {
	l.mu.Lock()
	l.open = true
	l.mu.Unlock()
	l.cond.Broadcast()
}

// Chapter 23: retry that stops waiting as soon as the context ends.
func Retry(ctx context.Context, attempts int, delay time.Duration, f func() error) error {
	var err error
	for i := 0; i < attempts; i++ {
		if err = f(); err == nil {
			return nil
		}
		if i == attempts-1 {
			break
		}
		select {
		case <-time.After(delay):
		case <-ctx.Done():
			return errors.Join(ctx.Err(), err)
		}
	}
	return fmt.Errorf("after %d attempts: %w", attempts, err)
}

// Chapter 24: run f in a goroutine and report a panic instead of crashing.
func SafeGo(f func(), onPanic func(any)) {
	go func() {
		defer func() {
			if r := recover(); r != nil {
				onPanic(r)
			}
		}()
		f()
	}()
}

func main() {
	a, b := make(chan string), make(chan string)
	go func() { time.Sleep(60 * time.Millisecond); a <- "slow" }()
	go func() { time.Sleep(5 * time.Millisecond); b <- "fast" }()
	fmt.Println(first[string](a, b))

	ctx := context.Background()
	sq, err := ParallelMap(ctx, []int{1, 2, 3, 4, 5}, 3, func(_ context.Context, n int) (int, error) { return n * n, nil })
	fmt.Println(sq, err)
	_, err = ParallelMap(ctx, []int{1, 2, 3, 4, 5}, 2, func(_ context.Context, n int) (int, error) {
		if n == 3 {
			return 0, errors.New("bad input 3")
		}
		return n, nil
	})
	fmt.Println(err)

	var sm SafeMap[string, int]
	var wg sync.WaitGroup
	for i := 0; i < 50; i++ {
		wg.Go(func() { sm.Set(fmt.Sprint(i%10), i) })
	}
	wg.Wait()
	fmt.Println(sm.Len())

	l := NewLatch()
	released := make(chan struct{})
	go func() { l.Wait(); close(released) }()
	select {
	case <-released:
		fmt.Println("released too early")
	case <-time.After(20 * time.Millisecond):
		fmt.Println("still waiting")
	}
	l.Open()
	<-released
	fmt.Println("latch opened")

	rctx, cancel := context.WithTimeout(ctx, 30*time.Millisecond)
	defer cancel()
	err = Retry(rctx, 10, 20*time.Millisecond, func() error { return errors.New("down") })
	fmt.Println(errors.Is(err, context.DeadlineExceeded))

	done := make(chan any, 1)
	SafeGo(func() { panic("worker exploded") }, func(r any) { done <- r })
	fmt.Println(<-done)
}
```

Output:

```
fast
[1 4 9 16 25] <nil>
bad input 3
10
still waiting
latch opened
true
worker exploded
```

Study how each solution decides who owns the data, who closes channels, and how cancellation travels. Those three questions solve most concurrency exercises.

***

## Appendix D: Glossary

[Back to the table of contents](#table-of-contents)

**ABA problem:** a lock-free bug where a value changes from A to B and back to A, fooling a compare-and-swap. Garbage collection avoids the pointer-reuse form of it in Go.

**Alias (type):** an alternate name for an existing type, written `type A = B`.

**Allocation:** reserving memory. Heap allocations are tracked by the garbage collector.

**Atomic operation:** an operation that completes as a single indivisible step, such as `atomic.AddInt64`.

**AEAD:** authenticated encryption with associated data, such as AES-GCM. It encrypts and detects tampering.

**Backpressure:** a slow consumer pushing back on a fast producer, for example through a full buffered channel.

**Barrier:** a synchronization point where goroutines wait until all of them have arrived.

**Benchmark:** a function that measures the speed and allocations of code, named `BenchmarkXxx`.

**Blank identifier:** the underscore `_`, used to discard a value.

**Buffered channel:** a channel with capacity greater than zero, so sends do not block until it is full.

**Bubble (synctest):** an isolated environment with a fake clock for testing time-dependent concurrent code.

**Cache line:** the unit (often 64 bytes) in which CPUs move memory between cache and RAM.

**CAS (compare and swap):** an atomic instruction that updates a value only if it still has an expected old value.

**cgo:** the mechanism for calling C code from Go.

**Channel:** a typed conduit for passing values between goroutines, with synchronization.

**Closure:** a function value that captures variables from its surrounding scope.

**Composite literal:** an expression that builds a struct, array, slice, or map, such as `Point{1, 2}`.

**Concurrency:** structuring a program as independently executing activities that overlap in time.

**Condition variable:** a primitive (`sync.Cond`) for waiting until a condition on shared state becomes true.

**Constraint:** in generics, an interface that limits which types may be used as a type argument.

**Context:** a value that carries cancellation, a deadline, and request-scoped values across API boundaries.

**CSP:** Communicating Sequential Processes, the model behind goroutines and channels.

**Data race:** unsynchronized concurrent access to memory where at least one access is a write. Undefined behavior in Go.

**Deadlock:** a state where goroutines wait on each other forever.

**Defer:** a statement that schedules a function call to run when the surrounding function returns.

**Embedding:** including a type in a struct without a field name, so its members are promoted.

**Escape analysis:** the compiler's decision about whether a value lives on the stack or must go to the heap.

**Fan-out and fan-in:** distributing work to many goroutines, and merging their results into one channel.

**Fuzzing:** testing with automatically generated and mutated inputs to find failures.

**Futex:** a Linux facility ("fast userspace mutex") that lets threads sleep only when a lock is contended.

**Garbage collector (GC):** the runtime component that frees memory no longer reachable.

**Generic method:** a method that declares its own type parameters (Go 1.27).

**GMP:** the scheduler model of goroutines (G), OS threads (M), and processors (P).

**Goroutine:** a lightweight concurrent function execution managed by the Go runtime.

**Goroutine leak:** a goroutine that is blocked forever and never exits.

**Happens-before:** the ordering relation in the memory model that guarantees visibility of writes.

**Heap:** memory managed by the garbage collector, used for values that outlive their function or are too large for the stack.

**HMAC:** a keyed hash that authenticates a message.

**Idempotent:** an operation that has the same effect whether applied once or many times.

**Interface:** a set of method signatures. A type satisfies it implicitly by having those methods.

**Iterator:** a function that produces a sequence of values by calling a `yield` callback (`iter.Seq`).

**iota:** a predeclared identifier that counts up inside a `const` block.

**Linearizability:** a strong consistency guarantee that operations appear to take effect instantly at some point between start and finish.

**Livelock:** goroutines keep changing state in response to each other but make no progress.

**Memory model:** the specification of when a read in one goroutine is guaranteed to see a write from another.

**Method set:** the methods that can be called on a value of a type, which decides interface satisfaction.

**Middleware:** a function that wraps a handler to add behavior before and after it.

**Module:** a versioned collection of packages defined by a `go.mod` file.

**Mutex:** a lock that gives one goroutine at a time exclusive access to a critical section.

**Nil:** the zero value of pointers, slices, maps, channels, functions, and interfaces.

**Package:** a directory of Go files that share a name and form the unit of encapsulation.

**Panic:** a runtime condition that unwinds the stack, running deferred calls, and crashes the program unless recovered.

**Parallelism:** executing multiple computations at the same instant on different cores.

**pprof:** Go's profiling tool and data format.

**Pipeline:** a chain of stages connected by channels, each stage transforming data.

**Pointer:** a value holding the memory address of another value.

**Race detector:** a tool (`-race`) that finds data races while a program runs.

**Rate limiter:** a mechanism that restricts how often an action may happen, often a token bucket.

**Receiver:** the parameter before a method name that binds the method to a type.

**Recover:** a built-in used in a deferred function to stop a panic.

**Reflection:** inspecting and manipulating types and values at runtime through the `reflect` package.

**Rune:** an alias for `int32` representing a Unicode code point.

**Scheduler:** the runtime component that decides which goroutine runs on which thread.

**Select:** a statement that waits on multiple channel operations.

**Semaphore:** a counter that limits how many goroutines can use a resource concurrently.

**Shadowing:** declaring a name in an inner scope that hides the same name from an outer scope.

**Slice:** a view onto an array, with pointer, length, and capacity.

**Stack:** per-goroutine memory for function calls and local variables, which grows as needed.

**Starvation:** a goroutine never getting the resource or CPU time it needs.

**Struct tag:** a string of metadata attached to a struct field, read by packages through reflection.

**TLS:** Transport Layer Security, the protocol that encrypts and authenticates network connections.

**Token bucket:** a rate limiting algorithm that refills tokens at a steady rate and allows bursts up to the bucket size.

**Type assertion:** an expression `x.(T)` that extracts a concrete value from an interface.

**Type parameter:** a placeholder type in a generic function or type.

**Type switch:** a `switch` that branches on the dynamic type of an interface value.

**Unbuffered channel:** a channel with no capacity, where send and receive meet.

**Unsafe:** a package that bypasses Go's type safety for low-level operations.

**Vendoring:** copying dependencies into a project directory for reproducible builds.

**WaitGroup:** a counter used to wait for a collection of goroutines to finish.

**Worker pool:** a fixed set of goroutines that process jobs from a shared channel.

**Zero value:** the default value of a type when no value is assigned.

### Everyday programming and computing terms (for beginners)

These terms are explained in the "Start here" section of the chapter named in brackets.

**Address (memory):** the number that identifies a box in memory (Chapter 0, Chapter 6).

**Argument:** the actual value you pass to a function when you call it (Chapter 5).

**Binary:** counting with only 0 and 1, the way computers store numbers (Chapter 0).

**Bit and byte:** a bit is a single 0 or 1. A byte is 8 bits and holds a value from 0 to 255 (Chapter 0).

**Callback:** a function you hand to another function so that it can call yours later (Chapter 37).

**Command line (terminal):** a window where you control the computer by typing commands (Chapter 0).

**Compiler:** a program that translates source code into an executable (Chapter 0).

**Condition:** an expression that is true or false, used by `if` and loops (Chapter 4).

**Cookie:** a small piece of data a website asks your browser to remember and send back (Chapter 31).

**Digest:** another word for the fixed-size result of a hash function (Chapter 30).

**DNS:** the internet's phone book that turns names into IP addresses (Chapter 28).

**Endianness:** the order in which the bytes of a multi-byte number are stored: big endian or little endian (Chapter 28).

**Executable:** a file the computer can run directly (Chapter 0).

**Expression and statement:** an expression produces a value (`2 + 3`). A statement is an instruction (`x = 5`) (Chapter 0).

**Field:** one named, typed value inside a struct (Chapter 3).

**Git, repository, commit:** the tool that records the history of a project, the project with its history, and one saved snapshot (Chapter 45).

**Hexadecimal:** counting with 16 digits (0 to 9 and a to f). Two hex digits describe one byte (Chapter 0).

**Index:** the position of an item in an array or slice, starting at 0 (Chapter 3).

**IP address and port:** the address of a computer on a network, and the number of a program on that computer (Chapter 28).

**JSON:** a plain-text format for structured data (Chapter 13).

**Key and value:** the two halves of an entry in a map (Chapter 3).

**Latency and throughput:** how long one operation takes, and how many are done per second (Chapter 35).

**Loop and iteration:** repeating statements, and one pass through the repeated statements (Chapter 4).

**Parameter:** the named input of a function, as it appears in the function's definition (Chapter 5).

**Path:** the address of a file in a folder tree (Chapter 0).

**Placeholder (SQL):** a `?` or `$1` in a query that is filled in separately, which prevents SQL injection (Chapter 33).

**Primary key and foreign key:** a column that uniquely identifies each row, and a column that refers to a row of another table (Chapter 33).

**Protocol:** an agreed set of rules for a conversation between programs (Chapter 28).

**Query string:** the `key=value` part of a URL after the question mark (Chapter 31).

**Request and response:** the message a client sends, and the message the server sends back (Chapter 31).

**Schema:** a written description of the shape of data (Chapters 29 and 33).

**Serialization:** turning data into bytes so it can be saved or sent (Chapter 29).

**Socket:** the programming handle for one end of a network connection (Chapter 28).

**Source code:** the human-readable text of a program (Chapter 0).

**SQL:** the language for talking to relational databases (Chapter 33).

**Status code:** the number in an HTTP response that tells whether it worked, such as 200 or 404 (Chapter 31).

**Table, row, column:** how a relational database organizes data (Chapter 33).

**TTL (time to live):** how long a stored value may be used before it expires (Chapter 42).

**Unicode and UTF-8:** the worldwide table of characters, and the common way to write it as bytes (Chapters 0 and 29).

**URL:** the address of something on the web (Chapter 31).

**Variable:** a named box in memory that holds a value (Chapter 2).

***

## Appendix E: Source Map and Credits

[Back to the table of contents](#table-of-contents)

### E.1 How the six source books map to this book

| This book | Learning Go (Bodner) | Go Cookbook (Chang) | Go Stdlib Cookbook (Sohlich) | Concurrent Programming (Cutajar) | Effective Concurrency (Serdar) | Network Programming (Newmarch) |
|:-|:-|:-|:-|:-|:-|:-|
| Ch 1 to 11 | 1 to 11 | 1, 2, 5 | 1 | | | |
| Ch 12 to 17 | 13, 16 | 4, 6 to 14, 19 | 1 to 6, 11 | | | 4, 6 |
| Ch 18 to 20 | 12 | 13 | 10 | 1 to 6 | 1 to 3 | |
| Ch 21 to 22 | 12 | | 10 | 7 to 10 | 4, 5 | |
| Ch 23 to 25 | 14 | | 9, 10 | 10 | 6 to 8 | |
| Ch 26 to 27 | | 19 | | 11, 12 | 9, 10 | |
| Ch 28 to 30 | | 16 | 7 | | | 2 to 7, 12, 14 |
| Ch 31 to 33 | 13 | 17 | 8, 9 | | | 8 to 11, 13 to 15 |
| Ch 34 to 36 | 15 | 18, 19 | | | 10 | |
| Ch 37 to 44 | beyond the sources | beyond the sources | beyond the sources | | | |
| Ch 45 to 46 | | | | | | |

The numbers refer to chapter numbers in the source books. Chapters 37 to 44 cover material that appeared after, or lies outside, those books.

### E.2 What this book adds

- **Modern Go (1.23 to 1.27):** iterators, `new(expr)`, generic methods, `errors.AsType`, `synctest`, `WaitGroup.Go`, `os.Root`, `go fix` modernizers, Swiss maps, the Green Tea collector, `encoding/json/v2`, and the goroutine leak profile. Source: the official Go release notes.
- **Third-party libraries:** Cobra, Viper, Bubble Tea, Lip Gloss, Bubbles, Huh, Glamour, Charm Log, chi, JWT, pgx, sqlc, GORM, Redis, bbolt, testify, go-cmp, zerolog, zap, `x/time/rate`, UUID, godotenv, fsnotify, `x/net/html`, `miekg/dns`, and `x/crypto/ssh`.
- **Verified code:** every complete program in the book was compiled, vetted, and run. Programs that use concurrency were run under the race detector. Samples for Cobra, Viper, the Charm libraries, chi, JWT, zerolog, uuid, godotenv, fsnotify, `x/time`, `x/net/html`, `miekg/dns`, and `x/crypto` were compiled against the current sources of those libraries. Fragments (shown without a `main` function), plus the pgx, sqlc, GORM, Redis, bbolt, gRPC, Gin, Echo, colly, chromedp, and zap snippets, show typical usage and were not compiled here, so check them against the version you install.

### E.3 Library versions used when verifying

The Charm libraries (Bubble Tea, Lip Gloss, Bubbles, Huh, Glamour, Log) were verified at their version 2 releases, with import paths under `charm.land`. Cobra 1.9, Viper 1.21, chi 5, golang-jwt 5, and the Go 1.26 toolchain were used for the other samples. Library APIs change. When something does not compile, read that library's release notes and upgrade guide.

### E.4 Credits and further reading

The six books are the foundation of this synthesis. This book restates their ideas in its own words, with original programs, and adds the later material above. Read the originals for depth:

1. Jon Bodner, *Learning Go*, 2nd edition.
2. Sau Sheong Chang, *Go Cookbook*.
3. Radomir Sohlich, *Go Standard Library Cookbook*.
4. James Cutajar, *Learn Concurrent Programming with Go*.
5. Burak Serdar, *Effective Concurrency in Go*.
6. Jan Newmarch, *Network Programming with Go*.

Free official resources worth bookmarking: the Go specification, the Go memory model, Effective Go, the Go Code Review Comments, the Go blog, `pkg.go.dev`, and the release notes for every version.

### A final word

You now have a map of the language, the standard library, concurrency, networking, the web, testing, performance, modern Go, and the ecosystem. A map is not the territory. Build the projects, read other people's code, break things on purpose, and fix them. Go rewards patience and clarity, and the habits in this book (small interfaces, explicit errors, careful ownership of goroutines, measured optimization) will serve you in any language you learn next.

Good luck, and enjoy writing Go.
