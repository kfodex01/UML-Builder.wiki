During the planning phase, it was important not only to list objectives, but also provide a good framework for achieving them. To make sure that the project adhered to proper object-oriented design, a class diagram was created. The final class diagram is in the figure below.

![Class Diagram](https://github.com/kfodex01/UML-Builder/blob/master/Class%20Diagram.jpg)

While most of the classes map to several objectives, the Menu and MainMenu classes do not map to any objective. Since this program is largely menu driven, and erroneous user input is a major cause of bugs, it was decided during the planning phase to make the creation of and return from menus the responsibility of a single class. This decision contributed to the success of the overall program.

The capstone program had a number of deliverables to mark the progress of the project. Each deliverable was verified using a checklist created during the planning process. The project deliverables are in the table below.

![Development Table](https://github.com/kfodex01/UML-Builder/blob/master/Development%20Table.jpg)

The Edit Mode deliverable marked the completion of the bare-bones-menu system for the proposed project. This mode is similar to the stepping mode, in that it steps through any created values, called nodes, in a similar fashion. This mode uses that stepping feature to keep track of which node is currently the active node.

A few changes were made to the original plan upon implementation. First, since the original plan only allows the user to navigate downstream, another menu option was added to allow the user to change the current node to the starting node. This allows the user to move back to the start without exiting the edit mode.

The second change that was implemented was changing the “delete node” option to “delete next node.” It was decided that allowing the user to delete the node they were currently in was problematic. Besides, the user needed to have the ability to unlink nodes from each other in case an error was made. This solution kills two birds with one stone.

The third and final change implemented was to add a “Make Node Linkable” menu option. This way, when the user chooses to link to an existing node, they are presented with a small list of nodes they have marked linkable. The original plan was to have a potentially much larger list of all nodes.

Another change that was considered was adding a menu option to bookmark nodes. The idea was to give the user the ability to freely navigate to a node other than the starting node. This change was ultimately rejected as it was considered too robust for the task at hand. This change may be implemented in a future version of the capstone program.

The Value Storage deliverable involved the planning and development of the data object, which is used to store the values entered by the user. Each value is stored in its own data object. When the data object is created, a default value is stored in its text attribute.

In the original plan, these data objects would contain unique identifiers to be used by later deliverables for linking existing nodes. The idea was that when a user wished to link to an existing node, they would be presented with a list of all nodes. During implementation, this idea was discarded. The reason for this is because it was thought that with large UML diagrams the complete list of all nodes would be overwhelming. The idea of making a node linkable was implemented instead. This way, the identifier used for each node is the node’s reference, which is already unique.

The Value Editing deliverable added the additional functions to the edit mode of the program. These functions allowed the user to change the value stored in the data object. The edit mode only allows changes to be made to the active node.

The UML Path deliverable added additional information to the data object. Each data object stores a reference to the next data object in the chain. Additional coding was added to the edit mode to allow the user to navigate to the next node. For this deliverable, the movement between nodes is strictly linear.

This is the point where the project started to run off the rails a bit. Because these nodes would contain multiple possibilities in the future, a HashMap was used instead of a simple Node reference. Since there did not seem to be any need for storing the keys for this map, several operations were needed to get the values out of the HashMap. With all the different operations necessary to pull these values without keys, a lot of code was written before any testing occurred. The result was a nested cluster of errors that took some time to troubleshoot. To overcome this, several print statements were added, to list the value of objects as they navigated through the different conversions. It took some time, but the code was ultimately fixed.

The Decision Trees deliverable added the ability to make multiple choice decisions as to which node to navigate to next. The edit mode was modified to present a multiple choice menu whenever a decision tree was detected. This was also the point where linkable node logic was implemented.

For this deliverable, the only change to the original plan involved allowing the user to make a node linkable, and giving the user a list of those nodes when they request to link an existing node. As stated previously, it seemed to be a better idea to try to limit the length of this list by only including nodes the user has chosen. In retrospect, it probably would have been a good idea to include the ability to undo making a node linkable as well.

The Value Deletion deliverable added the ability to delete a node from the current node’s "next node" list. Originally, the idea was to allow for the deletion of the current node. This idea was changed when it became clear that there needed to be some way for the user to delete a link to a next node. It is important to note that the methods created for this purpose do not actually delete nodes; they simply dereference them. This distinction is important, since this approach makes it impossible to create null-pointer-exception issues.

The Stepping Mode deliverable added a simplified version of the edit mode. The only option available in this node is to proceed to the next node. When more than one node can be navigated to, the user is presented with a menu with a list of conditions which lead to the next nodes in the chain.

During the implementation of this deliverable, it was quickly discovered that this objective was written out of order. Instead of being the second deliverable, this objective should have been the seventh. As such, the original code had no functionality whatsoever. It was not until much later that this mode was fully implemented and this objective reached.

The Save/Load UML deliverable added the ability to save and load previously entered node information. This information is stored in a simple text file. It can then be retrieved using another menu action.

Once this last deliverable was completed, the controlling process was complete. After the last bit of programming was complete, it became clear that this was more of a beginning project idea rather than a full version. There are other things that could be implemented into this project that were not. One of these things would be allowing for the bookmarking of nodes, so that a user could more easily jump between different areas of the UML while editing. Another idea would be to allow for the use of persistent data objects that could track the values of user defined variables as the user runs through the code.