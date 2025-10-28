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

This class uses the solution found in [text](https://stackoverflow.com/questions/52615115/how-to-create-collapsible-box-in-pyqt)