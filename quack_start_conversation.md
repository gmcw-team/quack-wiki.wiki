**Syntax**
```
quack_start_conversation(quack_state)
```

_quack_state_: The quack state ds_map to execute

Returns: n/a

**Description**

This function is used to trigger the parsing and display of dialogue. The quack state passed in as the first argument contains which passage should be loaded, so should be set beforehand if desired.

Internally, quack_start_conversation will check the adapter's `QUACK.can_create` guard before beginning parsing of the dialogue, and may return immediately if the adapter blocks parsing.