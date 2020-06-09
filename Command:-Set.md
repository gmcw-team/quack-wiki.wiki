**Syntax**
```
set <value:variable> = <value>
```

**Description**

The `set` command can be used to set variables. Global variables, ds_maps, ds_lists, ds_grid, and arrays are supported as the variable to be set. The value can be any value, including function calls.

```
set num = 1
set foo[? "abc"] = "def"
set bar[# 1, 9] = xyz()
set global.val = undefined
```

**Implementation**
Internally the `set` command implements `variable_instance_set()` to set variables
Internally the `set` command implements `script_execute(asset_get_index())` to execute functions
