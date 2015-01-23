#Wiki Page
Welcome to the wiki page of the ESWC2015-paper-evaluation repository.
##Repository Contents
In this repository you can find links to the DBPEDIA datasets that were used for the evaluation of the paper.
###Dataset links
The datasets used for the evaluation can be downloaded from the links below:
* The 100% DBPEDIA dataset: http://benchmark.dbpedia.org/benchmark_100.nt.bz2
* The 50% DBPEDIA dataset: http://benchmark.dbpedia.org/benchmark_50.nt.bz2
* The 10% DBPEDIA dataset: http://benchmark.dbpedia.org/benchmark_10.nt.bz2

The 1% DBPEDIA dataset can be created from the 10% dataset by keeping the first (number here) triples. This is done by using the split command

    split -l (number here) benchmark_10.nt

and keeping the first output file. The file should be renamed to 'benchmark_1.nt'.

###Automated evaluation script
We have prepared a script that takes as input the 4 DBPEDIA datasets (namely 1%, 10%, 50% and 100%) and outputs all RDF-type summary graphs, executes queries against the graphs, measures execution time and creates the scalability plots. (url comming soon)

##Evaluation
dd
###Node identification
(comming soon)
###Explanation of the time decrease in the plot
The time measurement depends mainly on the running time of the shortest-path algorithm. Since the 50% dataset contains less triples than the 100% dataset, the corresponding RDF-type summary graphs may contain different shortest paths between the same endpoints. This means that the algorithm would have to examine more nodes (in the RDF-type summary graph of the 50% dataset) in order to find the shortest path. As a result, the query execution time could be greater in the 50% dataset than in the 100% dataset.
(proof comming soon)