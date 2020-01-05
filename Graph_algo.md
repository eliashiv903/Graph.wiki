### Graph_algo class
In this class we produce a Graph_algo, Graph_algo allows us to do certain functions on a regular graph.
Graph_algo has one field: 

```
  smart - (DGraph) This is the graph on which we will perform the special functions of this class.
``` 

The main function in the class is:
- **init(graph g):** Init this set of algorithms on the parameter - graph.
- **copy():** Compute a deep copy of this graph.
- **init(String file_name):**  Init a graph from file.
- **save(String file_name):**  Saves the graph to a file .
- **isConnected():** Returns true if and only if there is a valid path from every node to each other node. information about Connected graph: https://en.wikipedia.org/wiki/Connectivity_(graph_theory)  
How the algorithm works: Takes a node and marks it and begins to advance from it to any other node it can reach and indicates it has reached it. When he finishes, he checks to see if all the nodes are really marked. And so it goes over every node.  
- **shortestPathDist(int src, int dest):** returns the length of the shortest path between src to dest.  
We use the Dijkstra's algorithm  
explain how the algoritem work: https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm.  
If there is no path, the distance is 9.99999999E8 (infinity).  

- **shortestPath(int src, int dest):** returns the shortest path between src to dest - as an ordered List of nodes:   
  src--> n1-->n2-->...dest.  see: https://en.wikipedia.org/wiki/Shortest_path_problem  
We use the Dijkstra's algorithm  
If no path returns an empty array.
- **TSP(List<Integer> targets):** computes a relatively short path which visit each node in the targets List. information about problem Similar to our : https://en.wikipedia.org/wiki/Travelling_salesman_problem  
explain about the algoritem:Greedy algorithm- At each stage the road goes to the next intersection whose distance from the current intersection is the smallest, until we reach the destination. more  information:https://en.wikipedia.org/wiki/Greedy_algorithm .

In TSP if there is no way or the List targets  is not strongly connected in graph the function will return an empty array.
