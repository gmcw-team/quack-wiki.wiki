The Online Editor can export all the stories and passages of a game in either the compressed .jz format, or the raw .json format.  The GML component can read either. .js is a much smaller file, but may not work on all platforms.

One exported from the Online Editor, the game can be included in the GameMaker project's Included Files.

Once added into Included Files, the data can be loaded using the `quack_load()` function.