# Rattle compiler, prebuilt

A ready-to-run copy of the compiler for [Rattle](https://github.com/anthropics/rattle), Anthropic's
verified systems language. With it you can skip the step that builds the compiler from source.

This is an unofficial build. Rattle is made by Anthropic; this repository only packages it.

| | |
|---|---|
| System | 64-bit Linux (x86-64), one static file |
| Built from | [anthropics/rattle at 3237c14](https://github.com/anthropics/rattle/tree/3237c1496bb7566637d2bacf51c67d8c984d4e56), with its own `bootstrap.sh`, no changes |
| Size | 25.5 MB to download, 109 MB unpacked |

## Use it

The compiler works together with the standard library in the Rattle source, so get both, at the same revision:

```sh
git clone https://github.com/anthropics/rattle
git -C rattle checkout 3237c1496bb7566637d2bacf51c67d8c984d4e56

git clone https://github.com/Bndrwe/rattlecompiler
mkdir -p rattle/rattle/build
xz -dc rattlecompiler/compiler/rattle-linux-x86_64.xz > rattle/rattle/build/rattle
chmod +x rattle/rattle/build/rattle
rattle/rattle/build/rattle --help
```

To check the download:

```sh
cd rattlecompiler/compiler && sha256sum --ignore-missing -c SHA256SUMS
```

[Bob](https://github.com/bndrwe/bob), a 3D modeling and rendering engine, is built with this compiler.

## License

The files in `compiler/` are Rattle: Apache License 2.0, Copyright 2026 Anthropic PBC. See `compiler/LICENSE` and
`compiler/NOTICE`. `compiler/rattle-licenses.tar.gz` has the license and notice files of the third-party code in it.

The MIT license at the top of this repository covers only this README.
