<div align="center">

# UFB | The Compiler

```
The compiler is the second most important module of Unsafe 4 Bit (UFB).
It compiles `.ufb` files into compiled `.ufbb` binary files.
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
- "-c" -> Compile one of the provided files
- "-l" -> Display license notice (GPL v3)

---

## Examples

```shell
ufb -v
ufb -l
ufb -vl
ufb -c ../test/UFB/Main.ufb
ufb -cvl ../test/UFB/Main.ufb
```
