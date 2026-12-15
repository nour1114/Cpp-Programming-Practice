# C++ Programming Practice

A consolidated collection of C++ exercises and small projects, organized by topic. This repository is a learning archive, not a single application.

## Repository structure

```text
Cpp-Programming-Practice/
├── 01-hacker-rank/
│   ├── compare-the-triplets.cpp
│   ├── simple-array-sum.cpp
│   ├── solve-me-first.cpp
│   └── very-big-sum.cpp
├── 02-problem-solving/
│   ├── mex-nesting-problem.cpp
│   ├── parentheses-balance-check.cpp
│   └── reordering-numbers-divisibility-split.cpp
└── 03-mini-projects/
    └── crypto-system/
        └── main.cpp
```

## Contents

### 01. HackerRank
- [Solve Me First](01-hacker-rank/solve-me-first.cpp)
- [Simple Array Sum](01-hacker-rank/simple-array-sum.cpp)
- [Compare the Triplets](01-hacker-rank/compare-the-triplets.cpp)
- [A Very Big Sum](01-hacker-rank/very-big-sum.cpp)

### 02. Problem solving
- [MEX Nesting Problem](02-problem-solving/mex-nesting-problem.cpp)
- [Parentheses Balance Check](02-problem-solving/parentheses-balance-check.cpp)
- [Reordering Numbers (Divisibility Split)](02-problem-solving/reordering-numbers-divisibility-split.cpp)

### 03. Mini projects
- [Crypto System](03-mini-projects/crypto-system/main.cpp): a console-based educational project demonstrating Caesar, Rail Fence, Vigenère, and row-transposition encryption routines. Some decryption functionality is incomplete. These classical ciphers are for learning only and are not suitable for protecting real data.

## Build and run

Compile an individual source file with a C++ compiler:

```bash
g++ -std=c++17 -O2 -Wall -Wextra path/to/file.cpp -o app
./app
```

Run each program separately. These files are independent exercises and are not designed to be linked into one executable.

**HackerRank note:** The Very Big Sum solution uses HackerRank's `OUTPUT_PATH` environment variable. When running locally, either provide that variable or adapt the output section to print to standard output.

## Original repositories

The source files were copied from the following repositories. Their original contents and repositories are retained unchanged:

| Collection item | Original repository |
|---|---|
| Very Big Sum | [`-A-Very-Big-Sum---HackerRank-Solution-C-`](https://github.com/nour1114/-A-Very-Big-Sum---HackerRank-Solution-C-) |
| Compare the Triplets | [`hackerrank-compare-the-triplets-cpp`](https://github.com/nour1114/hackerrank-compare-the-triplets-cpp) |
| Simple Array Sum | [`hackerrank-simple-array-sum-cpp`](https://github.com/nour1114/hackerrank-simple-array-sum-cpp) |
| Solve Me First | [`hackerrank-solve-me-first-cpp`](https://github.com/nour1114/hackerrank-solve-me-first-cpp) |
| MEX Nesting Problem | [`Mex-Nesting-Problem`](https://github.com/nour1114/Mex-Nesting-Problem) |
| Parentheses Balance Check | [`Parentheses-Balance-Check`](https://github.com/nour1114/Parentheses-Balance-Check) |
| Reordering Numbers | [`Reordering-Numbers-Divisibility-Split-`](https://github.com/nour1114/Reordering-Numbers-Divisibility-Split-) |
| Crypto System | [`crypto-system-cpp`](https://github.com/nour1114/crypto-system-cpp) |

## Notes
- This repository is a collection hub. The original repositories remain available as they were.
- Files are grouped for easier navigation; source code has been copied without intentional logic changes.
- No claim is made that every solution has been independently tested or that every project is production-ready.
