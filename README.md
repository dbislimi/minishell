# minishell

A small UNIX shell in C, written as a two-person project at 42. It reads a command line, expands variables, builds a list of commands and runs them with pipes, redirections and built-ins.

## Team

Built with [Aytirix](https://github.com/Aytirix). I worked mainly on the lexer, variable expansion and parser, Aytirix on the execution, and we shared the built-ins.

## Build

```bash
make
./minishell
```

Requires a C compiler, Make and the readline library.

## How it works

```text
line → lexer → expansion → parser → executor
```

1. **Lexer** splits the line into words and operators (`|`, `<`, `>`, `<<`, `>>`), keeping quoted text together. An unclosed quote is rejected.
2. **Expansion** replaces `$VAR` and `$?`, except inside single quotes, then removes the quotes.
3. **Parser** builds one node per command, with its arguments and redirections, and reports syntax errors.
4. **Executor** runs built-ins and external programs, connected by pipes.

## Not handled

`;`, `&&`, `||`, wildcards, and variable expansion inside heredocs.

## Structure

```
├── lexer/        - splitting, quotes and variable expansion
├── parser/       - command list and redirections
├── execution/    - processes, pipes and redirections
├── builtins/     - echo, cd, pwd, export, unset, env, exit, signals
├── extender/     - environment variable list
├── includes/     - headers
└── libft/        - personal C library
```
