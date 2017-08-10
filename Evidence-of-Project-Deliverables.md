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