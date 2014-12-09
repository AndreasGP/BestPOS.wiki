#Task 1
https://docs.google.com/spreadsheets/d/10cUKRaXIqcncnOBIXoXMhrWWi7TnEwrIpsco0w8xYtI/edit#gid=0

#Task 2
##Test case #1
###Related requirements: 
Items should be able to be removed from a bill by pressing a X button and edited by double tapping on the item.

When an item is about to be removed from an order, a modal window should ask the user for confirmation to make sure it was intentional.

###Input: Clicking/tapping on the item list of a bill.

####Cases and expected results:

`Case: User clicks/taps once anywhere except the X area of any item on the item list.
Excepted result: Nothing happens.`

`Case: User clicks/taps once on the X area on an item in the item list.
Expected result: A modal window opens asking for confirmation to determine if the item listed should really be removed.`

`Case: User multi-taps simultaneously on multiple X buttons of different items in the item list.
Expected result: A modal windows opens asking for confirmation to determine if the given items listed should really be removed.`

`Case: User double clicks/taps on an item anywhere except the X area of the item on the item list.
Expected result: A modal window opens offering options to change the item properties.`

`Case: User accidentally double clicks/taps on the X area of the item on the item list.
Expected result: Item properties change modal window is opened, remove item modal window is not opened.`

`Case: User accidentally double multi-taps simultaneously on X area of 1 item and non-X area of another item.
Expected result: Item properties change modal window is opened for all the tapped items, remove item modal window is not opened.`

##Test case #2
###Related requirements: 
When waiters create a bill, they should be able to choose a table to be attached to the bill.

###Input: User clicks/taps on a view that shows the restaurant layout.

####Cases and expected results:
`Case: User misclicks/taps and does not touch any tables. 
Expected result: Nothing happens.`

`Case: User clicks/taps on a table that has not been marked reserved or in use.
Expected result: The table is selected and software progresses to the next screen.`

`Case: User clicks/taps on a table that has been reserved.
Expected result: A modal window alerts the user that the table has been reserved for time interval X to Y.`

`Case: User clicks/taps on a table that is already in use by another active bill. 
Expected result: A modal window alerts the user that the table is already marked in use by another bill and offers the choice to view that bill.`

`Case: User clicks/taps on a button 'Do not attach bill to table'. 
Expected result: No table is attached to the bill and software progresses to the next screen.`

##Test case #3
###Related requirements: 
Head waiters should have a view to create employee timetables. It should work like a weekly table, where employees can be dragged to an open shift.

###Input: User attempts to create a new employee timetable.

####Cases and expected results:
`Case: User drags an employee from a list of employees to an open slot in the time table.
Expected result: The shift is assigned to the employee and the slot is filled.`

`Case: User drags an employee from a list of employees to a slot in the time table with someone there already.
Expected result: A modal window alerts the user that this shift already has an assignee and asks if the user wants to change the assignee.`

`Case: User drags an employee box away from the shift table.
Expected result: The shift is set unassigned and and slot is opened.`

`Case: User drags an employee box in timetable to change the start/end time of the shift.
Expected result: The employee box is put to the right place and the time of the shift changes.`

`Case: User clicks on an employee box on the shift table.
Expected result: Employee details are shown in a modal window.`

##Test case #4
###Related requirements: 
Administrators should be able to give users special permissions to access certain pages, it should work by simply ticking a checkbox at an employee profile.

###Input: User changes employee permissions

####Cases and expected results:
`Case: User checks a checkbox that hasn't been checked.
Expected result: Checkbox is set checked.`

`Case: User checks a checkbox that has already been checked.
Expected result: Checkbox is set unchecked`

`Case: User tries to close the page without pressing the save button.
Expected result: Modal window asks if you want to leave without saving changes.`

`Case: User presses save button.
Expected result: Changes are applied to the employee database records.`

`Case: User presses cancel button.
Expected result: None of the changes are applied.`

##Test case #5
###Related requirements: 
Waiters should be able to mark a meal delivered once it has been taken to a table.

###Input: User marks a set of items as delivered on a bill

####Cases and expected results:
`Case: User long-taps/hold-clicks on an item on a bill which are in 'ordered' status.
Expected result: Item is marked as delivered and user is notified with a message.`

`Case: User multi-long-taps on multiple items on a bill which are in 'ordered' status.
Expected result: Items are marked as delivered and user is notified with a message.`

`Case: User long-taps/hold-clicks on an item on a bill that has been marked as delivered.
Expected result: Modal window asks you if you want to revert the changes.`

#Task 3
###Usability requirements:
`Requirement: The system should support multiple languages.  
Testing: Checking that each window is in selected language. Also checking with native speakers to make sure everything is correct.`

`Requirement: The waiter's interface should be simple and very fast to use since they are very busy.  
Testing: Measuring time it takes to complete different tasks while simulating busy day work. "Very fast" means that using the interface a simple order should not take more than 10 seconds to make and complex order no more than 30 seconds to make.`

###Performance requirements:
`Requirement: The system should run on both Windows and Linux.  
Testing: We create multiple virtual machines with different specs and versions of Windows and Linux. Then try to install the system on each VM and check that all of the systems functionalities work properly.`

`Requirement: If the software crashes, it should be easily and quickly rebootable.  
Testing: Rebooting the system large number of times and measure the average reboot time. Quick reboot would be 15 seconds for local restart and 1 minute for global restart (databases + global servers).`
