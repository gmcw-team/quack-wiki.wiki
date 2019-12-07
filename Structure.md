Quack is structured as follows: game > stories > passages.

# Game
Each project/game is split into Stories. A game can have a single story, or multiple stories.

For example a Visual Novel may use only a single story that contains a large branching dialogue tree. While an RPG may contain a separate story per character/NPC.

# Story
A Story is a self-contained collection of passages. The passages in each Story can link to other passages in the Story, but cannot be linked across Stories.

A Story must contain a passage marked as the "default" passage. This is the passage that Quack will load by default unless commanded to load a different passage (when loading an existing game for example), and is typically used for the first passage in a story that the player will interact with.

# Passage
Each Passage consists of Quack commands that can generate text to display, run functions, evaluate variables and conditions, and generate user-selectable options that can lead to other passages. Smart story branching can be achieved by putting Options inside If blocks.

Use the Online Editor to create games, stories, and passages.