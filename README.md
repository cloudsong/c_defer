# c_defer — defer and scope guards for C

A header-only C library that brings Go-style `defer` and scope guards
(`scope_exit`) to C, implemented with GCC nested functions, statement
expressions, and `cleanup` attributes. No runtime, no dependencies — just
drop the headers into your project.

## Features

- `scope_exit` — run statements when the current scope exits, including on
  early `return`.
- `defer` — Go-style deferred calls, executed in LIFO order just before the
  enclosing function returns.
- Value capture — `scope_exit1` / `defer1` capture an expression's value into
  the closure, so the resource is released even if the original variable is
  reassigned or nulled afterwards.

## Quick start

Copy `c_defer.h` and `c_scopeguard.h` into your project and include them:

```c
#include "c_defer.h"
#include "c_scopeguard.h"
```

### scope_exit

```c
scope_exit({
    printf("scope exit!\n");
});

char *str = strdup("1234567890");
// capture str into the closure; free() still runs even if str is reassigned
scope_exit1(str, free(str));
str = NULL;
```

### defer

```c
defer_init(1024, NULL); // set up a defer stack (1024 entries) on the stack

defer({
    // external variables are accessible by reference here
    printf("defer is called!\n");
});

char *buf = malloc(100);
defer1(buf, {
    // buf is captured as a closure-local variable
    free(buf);
});
buf = NULL;
```

See `test1.c` for a runnable example:

```sh
gcc -std=gnu11 -Wall -Wextra -o test1 test1.c
./test1
# or simply:
make
```

## Requirements

This implementation relies on GCC extensions, so it needs GCC (Clang does
not support nested functions):

- nested functions
- statement expressions
- `cleanup` attributes

Compile with a GNU dialect, e.g. `-std=gnu11`. It is not portable to strict
ISO C compilers such as MSVC.

## Limitations

- `defer` uses a fixed-size stack allocated by `defer_init(size, ...)`; size
  it for the maximum number of deferred calls in the function.
- Nested functions are a GCC extension: the generated closures live on the
  stack and must not escape their scope.

## License

MIT — see [LICENSE](LICENSE).
