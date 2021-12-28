## NodeData

Simple class to define a node in the graph object

### Methods
`get_key(self) -> int` -> Each node has a unique key

`set_info(self, info: str)` -> String information about the specific node useful to paint the graph

`get_info(self) -> str` -> Get the info

`get_weight(self) -> float:` -> Weight of node 

`set_weight(self, weight):` -> Set the weight

`set_tag(self, tag: int):` -> Sign node

`get_tag(self) -> int:` -> Get the sign

`get_pos(self) -> tuple:` -> Geogrphic Location (x,y,z)

'set_pos(self, x: float, y: float, z: float): -> Setting node location


***


## DiGraph
Main class of the directed weighted graph object which implement the GraphInterface interface 
### Methods
`all_in_edges_of_node(self, id1: int) -> dict:` -> Return a dictionary of all edges that in to specific node

`all_out_edges_of_node(self, id1: int) -> dict:` -> Return a dictionary of all edges that out from specific node

` get_all_v(self) -> dict:` -> Return dictionay of all nodes in graph

` v_size(self) -> int: ` -> Return the number of vertices in graph

` e_size(self) -> int: ` -> Return the number of edges in graph

` get_mc(self) -> int: ` -> Return every change that happened in the graph

` add_edge(self, id1: int, id2: int, weight: float) -> bool: ` -> adding edge to the graph by connecting 2 vertices

` get_node(self, node_id: int) -> NodeData: ` -> Return NodeData object by input of node_id integer 

` add_node(self, node_id: int, pos: tuple = None) -> bool:` Add node to the graph
 
` remove_node(self, node_id: int) -> bool: ` -> Remove node and the all edges that relative to the specific node

` remove_edge(self, node_id1: int, node_id2: int) -> bool:` -> Remove edge by giving two connected vertices 

` get_edge_out(self) -> dict: ` -> Private method for clean function in GraphAlgo class        

`  get_edge_in(self) -> dict: ` -> Private method for clean function in GraphAlgo class

`  get_with_pos(self): ` -> To know if this graph nodes have geographical location


***
## GraphAlgo
Main graph which implements GraphAlgoInterface where we implement all algorithms that we can use on the graph. 

` clean(g: DiGraph) -> None ` -> Reset all node feature except key

`  dfs(g: DiGraph, starting_node: NodeData): ` ->  greedy algorithm which find if from source node if his connected to all others node in the graph

` check_graph_connectivity(g: DiGraph) -> bool: ` -> Function which iterate over all nodes and see the node tags
 
` reset(self): ` ->  Reset the graph when need to load a new graph.

` graph_transposer(self) -> DiGraph: ` -> Opposite the direction of the edges.

` dijkstra(self, start, end=None): ` ->  Finds shortest paths from the source to all other nodes in the
        graph, producing a shortest-path tree.

` connected(self) -> bool: ` -> Return if graph is strongly connected 

` get_graph(self) -> GraphInterface: ` -> Return the specific graph which the algorithm  work on

` centerPoint(self) -> (int, float): `-> Return the center node of the graph and the maximal distance from this node all other nodes.

` TSP(self, node_lst: List[int]) -> (List[int], float): ` -> Finds the shortest path that visits all the nodes in the list

` load_from_json(self, file_name: str) -> bool: ` -> Loading json file and convert it to graph object

` save_to_json(self, file_name: str) -> bool: ` ->  Convert graph object to json file

` shortest_path(self, id1: int, id2: int) -> (float, list):` Return the shortest distance between two node and path.

` plot_graph(self) -> None: ` Graphics of the graph and some interactive actions ` 

` find_the_rightest_node(self, node_lst): ` -> Function to TSP finding the rightest node pos_x value

` find_the_leftest_node(self, node_lst): ` -> Function to TSP finding the leftest node pos_x value

` search_for_closest_node(self, src, temp_list): ` Find the closest node from src to given node in a list(temp_list)

` valid_list(self, node_lst) -> bool: ` -> Check the input of the list in TSP algo

