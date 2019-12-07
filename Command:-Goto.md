**Syntax**
```
goto <value>
```

**Aliases:** gto

**Description**

Goto switches parsing to another passage. It is similar to the `import` command, but does not return to the original calling passage. Goto is often used in passages that don't produce any output but instead set variables or rout to other passages.

```
if quest_done {
  goto "passage_done"
}
else if quest_started {
  goto "passage_started"
}
```