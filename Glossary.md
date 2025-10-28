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

There are two class functions

`pressButton(self)`: this function checks the state the buttons are in (whether they are toggled on or not), updates the arrow icon to reflect the toggle,
                     and plays the animation to smoothly resize the box to show or hide content.


`   @QtCore.pyqtSlot()
    def pressButton(self):
        checked = self.toggleButton.isChecked()
        self.toggleButton.setArrowType(
            QtCore.Qt.DownArrow if not checked else QtCore.Qt.RightArrow
        )
        self.toggleAnimation.setDirection(
            QtCore.QAbstractAnimation.Forward
            if not checked
            else QtCore.QAbstractAnimation.Backward
        )
        self.toggleAnimation.start()`