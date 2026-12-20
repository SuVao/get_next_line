# get_next_line

A C function that reads from a file descriptor and returns input one line at a time.

## API

```c
char *get_next_line(int fd);
```

Each call returns the next line, including its line-feed character when one is present. The caller is responsible for freeing the returned string. The function returns `NULL` when no further line can be returned or when an error prevents reading.

## Implementations

- `get_next_line.c` and `get_next_line.h`: mandatory implementation.
- `get_next_line_bonus.c` and `get_next_line_bonus.h`: bonus implementation intended to manage multiple file descriptors.
- `get_next_line_utils*.c`: supporting string and buffer operations.

The buffer size is controlled by `BUFFER_SIZE`. The header currently defines a default value of `100000` unless the macro is supplied at compile time.

## Compile

There is no top-level Makefile in this repository. Compile the mandatory implementation with a test program:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 \
  get_next_line.c get_next_line_utils.c main.c -o gnl
./gnl
```

For the bonus implementation, replace the mandatory source and utility files with their `_bonus` counterparts.

## What this project explores

- Incremental reads using `read()`.
- Persistent state between function calls.
- Buffer management and string assembly.
- File descriptor handling, including multiple descriptors in the bonus version.
- End-of-file and read-error handling.

The repository includes small input files for local testing. No automated test suite is configured at the repository root.
