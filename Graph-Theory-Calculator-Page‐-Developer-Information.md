# Overview
Created using python3, SageMath, and PyQT5
This page, labeled at GT_Calc_Window is implemented as a QWidget in the app.py file to connect to the overall GUI interface

## Layout
Currently, this page is set up with a manual layout defined with the setGeometry command to move each element to the precise location wanted

## Creating the Graph
### Vertices and Edges Textboxes
The vertex and edges textbox is created using the QLineEdit widget. This widget creates a simple textbox and allows temporary examples in the textbox using set.PlaceholderText. We can call the information input into this textbox defining a variable  as the textbox_name.text().

### Using the Textbox Inputs
To allow the capability to edit the graph at any point, each button has the functionality of creating the graph before performing its main function. To define the graph, we employ the command G = Graph() and assign vertices and edges using G.add_vertices(vertices) and G.add_edges(edge_pairs).

G.add_vertices requires an input of the form ex: G.add_vertices([1,2,3,4]) and G.add_edges requires ex: G.add_edges([(1,2),(1,3)]), therefore under each button function, we define vertices and edge_pairs so that the input from the textboxes is in the correct form for the graph to be created. 

## Button Overview
Each button is defined using QPushButton and connects to a function with self.button_name.clicked.connect(self.function_name) and positioned using setGeometry. For buttons that display text when pushed, the default QLabel is blank and hidden using .hide() until the buttons are activated.

### Display Button
This button builds the graph by the process detailed above and then creates a png of the graph using the sage math call G.plot(). To be able to call any graph input, it stores the png in a temporary file and then calls that file in the opened window. The window for the graph is created by the GTImageWindow Qwidgit that opens a new window and displays a scaled picture

### Degree Button
After the graph is created and assigned to G, we use the sage math command G.degree() that creates an array of the degrees in the order they were input in the above defined vertices. To have a more pleasing output for the user, the degree_text is defined by zipping the vertice names and their degrees to more accurately see each degree. ex: vertices = [(1,2,3)], degrees = (2,4,1), then the displayed degrees would read 1: 2 2:4 3:1

### Density Button
Density cannot be computed on a graph of less than 2 vertices. Sage will throw an error, so to avoid this the vertice list and the edge list will print to the console for debugging. The code also runs a check before attempting the G.density() sage function. If there are less than 2 vertices, it will print N/A and will not attempt the density function. If there are 2 or more vertices, it will run the function. Density it typically output as a decimal, so the code multiplies by 100 to make it display as a percent to two decimal places. 

### Planar Buttton
Uses SageMath function G.is_planar() if TRUE, the button displays a green Yes, if FALSE, displays a red No

### Eulerian Button
Uses SageMath function G.is_eulerian() if TRUE, the button displays a green Yes, if FALSE, displays a red No

### Hamiltonian Button 
Uses SageMath function G.is_hamiltonian() if TRUE, the button displays a green Yes, if FALSE, displays a red No

### Glossary Button
See glossary tab of the wiki
