## Description

## Methods
| Return Type| Method Name and Parameters|
| ------------- |:-------------:| 
| bool      | is_server   | 
| void     | register_player_data(data: Dictionary) | 
| String | get_local_ip     | 
| void | start_server(port: int = DEFAULT_PORT, max_players: int = MAX_PLAYERS)    |   
| void| start_client(address: String = "127.0.0.1", port: int = DEFAULT_PORT)     | 
| void| exit  | 
| array | create_players(player_object: PackedScene, their_paren: Node)| 
| void | show_debug |
| void| start_game(scene_path: String) |

## Method Descriptions

* bool is_server(data: Dictionary)

Returns true if the caller is the server for the network.

* void register_player_data(data: Dictionary)

A remotesync function that registers player data on the server and all clients. It also emits the "player_data_changed" signal. An example can be found in the example lobby.

* String get_local_ip

Returns the ip address of the OS tha starts with 192 or "" if it does not exist. This does not work on all machines.

* void start_server(port: int = DEFAULT_PORT, max_players: int = MAX_PLAYERS)

Creates a server using the parameters received or the default values in the global. Adds the server to the player_id list.

* void start_client(address: String = "127.0.0.1", port: int = DEFAULT_PORT)

Creates a networking client at the received address and port, or the defaults if not sent.