### ****To implement the project we use on 3 classes****

### **Node:**

This class represents the nodes of our graph.

**Fields:**

1.key- Integer representing the node id.<br />
2.location- holding the pos the node gets from JSON or, if not, get random pos.<br />
3.numOfOutEdge- hold the numbers of edges connected from node_id.<br /> 
4.numOfInEdge- hold the numbers of edges connected into node_id.<br /> 
5.from_node- hold the key Node we visited before the current Node.<br />
6.visit- if we visited in the current node we get true, else, we get false.<br />
7.Weight- hold the weight of edges we had visited until getting the current node.<br />

**Functions**<br />

1.setters/getters.<br />
2. equal, hash, repr - use in tests.<br />

### **DiGraph<br />**
This class represents the graph.<br />

**Fields:**<br />
1.dict_vertices- A dictionary of all vertices -> {key: Node}.<br />
2.dict_edges_in- A dictionary of all-in edges -> {key: source's node id, value: edge's weight}.<br />
3.dict_edge_out- A dictionary of all-out edges -> {key: destination's node id, value: edge's weight}.<br />
4.MC- graph's mode counter.<br />
5.num vertices- hold the number of vertices in the graph<br />
6.numOfEdge- hold the number of edge's in the graph<br />

**Functions**<br />
1.getNode - get vertex by id.<br />
2.v_size - the number of vertices in this graph.<br />
3.e_size - Returns the number of edges in this graph.<br />
4.get_mc - Returns the current version of this graph.<br />
5.get_all_v - Return the graph's node's dictionary.<br />
6.add_edge -  Adds an edge to the graph.<br />
7.remove_edge - Removes a node from the graph.<br />
8.add_node - Adds a node to the graph.<br />
9.remove_node - emoves a node from the graph.<br />
10.all_in_edges_of_node -  return a dictionary of all the nodes connected to (into) node_id each node is represented using a pair (other_node_id, weight).<br />
11.all_out_edges_of_node -  return a dictionary of all the nodes connected from node_id, each node is represented using a pair.<br />

### **GraphAlgo<br />**
This class represents the algorithms applicable to DiGraph.<br />

**Fields:**<br />
1.graph - DiGraph.<br />

****Functions****<br />

**functions from interface:**<br />

1.get_graph - return: the directed graph on which the algorithm works on.<br />
2.load_from_json - Loads a graph from a JSON file.<br />
3.save_to_json -  Saves the graph in JSON format to a file.<br />
4.shortest_path - Returns the shortest path from node id1 to node id2 using Dijkstra's Algorithm.<br />
5. TSP - Finds the shortest path that visits all the nodes in the list.<br />
6.CenterPoint -  Finds the node that has the shortest distance to its farthest node.<br />
7.plot_graph -  Plots the graph. If the nodes have a position, the nodes will be placed there.<br />

**functions to help implement the interface  :**<br />

1.Dijkstra - see https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm.<br />
2.isConnected - Returns true if and only if (iff) there is a valid path from each node to each other node.<br />
3.getMinWeightFromDic -get the min weight of node - use in Dijkstra algorithem.<br />
4.BFS - see https://en.wikipedia.org/wiki/Breadth-first_search.<br />
5.is strongly connected - check if the graph is connected- every vertex can go to all the other vertexes.<br />

