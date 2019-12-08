**Syntax**
```
quack_load(filename)
```

_filename_: The filename or path of the file that quack should load data from

Returns: A ds_map that contains all quack data

**Description**

This function should be used to load quack data at the start of the game. The path provided can point to an Inculded File resource, or a temporary file created by `http_get_file()`. This is usually done at the start of the game, for example:
```
global.quack_data = quack_load("dialogue.jz");
```

The returned ds_map should be cleaned up when the data is no longer needed, this can be done using `quack_unload()`