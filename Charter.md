Welcome to the special-octo-robot wiki!

This page is to keep tabs on features, and fixes planned for the future. It would also be used to maintain any ideas under dev.

## Issues
- Deadline format mismatch in jira --sync

## Feature

# Phase 2 - Current
* Unlike how we always release features ( complete feature all at once ), this time I am planning to release features for this chunk by chunk. First let's simply release a basic session feature. 
* User should be able to select any task and begin a session on it. He can also directly begin a session and give it a name when it is marked completed, when the session is completed a task will automatically be added to the completed tasks with the respective session name. * When user inspects a session, they should be able to view distribution of time spent on each application used during the work. 
* A session flag will be added to the properties of each task. 
* User can view completed sessions through the task itself. 
* single task can have multiple sessions.

That's the starter of features we'll provide, now I'd be working on the linux end of it. @garima you are tasked with documenting all this. 
For linux, we need to mention that this will be supported on linux distros supporting x11 window manager. 

For macOS, the release will depend on @devesh 
