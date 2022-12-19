<div align="center">

# UFBC | The Compiler

```
The compiler is the second most important module of Unsafe 4 Bit (UFB).
It compiles `.ufb` files into the compiled `.ufbb` binary file.
Without the compiler, the optimizer would never exist.
And this would be the slowest language ever.
```

</div>

---

## Usage

```shell
ufb -c [ -flags ] [ file ]
```

---

## Flags

- "-v" -> Display semantic version tag
- "-h" -> Display help links and sources
- "-c" -> Compile one of the provided files
- "-l" -> Display license notice (GPL v3)

---

- "--unoptimized" -> Don't optimize when compiling

---

## Examples

```shell
ufb -pnv
ufb -p
ufb -m
ufb -nvp
ufb -pnhv
ufb -mn
ufb -c ../test/UFB/Main.ufb
ufb -c --unoptimized ../test/UFB/Main.ufb
```
