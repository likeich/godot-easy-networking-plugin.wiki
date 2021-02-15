The NetworkSyncer nodes are designed in a way to allow for custom interpolation and setting of variables in the parent object. This is useful to allow the user to easily decide how to handle data being applied to the parent node and this solves many problems that can occur with network syncing.

## Custom Setting Configurations

The methods that can be created in the parent object script of a NetworkSyncer node are listed below. These custom functions will be written in the parent script of the NetworkSyncer node.

* interpolate_*variable name*(old_data, new_data, interpolation_ratio)

Where *variable name* is the name of the property being interpolated. For example, if the translation is to be interpolated, the custom function would be called interpolate_translation(old, new, ratio). Using these variables, a custom interpolation function can be written. This can only be used for properties in the Synced Properties variable. An example can be found below.

![til](https://github.com/likeich/Godot-Easy-Networking-Plugin/blob/main/github_assets/InterpolationExample.png?raw=true)

***

* net_set_*variable name*(value)

Where *variable name* is the name of the property being interpolated. This is used to have custom code for when a value is changed. An example of this can be found in the color changer code in the example project. This is useful because when values are synced over the network, the results are not always seen. This custom method can be used for variables in both the Synced Properties and Synced Booleans.

For example, when the color of a player object in the example project is changed, the color change cannot be seen on the other servers or clients. The value is being synced correctly, so why is there no visible change? It is because the change of the variable is never checked for in any of the code. The net_set_ custom function fixes this by running custom code when a value is changed. Example below. 

![til](https://github.com/likeich/Godot-Easy-Networking-Plugin/blob/main/github_assets/NetSetExample.png?raw=true)