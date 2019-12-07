**Syntax**
```
newline
```
**Aliases:** endl, nwl

**Description**

Issues a newline literal. This is the equivalent of using a `say` command with a string literal containing a single newline character.

Because whitespace is ignored, `newline` commands can ba added onto the end of `say` commands for convenience. The following three examples produce the same output
```
say "hello"
newline
say "world!"
```
```
say "hello" endl
"world!"
```
```
say "hello" newline "world!"
```