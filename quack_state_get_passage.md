**Syntax**
```
quack_state_get_passage(quack_state)
```

_quack_state_: The quack state ds_map to get the passage from

Returns: the current passage name as a string

**Description**

This function is used to fetch the "passage" value from the quack state, it's equivalent to `quack_state_get(quack_state, "passage")`. This value in the quack state represents what the next passage that will be loaded when `quack_start_conversation(quack_state)` is run.