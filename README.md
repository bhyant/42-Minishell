*This project has been created as part of the 42 curriculum by [tbhuiyan/Taj Bhuiyan] & [asmati/Adel Smati].*

# Minishell

## Description

**Minishell** is a small interactive Unix shell written in C and inspired by `bash`. The goal of this project is to
understand what happens between typing a command and seeing its output: parsing, process creation, file descriptors and
signals.

It reads a line, checks its syntax, turns it into a list of commands, then runs them with `fork`, `execve`, `pipe` and
`dup2`.

**Key Objectives:**

* Parse a command line by hand, without a parser generator.
* Run programs and connect them through pipes and redirections.
* Handle signals and exit codes the way `bash` does.

## Features

### Commands & Operators

* **Program execution:** Looks up commands in `PATH`, and accepts absolute or relative paths.
* **Pipes:** Chains any number of commands with `|`.
* **Redirections:** `<` (input), `>` (output), `>>` (append) and `<<` (heredoc).
* **Quotes:** Single quotes keep text literal, double quotes still allow variable expansion.
* **Variables:** Expands `$VAR` and `$?` (exit code of the last command).
* **Syntax errors:** Unclosed quotes and misplaced operators are rejected before anything runs.

### Built-in Commands

| Command  | Behavior                                                   |
|----------|------------------------------------------------------------|
| `echo`   | Prints its arguments, with support for `-n`                |
| `cd`     | Changes directory, with support for `~`, `-` and no argument |
| `pwd`    | Prints the current directory                               |
| `export` | Sets variables, or lists them in sorted order              |
| `unset`  | Removes variables                                          |
| `env`    | Prints the environment                                     |
| `exit`   | Exits the shell with an optional exit code                 |

### Interactive Mode

* **Line editing and history** through GNU Readline.
* **Prompt** showing the current directory, with an arrow that turns red when the last command failed.
* **Signals:**
    * `Ctrl-C`: Cancels the current line, heredoc or running command.
    * `Ctrl-D`: Exits the shell.
    * `Ctrl-\`: Ignored at the prompt, quits a running command.

## Instructions

### Prerequisites

* **OS:** Linux.
* **Tools:** `cc` and `make`.
* **Libraries:** GNU Readline.
    * *Debian/Ubuntu:* `sudo apt-get install libreadline-dev`
    * *Fedora:* `sudo dnf install readline-devel`
    * *Arch:* `sudo pacman -S readline`

### Compilation

```bash
git clone https://github.com/bhyant/42-Minishell.git
cd 42-Minishell
make
```

* `make` or `make all`: Compiles the shell.
* `make clean`: Removes object files.
* `make fclean`: Removes object files and the executable.
* `make re`: Recompiles the entire project.

### Execution

```bash
./minishell
```

Minishell is interactive only: it needs a terminal and does not run script files.

### Examples

```bash
cat < input.txt | grep foo | wc -l
echo "Home is $HOME" > out.txt
ls /nope
echo $?
```

### Memory Check

Readline keeps some memory allocated on exit. The included suppression file hides it, so only leaks from this project
are reported:

```bash
valgrind --leak-check=full --suppressions=readline.supp ./minishell
```

## Technical Architecture

Each line goes through these steps:

1. **Syntax check** (`srcs/lexer`): Rejects invalid input early and sets the exit code to `2`.
2. **Tokenization** (`srcs/parsing`): Splits the line into words, pipes and redirections.
3. **Expansion and quote removal** (`srcs/parsing`): Replaces variables, then removes the quotes.
4. **Command building** (`srcs/parsing`): Groups tokens into a linked list of commands, each with its arguments and
   redirections.
5. **Execution** (`srcs/exec`): Creates one process per pipeline command and connects them with pipes.

Two design choices worth noting:

* **Some built-ins run without `fork`.** A child process cannot change its parent's directory or environment, so a
  single built-in with no redirection, such as `cd` or `export`, runs in the shell process itself.
* **Heredocs use a pipe, not a temporary file.** The text is written to a pipe, which then becomes the command's
  standard input.

## Authors

* **Taj Bhuiyan** ([@bhyant](https://github.com/bhyant)): Syntax checking, tokenization, expansion, command building,
  signals, prompt.
* **Adel Smati** ([@Karten1080](https://github.com/Karten1080)): Execution, pipes, redirections, heredocs, environment,
  most built-ins.

## Resources

* [Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html) – Reference for the expected behavior.
* [GNU Readline](https://tiswww.case.edu/php/chet/readline/rltop.html) – Line editing and history.
* `fork(2)`, `execve(2)`, `pipe(2)`, `dup2(2)`, `waitpid(2)` and `signal(2)` Linux manual pages.
