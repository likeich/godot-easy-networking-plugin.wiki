## Description
The Network Syncer node is attached to an object that has properties that will be synced over the network. 

This node is the backbone of the plugin and handles all of the networking with little to no code required. 

This node must be the child of the node it is networking. A single object can theoretically have infinite Network Syncer nodes as long as their root node is assigned to a uniquely named object. An example of where this would be useful can be found in my personal game where, as you can see below, the main player object has a NetworkSyncer node and the player weapon manager has it's own NetworkSyncer node as well.

<Insert Tree pic here>

## Properties
| Type          | Name          | Default|
| ------------- |:-------------:| -----:|
| NodePath      | Root Node     | null |
| bool     | Server Owned|   false |
| PoolStringArray | Synced Properties      |    empty |
| PoolStringArray | Synced Booleans     |    empty |
| int| Updates Per Second     |    60|
| bool| Print Latency     |    false|

## Property Descriptions
* Root Node - NodePath

This is the root of the Network Syncer node. The "root" is the node of the scene that will be uniquely named. This is NOT the node that will be networked, that is the parent of the NetworkSyncer node. The purpose of the root node is to be uniquely named so that the NetworkSyncer nodes can be cached to a unique path. If this is not set correctly, the syncing will break.

* Server Owned - Boolean

This sets who owns the object and will be in control of its variables. If true, the server will own this node and handle that. This is useful when creating world objects that the server will handle.

* Synced Properties - PoolStringArray

This is an array where the properties to be synced will be typed. Any value that the parent has can be synced in this manner. Examples of properties that can be synced are: translations, transforms, velocity, or any other custom properties.

* Synced Booleans - PoolString Array

This is used in a similar way to the Synced Properties property. The name of the boolean variable can be typed in the array and will be synced automatically.