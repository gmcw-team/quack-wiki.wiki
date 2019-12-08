To get your dialogue into a game, you can either export it as a file that can be included with your game project. Or publish it, making the game available to be fetched over the internet by your game project.

# Exporting
The Online Editor can export all the stories and passages of a game in either the compressed `.jz` format, or the raw `.json` format.

The JZ format is a much smaller file than the JSON format, but may not work on all platforms. It is the recommended format except for HTML5 where JSON should be used instead.

Include the JZ or JSON file in your GameMaker project's **Included Files**. Then, use the filename with the `quack_load()` function.

# Publishing
When publishing, as with exporting, the game can be published as either `.jz` format, or the raw `.json` format.

Once published, the Online Editor will reveal a URL where the game file can be loaded from. This URL can be hard-coded into the game and used in the future. Re-publishing will update the game file but will not change this URL.

For an example of how to implement live loading in GML, see the demos.

