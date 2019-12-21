This class represents a directional weighted graph.  

### Every DGraph have :   
* Vertex Hashtable   
* Edge Hashtable  (that is a Hashtable between Hashtable )  
* Count of the Edge   

### The function of DGraph :  
* getNode (int key) - return the Node of the key that the user entered .   
* getEdge(int src, int dest) - return the Edge between the Nodes that there key is src and dest .   
* addNode(node_data n) - add the Node that the user entered to the graph .   
* connect(int src, int dest, double w) - add an Edge between the 2 Node that we enetered there keys and give this Edge the weight that the user entered .  
* getV() - return the value of The Nodes by Collection <node_data> .  
* getE(int node_id) - return the value of the Edges by the key that the user entered by Collection <edge_data> .
* removeNode(int key)- remove the Node by the key that the user entered.
* removeEdge(int src, int dest) - remove the Edge between the to Nodes that the user entered there keys .  
* nodeSize() - return the Node size.    
* edgeSize() - return the Edge size.  
* getMC () - return the Mc . 


