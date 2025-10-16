# Overview
This page, labeled at GT_Calc_Window is implemented as a QWidget in the app.py file to connect to the overall GUI interface

## Layout
Currently, this page is set up with a manual layout defined with the setGeometry command to move each element to the precise location wanted

## Creating the Graph
### Vertices and Edges Textboxes
The vertex and edges textbox is created using the QLineEdit widget. This widget creates a simple textbox and allows temporary examples in the textbox using set.PlaceholderText. We can call the information input into this textbox defining a variable  as the textbox_name.text().

### Using the Textbox Inputs
To allow the capability to edit the graph at any point, each button has the functionality of creating the graph before performing its main function. To define the graph, we employ the command G = Graph() and assign vertices and edges using G.add_vertices(vertices) and G.add_edges(edge_pairs).

G.add_vertices requires an input of the form ex: G.add_vertices([1,2,3,4])and G.add_edges requires ex: G.add_edges([(1,2),(1,3)]), therefore under each button function, we define vertices and edge_pairs so that the input from the textboxes is always in the correct form for the graph to be created. 