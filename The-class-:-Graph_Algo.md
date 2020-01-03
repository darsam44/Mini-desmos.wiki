This class represents few algorithms that the user can use , we We'll expand on every algorithm in this paragraph. 

***

### The method of the class are:
* init(graph g)- This function get a graph from the user and init it to a type of Graph Algo.  
* init(String file_name) -This function will get a name of file from the user and init the Graph Algo from it (by DeSerializable).  
* save (String file_name) -This function will get a name of file from the user and save the Graph Algo to file in this name (by Serializable).  
* isConnected() -This function checking if the Graph algo is connected graph .   
*  shortestPathDist(int src, int dest) -This function get src and dest from the user and calculate the shorts path between them and return in by the distance (double).   
* shortestPath(int src, int dest) -This function get src and dest from the user and calculate the shorts path between them and return list of node_data she pass on .   
*  TSP (List<Integer> targets) -This function get list of integer that are the key of targets the user want to stop on them in his way . the function will calculate the shorts path between them and return list of node_data she pass on the way to the final node_data .   
*  copy() - This function create a copy for the Graph_Algo and return it.   

***
### Notice:
* in the function "shortestPathDist(int src, int dest)" if the user will entered for both integer the same key the function will return 0. 
* in the function "shortestPathDist(int src, int dest)" if the user will entered 2 nodes that aren't connected the function will return 999999999E.
* in the function "shortestPath(int src, int dest)" if the user will entered for both integer the same key the function will return the node himself.
* in the function "shortestPath(int src, int dest)" if the user will entered 2 nodes that aren't connected the function will return "null".  
* in the function "TSP(List<Integer> targets)" if the user entered null list the function return null, if the user will entered list with only one node the function will return the node. 
* in the function TSP(List<Integer> targets) - the realization of the algorithm isn't the most effective algorithm and in cases when the shortest path between the list of node that we get didn't start from the first node in the list the function won't return the shortest path between all the nodes.
*in the function TSP(List<Integer> targets)- if there isn't a path between the nodes the function will return "null".