**Syntax**
```
quack_state_new(quack_data, story_name, adapter)
```

_quack_data_: The quack game data to use

_story_name_: The name of the story in the quack game data to use

_adapter_: The adapter script resource

Returns: a quack state ds_map

**Description**

This function is used to create a quack state which contains all the internal values needed for quack. It is set up initially with the quack game data, story name, and adapter tbo use, and subsequently can be used to store and retrieve values relevant to parsing, as well as getting and setting the next passage name.

Typically, one quack_state is used per story. For example:

```
quack_state = quack_state_new(global.quack_data, "Main Story", quack_adapter_fc);
quack_state_set_passage(quack_state, "intro");
```

Quack state is a ds_map, so should be celaned up using `quack_state_cleanup()`