Welcome to the special-octo-robot wiki!

This page is to keep tabs on features, and fixes planned for the future. It would also be used to maintain any ideas under dev.

## Issues
- for Jira, add the title along with the key. for ex: REAL-45747: Resource Parent fix. Set character limit and escape the left-out string using ...
- Handle multiple tasks with the same name block addition in case of normal tasks, handle them in some way in case of subtasks.
- Remove the Unicode key from the config and make the check every time a command is run
- List weekly tasks is not functioning with Jira

## Feature
### Tree:

We already have a solution that creates filled block Trees using PrettyPrintTree. The next task is to expand this to be included in txt
and JSON formats. In the case of JSON format, the dictionary cannot be created with the existing logic of PrettyPrintTree. Also, an issue arises with txt files, as the text file cannot capture the filled blocks. Therefore, the only other solution would be to stick to Unicode characters by using the tree provided by rich for txt files and use PrettyPrint Trees for everything else.

The issue here is from experience, some people would want to stick to the basic view provided by rich as it is also lighter on the eyes as well as compute. To provide this support, we need to separate the tree logic and the type of tree used. Also provided the respective commands for configuring this.

My current idea is to use the tree provided by rich and map the required variable "value" from PrettyPrintTree to "label" from rich.
This way, the only thing that needs changing is the formatting of the node contents. We would also need to add a conditional for Json but that can be handled separately. 

### Multiple Tables  
 _TODO_