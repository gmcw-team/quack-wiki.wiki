Quack is a dialogue tree system, it deals with editing dialogue, and connecting dialogue together using user-selectable options, or logic. Quack does not deal with displaying dialogue in the game. Instead, Quack uses Adapters (actually a script resource) to pass on the parsed dialogue and options to a dialogue display system.

Quack comes with an officially supported adapter for FC's Dialogue System, but additional adapters can be written to allow Quack to use other dialogue systems.

# How do Adapters work?
Adapters are a single script file that is passed to `quack_state_new()` which will configure quack to use the adapter for all subsequent dialogue displays. It is possible to use multiple different adapters in a single game, just instantiate the quack state (using `quack_state_new()` with a different adapter).

The adapter script is called by Quack's internal functions during parsing of the dialogue tree, and it is up to the adapter script to dispatch these calls to a dialogue display system.

# Adapter Actions

The first argument passed to the adapter is always the "Action". Its value is one of the `QUACK` enums.

The second argument passed to the adapter is (if needed) always the "State" ds_map.

Subsequent arguments vary depending on the action. The following is a list of "Actions"

## QUACK.can_create
This is a creation guard, and is dispatched by Quack before dialogue is parsed. If the adapter returns `true`, then the creation is allowed. If the adapter returns `false`, then dialogue is not parsed.

This can be used to prevent dialogue from being started if an existing dialogue window is open. For example, FC's Dialogue adapter uses the following code, thus preventing any additional dialogue from being parsed if a textbox is open.
```
if (instance_exists(obj_textbox)) {
  return false;
}
return true;
```

## QUACK.create
This is triggered at the start of dialogue parsing. This is used to initialize any state that the dialogue system needs during parsing. The `state` ds_map passed in argument[1] can be used to store any internal state, as this ds_map will be available on subsequent actions.

For example, FC's dialogue adapter initializes the 13 arrays that are used by FC's dialogue system during this action.

## QUACK.say
This is triggered when the dialogue encounters a `say` command. The parsed string is passed as argument[2]. This string may contain newline characters, which the adapter must handle appropriately.

Any variables, or function calls are already evaluated by the time this action is triggered, thus argument[2] should always be the value literal to be displayed (though there is no guarantee that it is a string).

## QUACK.newpage
This is triggered when the dialogue encounters a `newpage` command. It is up to the adapter how to handle paging

## QUACK.option
This is triggered when the dialogue encounters an `option` command. The option label is passed as argument[2] and the passage name is passed as argument[3].  As with the above, these arguments are already evaluated and should be value literals.

It is up to the adapter to display these options to the user, and collect the selected passage as the next passage to trigger. Once the user makes a selection, the adapter (or user code) should update the `state` with the next passage to be parsed. This can be done using the `quack_state_set_passage()` script.

## QUACK.pragma
This is triggered when the dialogue encounters a `pragma` command. The purpose of the `pragma` command is to control any dialogue display system-specific features, such as speaker name, sprite, or text effects. It is up to the Adapter to handle these commands

## QUACK.finally
This is triggered when the dialogue parsing is completed. For "atomic" dialogue display systems (where all of the passage must be fully parsed before being displayed), this is where the dialogue system should be spawned or dispalyed.

## QUACK.is_atomic
Reserved for future use