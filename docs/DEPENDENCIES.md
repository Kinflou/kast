# Dependencies

To build either the OCaml Bootstrap compiler or Kast compiler, the following dependencies are needed:


## Requirements

The following libraries are necessary:
`git`
`just`
`unzip`
`gcc`
`make`
`opam`
`patch`
`bublewrap`
`libunwind-devel`
`libffi-devel`
`libbacktrace`


## Linux

## Nix

`nix.flake` provides all the dependencies in it so it will installed them when ran.


### Fedora

You can install the dependencies by doing:

```sh
sudo dnf install git just unzip gcc make patch bublewrap libunwind-devel libffi-devel
```

`libbacktrace` is not available in DNF so you can build and install from source:

```sh
git clone --depth 1 https://github.com/ianlancetaylor/libbacktrace
cd libbacktrace
./configure --prefix=$HOME/.local --enable-shared=no --with-pic

make -j8
make install
```


## Windows

For windows you will need first to get some dependencies via a package manager like winget
and the rest in VCPkg

### Winget

```psh
winget install Git.Git Ocaml.opan Casy,Just BrechtSander.WinLibs.POSIX.URCT
```

### VCPkg

```cmd
git clone https:/github.com/microsoft/vcpkg C:\vcpkg
C:\vcpkg\bootstrap-vcpkg.bat
C:\vcpkg\vcpkg install libffi:x64-mingw-static dlfcn-win32:x64-mingw-static
```



