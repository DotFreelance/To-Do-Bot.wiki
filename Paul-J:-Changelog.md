###February 19, 2016
- Renamed ‘value’ in TaskListItem ( and interface ListItem ) to TaskDescription to
provide a more comprehensive name over the placeholder that was previously chosen. Associated methods were also updated.
- Added the ‘service’ package.
- Added a new class, TaskListDBHelper, which handles the SQLite connection.
- Added a pass-through for a Context class from the Task List Activity.
- Added a new class, TaskListContract, which contains the TaskListSchema for the SQL schema for a Task Item.
- Added a method to the TaskListActivity called “initList()” that begins the initialization of the TaskList from the database and tying the TaskList to the ListView via an Adaptor.
- Modified TaskListManager to handle addTask() and initFromDB()
- Modified TaskListItem to handle all necessary values for a TaskListItem per contract
- Modified TaskListItem to take in construction a reference to the ListManager and the TaskListDBHelper in order to perform necessary functions such as:
	- reference the TaskListManager’s category
	- make DB write and read calls for updates to the items. This may be removed if not necessary in the future.
- Refactored TaskList to extend ArrayList in order to better interface with the TaskList -> ListView Adapter
	- Note: The ArrayList that is being extended contains TaskListItems, and so should show as such in the type identifier
- Added a new class, TaskListItemAdapter, which adapts the TaskListItems to the ListView
- Added a new design file, task_list_footer.xml, which will contain the + button so that it’s accessible when the list gets large
- Added android:windowSoftInputMode="adjustPan" to the AndroidManifest to make the ListView pan up when the keyboard opens
- Changed the method named editTaskDescription to setTaskDescription to follow standard practice getter/setters.
- Modified the setTaskDescription to update the database with the new description.
- Added calls in TaskListItemAdapter’s getView to handle focusing and the keyboard when a new item is created and updated.
- Removed the counter from TaskListManager

###March 4th, 2016
- Changed the plus and delete png files to have transparency as background.
- Added an icon for the app.
- Added currentFocus property to TaskListItemAdapter to track the focus of our user.
	- This is because the Adapter redraws the list frequently.
	- This also came with a getter and setter.
- Refactored updateTaskItemDescription to use the currentPosition value instead of the convoluted method of getting the item index.
- Added extra checks to TaskListItemAdapter to handle weird focus issues.
- Modified the init list SQL to not add checked items to the list.
- Refactored and modified the check method on TaskListItem.
- Refactored the onClick event for checkboxes… the design pattern I provided to BaileyBox wasn’t great.

###March 12th, 2016
- Added a column ‘priority’ for task priority persistence.
- Added support structure for a priority property in TaskListItem
- Added appropriate database accessors for TaskListItem add and TaskListManager init

###March 13th, 2016
- Modified Lam’s DeleteTask onClick handler to use the provided currentPosition value instead of creating a value through a convoluted method… again the design pattern I provided to Lam wasn’t great.
- Modified each of the priority images: none, medium and high to have transparent backgrounds.
- Modified the drop down menu to have a more attractive background colour.
- Removed the Add Alarm Time EditText box for now - we just don’t want to have the elements there for this iteration.
- Fixed the bug **Deleting task while trying to edit text causes program crash**