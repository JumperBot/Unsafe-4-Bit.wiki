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
java -jar UFB.jar -c [ -flags ] [ file ]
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
java UFB -pnv
java UFB -p
java UFB -m
java UFB -nvp
java UFB -pnhv
java UFB -mn
java UFB -c ../test/UFB/Main.ufb
java UFB -c --unoptimized ../test/UFB/Main.ufb
```
