**Syntax**
```
quack_state_get(quack_state, key)
```

_quack_state_: The quack state ds_map to get from
_key_: The name of the state value to get

Returns: _varies_

**Description**

This function is used to get state values from the quack state. Internally, quack state is a ds_map, so this function is a wrapper around a simple ds_map access.