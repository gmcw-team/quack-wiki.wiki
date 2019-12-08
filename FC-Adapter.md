The FC adapter allows Quack to drive FC's Dialogue System. It contains code to translate Quack's output into what FC's Dialogue System needs to display dialogue.  Several `pragma` commands can be used to control FC's Dialogue System output

# Speaker
In FC's Dialogue System, the array `mySpeaker` is used to control which instance is the "speaker". These instances contain instance variables such as display name, sprite, animations, and voice. Quack automatically handles FC Dialogue System arrays, and setting a speaker pragma will cause a new dialogue "page" to be created using the provided instance as the new speaker.  For example, in Quack:

```
pragma "speaker" inst_speaker_joebob
say "Why hello there!"

pragma "speaker" inst_speaker_billybob
say "Hi Joe!"
```
This is equivalent of passing to FC Dialogue (in GML):
```
myText = ["Why hello there!", "Hi Joe!"]
mySpeaker = [inst_speaker_joebob, inst_speaker_billybob]
```

This will set the speaker to the instance held inside instance variable `inst_speaker_joebob`. Due to limitations of FC's Dialogue System, the speaker must be an instance (not an object), and so must be spawend into the room beforehand.

# Emotion, Speed, Color, and Effects
FC's Dialogue system uses several arrays `myEmotion`, `myTextSpeed`, `myTextCol`, and `myEffects` to set various appearances for the text and the speaker sprite. Pragmas are provided to control these values. The FC Dialogue System arrays will be automatically generated based non these pragmas.

For example, in Quack, the following:
```
pragma "emotion" 1
pragma "speed" 0.5
pragma "effects" 3
say "Hello "

pragma "effects" 0
pragma "speed" 0.9
say "World"
```
Is the equivalent of passing to FC Dialogue (in GML):
```
myText = ["Hello World"];
myTextSpeed = [[1, 0.5, 7, 0.9]];
myEffects = [[1, 3, 1, 0]];
myEmotion = [1];
```

# Active
Quack runs one `quack_start_conversation()` per passage. However, a dialogue session may span multiple passages, ending only at pre-determined points in the dialogue. For example, a player may trigger a conversation with an NPC, and the conversation could span multiple passages and text selections before the conversation ends and the player can move around the map again.

To achieve this, it is common to, once the player manually triggers a conversation with an NPC, simply try to re-run `quack_start_conversation()` every step until an end of a conversation is found in the dialogue. The end of a conversation can be marked using `pragma "active" false`.

For example, the following can be put into a step event in GML:
```
if (quack_state_get(quack_state, "active") == true) {
	quack_start_conversation(quack_state)
}
```

Because the adapter will automatically set the state value "active" to `true` when the first conversation runs, this code will begin trying to re-trigger the conversation every step. However, because quack_start_conversation internally checks for the adapter's QUACK.can_create guard, it will be blocked from creating a new dialogue until the current one closes. Once closed (which will happen when the user hits the end of a passage or if there are selectable options, once an option is selected, setting the next passage), a new dialogue is triggered using whatever passage is set to be run.

Inside the quack dialogue, the following can be placed whenever it is desirable for the dialogue system to exit until next triggered:

```
pragma "active" false
```

# Preprocessor and Puppetmaster
A preprocessor script can be provided that will receive the quack state just before FC `create_dialogue()` is called. The preprocessor can be used to additionally process state or FC artefacts, such as for spawning speaker instances.

Similarly, a puppetmaster script can be provided that will run just after FC `create_dialogue()`, and is passed the FC `create_dialogue()` return value and the preprocessor script return value. The puppetmaster can be used to hook into FC dialogue system to do other tasks relating to the dialogue.

For example, the puppetmaster script may spawn an instance that reads FC dialogue's internal page and character count variables, and trigger other animations not tied to the dialogue system, allowing some light cutscene work to be defined in Quack.