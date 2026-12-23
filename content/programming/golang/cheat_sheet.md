---
title: ' Golang cheetsheet'
description: 'A short and quick Golang cheetsheet.'
category: 'Programming'
tags: ['programming', 'golang', 'cheetsheet']
date: '24-12-2026'
---

# The Ultimate Go Cheatsheet

## Table of Contents

1. [Go Fundamentals](#1-go-fundamentals)
2. [Control Flow](#2-control-flow)
3. [Arrays, Slices and Maps](#3-arrays-slices-and-maps)
4. [Strings, Runes and Bytes](#4-strings-runes-and-bytes)
5. [Structs, Pointers, Functions and Methods](#5-structs-pointers-functions-and-methods)
6. [Interfaces, Embedding and Generics](#6-interfaces-embedding-and-generics)
7. [Error Handling, defer, panic and recover](#7-error-handling-defer-panic-and-recover)
8. [Packages, Modules and Project Structure](#8-packages-modules-and-project-structure)
9. [Files, I/O and the OS](#9-files-io-and-the-os)
10. [Encoding, Hashing and Crypto](#10-encoding-hashing-and-crypto)
11. [Time, Regexp, Sorting, Math and Logging](#11-time-regexp-sorting-math-and-logging)
12. [Concurrency](#12-concurrency)
13. [Networking and HTTP](#13-networking-and-http)
14. [Testing, Benchmarks and Debugging](#14-testing-benchmarks-and-debugging)
15. [Database Programming](#15-database-programming)
16. [CLI Development](#16-cli-development)
17. [Iterators](#17-iterators)
18. [Runtime, Performance and Advanced Topics](#18-runtime-performance-and-advanced-topics)
19. [Production Development](#19-production-development)
20. [Go Tooling and CLI Commands](#20-go-tooling-and-cli-commands)
21. [Idioms and Best Practices](#21-idioms-and-best-practices)
22. [Common Gotchas](#22-common-gotchas)
23. [Go Version Changelog (1.18 to 1.26)](#23-go-version-changelog-118-to-126)
24. [Data Structure Operations Quick Reference](#24-data-structure-operations-quick-reference)
25. [Project Starting Points and Learning Loop](#25-project-starting-points-and-learning-loop)
26. [Standard Library Packages Worth Knowing](#26-standard-library-packages-worth-knowing)

---

## 1. Go Fundamentals

### Basic program

```go
// DECLARATION: Every executable starts in package main with a main function.
package main

import "fmt"

func main() {
    // USAGE: Call a function from an imported package.
    fmt.Println("Hello, Go!")
}
```

- `go run .` compiles and runs the current package. `go build` produces a binary.
- Unused imports and unused local variables are compile errors. Use `_` to discard a value.

### Variables

```go
// DECLARATION: Several ways to declare variables.
var username string = "alex" // explicit type
var age = 21                 // inferred type
var active bool              // zero value: false
var x, y int = 10, 20        // several at once
count := 10                  // short declaration, inside functions only
first, second := "Go", "Lang"

// DECLARATION: Grouped var block, common at package level.
var (
    host = "127.0.0.1"
    port = 8080
)

// USAGE: Assignment, and swapping without a temp variable.
count = 11
x, y = y, x
```

- `:=` declares at least one new variable and is not valid at package level. `var` works everywhere.
- `:=` inside an inner block creates a new variable that shadows an outer one with the same name. This is a classic source of `err` bugs.

### Constants and `iota`

```go
// DECLARATION: Typed and untyped constants.
const Pi = 3.14159
const MaxRetries int = 3

// DECLARATION: iota creates successive integers inside a const block.
const (
    StateNew   = iota // 0
    StateReady        // 1
    StateDone         // 2
)

// DECLARATION: iota with an expression, useful for sizes and bit flags.
const (
    _  = iota             // skip 0
    KB = 1 << (10 * iota) // 1024
    MB                    // 1048576
    GB                    // 1073741824
)

type Perm uint8

const (
    Read Perm = 1 << iota // 1
    Write                 // 2
    Exec                  // 4
)

// USAGE: Combine and test bit flags.
p := Read | Write
hasWrite := p&Write != 0
```

- Constants are compile-time values. `const` cannot hold maps, slices or other mutable values.
- `iota` resets to 0 in each `const` block and increments per constant specification.
- Untyped constants adapt to context: `const Big = 1 << 62` can be used as `int64` or `float64` without conversion.

### Basic types

- `bool`
- `string`: immutable sequence of bytes, usually UTF-8
- `int`, `int8`, `int16`, `int32`, `int64`: signed integers
- `uint`, `uint8`, `uint16`, `uint32`, `uint64`, `uintptr`: unsigned integers
- `byte`: alias for `uint8`
- `rune`: alias for `int32`, a Unicode code point
- `float32`, `float64`
- `complex64`, `complex128`
- `int` and `uint` are 32 or 64 bits depending on the target. Use `int` for counts and indexing. Use fixed-width types when a protocol, file format or API requires a specific width.
- Composite types: array, slice, map, struct, pointer, function, interface, channel.

### Zero values

- Numeric types: `0`
- `bool`: `false`
- `string`: `""`
- Pointer, slice, map, function, channel, interface: `nil`
- Struct: each field gets its own zero value
- Design types so the zero value is useful (`sync.Mutex`, `bytes.Buffer` and `strings.Builder` all work immediately).

### Type conversion and custom types

```go
// DECLARATION: Conversions are always explicit in Go.
var number int = 42
var decimal float64 = float64(number)
var whole int = int(3.9) // 3, truncates toward zero
letter := string(rune(65)) // "A"; string(65) is a vet error

// USAGE: String and number conversions use strconv.
text := strconv.Itoa(number)
parsed, err := strconv.Atoi("42")
if err != nil {
    return err // invalid input
}
_, _, _, _ = text, parsed, whole, letter

// DECLARATION: A defined type is distinct from its underlying type and can have methods.
type UserID int

// DECLARATION: A type alias is just another name for the same type.
type AccountID = int

// USAGE: Inspect a type at runtime.
fmt.Printf("%T\n", number) // int
```

### Operators

```go
// DECLARATION: Integer values for the examples below.
a, b := 12, 5

// USAGE: Arithmetic. Integer division truncates: 12 / 5 == 2.
sum, diff, prod, quot, rem := a+b, a-b, a*b, a/b, a%b

// USAGE: Comparison and logical operators. && and || short-circuit.
eq := a == b
valid := a > 0 && b > 0
either := a > 0 || b > 0
not := !valid

// USAGE: Bitwise operators.
and := a & b   // AND
or := a | b    // OR
xor := a ^ b   // XOR
clr := a &^ b  // AND NOT (bit clear)
shl := a << 1
shr := a >> 1
_, _, _, _, _ = sum, diff, prod, quot, rem
_, _, _, _, _, _, _, _, _ = eq, valid, either, not, and, or, xor, clr, shl
_ = shr

// USAGE: Compound assignment, increment and decrement.
a += 3 // also -=, *=, /=, %=, &=, |=, ^=, <<=, >>=, &^=
a++
b--
```

- `++` and `--` are statements, not expressions, so `x = i++` and `++i` do not exist.
- Go has no ternary operator and no implicit numeric conversion.

### Input and output with `fmt`

```go
// USAGE: Printing.
fmt.Print("Name: ")            // no newline, no added spaces between strings
fmt.Println("Hello", "Go")     // spaces between args, trailing newline
fmt.Printf("Name=%s age=%d\n", name, age)

// USAGE: Building strings without printing.
msg := fmt.Sprintf("Name: %s, Age: %d", name, age)
line := fmt.Sprintln("Name:", name) // includes trailing newline
cat := fmt.Sprint("Name: ", name)

// USAGE: Writing to any io.Writer, such as a file or os.Stderr.
fmt.Fprintln(os.Stderr, "warning")
fmt.Fprintf(file, "Found %d hosts\n", hostCount)

// USAGE: Reading input.
var word string
var n int
fmt.Scan(&word, &n)                        // whitespace-separated, across newlines
fmt.Scanln(&word)                          // stops at newline
fmt.Sscanf("localhost 8080", "%s %d", &host, &port) // parse from a string

// USAGE: Wrapping errors.
err := fmt.Errorf("open config: %w", io.EOF)
```

- Related families: `Fprint*` write to a writer, `Fscan*` read from an `io.Reader`, `Sscan*` parse a string.
- For line-oriented input, prefer `bufio.Scanner` or `bufio.Reader` over `Scanln`. Always check returned errors and the count of values read.
- Use `Sprintf` for a string you need later (HTTP response, log field, filename, error message), `Printf` for terminal output, `Fprintf` when the destination is a file or other writer.

### `fmt` format verbs

- `%v` default format, `%+v` struct with field names, `%#v` Go-syntax representation, `%T` type
- `%d` integer, `%b` binary, `%o` octal, `%x` / `%X` hex (lower, upper), `%c` character from rune, `%U` Unicode code point
- `%s` string, `%q` quoted string or char, `%x` on a string or byte slice prints hex bytes
- `%f` / `%.2f` decimal float, `%e` scientific, `%g` compact float
- `%t` bool, `%p` pointer address, `%%` literal percent
- Width and flags: `%8s` width 8, `%-8s` left-aligned, `%05d` zero-padded, `%8.2f` width 8 with 2 decimals, `%+d` always show sign

```go
fmt.Printf("|%8s|%-8s|\n", "Go", "Go")     // |      Go|Go      |
fmt.Printf("%8.2f|%05d\n", 3.14159, 42)     //     3.14|00042
fmt.Printf("%v %+v %#v\n", user, user, user)
```

- Implement `String() string` on a type (the `fmt.Stringer` interface) to control how `%v` and `%s` print it.

---

## 2. Control Flow

### if / else

```go
// USAGE: Conditions need no parentheses, braces are mandatory.
if age >= 18 {
    fmt.Println("Adult")
} else if age >= 13 {
    fmt.Println("Teen")
} else {
    fmt.Println("Child")
}

// USAGE: A short init statement scopes a variable to the if/else chain.
if value, err := strconv.Atoi(input); err != nil {
    return err
} else if value > 10 {
    fmt.Println("big")
}
```

- The idiomatic happy path is not indented: handle the error and return early.

### switch

```go
// USAGE: Expression switch. Cases do not fall through by default.
switch status {
case "ready":
    fmt.Println("Start")
case "busy", "working":
    fmt.Println("Wait")
default:
    fmt.Println("Unknown")
}

// USAGE: Tagless switch works like an if/else chain.
switch {
case score >= 90:
    fmt.Println("A")
case score >= 75:
    fmt.Println("B")
default:
    fmt.Println("Keep practising")
}

// USAGE: fallthrough forces execution of the next case body.
switch n {
case 1:
    fmt.Println("one")
    fallthrough
case 2:
    fmt.Println("one or two")
}

// USAGE: Type switch (see Interfaces).
switch t := v.(type) {
case int:
    fmt.Println("int", t)
case string:
    fmt.Println("string", t)
case nil:
    fmt.Println("nil")
default:
    fmt.Printf("other: %T\n", t)
}
```

### for: the only loop keyword

```go
// USAGE: Classic three-part loop.
for i := 0; i < 5; i++ {
    fmt.Println(i)
}

// USAGE: While-style and infinite loops.
for condition {
}
for {
    break // exit an infinite loop
}

// USAGE: Range over an integer (Go 1.22+).
for i := range 10 { // 0..9
    fmt.Println(i)
}

// USAGE: Range over slices, arrays, strings, maps and channels.
for index, value := range items {
    fmt.Println(index, value)
}
for key, value := range myMap { // random order
    fmt.Println(key, value)
}
for i, r := range "héllo" { // i is a byte index, r is a rune
    fmt.Println(i, r)
}
for v := range ch { // runs until the channel is closed
    fmt.Println(v)
}
for range 3 { // when you do not need the index
    fmt.Println("hi")
}
```

- Go 1.22+: every loop iteration has its own copy of the loop variable, so closures and goroutines capture the per-iteration value. Before 1.22 they shared one variable, which was a common bug.
- Ranging over a slice evaluates the slice once. Ranging over a value copy of an array copies the array.

### break, continue and labels

```go
// USAGE: continue skips an iteration, break leaves the loop.
for i := 0; i < 3; i++ {
    if i == 1 {
        continue
    }
    if i == 2 {
        break
    }
}

// USAGE: A label lets you break or continue an outer loop.
outer:
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            if i == j {
                break outer
            }
        }
    }
```

- `break` inside a `switch` or `select` only leaves that statement, not the surrounding `for`. Use a label to leave the loop.
- `goto` exists but is rarely appropriate.

---

## 3. Arrays, Slices and Maps

### Arrays: fixed size, value type

```go
// DECLARATION: The length is part of the type, so [3]int and [4]int are different types.
var ports [3]int
numbers := [3]int{80, 443, 8080}
inferred := [...]string{"one", "two"} // length inferred
sparse := [5]int{1: 10, 3: 30}        // indexed init
var grid [3][3]int                    // 2D array

// USAGE: Access and compare.
ports[0] = 80
fmt.Println(len(numbers), numbers == [3]int{80, 443, 8080}) // 3 true
copyOf := numbers   // assignment copies the whole array
ptr := &numbers     // pointer, no copy
view := numbers[:]  // slice over the array
_, _, _, _ = inferred, sparse, copyOf, ptr
_ = view
```

- Arrays are values: passing one to a function copies it. In day-to-day Go you will mostly use slices.

### Slices: a view over an array

A slice header holds three things: a pointer to the backing array, a length and a capacity.

```go
// DECLARATION: Several ways to create a slice.
var names []string                 // nil slice, len 0, cap 0
names = []string{"Ada", "Linus"}   // literal
scores := make([]int, 3)           // len 3, cap 3, all zeros
buffer := make([]byte, 0, 1024)    // len 0, cap 1024

// USAGE: Length, capacity and nil checks.
fmt.Println(len(names), cap(names), names == nil)

// USAGE: Slicing shares the same backing array.
part := names[0:2] // elements 0 and 1
head := names[:1]
tail := names[1:]
limited := names[0:1:1] // full slice expression: cap limited to 1
_, _, _, _ = part, head, tail, limited
_, _ = scores, buffer
```

- `len(s)` is the number of elements. `cap(s)` is the room from the slice start to the end of the backing array.
- A nil slice and an empty non-nil slice both have length 0. `append`, `len`, `cap` and `range` all work on a nil slice. `json.Marshal` encodes a nil slice as `null` and an empty slice as `[]`.

### Append, copy, insert, delete

```go
// USAGE: append returns the updated slice. Always assign the result back.
names = append(names, "Grace")
names = append(names, "Ken", "Rob")       // several
names = append(names, other...)           // another slice
bytes = append(bytes, "text"...)          // string into []byte

// USAGE: copy copies min(len(dst), len(src)) elements and returns the count.
dst := make([]int, len(src))
n := copy(dst, src)
_ = n

// USAGE: Clone.
clone := slices.Clone(src)            // Go 1.21+
clone2 := append([]int(nil), src...)  // classic idiom

// USAGE: Insert v at index i.
s = slices.Insert(s, i, v)

// USAGE: Delete s[i], keeping order.
s = slices.Delete(s, i, i+1)
s = append(s[:i], s[i+1:]...) // older idiom

// USAGE: Delete s[i] quickly, order not preserved.
s[i] = s[len(s)-1]
s = s[:len(s)-1]

// USAGE: Empty a slice but keep capacity, or zero all elements.
s = s[:0]
clear(s) // Go 1.21+, sets every element to its zero value

// USAGE: Filter in place without allocating.
kept := s[:0]
for _, v := range s {
    if keep(v) {
        kept = append(kept, v)
    }
}
s = kept

// USAGE: Stack and queue operations.
s = append(s, v)                       // push
last := s[len(s)-1]; s = s[:len(s)-1] // pop
first := s[0]; s = s[1:]              // dequeue
_, _ = last, first
```

- `append` may allocate a new, larger backing array. After that, the old and new slices no longer share memory.
- When `slices.Delete` shrinks a slice, Go 1.22+ zeroes the vacated tail elements so pointers do not leak.

### 2D slices

```go
// DECLARATION: Each row must be allocated separately.
grid := make([][]int, rows)
for i := range grid {
    grid[i] = make([]int, cols)
}
grid[1][2] = 5
```

### `make`, `new` and `clear`

```go
// DECLARATION: make initializes slices, maps and channels only.
items := make([]string, 0, 4)
lookup := make(map[string]int)
queue := make(chan int, 10)

// DECLARATION: new allocates a zeroed value and returns a pointer to it.
count := new(int)
*count = 10 // USAGE: dereference to read or write
_, _ = items, lookup
_ = queue
```

- Go 1.26: `new` also accepts an expression, `new(yearsSince(born))`, which allocates a variable with that initial value. It is handy for optional pointer fields in JSON structs: `Person{Age: new(30)}`.

### The `slices` package (Go 1.21+)

```go
import "slices"

slices.Sort(s)                                    // ascending, ordered types
slices.SortFunc(s, func(a, b T) int { return cmp.Compare(a.X, b.X) })
slices.SortStableFunc(s, cmpFn)
slices.IsSorted(s)
slices.BinarySearch(s, target)                    // (index, found), s must be sorted
slices.Contains(s, v)
slices.ContainsFunc(s, pred)
slices.Index(s, v)                                // -1 if missing
slices.IndexFunc(s, pred)
slices.Equal(a, b)
slices.Compare(a, b)
slices.Max(s); slices.Min(s)
slices.Reverse(s)
slices.Compact(s)                                 // removes consecutive duplicates
slices.Clone(s)
slices.Insert(s, i, vals...)
slices.Delete(s, i, j)
slices.Concat(a, b, c)                            // Go 1.22+
slices.Repeat(s, n)                               // Go 1.23+
slices.Chunk(s, n)                                // Go 1.23+, iterator of sub-slices
slices.Collect(seq); slices.Sorted(seq)           // Go 1.23+, build slices from iterators
```

- The `cmp` package (Go 1.21+) provides `cmp.Compare(a, b)`, `cmp.Less`, the `cmp.Ordered` constraint, and `cmp.Or(a, b, c)` which returns the first non-zero value.
- Sort by several keys: `cmp.Or(cmp.Compare(a.Last, b.Last), cmp.Compare(a.First, b.First))`.

### Slice gotchas

```go
// NOTE: Sub-slices share memory.
a := []int{1, 2, 3, 4}
b := a[:2]
b[0] = 99          // a[0] is now 99 as well
b = append(b, 100) // overwrites a[2] because cap(b) is 4

// NOTE: Cut the capacity or clone to avoid aliasing.
b = a[:2:2]
b = slices.Clone(a[:2])
```

- A small slice of a huge slice keeps the whole backing array alive. Clone what you keep if the original is large.

### Maps

```go
// DECLARATION: Create maps with make or a literal.
ages := make(map[string]int)
scores := map[string]int{
    "Ada":   95,
    "Linus": 90,
}
var nilMap map[string]int // reading is fine, writing panics

// USAGE: Insert, update, read, delete.
scores["Grace"] = 98
value := scores["missing"]       // 0, the zero value, when the key is absent
value, exists := scores["Ada"]   // comma-ok distinguishes absent from zero
delete(scores, "Linus")          // no-op if the key is missing
fmt.Println(len(scores))
clear(scores)                    // remove all entries, Go 1.21+
_, _, _, _ = ages, nilMap, value, exists

// USAGE: Iteration order is random. Sort the keys for stable output.
keys := slices.Sorted(maps.Keys(scores)) // Go 1.23+
for _, k := range keys {
    fmt.Println(k, scores[k])
}
// Before Go 1.23: collect keys in a slice, then slices.Sort(keys).

// USAGE: Set idiom. struct{} takes no memory.
set := map[string]struct{}{}
set["x"] = struct{}{}
_, inSet := set["x"]
_ = inSet

// USAGE: Map of slices and nested maps.
groups := map[string][]int{}
groups["a"] = append(groups["a"], 1) // works on a nil slice
nested := map[string]map[string]int{}
if nested["a"] == nil {
    nested["a"] = map[string]int{} // inner maps need explicit init
}

// USAGE: The maps package.
maps.Clone(scores)
maps.Copy(dst, src)
maps.Equal(a, b)
maps.DeleteFunc(scores, func(k string, v int) bool { return v == 0 })
maps.Keys(scores); maps.Values(scores) // iterators, Go 1.23+
```

- Map keys must be comparable: no slices, maps or functions. Structs and arrays of comparable types are fine.
- Maps are not safe for concurrent writes. Protect them with a mutex or use `sync.Map`. The runtime detects some concurrent misuse and crashes with a fatal error.
- You cannot take the address of a map element, and `m[k].field = v` does not compile for struct values. Read the struct, modify it, store it back (or store pointers).

---

## 4. Strings, Runes and Bytes

```go
// DECLARATION: Strings are immutable. len counts bytes, not characters.
s := "héllo"
fmt.Println(len(s))                    // 6
fmt.Println(utf8.RuneCountInString(s)) // 5

// USAGE: Indexing gives a byte, slicing gives a substring (by byte offsets).
first := s[0]   // byte
sub := s[1:3]   // "é" is two bytes
_, _ = first, sub

// USAGE: Conversions.
bs := []byte(s)       // copy of the bytes
rs := []rune(s)       // code points
back := string(rs)
_, _ = bs, back

// DECLARATION: Raw string literals keep backslashes and newlines.
raw := `line one
C:\path\not\escaped`

// USAGE: Efficient concatenation in loops.
var sb strings.Builder
sb.WriteString("x")
sb.WriteByte('y')
sb.WriteRune('世')
result := sb.String()
_ = raw
_ = result

// USAGE: Iterate by code point.
for index, character := range "Go世界" {
    fmt.Printf("%d: %c\n", index, character)
}
```

- A `rune` is a Unicode code point, not necessarily one user-perceived character (combining marks and emoji sequences span several runes).
- Go strings can hold arbitrary bytes. UTF-8 is the convention, not an enforced property.
- Never build large strings with `+=` in a loop. Use `strings.Builder` or `strings.Join`.

### `strings` package

```go
strings.Contains(s, sub)
strings.ContainsRune(s, 'x')
strings.ContainsAny(s, "abc")
strings.HasPrefix(s, p); strings.HasSuffix(s, p)
strings.Index(s, sub)             // -1 if absent
strings.LastIndex(s, sub)
strings.Split(s, ",")
strings.SplitN(s, ",", 2)
strings.Fields(s)                 // split on any whitespace run
strings.Join(parts, "-")
strings.Replace(s, old, new, n)   // n = -1 for all
strings.ReplaceAll(s, old, new)
strings.ToUpper(s); strings.ToLower(s)
strings.TrimSpace(s)
strings.Trim(s, "xy")             // cutset, not a substring
strings.TrimLeft(s, cs); strings.TrimRight(s, cs)
strings.TrimPrefix(s, p); strings.TrimSuffix(s, p) // exact substring
strings.Repeat("ab", 3)
strings.Count(s, sub)
strings.EqualFold(a, b)           // case-insensitive compare
before, after, found := strings.Cut(s, "=") // split once
strings.Map(func(r rune) rune { return r + 1 }, s)
strings.NewReader(s)              // io.Reader over a string
strings.NewReplacer("a", "1", "b", "2").Replace(s)
strings.Lines(s)                  // iterator over lines, Go 1.24+
strings.SplitSeq(s, ",")          // iterator version of Split, Go 1.24+
```

### `strconv`

```go
n, err := strconv.Atoi("42")
s := strconv.Itoa(42)
i64, err := strconv.ParseInt("ff", 16, 64)   // base 16, 64-bit
u64, err := strconv.ParseUint("42", 10, 64)
f, err := strconv.ParseFloat("3.14", 64)
b, err := strconv.ParseBool("true")
strconv.FormatInt(255, 2)                    // "11111111"
strconv.Quote("hi")                          // "\"hi\""
strconv.Unquote(`"hi"`)
```

### `unicode`, `utf8` and `bytes`

```go
unicode.IsLetter(r); unicode.IsDigit(r); unicode.IsSpace(r)
unicode.IsUpper(r); unicode.IsLower(r); unicode.IsPunct(r)
unicode.ToUpper(r)
utf8.RuneLen(r)
utf8.ValidString(s)
r, size := utf8.DecodeRuneInString(s)

// bytes mirrors strings for []byte, plus a growable buffer.
var buf bytes.Buffer
buf.WriteString("hello ")
buf.Write([]byte("world"))
fmt.Println(buf.String(), buf.Len())
bytes.Equal(a, b); bytes.Contains(a, b); bytes.Split(a, sep)
```

---

## 5. Structs, Pointers, Functions and Methods

### Structs

```go
// DECLARATION: A struct groups related fields.
type User struct {
    Name  string
    Age   int
    Admin bool
    email string // lowercase: unexported, visible only inside the package
}

// USAGE: Several ways to create a struct value.
var a User                                  // zero value
b := User{Name: "Linus"}                    // keyed fields (preferred)
c := User{"Grace", 28, false, "g@x.com"}    // positional, fragile if fields change
d := &User{Name: "Ken"}                     // pointer to a struct
b.Age = 31
d.Name = "Kenneth" // pointers auto-dereference: same as (*d).Name

// DECLARATION: Anonymous struct, handy in tests and one-off data.
point := struct{ X, Y int }{1, 2}
_, _, _ = a, c, point
```

```go
// DECLARATION: Struct tags give metadata to packages such as encoding/json.
type Profile struct {
    Username string `json:"username"`
    Email    string `json:"email,omitempty"` // omitted when empty
    Password string `json:"-"`               // never encoded
}

// DECLARATION: A nested struct groups related data.
type Account struct {
    ID      int
    Profile Profile
}

// USAGE: Initialize and access nested fields.
account := Account{ID: 1, Profile: Profile{Username: "ada"}}
fmt.Println(account.Profile.Username)

// USAGE: new returns a pointer to a zeroed struct.
ap := new(Account)
ap.ID = 2
```

- Struct fields starting with a lowercase letter are unexported. `encoding/json` only sees exported fields.
- Structs are comparable with `==` if every field is comparable.
- Field order affects memory layout and padding. Group large fields first if you care about size.

### Pointers

```go
// DECLARATION: A pointer holds the address of a value.
value := 10
pointer := &value // & takes the address
var none *int     // zero value is nil

// USAGE: * dereferences.
fmt.Println(*pointer) // 10
*pointer = 20         // updates value
fmt.Println(value)    // 20
_ = none
```

- Go has pointers but no pointer arithmetic in ordinary safe code.
- Pass a pointer to mutate the caller's value or to avoid copying a large struct.
- Maps, slices, channels and functions already contain references internally, so passing them does not copy their contents.
- Returning a pointer to a local variable is safe. The compiler moves it to the heap (escape analysis).

### Functions

```go
// DECLARATION: Basic functions and multiple returns.
func greet(name string) {
    fmt.Println("Hello", name)
}

func add(a int, b int) int { return a + b }
func multiply(a, b int) int { return a * b } // shared parameter type

func divide(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

// DECLARATION: Named returns. A bare return sends the current values. Use sparingly.
func dimensions() (width, height int) {
    width, height = 100, 50
    return
}

// DECLARATION: Variadic function. The parameter behaves like a slice.
func total(values ...int) int {
    sum := 0
    for _, v := range values {
        sum += v
    }
    return sum
}

// USAGE:
total(1, 2, 3)
nums := []int{1, 2, 3}
total(nums...) // spread a slice into variadic arguments
```

- A variadic parameter must be the last one.
- Go passes everything by value. A pointer is passed by value too, but both copies point to the same data.

### Function values, closures, callbacks and `init`

```go
// DECLARATION: Functions are values.
double := func(x int) int { return x * 2 }

// USAGE: Immediately invoked anonymous function.
func() { fmt.Println("now") }()

// DECLARATION: A closure captures variables from its surrounding scope.
func counter() func() int {
    count := 0
    return func() int {
        count++
        return count
    }
}
next := counter()
fmt.Println(next(), next()) // 1 2

// DECLARATION: A function type describes a signature, enabling callbacks.
type Calculator func(int, int) int

func apply(a, b int, op Calculator) int { return op(a, b) }

// USAGE:
fmt.Println(apply(2, 3, func(a, b int) int { return a + b })) // 5

// DECLARATION: init runs automatically before main, once per file that declares one.
func init() {
    // register drivers, validate package-level setup
}
```

- Avoid heavy logic in `init`. It makes initialization order hard to follow and hard to test.
- Package-level variables are initialized before `init`, in dependency order.

### Recursion

```go
func factorial(n int) int {
    if n <= 1 { // base case stops the recursion
        return 1
    }
    return n * factorial(n-1)
}
```

### Methods and receivers

```go
// DECLARATION: A method is a function with a receiver.
type Counter struct {
    Value int
}

// Value receiver: works on a copy, cannot change the original.
func (c Counter) Current() int { return c.Value }

// Pointer receiver: can mutate the original and avoids copying.
func (c *Counter) Increment() { c.Value++ }

// USAGE:
var c Counter
c.Increment()          // Go takes &c automatically
fmt.Println(c.Current())

// DECLARATION: Methods can be defined on any local named type.
type MyInt int

func (m MyInt) Double() MyInt { return m * 2 }

// USAGE: Method values and method expressions.
f := c.Current          // bound to c
g := Counter.Current    // takes the receiver as first argument
fmt.Println(f(), g(c))
```

- Use a pointer receiver when the method mutates the receiver, the struct is large, or the type contains a mutex.
- If any method needs a pointer receiver, use pointer receivers for all methods of that type, for consistency.
- A method set decides interface satisfaction: a value of type `T` has only value-receiver methods, while `*T` has both.

---

## 6. Interfaces, Embedding and Generics

### Interfaces

An interface describes behavior as a set of method signatures. Types satisfy interfaces implicitly: there is no `implements` keyword.

```go
// DECLARATION: An interface and a type that satisfies it.
type Speaker interface {
    Speak() string
}

type Dog struct{}

func (Dog) Speak() string { return "Woof" }

// USAGE: Store any satisfying value in the interface type.
var speaker Speaker = Dog{}
fmt.Println(speaker.Speak())

// DECLARATION: Interface composition.
type Reader interface{ Read(p []byte) (n int, err error) }
type Writer interface{ Write(p []byte) (n int, err error) }
type ReadWriter interface {
    Reader
    Writer
}
```

Common standard-library interfaces:

- `error`: `Error() string`
- `fmt.Stringer`: `String() string`
- `io.Reader`: `Read(p []byte) (n int, err error)`
- `io.Writer`: `Write(p []byte) (n int, err error)`
- `io.Closer`: `Close() error`
- `sort.Interface`: `Len`, `Less`, `Swap`
- `http.Handler`: `ServeHTTP(http.ResponseWriter, *http.Request)`

### Nil interfaces and compile-time checks

```go
// DECLARATION: A concrete type and an interface.
type FileStore struct{}

func (*FileStore) Close() error { return nil }

type Closer interface{ Close() error }

// USAGE: A typed nil pointer stored in an interface is NOT a nil interface.
var fileStore *FileStore
var closer Closer = fileStore
fmt.Println(closer == nil) // false

// DECLARATION: Compile-time assertion that *FileStore implements Closer.
var _ Closer = (*FileStore)(nil)
```

- An interface value is nil only when both its dynamic type and dynamic value are nil. Returning a typed nil pointer as an `error` interface is a common bug: return a plain `nil` instead.

### `any`, type assertions and type switches

```go
// DECLARATION: any is an alias for interface{}, the empty interface.
var value any = "hello"

// USAGE: A type assertion extracts the concrete value.
text, ok := value.(string) // safe, comma-ok form
if ok {
    fmt.Println(text)
}
n := value.(int) // NOTE: panics if the dynamic type is not int

// USAGE: A type switch handles several possible types.
switch item := value.(type) {
case string:
    fmt.Println("string:", item)
case int:
    fmt.Println("int:", item)
default:
    fmt.Printf("other: %T\n", item)
}
```

- Accept interfaces, return concrete types. Keep interfaces small, and define them where they are used (the consumer), not where the type is defined.

### Embedding

```go
// DECLARATION: Embedding promotes the inner type's fields and methods.
type Logger struct{}

func (Logger) Log(message string) { fmt.Println(message) }

type Service struct {
    Logger // embedded
    Name   string
}

// USAGE:
service := Service{Name: "api"}
service.Log("started") // promoted from Logger
```

- Embedding is composition, not inheritance. The outer type can override a promoted method by defining its own, and can still call `service.Logger.Log(...)` explicitly.
- Embedding an interface in a struct is a common way to override just one method of a larger interface (useful in tests and wrappers).

### Generics (Go 1.18+)

```go
// DECLARATION: A generic function. [T any] declares a type parameter.
func First[T any](items []T) (T, bool) {
    if len(items) == 0 {
        var zero T
        return zero, false
    }
    return items[0], true
}

// DECLARATION: A constraint is an interface listing a type set.
// ~int includes any type whose underlying type is int.
type Number interface {
    ~int | ~int64 | ~float64
}

func Sum[T Number](values []T) T {
    var total T
    for _, v := range values {
        total += v
    }
    return total
}

// DECLARATION: Generic transforming helper.
func Map[T, U any](s []T, f func(T) U) []U {
    out := make([]U, 0, len(s))
    for _, v := range s {
        out = append(out, f(v))
    }
    return out
}

// DECLARATION: A generic type with methods.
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

// USAGE: Type arguments are usually inferred.
fmt.Println(Sum([]float64{1.5, 2.5}))
strs := Map([]int{1, 2, 3}, strconv.Itoa)
st := Stack[int]{}
st.Push(1)
_ = strs
```

- Built-in constraints: `any` (anything) and `comparable` (supports `==`, needed for map keys). The `cmp.Ordered` constraint covers types that support `<`.
- Methods cannot have their own type parameters, only the receiver type's.
- Go 1.24+ supports generic type aliases. Go 1.26 lifts the restriction that a generic type cannot refer to itself in its own type parameter list, so `type Adder[A Adder[A]] interface { Add(A) A }` is allowed.
- Do not reach for generics too early. Use them for containers and algorithms that genuinely work on many types; plain interfaces are often simpler.

---

## 7. Error Handling, defer, panic and recover

### Returning and checking errors

```go
// DECLARATION: Errors are ordinary values that implement the error interface.
result, err := doWork()
if err != nil {
    return fmt.Errorf("do work: %w", err) // wrap with context using %w
}
_ = result

// DECLARATION: Sentinel errors.
var ErrNotFound = errors.New("not found")

// USAGE: errors.Is walks the wrap chain looking for a specific value.
if errors.Is(err, ErrNotFound) {
    // handle the sentinel
}
if errors.Is(err, fs.ErrNotExist) {
    // file does not exist
}

// USAGE: errors.As finds an error of a particular type in the chain.
var pathErr *os.PathError
if errors.As(err, &pathErr) {
    fmt.Println(pathErr.Path)
}
```

- Use returned errors for expected failures. Add context as you go up the stack, but do not log and return the same error at every level.
- Error strings are conventionally lowercase with no trailing punctuation.
- Compare with `errors.Is`, not `==`, once errors may be wrapped.

### Custom error types and joining errors

```go
// DECLARATION: A custom error type carries structured data.
type ValidationError struct {
    Field string
    Issue string
}

// USAGE: Implement the error interface with an Error method.
func (e *ValidationError) Error() string { return e.Field + ": " + e.Issue }

func validate(email string) error {
    if email == "" {
        return &ValidationError{Field: "email", Issue: "required"}
    }
    return nil
}

// USAGE: Combine independent errors (Go 1.20+).
combined := errors.Join(errors.New("first failure"), errors.New("second failure"))
fmt.Println(combined) // each error on its own line

// DECLARATION: Wrapping several errors with fmt.Errorf (Go 1.20+).
err = fmt.Errorf("both failed: %w and %w", err1, err2)
```

### defer

```go
// USAGE: defer schedules a call to run when the surrounding function returns.
file, err := os.Open("data.txt")
if err != nil {
    return err
}
defer file.Close() // put it right after the resource is acquired

// NOTE: Arguments are evaluated when defer is registered.
for i := 0; i < 3; i++ {
    defer fmt.Println(i) // prints 2 1 0 (last in, first out)
}
```

- Multiple defers run in last-in, first-out order.
- `defer` in a loop runs at function end, not at the end of each iteration. Wrap the loop body in a function if you need per-iteration cleanup.
- Deferred functions can modify named return values, which is how `recover` can turn a panic into an error.
- For writable files, check the error from `Close()`, because buffered data may only fail at close time.

### panic and recover

```go
// USAGE: recover only works inside a deferred function in the panicking goroutine.
func safeOperation() (err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("recovered: %v", r)
        }
    }()
    panic("unexpected failure")
}
```

- Use `panic` for programmer errors and impossible states, not for ordinary control flow. Libraries should return errors instead.
- A panic in one goroutine that is not recovered crashes the whole program. Recover at goroutine boundaries (for example in HTTP servers, which already recover per request).
- Common runtime panics: nil map write, nil pointer dereference, index out of range, closing a closed channel, failed type assertion without comma-ok, integer divide by zero.

---

## 8. Packages, Modules and Project Structure

### Package visibility

- Names starting with an uppercase letter are exported. Names starting with a lowercase letter are package-private.
- A package directory normally contains files that all declare the same package name.
- The package name should be short, lowercase and not repeat itself (`http.Client`, not `http.HTTPClient`).

```go
// DECLARATION:
package tools

func Scan() {}        // exported
func parseTarget() {} // unexported
```

### Imports

```go
import (
    "fmt"
    "net/http"

    str "strings"            // alias
    _ "image/png"            // blank import: side effects only (e.g. register a decoder or SQL driver)
    . "math"                 // dot import: avoid in normal code
)
```

### Modules

- `go.mod` declares the module path, Go version and dependencies. `go.sum` records dependency checksums and should be committed.
- Semantic import versioning: module major versions v2 and above are part of the path, for example `example.com/lib/v2`.
- `go mod init` in Go 1.26 writes a `go` line one release behind the toolchain (Go 1.26 writes `go 1.25.0`). Run `go get go@version` to choose another.

```bash
go mod init example.com/myapp         # create go.mod
go mod tidy                           # add missing, remove unused dependencies
go get example.com/library            # add latest
go get example.com/library@v1.2.3     # specific version
go get -u ./...                       # update dependencies
go list -m all                        # list all modules
go list -m -u all                     # show available updates
go mod download
go mod graph
go mod why example.com/library        # why is it needed
go mod vendor                         # copy dependencies into ./vendor
go mod edit -replace old=new         # local replace directive
go work init ./app ./lib              # multi-module workspace (go.work)
```

- A `replace` directive in `go.mod` points a dependency at a local directory, which is useful while developing two modules together.
- Tools can be tracked in `go.mod` with the `tool` directive (Go 1.24+): `go get -tool example.com/tool` then `go tool tool`.

### Example project layout

```text
myapp/
├── go.mod
├── go.sum
├── cmd/
│   └── myapp/
│       └── main.go        // entry point, kept thin
├── internal/
│   └── scanner/
│       └── scanner.go     // private to this module
├── pkg/
│   └── output/
│       └── output.go      // optionally importable by others
└── README.md
```

- A Go executable starts from a `package main` that contains `func main()`.
- `internal/` packages can only be imported by code inside the parent of `internal`. Use it by default for anything you do not want others to depend on.
- `cmd/<name>/main.go` is for entry points. Small projects can keep everything in one `main` package.
- Do not create packages or folders without a practical reason. Start flat and split when you feel the pain.

---

## 9. Files, I/O and the OS

### Read and write whole files

```go
// USAGE: Simple helpers for small files.
data, err := os.ReadFile("input.txt")
if err != nil {
    return err
}
err = os.WriteFile("output.txt", data, 0o644) // perm: rw-r--r--
if err != nil {
    return err
}
```

- For large files, stream with `os.Open`, `bufio` or `io.Copy` instead of loading everything into memory.
- Octal permission literals can be written `0o644` (Go 1.13+) or `0644`.

### Open, create and append

```go
// DECLARATION: Open for reading.
file, err := os.Open("input.txt")
if err != nil {
    return err
}
defer file.Close()

// DECLARATION: Create or truncate for writing.
out, err := os.Create("output.txt")
if err != nil {
    return err
}
defer out.Close()
_, err = io.WriteString(out, "hello\n")

// DECLARATION: OpenFile controls flags and permissions.
logFile, err := os.OpenFile("output.log", os.O_CREATE|os.O_APPEND|os.O_WRONLY, 0o644)
if err != nil {
    return err
}
defer logFile.Close()
```

- Flags: `os.O_RDONLY`, `os.O_WRONLY`, `os.O_RDWR`, `os.O_APPEND`, `os.O_CREATE`, `os.O_TRUNC`, `os.O_EXCL`. Actual permissions are reduced by the process umask.
- `os.IsNotExist(err)` is the older check. Prefer `errors.Is(err, fs.ErrNotExist)`.

### Buffered reading and writing

```go
// DECLARATION: Scanner reads lines or words from a reader.
scanner := bufio.NewScanner(file)

// NOTE: The default max line length is 64 KB. Raise it for long lines.
scanner.Buffer(make([]byte, 1024*1024), 1024*1024)

// USAGE: Read one line at a time.
for scanner.Scan() {
    line := scanner.Text()
    fmt.Println(line)
}
if err := scanner.Err(); err != nil {
    return err
}

// USAGE: Split by words instead of lines.
scanner.Split(bufio.ScanWords)

// DECLARATION: A buffered writer batches small writes.
writer := bufio.NewWriter(out)

// USAGE: Always flush before closing or exiting.
if _, err := writer.WriteString("completed\n"); err != nil {
    return err
}
if err := writer.Flush(); err != nil {
    return err
}

// USAGE: Read from stdin.
reader := bufio.NewReader(os.Stdin)
line, err := reader.ReadString('\n') // includes the delimiter
```

### io helpers

```go
io.Copy(dst, src)                // stream src into dst
io.ReadAll(r)                    // read everything (mind memory)
io.MultiWriter(a, b)             // write to several writers
io.TeeReader(r, w)               // copy what is read into w
io.LimitReader(r, 1<<20)         // cap how much can be read
io.Pipe()                        // in-memory synchronous pipe
io.Discard                       // writer that drops everything
```

### Directories, paths and metadata

```go
// USAGE: Directories.
os.MkdirAll("reports/daily", 0o755)
entries, err := os.ReadDir(".")   // []fs.DirEntry, sorted by name
os.Remove("file.txt")
os.RemoveAll("dir")
os.Rename("old", "new")
info, err := os.Stat("file.txt")  // size, mode, mod time
fmt.Println(info.Size(), info.IsDir(), info.ModTime())
wd, _ := os.Getwd()
os.Chdir("/tmp")
tmp, _ := os.MkdirTemp("", "scan-*")
tf, _ := os.CreateTemp("", "out-*.txt")

// USAGE: Paths. filepath uses the OS separator, path uses "/" always (URLs).
p := filepath.Join("reports", "daily", "scan.txt")
filepath.Base(p); filepath.Dir(p); filepath.Ext(p); filepath.Abs(p)
filepath.Glob("*.go")
filepath.WalkDir(root, func(path string, d fs.DirEntry, err error) error {
    if err != nil {
        return err
    }
    if !d.IsDir() {
        fmt.Println(path)
    }
    return nil
})
```

- When joining user-supplied path fragments, validate them. `filepath.Join("/base", "../etc/passwd")` cleans to `/etc/passwd`. Go 1.24+ adds `os.Root` and `os.OpenRoot` to confine file access to a directory tree, and `filepath.IsLocal` to check that a path stays inside its base.

### Environment, arguments and exit

```go
os.Args                           // os.Args[0] is the program name
value := os.Getenv("API_TOKEN")   // "" if unset
v, ok := os.LookupEnv("PORT")     // distinguishes unset from empty
os.Setenv("KEY", "value")
os.Exit(1)                        // exits immediately, deferred calls do NOT run
```

- Do not print secrets to logs. Prefer environment variables or a secrets manager over flags for credentials, since command-line arguments are visible to other users in process listings.

### Running external commands (`os/exec`)

```go
// DECLARATION: Build a command. Arguments are passed directly, with no shell.
cmd := exec.Command("nmap", "-sV", target)

// USAGE: Run and capture combined output.
output, err := cmd.CombinedOutput()
if err != nil {
    return fmt.Errorf("nmap: %w: %s", err, output)
}

// USAGE: With a timeout and separate streams.
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()
cmd = exec.CommandContext(ctx, "ping", "-c", "1", host)
var stdout, stderr bytes.Buffer
cmd.Stdout, cmd.Stderr = &stdout, &stderr
if err := cmd.Run(); err != nil {
    return err
}
```

- Never build a command by concatenating untrusted input into `sh -c "..."`. Passing arguments separately to `exec.Command` avoids shell injection, though the program you launch may still interpret its own arguments (for example a value starting with `-` being read as a flag).

---

## 10. Encoding, Hashing and Crypto

### JSON

```go
// DECLARATION: Tags control field names and options.
type User struct {
    Name  string   `json:"name"`
    Age   int      `json:"age,omitempty"`   // omitted when zero value
    Tags  []string `json:"tags"`
    Token string   `json:"-"`               // never encoded
    Seen  time.Time `json:"seen,omitzero"`  // omitted when zero (Go 1.24+)
}

// USAGE: Marshal and unmarshal complete in-memory values.
encoded, err := json.Marshal(user)
pretty, err := json.MarshalIndent(user, "", "  ")
var decoded User
err = json.Unmarshal(encoded, &decoded) // pass a pointer

// USAGE: Stream with Encoder and Decoder (HTTP bodies, files).
json.NewEncoder(w).Encode(user)
dec := json.NewDecoder(r)
dec.DisallowUnknownFields() // reject unexpected keys
err = dec.Decode(&decoded)

// USAGE: Unknown shape. Numbers become float64.
var v map[string]any
err = json.Unmarshal(encoded, &v)

// DECLARATION: Delay parsing part of a document with RawMessage.
type Envelope struct {
    Type string
    Data json.RawMessage
}
```

- Only exported fields are encoded or decoded.
- Customize encoding by implementing `MarshalJSON` and `UnmarshalJSON` on a type.
- The `omitzero` tag option (Go 1.24+) works with structs such as `time.Time`, where `omitempty` does not.
- Large integers (above 2^53) lose precision when decoded into `float64`. Use `json.Number` via `dec.UseNumber()` or a typed field.

### CSV

```go
// USAGE: Read all records, or iterate with Read() for large files.
records, err := csv.NewReader(file).ReadAll()

r := csv.NewReader(file)
for {
    row, err := r.Read()
    if errors.Is(err, io.EOF) {
        break
    }
    if err != nil {
        return err
    }
    fmt.Println(row)
}

// USAGE: Write records and flush.
w := csv.NewWriter(outputFile)
w.Write([]string{"host", "status"})
w.Write([]string{"example.com", "200"})
w.Flush()
if err := w.Error(); err != nil {
    return err
}
```

### Base64, hex and other encodings

```go
b64 := base64.StdEncoding.EncodeToString(data)
raw, err := base64.StdEncoding.DecodeString(b64)
urlSafe := base64.URLEncoding.EncodeToString(data)      // also RawURLEncoding, no padding
hexStr := hex.EncodeToString(data)
raw, err = hex.DecodeString(hexStr)
escaped := url.QueryEscape("a b&c")                      // "a+b%26c"
html.EscapeString("<script>")                            // "&lt;script&gt;"
```

- Other useful encodings: `encoding/binary` (fixed-size binary data and byte order), `encoding/xml`, `encoding/gob`, `encoding/pem`, `compress/gzip`, `archive/zip`, `archive/tar`.

```go
// USAGE: Read and write binary fields with explicit byte order.
buf := make([]byte, 8)
binary.BigEndian.PutUint32(buf[0:4], 0xdeadbeef)
n := binary.LittleEndian.Uint16(buf[4:6])
_ = n
```

### Hashing and HMAC

```go
// USAGE: One-shot hash.
sum := sha256.Sum256(data)                  // [32]byte
fmt.Printf("%x\n", sum)

// USAGE: Streaming hash, for example a file checksum.
h := sha256.New()
if _, err := io.Copy(h, file); err != nil {
    return err
}
fmt.Printf("%x\n", h.Sum(nil))

// USAGE: HMAC for message authentication.
mac := hmac.New(sha256.New, key)
mac.Write(message)
tag := mac.Sum(nil)

// USAGE: Constant-time comparison of secrets and MACs.
ok := hmac.Equal(tag, expected) // also subtle.ConstantTimeCompare
_ = ok
```

- MD5 (`crypto/md5`) and SHA-1 (`crypto/sha1`) are fine for non-security checksums and for interoperating with legacy formats, but are broken for collision resistance.

### Secure randomness and passwords

```go
// USAGE: crypto/rand for anything security-sensitive (tokens, keys, nonces).
b := make([]byte, 32)
if _, err := crand.Read(b); err != nil { // import crand "crypto/rand"
    return err
}
token := base64.RawURLEncoding.EncodeToString(b)
_ = token
// Go 1.24+ also offers crand.Text(), a random base32 string.
```

- Do not use `math/rand` for secrets. It is predictable.
- Store passwords with a slow, salted password hash such as Argon2id or bcrypt (`golang.org/x/crypto/argon2`, `golang.org/x/crypto/bcrypt`), never a plain SHA hash.
- For encryption use authenticated modes, for example AES-GCM from `crypto/cipher` with a unique nonce per message, or `golang.org/x/crypto/chacha20poly1305`. Do not invent your own crypto.

---

## 11. Time, Regexp, Sorting, Math and Logging

### Time

```go
now := time.Now()
t := time.Date(2026, time.January, 15, 10, 30, 0, 0, time.UTC)

// USAGE: Components and arithmetic.
now.Year(); now.Month(); now.Day(); now.Hour(); now.Weekday()
now.Unix(); now.UnixMilli()
later := now.Add(2 * time.Hour)
nextMonth := now.AddDate(0, 1, 0)
elapsed := later.Sub(now)               // time.Duration
now.Before(later); now.After(later); now.Equal(later)
time.Since(start); time.Until(deadline)

// USAGE: Formatting uses a reference time: Mon Jan 2 15:04:05 MST 2006.
s := now.Format("2006-01-02 15:04:05")
parsed, err := time.Parse("2006-01-02", "2026-03-01")
now.Format(time.RFC3339)

// USAGE: Durations.
d := 90 * time.Minute
fmt.Println(d.Seconds(), d.String()) // 5400 1h30m0s
timeout, err := time.ParseDuration("1m30s")

// USAGE: Sleeping, timers and tickers.
time.Sleep(500 * time.Millisecond)
timer := time.NewTimer(time.Second)
ticker := time.NewTicker(time.Second)
defer ticker.Stop()
<-time.After(time.Second)
_, _, _, _, _, _ = t, nextMonth, elapsed, s, parsed, timeout
_ = timer
```

- Keep timestamps in UTC internally and convert to local time only for display. Use `time.LoadLocation("Asia/Kolkata")` for a named zone.
- Never use `float64` seconds for durations. Use `time.Duration` and its constants.
- `time.Now()` carries a monotonic clock reading so `Sub` and `Since` are robust to wall-clock changes. Use `t.Round(0)` to strip it.

### Regexp

```go
// DECLARATION: Go uses RE2 syntax: linear time, no backreferences or lookaheads.
re := regexp.MustCompile(`(\d+)-(\w+)`) // panics on invalid pattern; use Compile for dynamic input

// USAGE:
re.MatchString(s)
re.FindString(s)
re.FindStringSubmatch(s)         // [full, group1, group2]
re.FindAllString(s, -1)          // -1 for all matches
re.FindAllStringSubmatch(s, -1)
re.ReplaceAllString(s, "$2-$1")
re.ReplaceAllStringFunc(s, strings.ToUpper)

// DECLARATION: Named groups.
named := regexp.MustCompile(`(?P<user>\w+)@(?P<host>[\w.]+)`)
m := named.FindStringSubmatch("ann@example.com")
user := m[named.SubexpIndex("user")]
_ = user
```

- Compile patterns once (package-level variable), not inside a loop or handler.

### Sorting

```go
sort.Ints(a); sort.Strings(a); sort.Float64s(a)
sort.Slice(people, func(i, j int) bool { return people[i].Age < people[j].Age })
sort.SliceStable(people, less)
sort.SearchInts(a, x)

// Preferred in new code (Go 1.21+): the slices package.
slices.SortFunc(people, func(a, b Person) int { return cmp.Compare(a.Age, b.Age) })
```

### Math, built-ins and random numbers

```go
math.Sqrt(x); math.Pow(x, y); math.Abs(x)
math.Floor(x); math.Ceil(x); math.Round(x); math.Trunc(x)
math.Max(a, b); math.Min(a, b)            // float64 only
math.MaxInt64; math.MinInt64; math.MaxInt32; math.MaxUint32
math.Inf(1); math.NaN(); math.IsNaN(x)
math.Pi; math.E

// Built-ins (Go 1.21+) work on any ordered type.
min(1, 2, 3); max(a, b)

// All built-in functions:
// len cap append copy delete clear make new panic recover close print println min max complex real imag

// math/rand/v2 (Go 1.22+): non-cryptographic randomness.
rand.IntN(10); rand.Float64(); rand.Perm(5)
rand.Shuffle(len(s), func(i, j int) { s[i], s[j] = s[j], s[i] })
```

- Integer overflow wraps silently with no error. Check bounds yourself or use `math/bits` helpers (`bits.Add64`, `bits.Mul64`) when it matters.
- Floating-point numbers are imprecise. Never compare money with `==`. Use integer minor units (cents) or a decimal library.

### Logging

```go
// USAGE: Classic log package.
log.Println("msg")
log.Printf("port=%d", port)
log.SetFlags(log.LstdFlags | log.Lshortfile)
logger := log.New(os.Stderr, "app: ", log.Ldate|log.Ltime|log.LUTC)
log.Fatal(err)   // logs, then os.Exit(1)

// USAGE: Structured logging with log/slog (Go 1.21+).
slog.Info("started", "port", 8080)
slog.Error("failed", "err", err)

jsonLog := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{Level: slog.LevelDebug}))
jsonLog.Info("scan complete", "hosts", 12, slog.Duration("took", elapsed))
jsonLog.With("component", "scanner").Warn("slow response")
slog.SetDefault(jsonLog)
_ = logger
```

- `slog.NewTextHandler` prints `key=value` lines for humans, `NewJSONHandler` is for log pipelines. Use `slog.LevelVar` to change levels at runtime.

### Templates

```go
tmpl := template.Must(template.New("t").Parse("Hi {{.Name}}\n")) // text/template
tmpl.Execute(os.Stdout, map[string]string{"Name": "Ada"})
```

- Use `html/template` (not `text/template`) for anything rendered into HTML. It escapes output contextually and prevents most XSS.

---

## 12. Concurrency

### Goroutines

```go
// USAGE: Start a lightweight concurrent task managed by the Go runtime.
go doWork()
go func(n int) { fmt.Println(n) }(5)
```

- The program exits when `main` returns, even if goroutines are still running, so you must wait for them (`sync.WaitGroup`, channels or `errgroup`).
- Every goroutine needs a clear way to finish: a closed channel, a cancelled context, or a natural end of its work. A goroutine blocked forever on a channel is a leak.
- Go 1.22+ gives each loop iteration its own variable, so `go func() { use(item) }()` in a loop is safe.

### Channels

```go
// DECLARATION:
ch := make(chan int)           // unbuffered: send blocks until a receiver is ready
buf := make(chan string, 3)    // buffered: send blocks only when the buffer is full

// USAGE:
go func() { ch <- 42 }()       // send
v := <-ch                      // receive
v, ok := <-ch                  // ok is false when closed and drained
close(buf)                     // signals "no more values"
for s := range buf {           // receive until closed and empty
    fmt.Println(s)
}
fmt.Println(len(buf), cap(buf))
_ = v
```

- Unbuffered channels synchronize sender and receiver. Buffered channels decouple them up to the buffer size.
- Only the sender should close a channel, and closing is only needed when receivers rely on it (for example `range`). Closing is not required for garbage collection.
- Sending on a closed channel panics. Closing a closed channel panics. Receiving from a closed, drained channel returns the zero value immediately.
- A nil channel blocks forever on send and receive, which is sometimes used deliberately inside `select` to disable a case.

### Channel direction

```go
// DECLARATION: Directional types restrict what a function can do.
func producer(out chan<- string) { out <- "ready" }   // send only

func consumer(in <-chan string) {                      // receive only
    if msg, open := <-in; open {
        fmt.Println(msg)
    }
}
```

### select

```go
// USAGE: Wait on several channel operations. If several are ready, one is picked at random.
select {
case msg := <-messages:
    fmt.Println(msg)
case results <- value:
    // sent
case <-time.After(2 * time.Second):
    fmt.Println("timeout")
case <-ctx.Done():
    return ctx.Err()
default:
    // runs immediately if nothing else is ready (non-blocking)
}
```

- `time.After` inside a hot loop allocates a timer each time. Use a reusable `time.NewTimer` with `Reset` instead for tight loops.

### WaitGroup

```go
var wg sync.WaitGroup
for _, task := range tasks {
    wg.Add(1) // call Add BEFORE starting the goroutine
    go func() {
        defer wg.Done()
        process(task)
    }()
}
wg.Wait()

// Go 1.25+: WaitGroup.Go combines Add, go and Done.
for _, task := range tasks {
    wg.Go(func() { process(task) })
}
wg.Wait()
```

### Mutex and RWMutex

```go
var mu sync.Mutex
var count int

mu.Lock()
count++
mu.Unlock()

// Idiom: pair Lock with defer Unlock when the function has several exits.
func (c *SafeCounter) Inc() {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.n++
}

var rw sync.RWMutex
rw.RLock(); v := shared; rw.RUnlock() // many readers at once
rw.Lock(); shared = 10; rw.Unlock()   // exclusive writer
```

- Use `Mutex` for exclusive access. Use `RWMutex` when reads dominate and are not trivially short.
- Never copy a `Mutex`, `WaitGroup` or any struct containing one after first use. Pass pointers. `go vet` detects copies.
- Keep the mutex next to the data it protects and document which fields it guards.

### `sync.Once`, `sync.Cond`, `sync.Map`, `sync.Pool`

```go
// Once: run a function exactly once, safe across goroutines.
var once sync.Once
once.Do(func() { cfg = loadConfig() })

// Go 1.21+: OnceFunc and OnceValue wrap a function that should run once.
getConfig := sync.OnceValue(loadConfig)
cfg := getConfig()

// Cond: wait for a condition. Always wait in a loop.
var mu sync.Mutex
cond := sync.NewCond(&mu)
mu.Lock()
for !ready {
    cond.Wait()
}
mu.Unlock()
// signaller: mu.Lock(); ready = true; mu.Unlock(); cond.Broadcast()

// Map: concurrent map for keys written once and read many times, or disjoint keys.
var m sync.Map
m.Store("k", 1)
v, ok := m.Load("k")
m.LoadOrStore("k", 2)
m.Range(func(k, v any) bool { return true })

// Pool: reuse temporary objects to reduce allocation pressure.
pool := sync.Pool{New: func() any { return new(bytes.Buffer) }}
buf := pool.Get().(*bytes.Buffer)
buf.Reset()
defer pool.Put(buf)
_, _ = v, ok
```

- `sync.Cond` is low level. Prefer channels when they make the coordination easier to understand.
- A plain `map` with a `Mutex` is usually clearer and often faster than `sync.Map`.

### Atomics

```go
// USAGE: Lock-free counters and flags.
var total atomic.Int64
total.Add(1)
current := total.Load()

var ready atomic.Bool
ready.Store(true)

var cfgPtr atomic.Pointer[Config]
cfgPtr.Store(&Config{})
_ = current
```

### Context and cancellation

```go
// DECLARATION: Contexts carry cancellation, deadlines and request-scoped values.
ctx := context.Background()
ctx, cancel := context.WithCancel(ctx)
ctx, cancel = context.WithTimeout(ctx, 5*time.Second)
ctx, cancel = context.WithDeadline(ctx, deadline)
defer cancel() // ALWAYS call cancel to release resources

// USAGE:
select {
case <-ctx.Done():
    return ctx.Err() // context.Canceled or context.DeadlineExceeded
case res := <-work:
    return process(res)
}

// USAGE: Pass ctx into I/O.
req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
conn, err := (&net.Dialer{}).DialContext(ctx, "tcp", "example.com:80")
rows, err := db.QueryContext(ctx, query)

// USAGE: Request-scoped values. Use an unexported key type.
type ctxKey struct{}
ctx = context.WithValue(ctx, ctxKey{}, "request-id-123")
id, _ := ctx.Value(ctxKey{}).(string)
_ = id
```

- Pass `ctx` as the first parameter, named `ctx`. Do not store it in a struct.
- Use `context.WithValue` only for request-scoped data such as trace IDs, not for optional function parameters.
- Go 1.20+ has `context.WithCancelCause` and `context.Cause`. Go 1.21+ has `context.AfterFunc`, `WithTimeoutCause` and `WithoutCancel`.

### Worker pool pattern

```go
// DECLARATION: A bounded pool: N workers read jobs from a channel.
func worker(ctx context.Context, jobs <-chan string, results chan<- Result) {
    for {
        select {
        case <-ctx.Done():
            return
        case job, ok := <-jobs:
            if !ok {
                return // channel closed: no more work
            }
            results <- process(job)
        }
    }
}

// USAGE:
jobs := make(chan string)
results := make(chan Result)
var wg sync.WaitGroup
for w := 0; w < 8; w++ {
    wg.Add(1)
    go func() {
        defer wg.Done()
        worker(ctx, jobs, results)
    }()
}

go func() { // feed the jobs, then close so workers exit
    defer close(jobs)
    for _, target := range targets {
        select {
        case jobs <- target:
        case <-ctx.Done():
            return
        }
    }
}()

go func() { // close results once every worker is done
    wg.Wait()
    close(results)
}()

for r := range results {
    fmt.Println(r)
}
```

- Bound concurrency. Starting one goroutine per item for millions of items wastes memory and can exhaust file descriptors or overwhelm a target.
- Semaphore alternative: a buffered channel `sem := make(chan struct{}, 20)`; `sem <- struct{}{}` before the work, `<-sem` after.
- If the receiver may return early, make the results channel buffered or select on `ctx.Done()` when sending. Otherwise the remaining senders block forever (goroutine leak). Go 1.26 adds an experimental goroutine leak profile (`GOEXPERIMENT=goroutineleakprofile`) that reports such leaks.

### errgroup

```go
import "golang.org/x/sync/errgroup"

// USAGE: WaitGroup plus error propagation and cancellation on first error.
g, ctx := errgroup.WithContext(ctx)
g.SetLimit(10) // at most 10 goroutines at once
for _, url := range urls {
    g.Go(func() error {
        return fetch(ctx, url)
    })
}
if err := g.Wait(); err != nil { // first non-nil error
    return err
}
```

### Race detection

```bash
go test -race ./...
go run -race .
go build -race
```

- A data race happens when two goroutines access the same memory at the same time and at least one writes, without synchronization. The race detector only reports races that actually occur during the run, so exercise concurrent paths in tests.

---

## 13. Networking and HTTP

### TCP, UDP and DNS

```go
// DECLARATION: Dial a TCP connection with a timeout.
conn, err := net.DialTimeout("tcp", "example.com:80", 5*time.Second)
if err != nil {
    return err
}
defer conn.Close()

// USAGE: Set deadlines, then read and write bytes.
conn.SetDeadline(time.Now().Add(5 * time.Second))
fmt.Fprintf(conn, "HEAD / HTTP/1.0\r\n\r\n")
banner, err := bufio.NewReader(conn).ReadString('\n')

// DECLARATION: UDP. Dial associates a local endpoint with a remote address, with no handshake.
udp, err := net.DialTimeout("udp", "127.0.0.1:53", 3*time.Second)
if err != nil {
    return err
}
defer udp.Close()
if _, err := udp.Write([]byte("example")); err != nil {
    return err
}

// DECLARATION: A TCP server.
ln, err := net.Listen("tcp", ":9000")
if err != nil {
    return err
}
defer ln.Close()
for {
    c, err := ln.Accept()
    if err != nil {
        return err
    }
    go handle(c) // one goroutine per connection
}

// USAGE: DNS lookups.
addrs, err := net.LookupHost("example.com")
ips, err := net.LookupIP("example.com")
mx, err := net.LookupMX("example.com")
txt, err := net.LookupTXT("example.com")
names, err := net.LookupAddr("8.8.8.8")
_, _, _, _, _ = banner, ips, mx, txt, names
_ = addrs
```

- UDP is connectionless at the protocol level. A "successful" UDP `Dial` proves nothing about the remote host.
- Use `net.Dialer{Timeout: ..., KeepAlive: ...}` and `DialContext` when you need cancellation. Always set deadlines on connections you read from, or a silent peer blocks you forever.
- IP and CIDR handling: `net.ParseIP`, `net.ParseCIDR`, and the modern, comparable `net/netip` package (`netip.ParseAddr`, `netip.ParsePrefix`, `prefix.Contains(addr)`).

```go
prefix := netip.MustParsePrefix("10.0.0.0/24")
addr := netip.MustParseAddr("10.0.0.7")
fmt.Println(prefix.Contains(addr)) // true
```

### Concurrent port check pattern

```go
// DECLARATION: A bounded TCP connect scan, using a worker pool.
func scan(ctx context.Context, host string, ports []int, workers int) []int {
    jobs := make(chan int)
    found := make(chan int)
    var wg sync.WaitGroup

    for i := 0; i < workers; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for port := range jobs {
                d := net.Dialer{Timeout: 2 * time.Second}
                c, err := d.DialContext(ctx, "tcp", net.JoinHostPort(host, strconv.Itoa(port)))
                if err == nil {
                    c.Close()
                    found <- port
                }
            }
        }()
    }

    go func() {
        defer close(jobs)
        for _, p := range ports {
            select {
            case jobs <- p:
            case <-ctx.Done():
                return
            }
        }
    }()

    go func() { wg.Wait(); close(found) }()

    var open []int
    for p := range found {
        open = append(open, p)
    }
    slices.Sort(open)
    return open
}
```

- `net.JoinHostPort` handles IPv6 literals correctly. Plain `host + ":" + port` does not.
- Only scan systems you own or have explicit written permission to test.

### HTTP client

```go
// DECLARATION: Always configure a timeout. http.DefaultClient has none.
client := &http.Client{Timeout: 10 * time.Second}

// USAGE: Simple GET.
resp, err := client.Get("https://example.com")
if err != nil {
    return err
}
defer resp.Body.Close() // always close the body

body, err := io.ReadAll(io.LimitReader(resp.Body, 10<<20)) // cap at 10 MB
if err != nil {
    return err
}
fmt.Println(resp.StatusCode, len(body))
```

- A 404 or 500 is not a Go error. The exchange succeeded, so check `resp.StatusCode` yourself.
- Always read or drain and close the body so the connection can be reused.

### Requests, headers, bodies and URLs

```go
// USAGE: Parse and build a URL safely.
u, err := url.Parse("https://example.com/search?q=go")
if err != nil {
    return err
}
q := u.Query()
q.Set("page", "2")
u.RawQuery = q.Encode()

// DECLARATION: Build a request with a context and custom headers.
payload, _ := json.Marshal(map[string]string{"name": "ada"})
req, err := http.NewRequestWithContext(ctx, http.MethodPost, u.String(), bytes.NewReader(payload))
if err != nil {
    return err
}
req.Header.Set("Content-Type", "application/json")
req.Header.Set("User-Agent", "mytool/1.0")
req.Header.Add("Accept", "application/json")
req.SetBasicAuth("user", "pass")

// USAGE: Send it.
resp, err = client.Do(req)
if err != nil {
    return err
}
defer resp.Body.Close()

// USAGE: Form post and multipart.
resp, err = client.PostForm("https://example.com/login", url.Values{"user": {"ada"}, "pass": {"x"}})
```

### Custom transport, proxies, redirects, cookies and TLS

```go
// DECLARATION: Transport controls connection pooling, proxies and TLS.
transport := &http.Transport{
    Proxy:                 http.ProxyURL(mustParse("http://127.0.0.1:8080")), // e.g. an intercepting proxy
    MaxIdleConns:          100,
    MaxIdleConnsPerHost:   10,
    IdleConnTimeout:       90 * time.Second,
    TLSHandshakeTimeout:   10 * time.Second,
    ResponseHeaderTimeout: 10 * time.Second,
    TLSClientConfig: &tls.Config{
        MinVersion: tls.VersionTLS12,
        // InsecureSkipVerify: true, // ONLY for testing against your own lab targets
    },
}

// DECLARATION: Cookie jar and redirect policy.
jar, _ := cookiejar.New(nil)
client := &http.Client{
    Timeout:   15 * time.Second,
    Transport: transport,
    Jar:       jar,
    CheckRedirect: func(req *http.Request, via []*http.Request) error {
        return http.ErrUseLastResponse // do not follow redirects, return the 3xx as-is
    },
}
```

- `http.ProxyFromEnvironment` honours `HTTP_PROXY`, `HTTPS_PROXY` and `NO_PROXY`. It is the default for `http.DefaultTransport`.
- To trust a custom CA (for example a proxy's certificate), load it into an `x509.CertPool` and set `tls.Config{RootCAs: pool}` instead of disabling verification.
- Reuse one `http.Client` (and its `Transport`) across requests. Creating a new transport per request defeats connection pooling and leaks idle connections.
- `httptrace` (`net/http/httptrace`) exposes DNS, connect, TLS and first-byte timings for a request.

### HTTP server

```go
// DECLARATION: Method-aware routing with path parameters (Go 1.22+).
mux := http.NewServeMux()

mux.HandleFunc("GET /health", func(w http.ResponseWriter, r *http.Request) {
    w.WriteHeader(http.StatusOK)
    _, _ = w.Write([]byte("ok"))
})

mux.HandleFunc("GET /users/{id}", func(w http.ResponseWriter, r *http.Request) {
    id := r.PathValue("id")       // path parameter
    q := r.URL.Query().Get("q")   // query string
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(map[string]string{"id": id, "q": q})
})

mux.HandleFunc("POST /users", createUser)
mux.Handle("GET /static/", http.StripPrefix("/static/", http.FileServer(http.Dir("./static"))))

// DECLARATION: Always set timeouts on the server.
server := &http.Server{
    Addr:              ":8080",
    Handler:           mux,
    ReadHeaderTimeout: 5 * time.Second,
    ReadTimeout:       10 * time.Second,
    WriteTimeout:      15 * time.Second,
    IdleTimeout:       60 * time.Second,
}
log.Fatal(server.ListenAndServe())
```

```go
// USAGE: Reading a request.
method := r.Method
path := r.URL.Path
ua := r.UserAgent()
auth := r.Header.Get("Authorization")
cookie, err := r.Cookie("session")
_ = r.ParseForm()
name := r.FormValue("name")

// USAGE: Safely decode a JSON body with a size limit.
r.Body = http.MaxBytesReader(w, r.Body, 1<<20) // 1 MB
var in CreateUserRequest
if err := json.NewDecoder(r.Body).Decode(&in); err != nil {
    http.Error(w, "bad request", http.StatusBadRequest)
    return
}

// USAGE: Responses and helpers.
http.Error(w, "not found", http.StatusNotFound)
http.Redirect(w, r, "/login", http.StatusFound)
http.SetCookie(w, &http.Cookie{
    Name: "session", Value: token,
    HttpOnly: true, Secure: true, SameSite: http.SameSiteLaxMode, Path: "/",
})
_, _, _, _, _ = method, path, ua, auth, cookie
_ = name
```

- Call `w.WriteHeader` before writing the body, and only once. Setting headers after the first write has no effect.
- Wrap handlers with middleware (see Production Development) and keep handlers thin.
- Go 1.22+ patterns: `"GET /items/{id}"`, `"/files/{path...}"` for a rest-of-path wildcard, and `"/{$}"` to match only the exact root.
- `http.TimeoutHandler` bounds handler execution time. Use `r.Context()` to notice a client disconnect.

### TLS and WebSockets

- Use `https://` with Go's standard certificate verification. Do not disable verification in production.
- Serve TLS with `server.ListenAndServeTLS(certFile, keyFile)`. Set `MinVersion: tls.VersionTLS12` (or 1.3) in `tls.Config`. `golang.org/x/crypto/acme/autocert` obtains certificates automatically.
- WebSockets give a persistent, bidirectional connection over an upgraded HTTP connection. Use a maintained library such as `github.com/coder/websocket` or `github.com/gorilla/websocket`. Validate origins, authenticate connections, and set read limits and deadlines.

---

## 14. Testing, Benchmarks and Debugging

### Unit tests

```go
// File: math_test.go (the _test.go suffix is required, same package or package foo_test)
func TestAdd(t *testing.T) {
    got := Add(2, 3)
    want := 5
    if got != want {
        t.Fatalf("Add(2, 3) = %d; want %d", got, want)
    }
}
```

- `t.Error` / `t.Errorf` mark failure and continue. `t.Fatal` / `t.Fatalf` mark failure and stop that test.
- Other helpers: `t.Helper()` (report failures at the caller's line), `t.Cleanup(fn)`, `t.TempDir()`, `t.Setenv(k, v)`, `t.Skip()`, `t.Parallel()`, `t.Context()` (Go 1.24+, cancelled when the test ends).
- Compare complex values with `reflect.DeepEqual`, `slices.Equal`, `maps.Equal`, or `github.com/google/go-cmp/cmp`. `github.com/stretchr/testify` is a popular assertion library.

### Table-driven tests and subtests

```go
func TestAddCases(t *testing.T) {
    tests := []struct {
        name    string
        a, b    int
        want    int
    }{
        {"positive", 2, 3, 5},
        {"zero", 0, 4, 4},
        {"negative", -1, -1, -2},
    }

    for _, tc := range tests {
        t.Run(tc.name, func(t *testing.T) {
            t.Parallel() // safe on Go 1.22+ because tc is per-iteration
            if got := Add(tc.a, tc.b); got != tc.want {
                t.Errorf("got %d, want %d", got, tc.want)
            }
        })
    }
}
```

### HTTP handler tests

```go
func TestHealthHandler(t *testing.T) {
    recorder := httptest.NewRecorder()
    request := httptest.NewRequest(http.MethodGet, "/health", nil)

    handler := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        w.WriteHeader(http.StatusOK)
        _, _ = w.Write([]byte("ok"))
    })
    handler.ServeHTTP(recorder, request)

    if recorder.Code != http.StatusOK {
        t.Fatalf("got status %d, want %d", recorder.Code, http.StatusOK)
    }
}

// A full fake server for client code:
srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
    fmt.Fprint(w, `{"ok":true}`)
}))
defer srv.Close()
resp, err := http.Get(srv.URL)
```

- Test against interfaces and inject dependencies (clients, clocks, file systems) so you can substitute fakes. `testing/fstest.MapFS` and `testing/iotest` help with I/O code.

### Benchmarks and fuzzing

```go
func BenchmarkAdd(b *testing.B) {
    for b.Loop() { // Go 1.24+; before that: for i := 0; i < b.N; i++
        Add(10, 20)
    }
}

func FuzzParse(f *testing.F) {
    f.Add("123") // seed corpus
    f.Fuzz(func(t *testing.T, input string) {
        _, _ = strconv.Atoi(input) // must never panic
    })
}
```

```bash
go test ./...                       # all packages
go test -v ./...                    # verbose
go test -run TestAdd ./...          # filter by regex
go test -run 'TestAddCases/zero'    # a single subtest
go test -count=1 ./...              # bypass the test cache
go test -short ./...                # honour testing.Short()
go test -cover ./...
go test -coverprofile=c.out ./... && go tool cover -html=c.out
go test -bench=. -benchmem ./...    # benchmarks with allocation stats
go test -fuzz=FuzzParse             # run the fuzzer; failures are saved in testdata/fuzz
go test -race ./...
```

- Go 1.25 adds `testing/synctest` for deterministic tests of concurrent code with fake time.

### Debugging and profiling

```bash
go vet ./...                                   # suspicious constructs
go test -cpuprofile=cpu.out -bench=.           # CPU profile
go test -memprofile=mem.out -bench=.           # memory profile
go tool pprof cpu.out                          # interactive
go tool pprof -http=:8081 cpu.out              # web UI (flame graph by default in 1.26)
go test -trace=trace.out && go tool trace trace.out
dlv debug .                                    # Delve debugger: break, continue, goroutines, print
```

- Use Delve (`dlv`) for breakpoints, stepping, inspecting variables and listing goroutines.
- Print debugging: `fmt.Printf("%+v\n", v)` and `log.Printf`. `runtime/debug.Stack()` and `debug.PrintStack()` show stack traces. Send `SIGQUIT` to a running Go program to dump all goroutine stacks.
- Profile before optimizing. Measure with benchmarks, not by guessing.

---

## 15. Database Programming

### `database/sql` connection

```go
// DECLARATION: Import the driver for its side effects.
import (
    "database/sql"
    _ "github.com/lib/pq" // or modernc.org/sqlite, github.com/go-sql-driver/mysql, ...
)

// DECLARATION: sql.Open validates arguments and prepares a pool. It does not connect yet.
db, err := sql.Open("postgres", connectionString)
if err != nil {
    return err
}
defer db.Close()

// USAGE: PingContext actually checks connectivity.
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()
if err := db.PingContext(ctx); err != nil {
    return err
}
```

- `*sql.DB` is a connection pool that is safe for concurrent use. Create one and share it, do not open one per request.

### CRUD patterns

```go
// CREATE: use placeholders supported by your driver.
res, err := db.ExecContext(ctx, "INSERT INTO users (name) VALUES (?)", name)
id, err := res.LastInsertId()       // not supported by every driver
affected, err := res.RowsAffected()

// READ one row.
var userName string
err = db.QueryRowContext(ctx, "SELECT name FROM users WHERE id = ?", id).Scan(&userName)
if errors.Is(err, sql.ErrNoRows) {
    // not found
}

// READ many rows.
rows, err := db.QueryContext(ctx, "SELECT id, name FROM users")
if err != nil {
    return err
}
defer rows.Close()
for rows.Next() {
    var id int
    var name string
    if err := rows.Scan(&id, &name); err != nil {
        return err
    }
}
if err := rows.Err(); err != nil { // check after the loop
    return err
}

// UPDATE and DELETE use ExecContext with placeholders.
_, err = db.ExecContext(ctx, "UPDATE users SET name = ? WHERE id = ?", newName, id)
_, err = db.ExecContext(ctx, "DELETE FROM users WHERE id = ?", id)
```

- Placeholder syntax depends on the driver: `?` (MySQL, SQLite), `$1, $2` (PostgreSQL), `@p1` (SQL Server). Never build SQL by concatenating untrusted input. Use parameters to prevent SQL injection.
- Table or column names cannot be parameters. If they must be dynamic, validate them against an allowlist.
- Use `sql.NullString`, `sql.NullInt64`, `sql.NullTime` (or pointers like `*string`) for nullable columns.

### Pool settings, prepared statements and transactions

```go
// USAGE: Tune the pool.
db.SetMaxOpenConns(20)
db.SetMaxIdleConns(5)
db.SetConnMaxLifetime(30 * time.Minute)
db.SetConnMaxIdleTime(5 * time.Minute)

// DECLARATION: A prepared statement for repeated queries.
stmt, err := db.PrepareContext(ctx, "SELECT name FROM users WHERE id = ?")
if err != nil {
    return err
}
defer stmt.Close()

// DECLARATION: A transaction. A deferred Rollback is safe after a successful Commit.
tx, err := db.BeginTx(ctx, nil)
if err != nil {
    return err
}
defer tx.Rollback()

if _, err := tx.ExecContext(ctx, "UPDATE accounts SET bal = bal - ? WHERE id = ?", amt, from); err != nil {
    return err
}
if _, err := tx.ExecContext(ctx, "UPDATE accounts SET bal = bal + ? WHERE id = ?", amt, to); err != nil {
    return err
}
if err := tx.Commit(); err != nil {
    return err
}
```

### Migrations, query builders and ORMs

- Migrations are version-controlled schema changes. Run them deliberately as part of deployment (tools: `golang-migrate`, `goose`, `atlas`) instead of trusting an ORM to alter a production schema.
- `sqlx` adds struct scanning on top of `database/sql`. `sqlc` generates type-safe Go from SQL. `pgx` is a full-featured PostgreSQL driver. An ORM such as GORM maps structs to rows.
- Learn SQL and `database/sql` first so you understand the queries and trade-offs an ORM hides.

---

## 16. CLI Development

### Arguments and flags

```go
// USAGE: Positional arguments.
args := os.Args // args[0] is the program name

// DECLARATION: Flags with defaults. Pointers are filled after Parse.
name := flag.String("name", "world", "name to greet")
port := flag.Int("port", 8080, "server port")
verbose := flag.Bool("v", false, "verbose output")
timeout := flag.Duration("timeout", 5*time.Second, "request timeout")
flag.Parse()

// USAGE:
fmt.Println(*name, *port, *verbose, *timeout)
rest := flag.Args() // non-flag arguments

// DECLARATION: Bind flags to existing variables, and customize usage.
var out string
flag.StringVar(&out, "o", "out.txt", "output file")
flag.Usage = func() {
    fmt.Fprintf(os.Stderr, "Usage: %s [flags] <target>\n", os.Args[0])
    flag.PrintDefaults()
}
_ = args
_ = rest
```

- Subcommands with the standard library: create a `flag.NewFlagSet("scan", flag.ExitOnError)` per subcommand and switch on `os.Args[1]`.
- Write normal output to `os.Stdout` and diagnostics to `os.Stderr`, so tools compose in pipelines. Return a non-zero exit code on failure.

### Environment variables and configuration

```go
port := os.Getenv("PORT")
if port == "" {
    port = "8080"
}
```

- Read configuration from environment variables or files, validate required values at startup, and fail fast with a clear message. Keep development, test and production settings separate.

### Signals and graceful shutdown

```go
// DECLARATION: A context that is cancelled on Ctrl+C or SIGTERM.
ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
defer stop()

<-ctx.Done()
fmt.Println("shutdown requested")
```

```go
// DECLARATION: Graceful HTTP server shutdown.
server := &http.Server{
    Addr:              ":8080",
    Handler:           mux,
    ReadHeaderTimeout: 5 * time.Second,
}

serverErrors := make(chan error, 1)
go func() {
    serverErrors <- server.ListenAndServe()
}()

select {
case err := <-serverErrors:
    if err != nil && !errors.Is(err, http.ErrServerClosed) {
        return err
    }
case <-ctx.Done():
    // Stop accepting new requests and let active ones finish.
    shutdownCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()
    if err := server.Shutdown(shutdownCtx); err != nil {
        return err
    }
}
```

- `http.ErrServerClosed` is the normal result after `Shutdown`, not a failure.
- A production server should also stop background workers and close database connections during shutdown.

### Interactive terminal tools

- `bufio.Scanner` on `os.Stdin` for line input. `golang.org/x/term` reads passwords without echo (`term.ReadPassword`) and detects whether stdout is a terminal (`term.IsTerminal`).
- Cobra (`github.com/spf13/cobra`) is the popular library for CLIs with subcommands, flags, help text and shell completion. Typical layout is `main.go` plus `cmd/root.go`, `cmd/scan.go`, `cmd/version.go`. Use plain `flag` for small tools and consider Cobra when you have multiple commands and shared configuration.
- Bubble Tea (`github.com/charmbracelet/bubbletea`) with Lip Gloss and Bubbles builds full terminal UIs. It follows the Elm architecture: a model, an `Update` function that handles messages, and a `View` function.

---

## 17. Iterators

Go 1.23 added range-over-function iterators and the `iter` package.

```go
// DECLARATION: iter.Seq[V] yields single values. iter.Seq2[K, V] yields pairs.
func Count(n int) iter.Seq[int] {
    return func(yield func(int) bool) {
        for i := 0; i < n; i++ {
            if !yield(i) {
                return // the loop body ended early (break or return)
            }
        }
    }
}

// USAGE: range over a function.
for v := range Count(5) {
    fmt.Println(v)
}

// DECLARATION: A pair iterator.
func Enumerate[T any](s []T) iter.Seq2[int, T] {
    return func(yield func(int, T) bool) {
        for i, v := range s {
            if !yield(i, v) {
                return
            }
        }
    }
}

// USAGE: Standard library helpers.
for i, v := range slices.All(s) {}        // index and value
for v := range slices.Values(s) {}
for v := range slices.Backward(s) {}
sorted := slices.Sorted(maps.Keys(m))     // collect and sort map keys
list := slices.Collect(maps.Values(m))
for chunk := range slices.Chunk(s, 3) {}

// USAGE: Pull style when you need manual control.
next, stop := iter.Pull(Count(3))
defer stop()
v, ok := next()
_, _, _, _ = sorted, list, v, ok
```

- Always honor `yield`'s return value. If it returns false, stop immediately.
- Iterators are good for lazy sequences and for hiding how a collection is traversed. For simple loops, a plain slice is still simpler.

---

## 18. Runtime, Performance and Advanced Topics

### Reflection

```go
// USAGE: Inspect types and values at runtime.
v := reflect.ValueOf(user)
t := reflect.TypeOf(user)
fmt.Println(t.Name(), t.Kind(), v.NumField())

for i := 0; i < t.NumField(); i++ {
    field := t.Field(i)
    fmt.Println(field.Name, field.Type, field.Tag.Get("json"), v.Field(i).Interface())
}

// USAGE: To modify a value you must pass a pointer and use Elem().
pv := reflect.ValueOf(&user).Elem()
pv.FieldByName("Name").SetString("Ada")

reflect.DeepEqual(a, b) // deep comparison, handy in tests
```

- Reflection powers serialization, ORMs and validation libraries. It is slower than direct code and moves errors from compile time to run time, so reach for it only when ordinary typed code (or generics) cannot do the job.

### Memory and garbage collection

- Go allocates values on the stack or the heap. The compiler decides using escape analysis, so do not assume a local variable always lives on the stack.
- The garbage collector reclaims unreachable heap objects. Go 1.26 enables the Green Tea GC by default, which reduces GC overhead for programs that allocate many small objects.
- Fewer allocations means less GC work. Preallocate with `make([]T, 0, n)`, reuse buffers with `sync.Pool`, avoid needless conversions between `string` and `[]byte`, and retain only the data you need.
- `GOGC` (default 100) and `GOMEMLIMIT` (a soft memory ceiling, for example `GOMEMLIMIT=512MiB`) tune GC behavior. `runtime.ReadMemStats` and `runtime/metrics` expose statistics.
- Since Go 1.25, `GOMAXPROCS` respects container CPU limits (cgroups) by default. In older versions use `go.uber.org/automaxprocs` in containers.

### Escape analysis and compiler inspection

```bash
go build -gcflags="-m" .            # shows which values escape to the heap
go build -gcflags="-m -m" .         # more detail on why
go tool compile -S file.go          # assembly output
go test -bench=. -benchmem ./...    # allocations per operation
go test -memprofile=mem.out -bench=.
go test -cpuprofile=cpu.out -bench=.
```

### Profiling live services

```go
import _ "net/http/pprof" // registers /debug/pprof/* on http.DefaultServeMux

go func() {
    // Bind to localhost only. Never expose pprof publicly.
    log.Println(http.ListenAndServe("127.0.0.1:6060", nil))
}()
```

```bash
go tool pprof http://127.0.0.1:6060/debug/pprof/profile?seconds=30   # CPU
go tool pprof http://127.0.0.1:6060/debug/pprof/heap                 # memory
curl http://127.0.0.1:6060/debug/pprof/goroutine?debug=2             # all goroutine stacks
```

- Other profiling packages: `runtime/pprof`, `runtime/trace`. Profile real workloads before changing code.

### The `runtime` package

```go
runtime.NumCPU()
runtime.GOMAXPROCS(0)       // read current setting
runtime.NumGoroutine()      // quick leak indicator
runtime.GOOS; runtime.GOARCH
runtime.Gosched()           // yield the processor
runtime.GC()                // force a collection (rarely needed)
_, file, line, ok := runtime.Caller(0)
```

### Embedding files with `embed`

```go
import "embed"

// DECLARATION: The directive must sit directly above the variable.
//go:embed version.txt
var version string

//go:embed templates/*.html
var templateFS embed.FS

// USAGE:
data, err := templateFS.ReadFile("templates/index.html")
tmpl := template.Must(template.ParseFS(templateFS, "templates/*.html"))
```

- `//go:embed` ships static files (templates, wordlists, SQL migrations, web assets) inside a single binary.

### Build tags and cross-compilation

```go
//go:build linux && amd64
package scanner // only compiled for Linux on amd64
```

- Files named `*_linux.go`, `*_windows.go` or `*_arm64.go` are selected by their suffix automatically. `//go:build ignore` excludes a file from normal builds.

```bash
GOOS=linux GOARCH=amd64 go build -o app-linux ./cmd/app
GOOS=windows GOARCH=amd64 go build -o app.exe ./cmd/app
GOOS=darwin GOARCH=arm64 go build -o app-mac ./cmd/app
CGO_ENABLED=0 go build -o app .                       # fully static binary, no libc
go build -ldflags "-s -w" -trimpath -o app .          # strip symbols and local paths
go build -ldflags "-X main.version=1.2.3" -o app .    # inject a string at build time
go tool dist list                                     # all supported OS/arch pairs
```

### Code generation

```go
//go:generate stringer -type=State
//go:generate go run ./gen
```

```bash
go generate ./...   # runs every //go:generate command
```

### `unsafe` and cgo

- `unsafe.Pointer` bypasses type safety for low-level work (for example zero-copy conversions). It can break portability and memory safety, so use it only with a clear requirement. `unsafe.String` and `unsafe.Slice` are the modern building blocks.
- cgo (`import "C"`) calls C libraries. It disables easy cross-compilation, slows builds and adds overhead per call (Go 1.26 cut it by about 30%). Prefer pure Go when possible.
- Assembly is for rare, hot, architecture-specific code. Learn it only when profiling proves a need.

### Directives you will see

- `//go:embed`, `//go:generate`, `//go:build`: described above.
- `//go:noinline`, `//go:nosplit`, `//go:linkname`: compiler and runtime internals, rarely needed in application code.
- `//go:fix inline`: marks a function so `go fix` can inline calls during API migrations (Go 1.26).
- `// Deprecated: use X instead.` in a doc comment flags an identifier as deprecated for tools such as `staticcheck` and `gopls`.

---

## 19. Production Development

### Middleware

```go
// DECLARATION: Middleware wraps a handler and returns a handler.
func loggingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        next.ServeHTTP(w, r)
        slog.Info("request", "method", r.Method, "path", r.URL.Path, "took", time.Since(start))
    })
}

// DECLARATION: Panic recovery, so one bad request does not crash the process.
func recoverMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if rec := recover(); rec != nil {
                slog.Error("panic", "value", rec, "stack", string(debug.Stack()))
                http.Error(w, "internal error", http.StatusInternalServerError)
            }
        }()
        next.ServeHTTP(w, r)
    })
}

// USAGE: Chain them, outermost first.
handler := recoverMiddleware(loggingMiddleware(mux))
```

### Rate limiting

```go
import "golang.org/x/time/rate"

// DECLARATION: Token bucket: 5 events per second with a burst of 10.
limiter := rate.NewLimiter(5, 10)

// USAGE: Allow checks immediately. Wait blocks until a token is available.
if !limiter.Allow() {
    http.Error(w, "rate limit exceeded", http.StatusTooManyRequests)
    return
}
if err := limiter.Wait(ctx); err != nil {
    return err
}
```

- `golang.org/x/time/rate` is a Go-team module, not part of the standard library.
- An in-memory limiter is local to one process. Use shared storage (for example Redis) when limits must apply across several instances.
- Decide the client identity carefully (IP, API key, user ID). IPs behind proxies need trusted `X-Forwarded-For` handling.
- Outbound rate limiting matters just as much: throttle your own scanners and crawlers so you do not overwhelm a target.

### Authentication and authorization

- Authentication answers "who is making the request?". Authorization answers "what is that identity allowed to do?".
- Hash passwords with Argon2id or bcrypt. Never store plain or fast hashes.
- Keep secrets out of source code and version control. Load them from the environment or a secrets manager.
- Enforce authorization on the server for every protected action. Hiding a button in the UI is not access control.
- Use `crypto/rand` for session tokens. Set cookies `HttpOnly`, `Secure` and `SameSite`. Compare secrets in constant time.
- Validate and limit all input: body size, field lengths, allowed values. Use parameterized SQL and `html/template` to avoid injection and XSS.

### Caching

- Cache expensive or frequently requested results with a clear expiration and invalidation strategy. Consider memory limits (use an LRU or TTL cache) and whether cached data is safe to share between users.
- `singleflight` (`golang.org/x/sync/singleflight`) collapses duplicate concurrent requests for the same key into one call, preventing cache stampedes.

### Configuration

- Read configuration from environment variables or configuration files, validate required values at startup, and keep development, test and production settings separate. Follow the twelve-factor habit of putting config in the environment.

### Health, readiness and observability

```go
mux.HandleFunc("GET /healthz", func(w http.ResponseWriter, r *http.Request) {
    w.WriteHeader(http.StatusOK) // process is alive
})
mux.HandleFunc("GET /readyz", func(w http.ResponseWriter, r *http.Request) {
    if err := db.PingContext(r.Context()); err != nil {
        http.Error(w, "not ready", http.StatusServiceUnavailable)
        return
    }
    w.WriteHeader(http.StatusOK) // dependencies reachable
})
```

- Logging: structured logs (`log/slog`) with request IDs, without secrets or personal data.
- Metrics: Prometheus client (`github.com/prometheus/client_golang`) for latency, error rate, saturation.
- Tracing: OpenTelemetry (`go.opentelemetry.io/otel`) for distributed traces.

### Docker and CI/CD

```dockerfile
# Multi-stage build: small, static, non-root image
FROM golang:1.26 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -trimpath -ldflags "-s -w" -o /out/myapp ./cmd/myapp

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/myapp /myapp
USER nonroot
ENTRYPOINT ["/myapp"]
```

```bash
docker build -t myapp .
docker run --rm -p 8080:8080 myapp
```

- A CI pipeline should check formatting, run tests (with `-race`), run static analysis (`go vet`, `staticcheck`, `golangci-lint`, `govulncheck`), build, and publish artifacts.
- Pin dependencies through `go.sum`, keep the toolchain version explicit, and use a minimal, maintained runtime image.
- GoReleaser automates cross-platform release builds, checksums and changelogs.

### Deployment checklist

- Validate configuration and secrets at startup.
- Set HTTP server, HTTP client and database timeouts.
- Handle shutdown signals and drain in-flight requests.
- Log useful structured events without leaking secrets.
- Add health and readiness endpoints.
- Apply authentication, authorization and input validation.
- Monitor errors, latency, resource usage and availability.
- Run `govulncheck ./...` regularly and keep dependencies updated.

---

## 20. Go Tooling and CLI Commands

```bash
# Run and build
go run .                         # compile and run the current package
go run main.go
go build                         # build the current package
go build -o app ./cmd/app        # choose the output name
go install example.com/tool@latest   # install a binary into $GOPATH/bin (or $GOBIN)

# Quality
go fmt ./...                     # format code (gofmt)
gofmt -s -w .                    # format and simplify
go vet ./...                     # static checks
go fix ./...                     # apply modernizers to update old idioms (revamped in Go 1.26)
staticcheck ./...                # extra lint (third party)
golangci-lint run                # many linters in one (third party)
govulncheck ./...                # known vulnerabilities in your dependencies and call graph

# Test
go test ./...
go test -v -run TestName ./pkg
go test -race -cover ./...
go test -bench=. -benchmem
go test -fuzz=FuzzParse

# Information
go version
go env                           # show environment; go env -w KEY=value to persist
go list ./...                    # list packages
go doc fmt.Println               # docs in the terminal
go doc -all net/http.Client
go clean -cache                  # clear the build cache
go clean -modcache               # clear the module cache

# Modules and workspaces
go mod init example.com/app
go mod tidy
go get example.com/lib@v1.2.3
go work init ./a ./b

# Profiling
go tool pprof cpu.prof
go tool trace trace.out
```

- Useful tools: `gopls` (language server used by editors such as Neovim), `dlv` (Delve debugger), `goimports` (format and fix imports), `gotests`, `air` (live reload), `mockgen`/`moq` (mocks).
- Neovim users: `gopls` through `nvim-lspconfig`, formatting with `gofumpt` or `goimports`, and `nvim-dap-go` for Delve debugging.
- Important environment variables: `GOPATH`, `GOBIN`, `GOOS`, `GOARCH`, `CGO_ENABLED`, `GOFLAGS`, `GOPROXY`, `GONOSUMDB`, `GOPRIVATE` (skip the public proxy and checksum database for private modules), `GOTOOLCHAIN` (control automatic toolchain download), `GOMAXPROCS`, `GOGC`, `GOMEMLIMIT`.

---

## 21. Idioms and Best Practices

- Accept interfaces, return concrete types. Keep interfaces small, defined by the consumer.
- Handle every error. Wrap with context using `%w`. Return early and keep the happy path unindented.
- Make the zero value useful, so callers need no constructor for simple types.
- "Share memory by communicating", though a mutex is perfectly fine for simple shared state.
- `defer` cleanup right after acquiring a resource.
- Preallocate slices and maps when the size is known: `make([]T, 0, n)`.
- Use `strings.Builder` instead of `+=` in loops.
- Pass `context.Context` as the first argument for cancellation and timeouts.
- Close channels from the sender side only.
- Run `go vet`, `gofmt` and tests with `-race` in CI.
- Prefer the standard library. Add a dependency only when it earns its place.
- Naming: short names in small scopes (`i`, `r`), `MixedCaps` not underscores, acronyms keep their case (`URL`, `HTTPServer`, `userID`), no `Get` prefix on getters (`Name()`, not `GetName()`), one-method interfaces end in "-er" (`Reader`, `Closer`).
- Package names are short, lowercase and singular. Avoid `util`, `common` and `helpers` packages.
- Document every exported identifier with a comment that starts with its name: `// Scan checks the host ...`.
- Write tests as table-driven tests, keep functions small, and prefer clear code over clever code.
- Avoid global mutable state. Pass dependencies explicitly (constructor injection) so code is testable.
- Do not communicate through `init()` side effects or package-level singletons unless a library requires it.
- Premature optimization: write it correctly first, then measure with benchmarks and profiles.

---

## 22. Common Gotchas

- **Writing to a nil map** panics. Always `make` (or use a literal) first. Reading from a nil map is fine.
- **Slice aliasing**: sub-slices share the backing array. Clone, or cap with `s[a:b:b]`, when you need independence.
- **Ignoring `append`'s result**: you must write `s = append(s, x)`.
- **Loop variable capture**: fixed in Go 1.22+ (each iteration has its own variable). It is a real bug in modules declaring `go 1.21` or older in `go.mod`, because the `go` line controls loop semantics.
- **`defer` in loops** runs at function end, not iteration end. Wrap the body in a function.
- **Nil interface vs typed nil**: an interface holding a nil `*T` is not equal to `nil`.
- **String indexing**: `s[i]` is a byte. Use `range` or `[]rune` for characters.
- **Map iteration order** is random by design. Sort keys for stable output.
- **Closing a closed channel** or **sending on a closed channel** panics.
- **Unbuffered channel deadlock**: a send with no receiver blocks forever. All goroutines asleep ends in `fatal error: all goroutines are asleep - deadlock!`.
- **Copying a `Mutex` or `WaitGroup`** after first use breaks it. Pass pointers.
- **Shadowing with `:=`**: `err :=` inside a block can hide the outer `err`, so the outer one stays nil.
- **Integer division**: `7 / 2` is `3`. Convert to `float64` for fractions.
- **Unused imports and variables** are compile errors. Use `_` to discard.
- **`http.DefaultClient` and `http.Get` have no timeout.** Build your own client.
- **Forgetting to close `resp.Body`** leaks connections.
- **`os.Exit` skips deferred calls**, and `log.Fatal` calls `os.Exit`. Return errors from `run()` and exit only in `main`.
- **`time.Tick` and `time.After` in loops** can hold memory until they fire. Use a `Timer` or `Ticker` you stop.
- **Range copies values**: modifying `v` in `for _, v := range structs` does not change the slice. Index into the slice instead (`structs[i].Field = x`) or store pointers.
- **`bufio.Scanner` line limit** of 64 KB by default. Raise it with `scanner.Buffer`.
- **JSON numbers decode to `float64`** in `map[string]any`, and unexported struct fields are silently skipped.
- **Map elements are not addressable**: `m[k].field = v` does not compile for struct values. Read the struct, modify the copy, store it back, or keep pointers in the map.
- **Comparing errors with `==`** misses wrapped errors. Use `errors.Is`.
- **Goroutine leaks**: goroutines blocked on a channel nobody will use again live until the program ends. Always provide a cancel path.
- **Floating-point equality** and money arithmetic. Use tolerances or integer minor units.
- **Integer overflow** wraps silently, and converting between sizes truncates without error (`int8(300)` at run time is `44`).

---

## 23. Go Version Changelog (1.18 to 1.26)

Knowing which release introduced a feature tells you what your `go.mod` `go` line must be.

- **Go 1.18**: generics (type parameters, constraints), fuzzing, workspaces (`go work`), `any`.
- **Go 1.19**: doc comment formatting, `atomic.Int64` and friends, soft memory limit (`GOMEMLIMIT`).
- **Go 1.20**: `errors.Join`, multiple `%w` in `fmt.Errorf`, `context.WithCancelCause`, `comparable` relaxed for interfaces, `time.DateTime` constants.
- **Go 1.21**: built-in `min`, `max`, `clear`; `slices`, `maps` and `cmp` packages; `log/slog`; `sync.OnceFunc` and `OnceValue`; `context.AfterFunc`; toolchain management (`GOTOOLCHAIN`).
- **Go 1.22**: per-iteration loop variables; `for i := range 10`; enhanced `net/http.ServeMux` (methods and `{id}` patterns, `r.PathValue`); `math/rand/v2`; `slices.Concat`.
- **Go 1.23**: range-over-function iterators and the `iter` package; `maps.Keys`, `maps.Values`, `slices.Sorted`, `slices.Collect`, `slices.Chunk`; `unique` package; timer and ticker channels become unbuffered and garbage-collectable.
- **Go 1.24**: generic type aliases; `omitzero` JSON tag option; `testing.B.Loop`, `testing.T.Context`; `os.Root` for directory-confined file access; `strings.Lines` and `SplitSeq`; `tool` directives in `go.mod`; `crypto/rand.Text`; Swiss-table map implementation (faster maps).
- **Go 1.25**: `sync.WaitGroup.Go`; `testing/synctest`; container-aware `GOMAXPROCS`; experimental Green Tea GC and `encoding/json/v2`.
- **Go 1.26** (February 2026): `new(expr)` accepts an initial value; generic types may refer to themselves in type constraints; Green Tea GC on by default; revamped `go fix` with modernizers and `//go:fix inline`; experimental goroutine leak profile; faster cgo calls; `go mod init` writes a `go` line one version behind the toolchain; `pprof` web UI opens on the flame graph.

---

## 24. Data Structure Operations Quick Reference

Use this as a side-by-side lookup for the four core data types.

**Create**

- Array: `[3]int{}` or `[...]int{1, 2, 3}`
- Slice: `make([]int, 0, n)` or `[]int{1, 2}`
- Map: `make(map[K]V)` or `map[K]V{}`
- String: `"text"` or a raw string in backticks

**Length and capacity**

- Array: `len(a)`, `cap(a)` (both fixed)
- Slice: `len(s)`, `cap(s)`
- Map: `len(m)` (no capacity)
- String: `len(s)` counts bytes. Use `utf8.RuneCountInString(s)` for characters.

**Access**

- Array and slice: `a[i]`, panics when out of range
- Map: `m[k]` (zero value if absent) or `v, ok := m[k]`
- String: `s[i]` is a byte

**Add**

- Array: fixed size, so not possible
- Slice: `s = append(s, v)`
- Map: `m[k] = v`
- String: `+` or `strings.Builder`

**Remove**

- Slice: `slices.Delete(s, i, i+1)` or `append(s[:i], s[i+1:]...)`
- Map: `delete(m, k)`
- String: slice and rebuild (strings are immutable)

**Copy**

- Array: assignment copies the whole array
- Slice: `copy(dst, src)` or `slices.Clone`
- Map: `maps.Clone`
- String: assignment is cheap (immutable)

**Iterate**

- Array, slice: `for i, v := range x`
- Map: `for k, v := range m` (random order)
- String: `for i, r := range s` (runes, byte index)

**Compare**

- Array: `==`
- Slice: `slices.Equal` (slices are not comparable with `==`, except to `nil`)
- Map: `maps.Equal`
- String: `==`, `strings.EqualFold` for case-insensitive

**Sort**

- Slice: `slices.Sort`, `slices.SortFunc`
- Map: sort the keys (`slices.Sorted(maps.Keys(m))`)

**Search**

- Slice: `slices.Contains`, `slices.Index`, `slices.BinarySearch` (sorted)
- Map: `_, ok := m[k]`
- String: `strings.Contains`, `strings.Index`

**Clear**

- Slice: `clear(s)` zeroes elements, `s = s[:0]` empties but keeps capacity
- Map: `clear(m)`
- String: assign `""`

---

## 25. Project Starting Points and Learning Loop

Build projects in increasing complexity. Keep each one small, testable and documented. The best way to learn a feature is to need it.

- **Password generator**: strings, `crypto/rand`, flags, testing.
- **File hash checker**: files, streaming, `crypto/sha256`, error handling.
- **Log analyzer**: `bufio`, strings, maps, JSON, benchmarks.
- **TCP port checker**: goroutines, `net`, timeouts, context.
- **DNS lookup tool**: `net`, concurrency, CLI flags.
- **HTTP client**: `net/http`, headers, JSON, context.
- **HTTP proxy**: HTTP handlers, streaming bodies, TLS concepts, `httputil.ReverseProxy`.
- **Network scanner**: worker pools, channels, timeouts, rate limits.
- **Web security checker**: HTTP, HTML parsing (`golang.org/x/net/html`), concurrency, safe input handling.
- **Fuzzer / request mutator**: byte slices, randomness, testing, crash reproduction.
- **Subdomain or directory brute-forcer**: wordlists via `bufio`, worker pool, response diffing, rate limiting.
- **Git-like version control**: files, hashing, trees, serialization, CLI.
- **Interpreter**: tokenization, parsing, ASTs, interfaces.
- **Terminal UI tool** with Bubble Tea: the Elm-style model, update and view loop.
- **REST API with a database**: routing, middleware, `database/sql`, migrations, tests, Docker.

### Recommended learning loop

1. Read one topic.
2. Write a tiny example without copying.
3. Change the example and predict the output.
4. Write tests for expected and edge-case behavior.
5. Use the concept in a small project.
6. Refactor after it works.

### Reading list and practice

- The Go Tour (`go.dev/tour`), Effective Go, the Go spec and the standard library source are all short and worth reading directly.
- Go by Example for quick snippets, and the Go blog for design notes on new features.
- Read the source of well-made packages (`net/http`, `bufio`, `sort`) to see idiomatic style.
- Use `go doc` constantly. It is the fastest reference you have.

---

## 26. Standard Library Packages Worth Knowing

**Core and text**

- `fmt`: formatted input and output
- `strings`, `bytes`: text and byte operations, builders and buffers
- `strconv`: conversions between strings and numbers
- `unicode`, `unicode/utf8`: character classes and UTF-8 handling
- `regexp`: RE2 regular expressions
- `text/template`, `html/template`: templating, the HTML one auto-escapes
- `errors`: error creation, wrapping and inspection
- `cmp`, `slices`, `maps`, `sort`: ordering, collections and helpers
- `iter`: iterator types (Go 1.23+)
- `math`, `math/rand/v2`, `math/big`, `math/bits`: numerics

**Files and I/O**

- `os`, `io`, `io/fs`, `bufio`, `path/filepath`, `embed`
- `os/exec`: running external programs
- `os/signal`: signal handling
- `archive/zip`, `archive/tar`, `compress/gzip`: archives and compression

**Encoding and crypto**

- `encoding/json`, `encoding/csv`, `encoding/xml`, `encoding/base64`, `encoding/hex`, `encoding/binary`, `encoding/pem`
- `crypto/rand`, `crypto/sha256`, `crypto/sha512`, `crypto/hmac`, `crypto/aes`, `crypto/cipher`, `crypto/tls`, `crypto/x509`, `crypto/subtle`
- `golang.org/x/crypto`: Argon2, bcrypt, ChaCha20-Poly1305, SSH (extended library, maintained by the Go team)

**Networking**

- `net`, `net/http`, `net/url`, `net/netip`, `net/http/httputil`, `net/http/httptest`, `net/http/httptrace`, `net/http/cookiejar`, `net/mail`, `net/smtp`
- `golang.org/x/net`: HTML parser, HTTP/2, proxy and DNS extras

**Concurrency and runtime**

- `sync`, `sync/atomic`, `context`, `time`, `runtime`, `runtime/debug`, `runtime/pprof`, `runtime/trace`
- `golang.org/x/sync`: `errgroup`, `semaphore`, `singleflight`

**Quality and tooling**

- `testing`, `testing/fstest`, `testing/iotest`, `testing/synctest`, `log`, `log/slog`, `reflect`, `unsafe`
- `go/ast`, `go/parser`, `go/token`, `go/format`: parse and analyze Go source (basis for linters and generators)

**Popular third-party modules**

- CLI: `github.com/spf13/cobra`, `github.com/spf13/pflag`, `github.com/urfave/cli`
- Terminal UI: `github.com/charmbracelet/bubbletea`, `lipgloss`, `bubbles`
- HTTP routing: `github.com/go-chi/chi`, `github.com/gin-gonic/gin`, `github.com/labstack/echo` (the 1.22+ standard `ServeMux` covers many needs)
- Database: `github.com/jackc/pgx`, `github.com/jmoiron/sqlx`, `github.com/sqlc-dev/sqlc`, `gorm.io/gorm`
- Testing: `github.com/stretchr/testify`, `github.com/google/go-cmp`
- Config: `github.com/spf13/viper`, `github.com/kelseyhightower/envconfig`
- Scraping and security tooling: `github.com/PuerkitoBio/goquery`, `github.com/gocolly/colly`, `github.com/miekg/dns`, `github.com/google/gopacket`

---

> **Remember:** Prefer the standard library, explicit error handling, small functions, clear names and tests. Learn a feature when a project gives you a reason to use it.
