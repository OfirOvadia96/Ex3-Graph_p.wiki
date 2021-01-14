<h1> Ex3-Graph: </h1>

<h2> Node </h2> 
<h5>Class variables:</h5>

* id: id of the node. 
* Info:  This function returns the information of this node 
* Loc: Retuns the Location of the node.
* tag: Determines whether or not we visited this vertex
* weight: returns the nodes weight
* edges_in : a dictionary that holds the incoming edges
* edges_out: a dictionary that holds the sent edges

<h2> DiGraph: </h2>

* v_size: Returns the number of vertices in this graph.
* e_size: Returns the number of edges in this graph.
* get_all_v: Returns a dictionary that contains all the nodes in the graph that. have node_id, node_data.
* all_in_edges_of_node: return a dictionary of all the nodes connected to node_id.
* all_out_edges_of_node: Return a dictionary that all nodes are. connected to node_id and all nodes contain within it other_node_id, weight.
* get_mc: Returns the number of changes made to the graph.
* add_edge: Adds a node to a graph, if the node exists return false.
* remove_node: Removes a node from the graph, if there is no requested node you will do nothing.
* remove_edge: Removes a rib from the graph, if the rib does not stand up do nothing.

<h2>GraphAlgo: </h2>

* get_graph: return: the directed graph.
* load_from_json: Loads the graph from the file
* save_to_json : Saves this weighted directed graph to the given file name in JSON
* shortest_path: Returns the shortest way between nodes using Dijkstra.
* connected_component: Finds the Strongly Connected Component (SCC). If the graph does not have a strong binding it will return an empty list
* plot_graph: Plots the graph by position
* connected_components: Finds all the Strongly Connected Component(SCC) in the graph. If the graph does not have a strong binding it will return an empty list

* Dijkstra: Algorithm for finding the shortest paths between nodes in a graph.
* dfs: The algorithm starts the search from a node in the graph and advances along the graph until it gets stuck, then it repeats its traces until it can choose to advance to the node it has not yet reached.
* Reboot: Initializes the graph nodes for the work of the various algorithms and functions


![גרף](https://user-images.githubusercontent.com/73709686/104656658-54bc3300-56c8-11eb-88a0-db2dbf87fac6.PNG)

<h2> Run_Times: </h2>


EX3 PYTHON             |  shortest_path                      | connected_component  |  connected_components
:-------------------------:|:-------------------------: |:-------------------------: | :-------------------------: | 
G_10_80_1      |             0.000364100000000081 |            0.000540500000000092   |    0.00108259999909886  |  | 
G_100_800_1       |             0.003246500009              |    0.0236312999999999|             0.0488495     | |
G_1000_8000_1|                0.0262377999999998 |                 2.5198161 |                     6.170399     || 
G_10000_80000-1     |           0.728426500000007|                   24.00232|                 822.15345       |  |
G_20000_160000_1    |           0.817429500001|                   167.3200006|                 1827.4458        | |
G_30000_240000_1|               1.23403 |                         236.024333  |               2595.20111        | | 



 EX2 JAVA            |  shortest_path                      | connected_component  |  connected_components 
:-------------------------:|:-------------------------: |:-------------------------: | :-------------------------: | 
G_10_80_1      |             0.002|            0.001|    0.006|  | 
G_100_800_1       |             0.005|    0.004|             0.202| |
G_1000_8000_1|                0.063|                 0.033|                     4.397|| 
G_10000_80000-1     |           1.345|                   0.087|                 425.88|  |
G_20000_160000_1    |           4.637|                   0.149|                 1524.243| |
G_30000_240000_1|               6.963|                         0.212|               3267.325| | 




networkX             |  shortest_path                      | connected_component  |  connected_components
:-------------------------:|:-------------------------: |:-------------------------: | :-------------------------: | 
G_10_80_1      |             0.000131700000000001|            0.000231129999999991|    0.000462100000000016|  | 
G_100_800_1       |             0.0011709|               0.0184537|             0.00899820000000003| |
G_1000_8000_1|                0.0145179|                     0.8839075|                     2.2315195|| 
G_10000_80000-1     |           0.1932926|                      621.5119662|                 101.442834599999|  |
G_20000_160000_1    |           0.413456399999945|                    927.4754|                 324.99722| |
G_30000_240000_1|               0.5178345|                           1132.47812003|               446.854402| | 

                   
