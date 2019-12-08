**Syntax**
```
quack_state_cleanup(quack_state)
```

_quack_state_: The quack state ds_map to clean up

Returns: n/a

**Description**

This function cleans up the quack state map. As ds_maps are used for the quack state, it must be cleaned up when no longer used to prevent a memory leak.