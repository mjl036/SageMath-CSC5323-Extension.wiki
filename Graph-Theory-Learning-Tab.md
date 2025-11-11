# Overview
This tab's frame work is set up very similarly to the graph theory calculator tab (see that wiki page for details)
# The Inputs
Rather than buttons that simply display the answer like the Graph Theory Calculator Tab, this tab has inputs for each calculation for the user to input their answer and check it against the correct answer for the graph created by their input vertices and edges. For degrees and density, these are text boxes. For planar, hamiltonian, and eulerian, these are drop down selects with Yes or No created using QComboBox(). Once a variable is initialized using QComboBox, items can be added using variable_name.addItems("item 1","item 2","Item 3") etc. For each calculation, there is a check button that runs the check functions that compare the inputs against the actual sage math calculations
## Quiz Me Buttons
This tab also has the capability to quiz with a random question in both edge list form and with a picture of the graph. More details will be on the Graph Theory Learning Quiz wiki page.
## Correct
When the input is correct, a simple Correct message box appears using QMessageBox
## Incorrect
To offer the user a variety of incorrect messages that get more detailed the more times the incorrect answer is input, a counter is built into both the on_degree_check() and on_density_check() functions. The code uses hasattr to check the input and keep track of the number of incorrect inputs but defining incorrect_attempts and starting at 0. There is then a series of else, if, elif statements to pull a specific message depending on the number of incorrect_attempts and increasing the count if still incorrect. On the third incorrect attempt for degrees and density and the first incorrect attempt for planar, hamiltonian, and eulerian, the show_youtube_hint() function is called to play an informative video. More details on each function are below.
## Example buttons
In addition to the help features that come up when a question is answered incorrectly, there are also Example buttons for each function that show a step by step example.
# Frequently Used Functions
There are two functions which are frequently called on in other functions to simplify the code:
## get_graph()
To reduce clutter and allow the vertices and edges to be changed frequently, this function is called on at the beginning of each of the calculation functions. Similarly to the Graph Theory Calculator Tab, this will pull the information from the vertice and edge text boxes and define a graph G with those inputs.
## show_youtube_hint()
As part of the learning aspect of this tab, if a learner fails to answer the degrees and density questions correct three times, a chosen youtube video will open in a separate window detailing the process for these calculations. For planar, eulerian, and hamiltonian it will pop up on the first incorrect attempt due to the boolean nature of these inputs. This is a simple function that defines a new window using QDialog and can access a web link using QWebEngine and QWebEngineView to load QUrl.
### QWebEngine
QWebEngine is not built into PyQt5 automatically and does require ,for Mac OS users, to run 'pip install QWebEngine' in terminal to inherit the functionalities
# Individual Check Functions
As each function has the counter checks and the video functionality already described, this will address the unique functionality of each button
## on_degree_check()
To ensure correct format when checking against the G.density() function from sage, the text box input is first tried to strip the integers from the input and put into an array that will match. If it cannot be done, the except will be triggered and the user will be shown an Invalid Input message.
## on_density_check()
The input from the text box must first be reassigned as a float and the output from the G.density() sage math function is assigned as a float and multiplied by 100 to achieve a percentage. An absolute value check is used to ensure the difference between the actual_density and the input_density is correct to at least two decimal points to determine a correct answer. 
## on_planar_check(), on_euler_check(), on_hamilton_check()
These functionalities in sage math as boolean outputs, so a simple check of the true or false against the yes or no inputs from the drop down select is used to determine correct/incorrect
## Glossary
The glossary is carried over from the Graph Theory Calculations Tab. More details can be found on the glossary wiki page
