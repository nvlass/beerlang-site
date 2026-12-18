{:title "Embed & FFI"
 :layout :page
 :page-index 5
 :navbar? true
 :toc true
 :description "Embedding Beerlang in C applications via libbeerlang, and calling C libraries from Beerlang via beer.ffi."}

## Embedding Beerlang in C

`libbeerlang` is the Beerlang runtime as a static library: run Beerlang inside
any C program, call it from C, and expose C functions to it. The same runtime
runs in the browser (the REPL on the home page is WASM) and bare-metal in
[Beer/OS](https://github.com/nvlass/beeros).

### Build the library

```bash
git clone https://github.com/nvlass/beerlang.git
cd beerlang
make libbeerlang          # → build/libbeerlang.a
```

### Link your application

```bash
gcc -Ibeerlang/include myapp.c \
    -Lbeerlang/build -lbeerlang \
    -lm -lpthread -o myapp
```

### Minimal example

```c
#include <stdio.h>
#include "beer.h"

static BeerValue greet(BeerVM* vm, int argc, BeerValue* argv) {
    printf("Hello from C, %s!\n", beer_to_cstring(argv[0]));
    return beer_nil();
}

int main(void) {
    BeerState* B = beer_open();
    beer_register(B, "user", "greet", greet);       /* C function, callable from beerlang */
    beer_do_string(B, "(defn square [x] (* x x)) (greet \"world\")");

    BeerValue sq  = beer_lookup(B, "square");       /* beerlang function, callable from C */
    BeerValue arg = beer_int(7);
    BeerValue r   = beer_call(B, sq, 1, &arg);
    printf("%lld\n", (long long)beer_to_int(r));   /* 49 */

    beer_release(r);
    beer_release(sq);
    beer_close(B);
}
```

`examples/embed.c` in the repository is a complete example:

```bash
make embed          # → bin/embed
./bin/embed
```

### The API (`include/beer.h`)

**Lifecycle**

| Function | Description |
|----------|-------------|
| `BeerState* beer_open(void)` | Start the runtime: namespaces, natives, scheduler, `core.beer` |
| `void beer_close(BeerState* B)` | Shut it down |
| `void beer_add_load_path(B, path)` | Add a library directory (like `BEERPATH`) |

**Running code**

| Function | Description |
|----------|-------------|
| `int beer_do_string(B, src)` | Run every form in `src`; 0 on success, 1 on error |
| `int beer_do_file(B, path)` | Same for a file |
| `BeerValue beer_eval_expr(B, expr)` | Evaluate one expression and return its value |
| `BeerValue beer_lookup(B, "ns/name")` | A var's value (unqualified: `beer.core`, then `user`) |
| `BeerValue beer_call(B, fn, argc, argv)` | Call a Beerlang function |
| `void beer_register(B, ns, name, fn)` | Expose a C function `BeerValue fn(BeerVM*, int, BeerValue*)` |
| `void beer_run(B)` | Run spawned tasks to completion (`beer_do_*` already does) |
| `const char* beer_error(B)` / `beer_clear_error(B)` | The last error message |
| `void beer_vm_error(vm, msg)` | Throw a catchable error from a native |

**Values**

- Constructors: `beer_int`, `beer_float`, `beer_bool`, `beer_nil`, `beer_string`,
  `beer_keyword`, `beer_symbol`
- Predicates: `beer_is_nil`, `beer_is_int`, `beer_is_float`, `beer_is_bool`,
  `beer_is_string`, `beer_is_keyword`, `beer_is_symbol`, `beer_is_map`,
  `beer_is_vec`, `beer_is_list`
- Accessors: `beer_to_int`, `beer_to_double`, `beer_to_bool`, `beer_to_cstring`,
  `beer_length`, `beer_nth`, `beer_get`

Values are reference counted. A value returned to you (`beer_eval_expr`,
`beer_lookup`, `beer_call`, `beer_string`, ...) is yours: `beer_release` it
when done, `beer_retain` to keep a borrowed one. Numbers, booleans, nil,
keywords and symbols need neither.

### Building the runtime into your own build

`beerlang.mk` lists the runtime's sources and flags, so you can compile them
as part of your project instead of linking `libbeerlang.a`. The host
`Makefile`, the WASM build and embedders all include it:

```make
BEER_ROOT     := path/to/beerlang
BEER_PLATFORM := none
include $(BEER_ROOT)/beerlang.mk

SRCS   += $(BEER_SRCS) $(BEER_VENDOR_SRCS)
CFLAGS += $(BEER_CFLAGS)
```

| Switch | Values | Default | Selects |
|--------|--------|---------|---------|
| `BEER_PLATFORM` | `posix`, `none`, `embedder` | `posix` | `posix`: kqueue/epoll I/O. `none`: no fd readiness (WASM, bare metal). `embedder`: your own `reactor.h` (e.g. tasks waiting for IRQs) |
| `BEER_NET` | `1`/`0` | `1` on posix | `beer.tcp`, `beer.udp` |
| `BEER_SHELL` | `1`/`0` | `1` on posix | `beer.shell` |
| `BEER_CRYPTO` | `1`/`0` | `1` | `beer.crypto` (SHA-256, HMAC, random bytes) |
| `BEER_AOT` | `1`/`0` | `1` | `.beerc` bytecode files |
| `BEER_CFFI` | `1`/`0` | `0` | `beer.ffi` (link libffi yourself) |

A switched-off feature is simply not registered; no stubs needed. The host
build takes the same switches (`make BEER_NET=0`).

The runtime offers hooks instead of patches: `beer.core/*fs*` routes `slurp`,
`spit`, `load` and `require` through your own file system,
`vm_request_interrupt()` stops the running task (safe from a signal or IRQ
handler), `docs_register` gives your natives docstrings and arglists, and
`binding` of `*ns*`/`*in*`/`*out*` runs several REPL sessions in one image.
[`docs/EMBEDDING.md`](https://github.com/nvlass/beerlang/blob/main/docs/EMBEDDING.md)
covers them all.

---

## Calling C from Beerlang (CFFI)

`beer.ffi` lets Beerlang scripts call arbitrary C functions in shared libraries
at runtime, using [libffi](https://github.com/libffi/libffi) for ABI handling.

### Enable at build time

The macOS and `-cffi` Linux [release builds](/install/) include `beer.ffi`
(`beerlang --version` lists `cffi`). From source:

```bash
make CFFI=1           # links -lffi, registers beer.ffi namespace
make CFFI=1 install
```

Without `CFFI=1` the binary has no libffi dependency — `beer.ffi` simply
won't be registered.

### Quick example: calling `sqrt` from libm

```clojure
(ns myscript
  (:require [beer.ffi :as ffi]))

(def libm    (ffi/open "/usr/lib/libm.dylib"))   ; macOS path
(def sqrt-fn (ffi/sym  libm "sqrt"))

(ffi/call sqrt-fn [:double] :double [2.0])   ;=> 1.41421356...

(ffi/close libm)
```

### API reference

#### Library handles

| Function | Signature | Description |
|---|---|---|
| `ffi/open` | `(ffi/open path)` → cpointer | Load a shared library (`dlopen`) |
| `ffi/sym`  | `(ffi/sym handle name)` → cpointer | Look up a symbol (`dlsym`) |
| `ffi/close` | `(ffi/close handle)` → nil | Unload library (`dlclose`) |

#### Calling C functions

```clojure
(ffi/call fn-ptr arg-types ret-type args)
```

- **`fn-ptr`** — a `cpointer` returned by `ffi/sym`
- **`arg-types`** — vector of type keywords (see table below)
- **`ret-type`** — a single type keyword
- **`args`** — vector of Beerlang values, one per arg-type

#### Type keywords

| Keyword | C type | Notes |
|---|---|---|
| `:void` | `void` | Return type only |
| `:bool` | `int` (0/1) | Marshalled to/from `true`/`false` |
| `:int8` `:uint8` | `int8_t` / `uint8_t` | |
| `:int16` `:uint16` | `int16_t` / `uint16_t` | |
| `:int32` `:uint32` | `int32_t` / `uint32_t` | |
| `:int64` `:uint64` | `int64_t` / `uint64_t` | |
| `:float` | `float` | Boxed as Beerlang float (double precision) |
| `:double` | `double` | |
| `:pointer` | `void*` | Passed as/returned as `cpointer` or `nil` |
| `:string` | `char*` | Beerlang string → null-terminated copy for the call |

#### Memory management

```clojure
(def ptr (ffi/malloc 64))          ; allocate 64 zero-initialised bytes

(ffi/cset! ptr :int32  0  42)      ; write int32 at byte offset 0
(ffi/cset! ptr :double 8  3.14)    ; write double at byte offset 8

(ffi/cget  ptr :int32  0)          ;=> 42
(ffi/cget  ptr :double 8)          ;=> 3.14

(ffi/free ptr)                     ; release the memory
```

#### Predicates

```clojure
(ffi/cpointer? x)    ; true if x is a C pointer value
(ffi/cnull?    ptr)  ; true if ptr is nil or points to NULL
```

### Longer example: calling `snprintf`

```clojure
(ns fmt-demo
  (:require [beer.ffi :as ffi]))

(def libc     (ffi/open "libc.dylib"))
(def snprintf (ffi/sym  libc "snprintf"))

(def buf (ffi/malloc 64))

;; snprintf(buf, 64, "%d + %d = %d", 3, 4, 7)
(ffi/call snprintf
          [:pointer :uint64 :string :int32 :int32 :int32]
          :int32
          [buf 64 "%d + %d = %d" 3 4 7])

(println (ffi/cget buf :string 0))   ;=> "3 + 4 = 7"

(ffi/free buf)
(ffi/close libc)
```

### Higher-level macros

`beer.ffi` provides macros that make working with C libraries feel natural.
Require `beer.ffi` and use the qualified forms:

```clojure
(ns myscript
  (:require [beer.ffi :as ffi]))

;; Bind a C function by name
(ffi/def-cfn sqrt "m" "sqrt" [:double] :double)

(sqrt 2.0)   ;=> 1.41421...

;; Define a struct layout (sizes and offsets from beer-probe)
(ffi/def-cstruct Point {:size 16
                        :fields [{:name :x :type :double :offset 0}
                                 {:name :y :type :double :offset 8}]})

;; Generate getter/setter/alloc/size helpers
(ffi/def-cstruct-accessors Point)

(def p (point-alloc))     ; ffi/malloc'd, zeroed
(set-point-x! p 3.0)
(set-point-y! p 4.0)
(point-x p)   ;=> 3.0
(point-size)  ;=> 16
(ffi/free p)
```

### Binding files and `load-bindings`

For libraries you use regularly, generate a binding file once with `beer-probe`
and load it at the top of your script:

```bash
# Generate (run once per library / platform)
beer-probe my-lib-spec.beer bindings/mylib.beer
```

```clojure
(ns myscript
  (:require [beer.ffi :as ffi]))

;; Load all fns and structs from the binding file
(def mylib (read-string (slurp "bindings/mylib.beer")))
(ffi/load-bindings mylib)

;; Functions and struct accessors are now defined in the current namespace
```

The binding file is a plain beerlang data map with `:meta`, `:fns`, and
`:structs` (keyed by ABI string, e.g. `"x86_64-darwin"`), so it can contain
layouts for multiple platforms in one file.
