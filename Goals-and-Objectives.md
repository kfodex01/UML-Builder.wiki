The only goal of the capstone program was to provide a method to easily validate the programmer’s code and to verify that the code performed the way it was intended. The capstone program provides an alternative to traditional validation methods, insuring the accuracy and timeliness of the results. The capstone program achieves this goal by accomplishing several objectives:

* the program has an edit mode which allows the user to create and change a UML flow chart
* the program has a stepping mode to allow the user to logically flow through the UML flow chart once it is complete
* the program has a method for storing entered values for future use
* the program has a way for the user to edit values that were previously entered
* the program links values together in a logical string
* the program allows the user to create multiple paths to different following values
* the program allows the user to delete values
* the program allows the user to save and load data to and from a file

The first objective was that the program had to contain an edit mode. This mode allows the user to freely create and edit a UML flow chart. Unless the user has previously saved UML data, the user would always use this mode first. This objective was met early on in the project. Originally, this mode was only some dummy text. The edit mode evolved throughout the project as each objective was met.

The second objective was that the capstone program needed a stepping mode. This mode is used to step through the UML flow chart created in the edit mode. This is the process the user executes to verify the functionality of their code. This objective was also met early in the project. Like the edit mode objective, the stepping mode was only some dummy text when this objective was met. It was not until the completion of the sixth objective, which allows for multiple paths, that this mode was finalized.

The third objective was that the capstone program had to be able to take user entered values and store them for later use. When the programmer later executes the stepping mode of the program, these values are sent back to the programmer. These values are used to let the programmer know what step is currently being executed and what tasks should currently be under way. This objective was easily reached through the creation of getter and setter methods.

The fourth objective was that the capstone program had to allow the user to edit entered values should the need arise. This is another function of the edit mode. Without this, the programmer would be required to enter values correctly on the first try. This objective was reached at near the same time as the previous objective. It was only necessary to create the menu options which would allow the user to do this.

The fifth objective was that the capstone program had to link these values together in a logical string. This string is created and edited within the edit mode. This string tells the stepping mode which value will be the next for display. Completing this objective started the meat of the overall project. This is when the overall logic of the linked lists that serve as the basis for the program’s functionality was developed.

The sixth objective was to allow for multiple paths from the current value to different following values. These junctures allow the user to make multiple choice decisions as to which step to continue with. This objective was key. It is this decision path process that creates the greatest confusion while trying to troubleshoot and while trying to validate a process. Without achieving this objective, the programmer is left with a strictly linear process, which is not difficult to model or test. It was therefore imperative that the capstone program meet this objective. Once this objective was completed, the stepping mode had reached its final state.

The seventh objective was to allow the user to delete values if necessary. Creating a UML diagram can be a messy process. With the capstone program, the user is not forced to start over if a value entered previously turns out to not actually be part of the process being mapped. Once this objective was reached, the edit mode was in its final state.

The eighth objective was to create the ability to save and load the UML created during the edit mode process. Because the UML necessary to map a process can be quite large, the capstone program has the capability to store this information for later retrieval. Once this objective was reached, the capstone program was complete.