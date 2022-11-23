<div align="center">

# UFB | The Interpreter

```
The interpreter is the most important module of Unsafe 4 Bit (UFB).
It interprets `.ufbb` files and runs all the magic you coded.
Without the interpreter, the language would never exist.
And you would never be able to read this at all.
```

</div>

---

## Usage

```shell
java -jar UFB.jar [ -flags ] [ file ]
```

---

## Flags

- "-p" -> Performance measurement flag -> milliseconds
- "-n" -> Accurately use the "-p" flag -> nanoseconds
- "-m" -> Time all commands being run
- "-v" -> Display semantic version tag
- "-h" -> Display help links and sources
- "-l" -> Display license notice (GPL v3)

---

(WARNING: NOT RECOMMENDED!):
- "-b" -> Activate backwards/forwards compatibility
	- Ignore/Skip unrecognized command
		- Only skips one byte
		- "Might" be a major issue, for you

---

## Examples

```shell
java UFB -pnv
java UFB -p
java UFB -m
java UFB -nvp
java UFB -pnhv
java UFB -mn
java UFB -b ../test/UFB/Main.ufbb
```
