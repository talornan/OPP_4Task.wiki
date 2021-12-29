## ****isConnected(self):**** <br />
1.Scanners the node key in the vertex dictionary.<br />
2.Scanners the node value in the vertex dictionary.<br />
3.check if the cur vertex is strongly connected to the other's vertexes. if there is some vertex that isn't, return false. else ' return true.<br />

## ****shortest_path:****<br />
first, we define a new list to contain the path and then check if src and dest are equals, if yes, add src value to the path list and return the list and 0. if not we checked if src and dest Exist. then we activate the Dijkstra function to get the shortest path and add the path we get to the path list. In the end, we add src to the path and reverse the path list. then we return to the path. if there is a path between src and dest the function returns the path if not the return - float('inf'), empty path list.<br />

## ****TSP:****
first, define a new list to contain the path. then go over the Vertices of the graph and update visit status to false. if there is no value's in cities return an empty list. next, we define a new node as the value of the cities list in the first place and update the prev visit status to true. in addition, I add to TCP prev cities in the first place/ To the end, I go over cities size and go in the Shortest Path from prev to curr vertex, I update all the vertex I pass as visited and not go over them again.<br />

## ****CenterPoint:****
first, define a new dictionary - distance check if the graph is connected, if not the distance dictionary is empty. then go over Vertices value and add for every vertex its distance from all the other vertexes. The next step is to put the distance in the distance dictionary in the place of the current vertex key  And to end I check what node has the shortest path from the other by comparing the values is in the dictionary.<br />

## ****Dijkstra:****
Based on this https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm. To create this method we used dictionary structure and add to it all the nodes in the graph in their node key place. in addition, we update their Weight to INF their From field to None and their visit status to False.  then update src weight to 0 and put src in the dictionary.
then while there is a vertex in the new dictionary we check if we visited if not delete it from the dictionary and go over the edges from the cur vertex.
and made Dijkstra calculate to find the shortest path.<br />


## ****BFS:****
Based on this https://en.wikipedia.org/wiki/Breadth-first_search. an iterative method to implement BFS. In the first node, I change the visit statue to True and add this node to the new List. and then if the List is not empty I remove the last element and go over is NeighborsNode if I do not visit some of their neighbor I change is visit status to true and add it to List.<br />

## ****isStronglyConnected:**** Used the bfs algo in recursive to validate there is a path to each node.<br />
