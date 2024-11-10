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

_Update:_

Final Solution:
The tasks appear in a pretty_tree format by default whenever there are any subtasks. You can use a pretty_tree or a rich tree by setting the configuration using `devcord --init pretty-tree` False/True. When saving output to a file or displaying it in plain text, the rich tree is used. The package for prettyPrintTree was very flexible so I used the Tree class provided by rich for both rich and pretty-print tree, removing the need for a wrapper. For JSON though I had to write the same logic separately as it was not feasible to have support for in the tree function. 

### Multiple Tables  
 The need for multiple tables arises as integration such as Jira can completely clutter a table and ruin all the work you did to maintain your task list. Also, it's not a bad feature to have, if some of your tasks are completely independent of others you can separate them. This also increases the speed of querying and editing an indexed db. 

### Additional DB
Another one of my ideas was to create an archive db to move completed tasks to, as they are rarely edited. Just that we'd have to modify the queries to include data from two separate DBs. Shouldn't be an issue as the completed tasks should always appear at the bottom of any listing. So we can simply merge the tasks from the two DBs. NOTE: Currently this is not how completed tasks are shown. 

### Writing more testcases
Currently, all the tests for the application layer are covered. But there should be more testcases covering other layers. I am not sure how we approach this. Maybe we sit together and do this one as it's boring and doing it alone we might miss few essential testcases.
Before the next major release, we should probably do that.

### Centering on a task
Why: First of all we don't want tasks with the same name. We can do this for the root level tasks, but then on the further levels, tasks can have the same task name. Meaning, root task A and root task B can both have the same child task C. But root task A cannot have 2 task Cs. 
This is essential because we are searching on the basis of task names, and if two tasks have the same names, we would be only be able to modify the first one. Secondly, if we include the subtasks of all tasks, then subtasks having the same will cause the same problem. So we can't show subtasks of all tasks together. Thirdly, when working with a huge ass tree, it'll be difficult to navigate through the whole tree again and again. Instead it'll be easier if the progress in the tree is saved. 

Now this is one of the bigger changes I am excited for, kuddos to @garima for helping me brainstorm this one. 
The plan here is to let users sit on a task just like they do in a directory and let them move on one step lower or upper using some commands. Also allow them to move back to the root task with a single command. We will have to maintain where the user sits for each table in the config file or alternatively, we can reset to the root whenever a user switches which also makes sufficient sense. I think we can move forward with the second method as its simpler and if required we can increment to the first one later on. 

### Jira

For Jira there can be a few changes, The first one of em all has to be the task name because it is confusing af to just see the ticket ID. The challenge we will face here is that if the task name changes, we will lose the task. For that, we'll have to use regex while searching through tasks. Also, I am not sure if we remove the issues that no longer exist, but we should probably not worry about it, issues rarely get deleted and the user can worry about them. 

Okay, that's all for now folks. We should be nearing completion of phase 1. But the way ideas keep on popping idk if we'll ever move on to phase 2. I guess we'll have to toughen and cut additional changes so that we can finally move on to the original purpose of devcord.

_Update_

### Unicode support
Earlier Unicode support boolean was stored in the config file whenever it was created, the issue with this is users can be using any terminal that may or may not have unicode support. 
Therefore it's better to check for Unicode support every time a command is run. 
To do this, we simply checked if the value of sys.std.encoding == "utf-8". 

