**Syntax**
```
return
```
**Aliases:** ret, rtn

**Description**

Return ends parsing of the current passage. Any strings or options produced is kept. If the passage was called using `import`, then parsing returns to the passage that called the `import` command.

Quack cannot return values when using `return`