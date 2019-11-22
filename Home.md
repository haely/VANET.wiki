Welcome to the VANET wiki!

Both the codes in this repo implement multi-layer clustering in VANETs in Python.
Clustering_global.py uses a global mean for cluster formation.
Clustering_local.py creates clusters without any global knowledge.

Both the codes:-
This program implements multi-layer clustering in VANETs. The user provides the number of nodes for simulation, the speed of the nodes, the update time after which the plots are updated, and the number of simulations before forming clusters.
For global clustering:
4 layer 1 clusters are formed in the 4 quadrants
2 layer 2 clusters are formed in the + and - Y axis
All the nodes begin at a random position in a 2D space ranging from -250 m to +250 m in both directions.
The nodes travel at a constant speed provided by the input in any of the four directions. The nodes randomly keep
on changing the direction after the clusters are formed.
Each node has attributes:
    unique ID
    current speed vector
    current position vector
    current direction           1:+X, 2:+Y, 3:-X, 4:-Y 
    a list of last 5 speed vectors
    a list of last 5 position vectors
    a list of last 5 directions
    color:          Represents 1 of the 4 clusters
    marker:         Represents the node status: a dot for cluster members, square for cluster heads
    edge colors:    Represents the cluster layer: No edge color for layer 1, layer 2 has blue or red edge colors
