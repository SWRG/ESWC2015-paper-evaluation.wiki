Welcome to the ESWC2015-paper-evaluation wiki!

###Automated evaluation script
We have prepared a script that takes as input the 4 DBPEDIA datasets (namely 0.1%, 10%, 50% and 100%) and outputs all RDF-type summary graphs, executes queries against the graphs, measures execution time and creates the scalability plots. (url comming soon)

###Explanation of the time decrease in the plot.
The time measurement depends mainly on the running time of the shortest-path algorithm. Since the 50% dataset contains less triples than the 100% dataset, the corresponding RDF-type summary graphs may contain different shortest paths between the same endpoints. This means that the algorithm would have to examine more nodes (in the RDF-type summary graph of the 50% dataset) in order to find the shortest path. As a result, the query execution time could be greater in the 50% dataset than in the 100% dataset. Proof:...