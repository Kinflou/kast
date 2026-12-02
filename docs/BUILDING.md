# Building

The prefered method of building Kast is via Nix


## Building the Bootstrap compiler (OCaml)

NOTE: The building steps for this bootstra[] are equal for all operative systems.

First make sure you have the dependencies installed which you can check in the
[Dependencies section](./DEPENDENCIES.md) for your platform.


Then clone the bootstrap:
```
git clone -b bootstrap-ocaml https://github.com/kast-lang/kast kast-bootstrap/
```

Change directory into it:
`cd bootrap-ocaml`

Then build it:

```sh
opam init --bare -y
opam switch create kast ocaml-base-compiler.5.4.0
opam install --switch=kast -- -y dune
opam exec --switch=kast -- dune build kast.opam
opam install --switch=kast -y . --deps-only
opam exec --switch=kast -- dune build -p kast
```


## Building the Self-hosted compiler (Kast)

### Linux

Clone the kast bootstrap:

`git clone --recursive -b self-host https://github/kast-lang/kast`

Change directory into it:
`cd kast-bootstrap/`

Setup the environment variables:

```sh
KAST_PATH=/path/to/kast-bootstrap
KAST_BIN=/path/to/kast-bootstrap/
CFLAGS="-g -03 -I$HOME/.local/include -L$HOME/.local/lib -lbacktrack -lunwind -lffi -lm"

just build

```

Then you can test if the compiler is working by running an example:
```sh
KAST_PATH=(pwd)/kast_path ./kast_path ./target/kast.exe run examples/hello
```


### Windows

First make sure you have the dependencies installed which you can check in the
[Dependencies section](./DEPENDENCIES.md) for your platform.


Then clone the bootstrap:
```cmd
git clone --recursive -b self-host https://github/kast-lang/kast kast-bootstrap/
```

Change directory into it:
```cmd
cd kast-bootstrap/
```

Then build it:

```cmd
$env:KAST_PATH = "$CWD\kast-bootstrap\"
$bootstrap-ocaml = "$env:KAST_PATH\_build\install\default\bin\kast.exe"

$vcp = "C:\vcpkg\installed\x64-mingw-static"
$env:CC = gcc'
$env:CFLAGS = '-O2 -I$vcp\include -L$vcp\lib -lffi -ldl -lm"

mkdir target
& $bootstrap-ocaml compile --target c --output target\kast.c src\cli\_main.kds
& $bootstrap-ocaml cc target\kast.c -o target\kast.exe

$env:KAST_PATH = "C:\src\kast\kast_path"
```

Then you can test if the compiler is working by running an example:
```cmd
.\target\kast.exe run examples\hello.ks
```
