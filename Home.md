<div align="center">

[![License Type Badge](https://img.shields.io/badge/license-GPL--3.0-blue?style=for-the-badge)]()
[![Version Tag  Badge](https://img.shields.io/github/v/release/JumperBot/Unsafe-4-Bit?color=green&style=for-the-badge)]()
[![Code Size    Badge](https://img.shields.io/github/languages/code-size/JumperBot/Unsafe-4-Bit?color=orange&style=for-the-badge)]()
[![Repo Size    Badge](https://img.shields.io/github/repo-size/JumperBot/Unsafe-4-Bit?color=red&style=for-the-badge)]()

---

[![Banner.png](https://github.com/JumperBot/Unsafe-4-Bit/blob/6ef49ec496f9fd6120c2088980c6aa754eb08c68/ShortenedBanner.png)]()

[![UFBDesc.apng](https://github.com/JumperBot/Unsafe-4-Bit/blob/6ef49ec496f9fd6120c2088980c6aa754eb08c68/UFBDesc.apng)]()
---

> Unsafe Four Bit / UFB / Unsafe-4-Bit is a fast-paced, compiled-interpreted, dynamically-typed, imperative-procedural programming language built on top of the Rust programming language.

---

UFB reminds you of its ***lower-level counterparts*** as you manage your ***"RAM"***.

The [256 items in memory](./Z-Others#Memory) is divided into two parts: ROM and non-ROM.

This ***"freedom"*** lets you ***"shoot yourself in the foot"***.

</div>

---

<div align="center">

# ➕ Installation ⬇️

Download the ***latest*** binary:

https://github.com/JumperBot/Unsafe-4-Bit/raw/master/build/ufb

Or clone the repository and get continous updates:

```bash
git clone https://github.com/JumperBot/Unsafe-4-Bit.git
```

</div>

---

```python
// This program creates an endless background of "Hello World"s.

/*
Write "Hello World" to memory index: 38
*/
wvar  38  "Hello World "
// Print the variable residing in memory index: 38
print 38
/* Jump to command no. 0
   if the values in memory indexes 0 and 0 are equal */
je    0  0  0
// Empty out memory index 38 to avoid memory leakage
nvar  38
```

