<div align="center">

# UFB | The Interpreter

```
The interpreter is the most important module of Unsafe 4 Bit (UFB).
It interprets `.ufbb` files and runs all the magic in your code.
```

</div>

---

## Usage

```shell
ufb [ -flags ] [ file ]
```

---

## Flags

- "-p" -> Performance measurement flag -> milliseconds
- "-n" -> Accurately use the "-p" flag -> nanoseconds
- "-m" -> Time all commands being run
- "-v" -> Display semantic version tag
- "-l" -> Display license notice (GPL v3)

---

## Examples

```shell
ufb -pnv ../test/UFB/Main.ufbb
ufb -p ../test/UFB/Main.ufbb
ufb -m ../test/UFB/Main.ufbb
ufb -nvp ../test/UFB/Main.ufbb
ufb -pnv ../test/UFB/Main.ufbb
ufb -mn ../test/UFB/Main.ufbb
ufb ../test/UFB/Main.ufbb
```
