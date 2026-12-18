{:title "Install"
 :layout :page
 :page-index 1
 :navbar? true
 :description "Install Beerlang — download a release for macOS or Linux, or build from source."}

## Installing Beerlang

### Download a release

Beerlang **v0.1.0** is out. Download a tarball from the
[releases page](https://github.com/nvlass/beerlang/releases/tag/v0.1.0):

| Platform | Tarball | `beer.ffi` |
|----------|---------|------------|
| macOS 11+, Apple silicon | `beerlang-0.1.0-darwin-arm64.tar.gz` | yes |
| Linux x86_64, glibc 2.35+ | `beerlang-0.1.0-linux-x86_64-cffi.tar.gz` | yes |
| Linux arm64, glibc 2.35+ | `beerlang-0.1.0-linux-arm64-cffi.tar.gz` | yes |
| any Linux x86_64 (static musl) | `beerlang-0.1.0-linux-x86_64-static.tar.gz` | no |
| any Linux arm64 (static musl) | `beerlang-0.1.0-linux-arm64-static.tar.gz` | no |

`SHA256SUMS` on the same page lists the checksums. Unpack the tarball and put
its `bin/` on your `PATH`:

```bash
tar xzf beerlang-0.1.0-linux-x86_64-static.tar.gz
export PATH="$PWD/beerlang-0.1.0-linux-x86_64-static/bin:$PATH"
beerlang --version
```

The unpacked directory can live anywhere: `beerlang` finds its standard
library next to itself, so there is nothing else to set up.

On macOS a downloaded binary is quarantined and Gatekeeper refuses to run it.
Clear the flag once after unpacking:

```bash
xattr -dr com.apple.quarantine beerlang-0.1.0-darwin-arm64
```

Intel Macs have no release build; build from source there.

### Build from source

You need a C compiler (GCC or Clang) and `make`. Optional:
[libffi](https://github.com/libffi/libffi) for `beer.ffi`, and
[rlwrap](https://github.com/hanslub42/rlwrap) for line editing in the REPL.

```bash
git clone https://github.com/nvlass/beerlang.git
cd beerlang
make            # or: make CFFI=1 to include beer.ffi
make test       # unit tests + smoke tests
```

This produces `bin/beerlang`. `make repl` starts the REPL.

### make install

```bash
make install                      # installs to /usr/local
make install PREFIX=$HOME/.local  # custom prefix
```

This places:

- `$PREFIX/bin/beerlang` — the REPL, script runner and project tool
- `$PREFIX/bin/beer` — a symlink to `beerlang` (`beer new`, `beer run`, `beer build`, `beer ubertar`)
- `$PREFIX/share/beerlang/lib/` — the standard library

Like a release tarball, the installed tree can be moved anywhere.

### Library path

`BEERPATH` is an optional colon-separated list of directories searched for
libraries before the bundled one. A `.tar` file in any of them works as a
library bundle: its `.beer` files are available to `require`.

```bash
export BEERPATH=/path/to/libs:/other/libs
```

### Verifying the install

```
$ beerlang --version
beerlang 0.1.0 (darwin arm64; net shell crypto aot)

$ beerlang
Beerlang v0.1.0
Type (exit) to quit

user:1> (+ 1 2)
3
user:2> (defn greet [n] (str "Hello, " n "!"))
#<fn greet>
user:3> (greet "world")
"Hello, world!"
user:4> (exit)
Goodbye!
```

`--version` lists the compiled-in features (`cffi` in builds with `beer.ffi`).
`*beerlang-version*` holds the version as a map.

### Running things

```bash
beerlang                           # REPL
beerlang script.beer               # run a file
beerlang -e '(println "hello")'    # evaluate an expression
beer new myapp && cd myapp && beer run
beer build                         # package the project as myapp.tar
beer ubertar                       # ... with its dependencies, as myapp-standalone.tar
beer run myapp.tar                 # run a package by its beer.edn :main
```
