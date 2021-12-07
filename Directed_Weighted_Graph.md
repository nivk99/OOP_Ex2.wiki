**This Class represents a Directional Weighted Graph.**
**This class uses a hash table data structure.**

**The class field has 2 hash tables.**

**1. For all vertices in the graph.**

**2. For all the neighbors that each vertex has. (Represents the edge coming out of the vertex).**

**In general this class stores all the information for the edge and vertices of the graph and allows operations to be performed on the information.**

### NodeData getNode(int key)
The method returns the node_data by the node_id,

 key -  the node_id

return the node_data by the node_id, null if none.Time O (1)


### EdgeData getEdge(int src, int dest)
 This method returns the data of the edge (src,dest), null if none.

The method checks if it exists. If it does not exist it just returns null.Time O (1)


### void addNode(NodeData n)
 This method adds a new node to the graph with the given node_data.

n - the new node  

The method checks if such a vertex does not exist. If it exists it just adds nothin.Time O (1)

### void connect(int src, int dest, double w)
This method  Connects an edge with weight w between node src to node dest.

 src - the source of the edge.

 dest - the destination of the edge.

 w - positive weight representing the cost (aka time, price, etc) between src-->dest.

A method that examines all the options for adding an edge.Time O (1)


### Iterator<NodeData> nodeIter()
This method returns an Iterator for the collection representing all the nodes in the graph.

if the graph was changed since the iterator was constructed - a RuntimeException be thrown.

return Iterator<node_data>

This method implements the Iterator interface with tests of whether the graph has changed since the Iterator.Time O (the number of nodes)



### Iterator<EdgeData> edgeIter()
This method returns an Iterator for all the edges in this graph.

if any of the edges going out of this node were changed since the iterator was constructed - a RuntimeException  be thrown.

return Iterator <EdgeData>

This method implements the Iterator interface with tests of whether the graph has changed since the Iterator.Time O (the number of edge)


### Iterator<EdgeData> edgeIter(int node_id)
  This method returns an Iterator for edges getting out of the given node (all the edges starting (source) at the given node).

 if the graph was changed since the iterator - a RuntimeException  be thrown.

This method implements the Iterator interface with tests of whether the graph has changed since the Iterator

node_id - ID number of the vertex from which the edge come out Time O (the number of kids)


### NodeData removeNode(int key)
 The method deletes the node (with the given ID) from the graph -
 and removes all edges which starts or ends at this node.

Time O (k), V.degree = k

 return the data of the removed node (null if none).

 key -  Vertex ID number

The method goes over all the ranks of the vertices and deletes them


### EdgeData removeEdge(int src, int dest)
This method checks that it exists and then deletes it from the hash table.
Also updates size and mc.Return The deleted edge. Time O (1)

src - The source of the vertex

dest - Vertex target

### int nodeSize()
 This method returns the number of vertices (nodes) in the graph.Time O (1)

### int edgeSize()
This method returns the number of edges ( directional graph).Time O (1)

### int getMC()
This method returns the situation count - to check for changes in the graph. Time O (1)

![](https://upload.wikimedia.org/wikipedia/commons/thumb/7/7d/Hash_table_3_1_1_0_1_0_0_SP.svg/1200px-Hash_table_3_1_1_0_1_0_0_SP.svg.png)
