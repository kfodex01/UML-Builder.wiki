# Edit Mode Deliverable

The checklist for the Edit Mode deliverable was as follows:

* Lists the current step
* List conditions for next nodes (if more than one)
* Lists menu options for the following:
  * edit the current node
  * go to next node
  * add next node (creates a new node)
  * add an existing next node (links this node to an already existing node)
  * edit a condition (for decision trees)
  * delete node
  * exit edit mode

As the figure below shows, this deliverable ended up being a simple menu. The menu for the entire project is seen at the top. Before the menu, the current step and conditions for the next node print. The figure below does not have text for conditions, but an example further down does. The menu has options for all the checklist items plus the ability to make nodes linkable and to return to the start of the UML.

![Edit Mode](https://github.com/kfodex01/UML-Builder/blob/master/Edit%20Mode.jpg)

# Value Storage Deliverable

The Value Storage deliverable only involves code which is shown in the figure below. It is a data object which stores values for future use. It had the following checklist:

* create a data storage object (node) which can hold user data
* create a unique identifier for each node (this item was not implemented)

![Value Storage](https://github.com/kfodex01/UML-Builder/blob/master/Value%20Storage.jpg)

# Value Editing Deliverable

The checklist for the Value Editing deliverable was as follows:

* take user input to change a node’s text
* swap out the node’s text with the inputted text

As shown in the figure below, this operation is a simple use of getter and setter methods. The user is prompted for a new value, and the program stores it.

![Value Editing](https://github.com/kfodex01/UML-Builder/blob/master/Value%20Editing.jpg)

# UML Path Deliverable

The checklist for the UML Path deliverable was as follows:

* add a reference to a node for the next node in the chain
* allow the user to navigate to the next node

![UML Path](https://github.com/kfodex01/UML-Builder/blob/master/UML%20Path.jpg)

In the example above, the original node does not have a next node. The user is prompted if they would like to create one. In the example below, the current node has a next node. In the second case, the program simply navigates to the next node.

![UML Path 2](https://github.com/kfodex01/UML-Builder/blob/master/UML%20Path%202.jpg)

# Decision Trees Deliverable

The checklist for the Decision Trees deliverable was as follows:

* allow user to add more than one next node
* when more than one next node exists, prompt the user with conditional text when switching nodes
* when more than one next node exists, allow the user to edit conditional text
* allow the user to link to an existing node

In the following figure, Step One already has a next node. The user is prompted for the condition that will lead to this second path. Now that Step One has two next nodes, a list of conditions appears below the current step.

![Decision Tree](https://github.com/kfodex01/UML-Builder/blob/master/Decision%20Tree.jpg)

Now that Step One has multiple conditions, it is now possible to edit the conditions that lead to those nodes. The figure below shows the user changing the text of the default condition.

![Decision Tree 2](https://github.com/kfodex01/UML-Builder/blob/master/Decision%20Tree%202.jpg)

Since there are now multiple next nodes, the program will now ask the user about which node they wish to navigate to when selecting “Go to Next Node.” This is shown in the figure below.

![Decision Tree 3](https://github.com/kfodex01/UML-Builder/blob/master/Decision%20Tree%203.jpg)

The last task for this deliverable was to allow the user to link to an existing node. The first step in this process is to make a node linkable. This is shown in the figure below.

![Decision Tree 4](https://github.com/kfodex01/UML-Builder/blob/master/Decision%20Tree%204.jpg)

Now that this node is linkable, the user is able to navigate to another node and link the existing node. This is shown in the figure below.

![Decision Tree 5](https://github.com/kfodex01/UML-Builder/blob/master/Decision%20Tree%205.jpg)

Now that the user has linked this node to the existing node, they can navigate directly to the node they linked. This is shown in the figure below.

![Decision Tree 6](https://github.com/kfodex01/UML-Builder/blob/master/Decision%20Tree%206.jpg)

# Value Deletion Deliverable

The checklist for the Value Deletion deliverable was as follows:

* Allow the user to remove a node from the node chain

In the figure below, the user deletes one of the next nodes. Since the current node no longer has two next nodes, the program no longer prints a list of conditions.

![Value Deletion](https://github.com/kfodex01/UML-Builder/blob/master/Value%20Deletion.jpg)

To demonstrate that this node is no longer linked to, the figure below shows the user navigating to the only next node available.

![Value Deletion 2](https://github.com/kfodex01/UML-Builder/blob/master/Value%20Deletion%202.jpg)

# Stepping Mode Deliverable

The checklist for the Stepping Mode deliverable was as follows:

* Lists the current step
* If there is no next node, alert the user that the stepping mode is complete and will exit
* If there is one next node, ask the user to hit any key to continue
* If there are multiple next nodes, present a menu to the user populated with node conditions to allow the user to choose how to proceed

To demonstrate the stepping mode, UML for how to make a sandwich was loaded into the program. As the figure below demonstrates, the program prints the current step. If there is only one next node, it asks the user to hit any key to continue. If there are multiple next nodes, the user is given a menu with choices for the next node. If there are no next nodes, the user is notified that an end has been reached.

![Stepping Mode](https://github.com/kfodex01/UML-Builder/blob/master/Stepping%20Mode.jpg)

# Save/Load UML Deliverable

The checklist for the Save/Load UML deliverable is as follows:

* Allow the user to save UML information to a text file
* Allow the user to load UML information from a text file

When the user wishes to save, they simply go back to the main menu and choose the “Save UML to File” option this is shown in the figure below.

![Save UML](https://github.com/kfodex01/UML-Builder/blob/master/Save%20UML.jpg)

The program saves the UML in a text file. In the figure below, the sandwich UML was saved. This was the result.

![Save UML 2](https://github.com/kfodex01/UML-Builder/blob/master/Save%20UML%202.jpg)

The final component of this program was to have the ability to load UML from a text file. This is demonstrated in the figure below.

![Load UML](https://github.com/kfodex01/UML-Builder/blob/master/load.jpg)