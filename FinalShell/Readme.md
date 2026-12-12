# Custom Linux Shell 

A lightweight POSIX-compliant command-line interpreter implemented in C using core Linux system calls. Developed as part of the **STMicroelectronics System Programming with Linux** track, this shell supports built-in commands, external binary execution, file I/O redirection, and dynamic memory management.

## Features

- **Built-in Commands:** Native handling of `cd`, `pwd`, `echo`, and `exit` directly within the parent shell process.
- **External Command Execution:** Spawns child processes using `fork()`, resolves system binaries via `execvp()`, and synchronizes execution with `wait()`.
- **I/O Redirection:** Supports standard input (`<`) and output (`>`) redirection using low-level file descriptors (`open`, `dup2`, `close`).
- **Dynamic Input & Tokenization:** Reads arbitrary-length command lines via `getline()` and dynamically constructs a `NULL`-terminated `argv` vector using `realloc()` and `strdup()`.
- **Memory Management:** Explicitly frees dynamically allocated input buffers and token arrays after every REPL cycle to prevent memory leaks.

## Architecture & Execution Flow

The shell operates on a continuous **Read-Eval-Print Loop (REPL)**:

1. **Read:** Prompts the user and captures raw input from `stdin` via `getline()`, stripping trailing newlines and skipping empty lines.
2. **Tokenize (`tokenizeInput`):** Splits the input string on whitespace delimiters and dynamically builds a `NULL`-terminated `char **` argument array.
3. **Redirection Scan:** Scans the token vector for `<` (input redirection) and `>` (output redirection) operators and records their positions.
4. **Command Dispatch:**
   - **Built-ins:** Executed directly in the parent process (essential for state-changing commands like `cd` and `exit`). Supports `>` output redirection for `echo` and `pwd`.
   - **External Binaries:** Forks a child process, wires `STDIN_FILENO` / `STDOUT_FILENO` to target files via `dup2()`, strips redirection operators from `argv`, and replaces the child image via `execvp()`.
5. **Cleanup:** Releases all heap memory allocated during the iteration before starting the next prompt cycle.

## Getting Started

### Prerequisites
- Linux / UNIX-like operating system (or WSL)
- `gcc` compiler

### Compilation
```bash
gcc -Wall -Wextra -O2 FinalShell.c -o finalshell
```

### Running the Shell
```bash
./finalshell
```

## Usage Examples

```text
Hello brother lets start >> pwd
/home/user/STM_System-Programming-with-Linux/FinalShell

Hello brother lets start >> cd ..
Hello brother lets start >> pwd > current_dir.txt
Hello brother lets start >> echo Hello Linux Systems > output.txt

Hello brother lets start >> ls -la
External command will be executed
total 24
drwxr-xr-x 2 user user 4096 Dec 12 19:00 .
drwxr-xr-x 4 user user 4096 Dec 12 18:55 ..
-rw-r--r-- 1 user user   25 Dec 12 19:00 output.txt

Hello brother lets start >> cat < output.txt
External command will be executed
Hello Linux Systems

Hello brother lets start >> exit
GOOD BYE !
```

## Supported Built-ins & Redirection Rules

| Command | Description | Input Redirection (`<`) | Output Redirection (`>`) |
| :--- | :--- | :---: | :---: |
| `cd <dir>` | Changes the current working directory via `chdir()` | Not supported | Not supported |
| `pwd` | Prints the current working directory via `getcwd()` | Not supported | Supported |
| `echo <args>` | Prints space-separated arguments | Not supported | Supported |
| `exit` | Terminates the shell session | Not supported | Not supported |
| `<external>` | Executes system binaries via `fork()` + `execvp()` | Supported | Supported |

## Known Limitations & Future Improvements

- **Pipelines (`|`):** Add multi-stage command piping using `pipe()` and chained `fork()`/`dup2()` calls.
- **Append Mode (`>>`):** Extend output redirection to support `O_APPEND` alongside `O_TRUNC`.
- **Background Execution (`&`):** Support non-blocking background jobs with `WNOHANG` signal handling (`SIGCHLD`).
- **Quoted Strings:** Enhance the tokenizer to preserve whitespace inside single or double quotes.
