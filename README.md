# Classical Cipher Exercises in C++

Small console implementations of classical text transformations, written as programming exercises. The repository explores character handling and menu-driven input; it is not a modern cryptographic library.

## Contents

- [caesar](caesar/main.cpp)
- [play_fair](play_fair/main.cpp)
- [monoalphabetic](monoalphabetic/main.cpp)
- [ployalphabetic](ployalphabetic/main.cpp)
- [railfence](railfence/main.cpp)
- [Vernom](Vernom/main.cpp)
- [All_together](All_together/main.cpp): a combined menu exercise.

## Build one exercise

With a C++ compiler installed, run from the repository root:

```bash
g++ -std=c++17 caesar/main.cpp -o caesar
./caesar
```

## Example usage

The Caesar exercise asks for a word and a numeric key. Use a lowercase word such as `hello` and a small non-negative key such as `3`; the program prints the transformed word. Inputs are read as single tokens, and the implementation assumes lowercase English letters.

The combined program can be built separately:

```bash
g++ -std=c++17 All_together/main.cpp -o cipher-menu
./cipher-menu
```

Choose a menu number and follow that exercise's prompts. Each source file is a separate console program, so compile them individually.

## Scope

These are historical educational transformations and should not be used to protect passwords, files or sensitive data. Input validation and error handling are limited. Use an established, maintained cryptographic library for real security requirements. No graphical UI or screenshots are included.
