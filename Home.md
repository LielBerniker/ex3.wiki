# Weighted Directed Graph:

the Weighted Directed Graph include in it a couple of classes
I will explain each class and its usability.

## NodeGraph:
this class represents a vertex in a graph.

### objects of the NodeGraph class:
* *key* - the node contains a unique key that represents his id
* *position* - a location to the node
* *information*- the node contains info that can be used to insert information about the specific node
* *tag* - a tag used by the algorithms at the GraphAlgo class
* *parent* - used by the algorithms at the GraphAlgo class

### functions in the NodGraph   class:
* *set and get* functions for the position of the node
* *set and get* function for the information that the node contains
* *set and get* function for the tag of the node
* *set and get* function for the parent of the node
  
## DiGraph:
this class represent a Weighted Directed Graph, the DiGraph inherits from the graphInterface class

### objects in the DiGraph class:
* *Graph_nodes* - a collection of nodeGraph that represents the vertices in the graph.
I chose this collection to be a dictionary so it will be possible to reach any information about a vertex in the graph at O(1),
the key of the dict is the vertex id and the value is the vertex itself.

* *MC* - mc which holds the number of changes that have been made on the graph
* *Edge_counter* - Edge_count that represent the number of edges in the graph, I use a specific object for this purpose,
 so that will be possible to know the number of edges at the graph in O(1)

edges of the graph:
the edges of the graph are represented by two collection one that holds information about edges that go out from a specific node, and the second is a collection for edges going into a specific node
* *Graph_Edges_go_in* - a collection of edges that go into the node in the graph, this collection is a dictionary inside of a dictionary, the main key is the id of the source node and the value is another dict that contains all the edges going in this node, the inner dict key is the id of the destination node of the specific edge
* *Graph_Edges_go_out* - a collection of edges that go out from a node in the graph, this collection is a dict inside of a dict, the main key is the id of the source node and the value is another dict that contains all the edges going out from this node, the inner dict key id the id of the source node of the specific edge

### functions in the DiGraph class:
* *getNode* - get a vertex from the graph by the vertex id, if there is no such a vertex return null
* *getEdge* - get an edge from the graph by the edge source vertex id and the destination vertex id, if there is no such an edge return null
* *addNode* -add a new node to the graph; if this node id already exists do not add the node
* *add_edge* - connect between two vertices in the graph only if the two of the vertices are in the graph, by the id of the source vertex and the id of the destination vertex. 
if the edge already exists do nothing, if inserted exists edge with a different weight the function just change the edge weight
* *get_all_v* - this function returns a collection of all of the vertices in the graph, this function operates at O(1).
 that because the collection used in the graph to hold the vertices is a dictionary.
* *all_out_edges_of_node* - this function returns the collection of edges that goes out from the vertex id that the function gets.
the function operates at O(1) because the information about the edges in the graph is kept in a dict inside of a dict.

* *all_in_edges_of_node* - this function returns the collection of edges that goes into the vertex id that the function gets.
the function operates at O(1) because the information about the edges in the graph is kept in a dict inside of a dict.

* *remove node*- This function removes a vertex from the graph if the vertex exists in the graph, the function also delete all of the edges that are going out from the vertex, and all of the edges that go into that vertex
* *remove edge* - this function removes an edge between two vertices in the graph, remove the edge only if the two vertices and the edge exist in the graph.
* *v_size* - return the number of vertices in the graph, operates at O(1) because it returns the size of the collection of the vertices.
* *e_size*- return the number of the edges in the graph, operate at O(1) that is because the function uses the edge counter that counts the number of edges.
* *get_MC*- return the number of changes in the graph at O(1), the function uses the MC counter to return the number of changes.
* *equals* - return true or false if the object of type graph that the function gets is equal to the current graph. 
compare the number of vertices, edges, and check if all of the vertices are similar, and if the edges are equal.

 ## GraphAlgo:
this class represents an algorithm that operates on a Weighted Directed Graph, the  GraphAlgo inherits from the graphAlgoInterface.

### objects in the  GraphAlgo class:
* *graph1* - is a Weighted Directed Graph that the class operates on.

functions in the GraphAlgo class:
* *initiate_graph* - initiate a graph, by the graph the function gets
* *get graph* - returns the current graph that the algorithms operate on 

