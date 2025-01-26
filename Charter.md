Welcome to the special-octo-robot wiki!

This page is to keep tabs on features, and fixes planned for the future. It would also be used to maintain any ideas under dev.

## Issues
- Deadline format mismatch in jira --sync

## Feature

### Writing more testcases
Currently, all the tests for the application layer are covered. But there should be more testcases covering other layers. I am not sure how we approach this. Maybe we sit together and do this one as it's boring and doing it alone we might miss few essential testcases.
Before the next major release, we should probably do that.

### Centering on a task
Why: First of all we don't want tasks with the same name. We can do this for the root level tasks, but then on the further levels, tasks can have the same task name. Meaning, root task A and root task B can both have the same child task C. But root task A cannot have 2 task Cs. 
This is essential because we are searching on the basis of task names, and if two tasks have the same names, we would be only be able to modify the first one. Secondly, if we include the subtasks of all tasks, then subtasks having the same will cause the same problem. So we can't show subtasks of all tasks together. Thirdly, when working with a huge ass tree, it'll be difficult to navigate through the whole tree again and again. Instead it'll be easier if the progress in the tree is saved. 

Now this is one of the bigger changes I am excited for, kuddos to @garima for helping me brainstorm this one. 
The plan here is to let users sit on a task just like they do in a directory and let them move on one step lower or upper using some commands. Also allow them to move back to the root task with a single command. We will have to maintain where the user sits for each table in the config file or alternatively, we can reset to the root whenever a user switches which also makes sufficient sense. I think we can move forward with the second method as its simpler and if required we can increment to the first one later on. 

# Phase 2 - Current
* Unlike how we always release features ( complete feature all at once ), this time I am planning to release features for this chunk by chunk. First let's simply release a basic session feature. 
* User should be able to select any task and begin a session on it. He can also directly begin a session and give it a name when it is marked completed, when the session is completed a task will automatically be added to the completed tasks with the respective session name. * When user inspects a session, they should be able to view distribution of time spent on each application used during the work. 
* A session flag will be added to the properties of each task. 
* User can view completed sessions through the task itself. 
* single task can have multiple sessions.

That's the starter of features we'll provide, now I'd be working on the linux end of it. @garima you are tasked with documenting all this. 
For linux, we need to mention that this will be supported on linux distros supporting x11 window manager. 

For macOS, the release will depend on @devesh 
