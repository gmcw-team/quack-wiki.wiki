The Online Editor can export all the stories and passages of a game in either the compressed `.jz` format, or the raw `.json` format.

The JZ format is a much smaller file than the JSON format, but may not work on all platforms. It is the recommended format except for HTML5 where JSON should be used instead.

Include the JZ or JSON file in your GameMaker project's **Included Files**. Then, use the filename with the `quack_load()` function.