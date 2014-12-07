#Test cases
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

###Input:

####Cases and expected results:

##Test case #3
###Related requirements: 

###Input:

####Cases and expected results:

##Test case #4
###Related requirements: 

###Input:

####Cases and expected results:

##Test case #5
###Related requirements: 

###Input:

####Cases and expected results: