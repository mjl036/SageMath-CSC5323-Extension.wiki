# Technical Documentation
Before discussing the class functions, there are a couple of things to talk about when it comes to the setup for tab.

The actual setup is quite long but follows the flow:

1.) Initialize glossary window, sets limit for the maximum amount of sets the user can input for the partition, and set up the partition portion of the tab. This includes setting up left and right layouts for the inputs of the partition buttons, button to add more boxes for user input.

2.) Create inputs for the user to perform set operations, dropdowns for the operations, and the button to evaluate them. The same with logical checks (i.e. subset and equality).

3.) Create labels for outputs of the set operations.

## Class functions.
Note: I needed significant help from generative AI (ChatGPT for advice and some code, Copilot for debugging) for functions related to adding and removing text boxes. (These functions are addTextBox, deleteTextBox, and clearLayout.)

### `addTextBox`
This function adds a text box for the partition button below the existing one upon pressing the "Add" button. The user can add up to 8 text boxes. When a text box is created, the text box will have a "Remove" button attached to it.

<img width="636" height="294" alt="image" src="https://github.com/user-attachments/assets/a2add813-a684-497f-93d4-2a9d4335af78" />


### `deleteTextBox`

This function deletes a text box from the layout. This function is called in the app when the "Remove" is pressed.

<img width="447" height="166" alt="image" src="https://github.com/user-attachments/assets/e9ba4397-8de3-4ad3-b046-d82492c0de9c" />

The loop at the end of this function renumbers the text boxes after removing a text box.

#### `clearLayout`

A helper function that deletes the widget in the layout that is called on in `deleteTextBox`

<img width="317" height="103" alt="image" src="https://github.com/user-attachments/assets/ae31e7d2-3102-4c5c-914d-3fee81cd5d62" />

### `parseSetInput`

Takes in user input for a set, for example "{1,2,3}" and converts it to a Sage set of the form Set(['1','2','3']).

<img width="553" height="93" alt="image" src="https://github.com/user-attachments/assets/98601534-5d5e-4a38-8ee3-89c9dd748da5" />


### `onCheckPartition`

This is the function that is called up on pressing the "Check Partition" button. It has several checks for if the text boxes are empty, invalid format for the sets.

If all criteria are met to actually check a partition, it sends a call to the `checkIfPartition` function (to be discussed shortly). It then shows a window saying whether the proposed partition is a partition or not.

<img width="580" height="552" alt="image" src="https://github.com/user-attachments/assets/0d94f093-c676-41af-a576-5cc72f5c9392" />


### 'checkIfPartition'

This function takes in a set X and a list of (potential) subsets of X. It then does all the mathematical checks that are specified by the definition of a partition to check if the (potential) subsets form a partition.

<img width="482" height="305" alt="image" src="https://github.com/user-attachments/assets/51119cff-c08e-4828-a24b-b610e0768f0b" />

### `performSetOperation`

This function takes in the operation from the dropdown after being called on by the button with "=" written on it. It then outputs the resultant set of the operation between the sets.

<img width="587" height="214" alt="image" src="https://github.com/user-attachments/assets/c9481e74-496a-4839-842e-f09c82172c9b" />


### `performLogicalOperation`

Very similarly functionality to `performSetOperation`, except it returns a boolean. This function is used to determine equality or containment of sets.

<img width="416" height="151" alt="image" src="https://github.com/user-attachments/assets/07d9b6d5-8bae-4560-9c08-e684cd5a8077" />

### `showGlossary`

This is the same function used in the other tabs. If the window has not been opened before, it creates a new instance of the window, otherwise it shows the window in the last state it was in.

<img width="440" height="137" alt="image" src="https://github.com/user-attachments/assets/1168f3b9-fc47-4d1e-b67d-879bbc21f116" />
