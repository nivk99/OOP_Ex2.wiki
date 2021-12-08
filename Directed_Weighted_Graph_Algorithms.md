In this class you can find methods that work on the graph. In this class you can see a number of different algorithms that help this class.

In the department you can find a data structure of hash table.

The fields of the class are:

A. hash table - of all children.

B. hash table - of all parents.

C. hash table - of all the children (of the inverted graph).

D. hash table - of all parents (of the inverted graph)

### void init(DirectedWeightedGraph g)
This method Inits the graph on which this set of algorithms operates on.

 The method simply copies all vertices and edges into a data structure.

 It does the same on the reverse graph

g - The data structure of the graph contains everything


### DirectedWeightedGraph getGraph()

This method returns the underlying graph of which this class works.

### DirectedWeightedGraph copy()
  This method computes a deep copy of this weighted graph.

The method simply creates a new copy


### boolean isConnected()
Depth-first search (DFS) is an algorithm for traversing or searching tree or graph data structures. 

The algorithm starts at the root node (selecting some arbitrary node as the root node in the case of a graph) and explores as far as possible along each branch before backtracking.[Learn more](https://en.wikipedia.org/wiki/Depth-first_search)




This method Returns true if and only if there is a valid path from each node to each.

The method goes over the whole graph The Depth-first search method and marks each vertex when visiting it. It then checks for all the vertebrae whether they have been visited. If not then returns false.

Plus it does the process again but on the reverse graph. And also there checks for each vertex whether mud has been visited




![](https://media.geeksforgeeks.org/wp-content/uploads/20200507074112/ezgif.com-gif-maker61.gif)


### double shortestPathDist(int src, int dest)

This method computes the length of the shortest path between src to dest

 if no such path --> returns -1

src - start node

dest - end (target) node

Method uses Dijkstra's algorithm The explanation of the algorithm can be seen on 
[The main page](https://github.com/nivk99/OOP_Ex2/wiki)

### List<NodeData> shortestPath(int src, int dest)

This method computes the the shortest path between src to dest - as an ordered List of nodes:

src--> n1-->n2-->...dest

if no such path --> returns null;

 src - start node

 dest - end (target) node

Method uses Dijkstra's algorithm The explanation of the algorithm can be seen on 
[The main page](https://github.com/nivk99/OOP_Ex2/wiki)


### NodeData center()

The center  of a graph is the set of all vertices of minimum eccentricity, that is, the set of all vertices u where the greatest distance d(u,v) to other vertices v is minimal. Equivalently, it is the set of vertices with eccentricity equal to the graph's radius. Thus vertices in the center (central points) minimize the maximal distance from other points in the graph.

This method Finds the NodeData which minimizes the max distance to all the other nodes.

 return the Node data to which the max shortest path to all the other nodes is minimized.

The method goes through each and every vertex and checks which distance is the shortest


![](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f0/Graphcenter.svg/440px-Graphcenter.svg.png)



### List<NodeData> tsp(List<NodeData> cities)

The travelling salesman problem (also called the travelling salesperson problem or TSP) asks the following question:
 "Given a list of cities and the distances between each pair of cities, what is the shortest possible route that visits each city exactly once and returns to the origin city?" It is an NP-hard problem in combinatorial optimization, important in theoretical computer science and operations research.

The travelling purchaser problem and the vehicle routing problem are both generalizations of TSP.[Learn more](https://en.wikipedia.org/wiki/Travelling_salesman_problem)

 This method Computes a list of consecutive nodes which go over all the nodes in cities.

 the sum of the weights of all the consecutive (pairs) of nodes (directed) is the "cost" of the solution .

The function checks for each vertex where it is best to go. This is a greedy method

cities - list

The method returns an orderly list of vertices




### boolean save(String file)
Saves this weighted (directed) graph to the given

file name - in JSON format

fle - the file name (may include a relative path).

return true - iff the file was successfully saved



### boolean load(String file)

 This method loads a graph to this graph algorithm.

if the file was successfully loaded - the underlying graph

of this class will be changed (to the loaded one), in case the

graph was not loaded the original graph should remain "as is".

file - file name of JSON file

return true - if the graph was successfully loaded.


![](https://upload.wikimedia.org/wikipedia/commons/thumb/1/11/GLPK_solution_of_a_travelling_salesman_problem.svg/440px-GLPK_solution_of_a_travelling_salesman_problem.svg.png)