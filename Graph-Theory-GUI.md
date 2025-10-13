# Purpose
The purpose of this page is to provide information on how to operate the graph theory calculator page on the GUI.

## Creating a Graph
To use this page, first we must create a graph. We do this by manually inputing the vertices and edges. Currently we are set up for simple, unweighted graphs (no loops, weights, or directions) These graphs can be altered at anytime, and the new calculations/picture can be viewed by pressing the desired button again after changing any vertex names or edges.

### Vertices
For vertices, we simply enter the vertex names separated by commas. It will accept numbers or letters, however longer names are difficult to see on the picture of the graph.
ex: 1,2,3 or a,b,c 

### Edges
Edges are enter as ordered pairs representing the endpoints of each edge, ie for an edge between vertices 2 and 3, we would write (2,3). Again we separate each edge by commas.
ex: (1,2), (2,3), (1,3)

## The Buttons

### Show Graph
This will open a separate window with a png of the graph created using the vertices and edges inputted.

### Degrees
This will show text underneath the button that displays the degrees (how many edges are connected) of each vertex. 
ex: 1:3, 2:1  tells us vertex 1 has degree 3 and vertex 2 has degree 1

### Density
Will show text underneath the button that lists the density of the graph as a percentage. (tells us what percentage of the possible edges are in the current graph. A complete graph has a density of 100%)

### Planar
Can only display Yes or No text underneath the button. Yes tells us the graph can be imbedded in the plane with no crossing edges, no says it cannot.

### Hamiltonian
Can only display Yes or No text underneath the button. Tells us if there exists a hamiltonian cycle (a cycle that contains all of the vertices of the graph)

### Eulerian
### Hamiltonian
Can only display Yes or No text underneath the button. Tells us if there exists an eulerian circuit (a circuit that contains all of the edges of the graph)