Welcome to the RDP_to_JSON wiki!

This is a C programme to create a JSON file from a taxonomy assignment from the RDP classifier (https://rdp.cme.msu.edu/) combined with totals for abundances for the OTUs, in order to create a sunburst partition graph (see http://bl.ocks.org/mbostock/4063423).

To compile the code simply run:

`cc RDP_to_JSON.c -o RDP_to_JSON`

(ignore the warnings)

Then run the tool using the provided examples with:

`./RDP_to_JSON allrank_OTU.fas_classified.txt OTU_totals.txt 80`

Where:

"allrank_OTU.fas_classified.txt" is the unchanged output from the allrank results from the RDP classifier

"OTU_totals.txt" is a file detailing the abundance of each OTU.

"80" represents a cutoff for the classification (representing 80%).

This produces a file called "taxonomy.json", which is loaded from the provided "index.html" to display the starburst graph.

To see this and other visualisations of the JSON in action, check the following:

 [sunburst](http://rawgit.com/ChrisCreevey/RDP_to_JSON/master/index.html)

 [sequential sunburst](http://rawgit.com/ChrisCreevey/RDP_to_JSON/master/sequential_sunburst.html)

 [treemap](http://rawgit.com/ChrisCreevey/RDP_to_JSON/master/treemap.html)

 [bubble chart](http://rawgit.com/ChrisCreevey/RDP_to_JSON/master/bubble_chart.html)

 [circle packing](http://rawgit.com/ChrisCreevey/RDP_to_JSON/master/circle_packing.html)



