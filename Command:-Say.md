**Syntax**
```
say <value>
```

**Description**

The `say` command can be used to command the dialogue system to show strings, variables, or the return value of functions. Only one value can be used with each say command. Use multiple say commands to catenate values together.

```
say "Hello "
say player_name
say ", how are you doing "
say get_time_greeting()
say "?"
```

If `player_name` was a variable containing the string "Meseta", and the GML script `get_time_greeting` were to return "this evening", then the above example would have produced the string "Hello Meseta, how are you doing this evening?" as a dialogue.

As per usual, `say` commands don't need to be separated by newlines, and could be written as follows for the same result
```
say "Hello " say player_name say ", how are you doing " say get_time_greeting() say "?"
```