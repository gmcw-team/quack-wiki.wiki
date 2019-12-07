**Syntax**
```
option <value> <value>
opt <value> <value>
```

**Description**

Creates a user-selectable option. Each option is structured as `option <label> <passage>` and provides the text label (displayed to the user), and the target passage (name of the passage to go to when being selected). Either text label or target passage can be any value type, including string literals, variables, or the return of functions.

Option commands can be placed inside If blocks to create conditional branching stories. E.g.

```
option "Continue" "passage_123"

option generate_label() "passage_xyz"

if variable == true {
  option global.passagenames[? "xyz"] "passage_secret"
}
```
