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
Main class of the graph object which implement the GraphInterface interface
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

