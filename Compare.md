# Comparison # 
This wiki page is about comparison between java environment to python environment performance.

***
We will do it by using graphs with 1000, 10000, 100000,1000000 nodes respectively and 20 times edges in average to each node.
 
We check it by using five main functions: 
* ### TSP ###
* ### Shortest Path ###
* ### Center Point ###
* ### Load From Json ### 
* ### Save To Json ###


***
  
## Computer Details
### Device Specification
* Processor:	Intel(R) Core(TM) i7-10750H CPU @ 2.60GHz   2.59 GHz
* Installed RAM:	16.0 GB (15.9 GB usable)
* System type:	64-bit operating system, x64-based processor
### Windows Specification
* Edition:	Windows 11 Home
* Version:	21H2
* OS build:	22000.376
* Experience:	Windows Feature Experience Pack 1000.22000.376.0


***
## Compare 
Timed Out > 10min

*Note: In center, TSP, Save The time is included with time of building the graph or loading them.
### Load
| Environment | 1K nodes | 10k Nodes | 100k Nodes |1m Nodes|
| --- | --- | --- | --- | --- |
| Java | 148ms | 746ms | 4sec 848ms | Java Heap Space | 
|Python| 53ms | 509ms | 5sec 805ms | 1min 12sec |

### Save
| Environment | 1K nodes | 10k Nodes | 100k Nodes |1m Nodes|
| --- | --- | --- | --- | --- |
| Java | 261ms | 1 sec 243ms | 8sec 940ms | Java Heap Space | 
|Python| 258ms |2sec 728ms| 27sec 448ms  | 7min 19sec |

### Center
| Environment | 1K nodes | 10k Nodes | 100k Nodes |1m Nodes|
| --- | --- | --- | --- | --- |
| Java | 3sec 206ms | 7min 2sec | Timed Out | Timed Out | 
|Python| 51sec |Timed Out| Timed Out  | Timed Out |

### TSP
List of node [1,100,749,252]
| Environment | 1K nodes | 10k Nodes | 100k Nodes |1m Nodes|
| --- | --- | --- | --- | --- |
| Java |415ms | 2sec 504ms | 45sec 542ms | Java Heap Space | 
|Python| 484ms |4sec 701ms| 1min 6sec | Timed Out |

### Shortest Path
Two random node 52, 577
| Environment | 1K nodes | 10k Nodes | 100k Nodes |1m Nodes|
| --- | --- | --- | --- | --- |
| Java |175ms | 859ms | 5sec 749ms | Java Heap Space | 
|Python| 147ms | 1sec 626ms | 16sec 813ms | 2min 52sec |



