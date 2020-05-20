## Time Tasker
### Main
```
FormManager - Handles loading and closing the form
ITimeTaskerForm - Interface, implementing Tasks getter property
Program - Begins the application by creating the TasksForm
```
### Forms
``` 
CalenderForm - N/A (Needs to be implemented)
TaskCreateForm - Create task popup, has an input for the message and create button
TaskEditForm - Edit task popup, has input to modify the message, save changes and delete task
TasksForm - Manages implementing tasks into the main screen. (View its separate section)
UserSettingsForm - N/A (Needs to be implemented)
Task Controler Designer - Deals with labels for the form
```

### TaskForm
```
tasks - property - (TaskControl type)
btnAdd_Click - (o, e => create task)
AddTask - Adds the task to the tasks property
CalculateTaskLocations - Ensures tasks have a gap between each other. Draws for each task in the tasks list
OrderTasks - N/A (Needs to be implemented)
Tasks_CollectionChanges - OrderTasks and CalculateTaskLocations, automatically draws and orders tasks as required 
CreateOutsidePoint - Draws task outside of drawable location (Used for Unit Testing)
```

### Resources
```
ButtonHamMenu - Hamburger navigational menu button png format
ButtonPlus - Adding button png format
```

## Unit Testing
```
Test_Add_Tasks (Tests tasks can be added, won't leave the screen, automatically adapts to the screen)
Test_Remove_Tasks (Tests removing tasks and modifying the text of a task)
```