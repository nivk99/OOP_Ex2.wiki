# How to use the graphical interface

First enter the command line and write
java -jar Ex2.jar G1.json

![](https://github.com/nivk99/OOP_Ex2/blob/main/Photos%20of%20gui/1.png)






### What can be seen

![](https://github.com/nivk99/OOP_Ex2/blob/main/Photos%20of%20gui/2.png)

You can see that a graph is drawn with directions and weights.

 Write its key to each vertex and in addition write the source, destination and weight for each edges 
![](https://github.com/nivk99/OOP_Ex2/blob/main/Photos%20of%20gui/20.png)

In the title of the page you can see the number of vertices, the number of edges, 
whether the graph is  Connected and the center of the graph.

![](https://github.com/nivk99/OOP_Ex2/blob/main/Photos%20of%20gui/3.png)

Buttons can also be seen on the left side

The drawing has 3 buttons:

![](https://github.com/nivk99/OOP_Ex2/blob/main/Photos%20of%20gui/21.png)



**1.File - There are 3 buttons:**

![](https://github.com/nivk99/OOP_Ex2/blob/main/Photos%20of%20gui/4.png)


A) Load - Opens a menu and you need to select the file and then click on open.


![](https://github.com/nivk99/OOP_Ex2/blob/main/Photos%20of%20gui/7%20.png)


B) Save - Opens a menu and you need to select the location to save the file. 

Then you need to type the file name (without the word .json) and click save.

![](https://github.com/nivk99/OOP_Ex2/blob/main/Photos%20of%20gui/88.png)

C) Exit - to exit

![](https://github.com/nivk99/OOP_Ex2/blob/main/Photos%20of%20gui/9.png)

**2.Edit -There are 7 buttons:**

![](https://github.com/nivk99/OOP_Ex2/blob/main/Photos%20of%20gui/5.png)

A) Remove Node - Deletes a vertex. To delete, you need to type the vertex key.

![](https://github.com/nivk99/OOP_Ex2/blob/main/Photos%20of%20gui/10.png)

B) Remove Edge - Deletes the edge. To delete you need to type the vertex of the source key and the vertex of the target key.

For example 5,4 - delete from source 5 to destination 4.

![](https://github.com/nivk99/OOP_Ex2/blob/main/Photos%20of%20gui/11.png)

C) Connect 2 Nodes - Connects between 2 vertices. To connect,

you need to type the vertex of the source key and the vertex of the target key and the weight.

For example 1,5,4 - add from source 1 to destination 5 in weight 4.

![](https://github.com/nivk99/OOP_Ex2/blob/main/Photos%20of%20gui/12.png)

D) Add Node - Inserts a vertex. To add you need to type a new key that does not exist. To add you have to type x, y, z

![](https://github.com/nivk99/OOP_Ex2/blob/main/Photos%20of%20gui/13.png)

E) Tsp List - This method Computes a list of consecutive nodes which go over all the nodes in cities.

the sum of the weights of all the consecutive (pairs) of nodes (directed) is the \"cost\" of the solution .

To use this you need to enter keys of vertices. kay, kay, kay ... For example: for 3 and 7 and 8, write 8, 3,7"

![](https://github.com/nivk99/OOP_Ex2/blob/main/Photos%20of%20gui/14.png)

F) Shortest path sum - Finds you the smallest amount of the route.

To search you need to type in a source vertex key and a target vertex key

For example for source 5 and destination 3 you have to type 5,3

![](https://github.com/nivk99/OOP_Ex2/blob/main/Photos%20of%20gui/15.png)

G) Shortest Path List - This method computes the shortest path between src to dest - as an ordered List of nodes:

    src -> n1 -> n2 -> ... dest

To use this you only need to enter 2 keys of vertices. src, dest.

 For example: for source 5 and destination 3 you have to write 5,3 

![](https://github.com/nivk99/OOP_Ex2/blob/main/Photos%20of%20gui/16.png)


**3.Help - There are 2 buttons:**

![](https://github.com/nivk99/OOP_Ex2/blob/main/Photos%20of%20gui/6.png)

A) Vertex information - It is a button which gives information about each vertex.

 To use you have to select one of the vertex keys and then it gives you a window explaining all the information that is on the vertex. 
![](https://github.com/nivk99/OOP_Ex2/blob/main/Photos%20of%20gui/17.png)

It is very helpful to know the indegree and outdegree of each vertex!!!.

![](https://github.com/nivk99/OOP_Ex2/blob/main/Photos%20of%20gui/18.png)



B) explanation - Opens a window to explain the drawing 

![](https://github.com/nivk99/OOP_Ex2/blob/main/Photos%20of%20gui/19.png)





## Diagram class

![](https://github.com/nivk99/OOP_Ex2/blob/main/Diagram%20class/Package%20gui.png)