* *shortest Path Dist* - return the shortest path from a vertex in the graph to a second vertex.
return the distance only if there is a valid path from one vertex to the second and only if the vertex is in the graph, if not return -1. calculate the path by an inner function  short_path_by_edge
* *shortest path* -this function returns a tuple that contains a distance and a list of the nodes in the path :
*1*) the list that contains the id of the vertices in the path from one vertex to another vertex, by the two id vertices the function gets, if there is no path between the two vertices or that one of the vertices is not in the graph return null. 
doing so by using the parent variable in the NodeGraph with this information the function creates a list ordered by the id of the vertices in the path.
*2*) the shortest path distance .the function calculates it by summing .the weight of the edges.
* *save_to_json* - this function crate a string ordered in a JSON pattern that conation all of the graph information and save the JSON to a file by the name of the string the function gets
* *load_from_jason* - load a graph and initiate the graph to the graph algorithms, loading the graph from a file named by the string the function gets.
* *connected_component* - this function returns an id list of all the nodes in the same connected component as the given node id.
by calling the function find_connected_component that uses the bfs algorithm
 * *connected_components*- this function returns a lists inside list 
each list contains the id of all nodes in the same connected component in the graph.
 * *plot_graph*- make a visualization of the graph, this function uses the function find_position that set the nodes in a certain position acording the number of nodes.
if the nodes have no position we chose to order them like a rectangle to allow us to see the graph in a better way.  

## part 3
in this part of the project, we make a comparison between our python project and some other solutions.
### Checking correctnes
Checking correctness of our project using the same JSON files we used in a previous
java project
for example, we used the plot function in order to draw the A5 JSON file, which represents a graph with 47 vertices that have a position.

![A5](https://user-images.githubusercontent.com/73255482/104445112-67881800-55a1-11eb-96fc-5b2ce07240da.jpg)

and also the A4 graph 

![A4](https://user-images.githubusercontent.com/73255482/104445585-ef6e2200-55a1-11eb-9f41-4bc3f9a9dd31.jpg)

### run time compression
we performed run time comparison between some function in this project and a previous java project.
for this purpose we added functions like connected component and connected components to the java project.

_this function returns a hashmap contains the id of all nodes that in the same connected component as the given id._
![conected component](https://user-images.githubusercontent.com/73255482/104446200-c8fcb680-55a2-11eb-8f76-c38be66e471b.jpg)

_inner function for the connected component_
![conected component](https://user-images.githubusercontent.com/73255482/104445821-483dba80-55a2-11eb-859f-b9c8e9ee8be2.jpg)

_inner function for the connected component_
![bacwordes component](https://user-images.githubusercontent.com/73255482/104446495-36a8e280-55a3-11eb-9353-8a0a3f738ae0.jpg)

_this function returns a hashmap inside a hashmap each hashmap contains the id of all nodes in the same connected component in the graph._

![conected components](https://user-images.githubusercontent.com/73255482/104446365-0103f980-55a3-11eb-902a-d37ceb8e5f19.jpg)

and also run time comparison between our graph algorithms and networkx graph algorithms.
to ensure that the comparison is accurate we need to operate the algorithms on the same graph for this purpose we wrote a load function to use in the networkx.

### the run time comparison results are in this matrix:

_shortest path comperson_

![shortest path](https://user-images.githubusercontent.com/73255482/104448113-6d7ff800-55a5-11eb-8210-2e940126d5c3.jpg)

_connected component comperson_

![connected component](https://user-images.githubusercontent.com/73255482/104448572-06af0e80-55a6-11eb-94f9-2e178850c14c.jpg)

_connected components comperson_

![conected components](https://user-images.githubusercontent.com/73255482/104448734-35c58000-55a6-11eb-8300-33cf3af59fed.jpg)


### adding solution graphs

this is an example of graphs from JSON files that we drow using our plot_graph function-
we drow them in the shape of a square.

* **JSON file that saves graph with no position to the nodes**

 
G_10_80_0 - graph with 10 vertex and 80 edges

![g_10_80_0](https://user-images.githubusercontent.com/73255482/104446614-648e2700-55a3-11eb-8360-fba21b3c3e9d.jpg)

G_100_800_0 -graph with 100 vertex and 800 edges

![g_100_800_0](https://user-images.githubusercontent.com/73255482/104446787-9f905a80-55a3-11eb-951f-84ebdfb9adf2.jpg)


* **JSON file that saves circle graph with position to the nodes **


G_10_80_1 - graph with 10 vertex and 80 edges

![g_10_80_1](https://user-images.githubusercontent.com/73255482/104447018-e2523280-55a3-11eb-90a4-6940fb7d0991.jpg)

G_100_800_1 -graph with 100 vertex and 800 edges

![g_100_800_1](https://user-images.githubusercontent.com/73255482/104447177-1b8aa280-55a4-11eb-9b69-776801f5e1f6.jpg)

G_1000_8000_1 -graph with 1000 vertex and 8000 edges

![g-1000_8000](https://user-images.githubusercontent.com/73255482/104447301-437a0600-55a4-11eb-8ca5-af1e6b7eda22.jpg)


###  Computer specifications:
* cpu-1
* i7 cores-4
* memmory-7.8 GB