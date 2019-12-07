The typical usage for Quack in a GameMaker project is:

# Loading Quack Data (once per game)
At the start of the game, load the story:
```
global.quack_data = quack_load("<name of exported dialogue>.jz")
```

# Initializing Quack State (once per story/character)
When a story is initialized, this might be once a game for something like a Visual Novel, or it might be once per loaded NPC for an RPG, the quack state should be initialized. The Quack state contains everything quack needs to launch a dialogue, including the story data (loaded above), and adapter.

This is typically an instance variable
```
quack_state = quack_state_new(global.quack_data, "<story name>", quack_adapter_fc);
```
By default, the quack state will use the "default" passage of the story.

# Getting the passage (for game saves)
When saving a game, it's usually desirable to save the current passage that the story is on. The passage can be pulled out of the state using:
```
var passage = quack_state_get_passage(quack_state)
```
This string should be saved alongside other save data.

# Setting the passage (for game loads)
When restoring a save game, it is desired to set the current passage back to the one stored in the savefile. The passage can be set in the state using:
```
quack_state_set_passage(quack_state, passage)
```

# Triggering a dialogue
When dialogue should be triggered, the following code should be run, using the state created above
```
quack_start_conversation(quack_state)
```
It is expected that the adapter will handle updating the next passage inside quack_state so that the next time the dialogue is triggered, it will load the appropriate passage.

# Cleaning up Quack State (when destroying the character)
State should be cleanend up if the instance that holds the quack state needs to be unloaded, for example when changing rooms.  This is typically done in a CleanUp event
```
quack_state_cleanup(quack_state)
```

# Cleaning up Quack Data (when exiting the game)
The loaded quack data should be cleaned up. This is typically done at the end of the game, or when exiting back to a main menu.
```
quack_unload(global.quack_data);
```
