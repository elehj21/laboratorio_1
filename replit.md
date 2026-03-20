# Listas y Pilas - C Lab

## Overview
A C programming lab exercise about Lists (ArrayList) and Stacks data structures. Students implement functions in `exercises.c` and run tests via `bash test.sh`.

## Project Structure
- `exercises.c` — Student code (the only file students should edit)
- `test.c` — Test suite (do not modify)
- `arraylist.h` / `arraylist.c` — ArrayList TDA implementation
- `stack.h` — Stack TDA interface
- `test.sh` — Test runner script (compiles and runs tests)
- `log` — Tracks test run history

## How to Run Tests
Open the Shell and run:
```bash
bash test.sh
```

## Workflow
- **Run Tests**: Runs `bash test.sh` (console output). Use the Shell directly for interactive prompts.

## Environment
- Language: C (GCC 14)
- Build: `gcc -g test.c -Wall -Werror -o a.out`
- No frontend, no backend server, no database
