**COMPLETED**: 

## Jira

For Jira, there can be a few changes. The first one is the task name because it's confusing to only see the ticket ID. The challenge we will face here is that if the task name changes, we will lose track of the task. To address this, we'll need to use regex while searching through tasks. Additionally, I'm not sure if we should remove issues that no longer exist, but we probably don't need to worry about it. Issues rarely get deleted, and the user can handle those.

---

### Update

#### Jira

For Jira, there can be a few changes. The first one is the task name because it's confusing to only see the ticket ID. The challenge we will face here is that if the task name changes, we will lose track of the task. To address this, we'll need to use regex while searching through tasks. Additionally, I'm not sure if we should remove issues that no longer exist, but we probably don't need to worry about it. Issues rarely get deleted, and the user can handle those.

---

### Unicode Support

Earlier, the Unicode support boolean was stored in the config file whenever it was created. The issue with this approach is that users may be using different terminals that may or may not have Unicode support. Therefore, it's better to check for Unicode support every time a command is run. 

To do this, we simply check if the value of `sys.stdout.encoding == "utf-8"`.

---

### Tree

We already have a solution that creates filled block trees using PrettyPrintTree. The next task is to expand this to support both `.txt` and `.json` formats. In the case of JSON format, the dictionary cannot be created with the existing logic of PrettyPrintTree. Additionally, an issue arises with `.txt` files, as they cannot capture the filled blocks. Therefore, the only solution is to stick to Unicode characters by using the tree provided by the `rich` library for `.txt` files and use PrettyPrintTrees for everything else.

The issue here is that, from experience, some users might prefer the basic view provided by `rich`, as it is lighter on the eyes and 

---

### Task Listing

I have deviated from the original plan to maintain task level ( similar to how we navigate in terminals using cd ), as even though it allowed us to keep tasks unique on the same level and allowed user to navigate the tree instead of searching through a suggestion list that could often result into an undesired result, the navigation/search was extremely inefficient. So I pivoted to complete navigation instead of search. We now list root level tasks and allow user to navigate them using arrow keys, the user can also access tasks on different levels using arrow keys. This is quicker and allows user to see and pick from the tasks instead of having to remember the task. 

### Devcord Phase 2 ( sessions )

Phase 2 completed for linux
