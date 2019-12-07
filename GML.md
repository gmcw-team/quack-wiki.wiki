The typical usage for quack is as follows:

# Once per game
At the start of the game, load the story:
```
global.quack_data = quack_load("<name of exported dialogue>.jz")
```

# Once per story/character
When a story is initialized, this might be once a game for something like a Visual Novel, or it might be once per loaded NPC for an RPG, the quack state should be initialized. The Quack state contains everything quack needs to launch a dialogue, including the story data (loaded above), and adapter.

This is typically an instance variable
```
quack_state = quack_state_new(global.quack_data, "<story name>", quack_adapter_fc);
```

# Any time a dialogue should be triggered
When dialogue should be triggered, the following code should be run, using the state created above
```
quack_start_conversation(quack_state)
```
It is expected that the adapter will handle updating the next passage inside quack_state so that the next time the dialogue is triggered, it will load the appropriate passage.

# Cleaning up state
State should be cleanend up, typically in a CleanUp event
```
quack_state_cleanup(quack_state)
```
# Cleaning up the game
The loadde quack data should be cleaned up, typically at the end of the game.
```
quack_unload(global.quack_data);
```
