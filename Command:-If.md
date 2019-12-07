**Syntax**
```
if <condition> {
  <commands>
}
```
```
if <condition> {
  <commands>
}
else {
  <commands>
}
```
```
if <condition> {
  <commands>
}
else if <condition> {
  <commands>
}
else {
  <commands>
}
```

**Description**

An If block allows conditional execution of commands. `if`, `else if` and `else` are all supported. Brace position is not important, and alternative whitespace conventions may be used.

The following equality/inequalities are supported: `==`, `<=` `<`, `>`, `>=`, `!=`. E.g.

```
if health > 10 {
  say "'tis but a scratch"
}
else if health > 5 {
  say "'Just a flesh wound"
}
else if health > 3 {
  say "I'm invincible!"
}
else {
  say "Alright, we'll call it a draw"
}
```

In addition, the equality/inequality can be ommitted and a single value tested for truthiness.

```
if current_quest[? "done"] {
  say "You've found my child!"
}
```