# Glossary
The glossary is intended to give the application user direct access to a list of terminology and theorems.

## How to use
On either the Graph Theory or Linear Algebra tabs, click the button that says "Glossary". The glossary window will open separately from the app and will stay open as you navigate.

## Searching
To search for a specific term, click the search bar at the top o the window, then begin typing the term you would like to find.

Note: The search filter will not only find terms with the same name, but also find terms with the query in the term content.

Then click the button for the desired term to reveal the content for that term.

## Subjects
Depending on the tab the user is on, the glossary will reveal different content. For example, if the user is on the Graph Theory tab, then the glossary will display only Graph Theory definitions and theorems.

Note: No duplicate windows of the same subject can be created, but multiple windows from different subjects can be created.

# Technical Documentation

The glossary is in its own class (`glossary.py`), but utilizes a class for the content shown in the glossary window.

## CollapsibleBox

This class uses the solution found in [this stack overflow board](https://stackoverflow.com/questions/52615115/how-to-create-collapsible-box-in-pyqt). The modification made was adapting the solution into a class to be called on later as a widget in a different part of the app.

There are two class functions:

`pressButton(self)`: this function checks the state the buttons are in (whether they are toggled on or not), updates the arrow icon to reflect the toggle,
                     and plays the animation to smoothly resize the box to show or hide content.

<img width="537" height="243" alt="Screenshot 2025-10-27 201628" src="https://github.com/user-attachments/assets/5372d595-778d-4082-8a94-5daa4437cba3" />

`setContentLayout(self)`: wraps layout in a QWidget, sets the layout into a collapsible content area, measures the heights of the boxes when they are collapsed and expanded, and configures the animations.

The flow that this function has goes like so:

1.) Build the layout
2.) Place the layout inside the scroll area
3.) Measure heights of the boxes that can be collapsed
4.) Attach animations to the boxes

<img width="543" height="423" alt="Screenshot 2025-10-27 203345" src="https://github.com/user-attachments/assets/7ec455e2-6ba2-4e31-b054-22409765122d" />


The class itself then calls on these two functions as needed. Below will be the rest of the class that lies above the two class functions.

<img width="565" height="792" alt="Screenshot 2025-10-27 203652" src="https://github.com/user-attachments/assets/f92d4d8c-d96e-41df-a1ac-9d6dbb0308b7" />

## Glossary
`Glossary.py` is the focal point.

There is one class function:

`filterContentBoxes`: the function that handles the search functionality by filtering user input in the text box and showing the box that has title or content that has a string that contains a substring that is the query.


<img width="746" height="182" alt="Screenshot 2025-10-27 204235" src="https://github.com/user-attachments/assets/53d957bb-c351-4298-b4e2-cc8977dcb72b" />
