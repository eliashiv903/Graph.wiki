### DGraph class
In this class we produce a graph, the DGraph includes fields of:

```
   dataNode -> (HashMap<Integer, node_data>) all nodes are kept inside HashMap.
   edgedataNode -> (HashMap<Integer, HashMap<Integer,edge_data>>) all the edge are kept inside the HashMap. The amount of 
   edge is saved inside the HashMap whose key is the keySrc. 
   ed -> (ArrayList<Edgedata>) all the edge are kept inside ArrayList. this is for the GUI  
   sizeEdge-> (int) size of the Edge.
   MC-> (int) number of change in the graph.
``` 

The main function in the class is:
- **getNode(int key):** return the node_data by the node_id. 
- **getEdge(int src, int dest)** return the data of the edge (src,dest), null if none. this method run in O(1) time.
- **addNode(node_data n):** Connect an edge with weight w between node src to node dest. this method run in O(1) time.
- **getV():** This method return a pointer (shallow copy) for the collection representing all the nodes in the graph. 
- **getE(int key):** This method return a pointer (shallow copy) for the collection representing all the edges getting out of the given node (all the edges starting (source) at the given node).
- **removeNode(int key):**  Delete the node (with the given ID) from the graph and removes all edges which starts or ends at this node. This method  run in O(n), |V|=n.
- **removeEdge(int src, int dest):** Delete the edge from the graph, this method run in O(1) time.
- **nodeSize():** return the number of vertices (nodes) in the graph. 
- **edgeSize():** return the number of edges. 
- **MC():** return the number of change in the graph. 
	