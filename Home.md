##Part 1- api: The data structure of the graph: Logical implemantation of directed weighted graph
This part contanis the following files:
### Interfaces:
- directed_weighted_graph.java
- dw_graph_algorithms.java
- node_data.java
- edge_data.java
- geo_location
### Implementations:
- S_DWGraph.java
- DWGraph_Algo.java
- Edge.java
- NodeData.java
### JUNIT tests:
- S_DWGraphTest.java
- DWGraph_AlgoTest.java

### The graph is implemented as a hash map of nodes and hash map of edges, each node contains the information about him and a array liat of the keys of the node neighbors and each edge contains inforamatin about it.



The class implements the corresponding interfaces: node_data, edge_data, directed_weighted_graph, dw_graph_algorithms (written by boaz benmoshe).

**S_DWGraph:**
A class representing a directed weighted graph, implemented using HashMaps,    
which allows access to variables in O(1).  implemants the intreface directed_weighted_graph, and the hash maps contains variable from the class NodeData and Edge which imlements the interfaces  node_data and edge_data. 

The class allows basic operations on a graph in 0(1), such as:
- addNode(int key): adding a node to the graph
- getNode(int key)
- connect(int node1, int node2, double w): connecting two nodes
- getEdge(int node1, int node2)  
  etc.

the following methods has different time comlexity:
- Collection<node_data> getE(int node_id): getting a collection of the node neighbors in  O(k) time, k - being the degree of node_id. happens because goes through all the keys of the neibores in the hash map of the neighbors inside the no
  removing a node, etc.
- removeNode(int key): o(n), |V|=n, as all the edges should be removed

**DWGraph_Algo:**
This class representing an Undirected (positive) Weighted Graph Theory algorithms using a WGraph_DS variable.   
The class include the following algorithms:
- clone(): deep copy of the graph
- init(graph): shallow copy to initialize the WGraph_DS variable
- isConnected()- check if the graph is strongly connected, implemented using the bfs algorithm. from both directions.
- double shortestPathDist(int src, int dest): return what the shortest path distance between two nodes. implemented using Dijkstra's algorithm twice. (fron
- List<node_info> shortestPath(int src, int dest): what the shortest path between two nodes, implemented using Dijkstra's algorithm.
- Save(file): save the graph to file in Json format using Gson library
- Load(file): load the graph from file in Json format using Gson library

### Tests:
To check the shortestPathDist, shortestPath, Created the following graph:
![alt text](images/weighted%20graph%20example.jpg)

