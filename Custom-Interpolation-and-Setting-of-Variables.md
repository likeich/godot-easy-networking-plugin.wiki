The NetworkSyncer nodes are designed in a way to allow for custom interpolation and setting of variables in the parent object. This is useful to allow the user to easily decide how to handle data being applied to the parent node and this solves many problems that can occur with network syncing.

## Custom Setting Configurations

The methods that can be created in the parent object script of a NetworkSyncer node are listed below. These custom functions will be written in the parent script of the NetworkSyncer node.

* interpolate_<variable name>(old_data, new_data, interpolation_ratio)

Where <variable name> is the name of the property being interpolated. For example, if the translation is to be interpolated, the custom function would be called interpolate_translation(old, new, ratio). Using these variables, a custom interpolation function can be written. An example can be found below.

