# Network Syncer Node Overview

## Description
The Network Syncer node is attached to an object that has properties that will be synced over the network. This node is the backbone of the plugin and handles all of the networking with little to no code required. This node must be the child of the node it is networking. A single object can theoretically have infinite Network Syncer nodes as long as their root node is assigned to a uniquely named object. An example of where this would be useful can be found in my personal game where, as you can see below, the main player object has a NetworkSyncer node and the player weapon manager has it's own NetworkSyncer node as well.

<Insert Tree pic here>