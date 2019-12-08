**Syntax**
```
quack_unload(quack_data)
```

_quack_data_: The quack game data ds_map to clean up

Returns: n/a

**Description**

This function cleans up the quack game data. As ds_maps are used for the quack game data, it must be cleaned up when no longer used to prevent a memory leak.