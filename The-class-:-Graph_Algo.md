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

