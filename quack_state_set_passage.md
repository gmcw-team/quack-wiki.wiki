**Syntax**
```
quack_state_set_passage(quack_state, passage)
```

_quack_state_: The quack state ds_map to set the passage in

_passage_: The passage name to set

Returns: n/a

**Description**

This function is used to set the "passage" value in the quack state, which will set what the next passage that will be used when `quack_start_conversation(quack_state)` is run.