## GUI class
### Graphic Interface Operating Instructions:
after running this window opens:  
![](https://user-images.githubusercontent.com/58138902/71717781-da54a400-2e21-11ea-8058-6b8e964e36bc.png)  
All the actions must be done below the black line, because above it is shown the actions we did on the graph and information about it.
- To create a new node we need to click the mouse on where we want to create the node.  
note: It is impossible to create a new node very close to an existing node.   
By default, the keys of  new nodes will be in chronological order.   
- To create a new edge, click the mouse at the junction you want the edge to begin with (src) and release the mouse at the junction to which the edge will reach (dest).  
To know where the edge starts and in which direction it will go, we will mark the edge near the beginning a light blue circle.  
In the middle of the edge is the weight of the edge. The default weight drawing is the distance.  
If the edge is bilateral then its color will be blue.  
![](https://user-images.githubusercontent.com/58138902/71718099-d5442480-2e22-11ea-8c3e-fa4c9a76f754.png)  
### In the upper right window there are two menus: "menu" , "algo": 
![](https://user-images.githubusercontent.com/58138902/71784623-0167cd00-2ffe-11ea-90eb-3f274ff64432.png)
### menu:  
The menu contains the following items: savePic, clearAll, clearWay,DataGraphToString, saveGraph, removeEdgeFromGraph, removeNodeFromGraph, toGoBackOneClick.
 - **savePic**: Saves the image of the visual graph as an image.
 - **clearAll**: Resets the graph so the screen will be blank after item.
 - **clearWayAns**: Deletes actions on the graph.
 - **DataGraphToString**: displays the status of the graph
 - **saveGraph**: Saves the graph data in a file.
 - **removeEdgeFromGraph**: We select two nodes by clicking on them and if there is a edge between them we will delete it
 - **removeNodeFromGraph**: Deletes the node that is pressed on it and any edges that exit or enter it.  
 - **toGoBackOneClick**: Repeats one step back about the graph.
### algo:
The algo contains the following items: isconnected, shortestPathDist, path, TSP, endTSP.
- **isconnected**: Checks whether each node can be reached from any node in the selected graph.
- **shortestPathDist**: Choose two points and return the shortest way between them.
- **path**: Write down the shortest way (if there is a way) and paints it in black.
- **TSP**: Click on any nodes you want to include in tsp, If you're done pressing endTSP. 
- **endTSP**: Paint the road in black and write the road in order.












