# Overview
These two quiz buttons (quiz me with an edge list and Quiz me with a graph) will give the user a graph, and they can answer the same questions as before.
## Quiz Area
Both of these quiz buttons will display the given edge list or picture of the graph at the top of the page, replacing the vertice and edge inputs. This is accomplished using the clear_layout() function. First it checks if the layout is already empty so it doesn't crash the build. If the layout does still have any widgets, the function counts how many items are in the layout and then removes those items. This ensures that the main layout itself is not deleted, only the items/widgets/sublayouts in it. 
## Reset Quiz Button
This button only appears in quiz mode and will perform a similar function as the clear_layout(). It will clear out the quiz question and replace the area with the vertex and edge input boxes. 
## Quiz Me with Edge List
This button will clear_layout() and replace it with text that gives the user an edge list. The text itself is the same for any edge list, and the actual edge list is pulled at random from an edge list bank. The current_quiz_graph will take that edge list and use it as the current graph that the input boxes at the bottom will compare the answers to. 
## Quiz me with Graph
This will instead show the user a picture of a graph to then answer the questions about. There again is a bank of vertices and edges that the function pulls from and creates a graph using the plot() sage function and then saves it as a temporary file to display. 