**Syntax**
```
import <value>
```

**Aliases:** imp

**Description**

Import allows a passage running another passage inside it. This allows passages to be re-used in multiple places.  When the imported passage is completed parsing, control returns to the original calling passage. It is as if the contents of the other passage has been imported into the currently running one.

```
say "Here is your quest list:" endl
import "passage_quest_list"
say "That's a lot of quests!"
```

In the above example, the passage "passage_quest_list" will be parsed, and any `say` commands inside it will be output as if the contents of that passage had been copy/pasted into this one.


