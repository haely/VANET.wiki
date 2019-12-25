
Initial clustering and head election:
The node with the lowest ID announces itself as the head and forms a cluster with the nodes in a set radius from itself. These nodes are now members of the cluster headed by the node with the lowest ID. The same process is repeated for the rest of the nodes.
Based solely on the location, clusters are formed and a temporary head is elected (lowest ID). Cluster members compute the mean position of all the nodes in the cluster. The cluster member closest to the mean position is elected as the new cluster head. This cluster head then 