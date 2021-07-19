# Introduction
When built with `USE_LUA_PLUGINS` (enabled by default), koinonia will load all files in `./plugins` as Lua plugins.  Plugins are run on the server, they enable koinonia to be tweaked to the admin's content.  Koinonia will call your plugin's callback methods when their corresponding events occur.  Plugins have the ability to send WebSocket messages and arbitrary JavaScript to clients.

### pitfall warning: Lua Restrictions
It should be noted that plugins don't have access to all standard Lua functions for security.  Currently, only `table`, `string`, and `math` are exposed to plugins.  This may change in the future.

# Callback Functions
| Function Name | Callback Condition |
| --- | --- |
| `on_join(uuid)` | called when the WebSocket is created (page load/reload) |
| `on_leave(uuid)` | called when the WebSocket is closed (page close/reload) |
| `on_msg(uuid, msg)` | called when a WebSocket is sent to the server where `type` is `plugin` AND `id` is your plugin's id |

### pitfall warning: Callback Scope
Koinonia looks for these functions in the global scope, **if you declare them as local koinonia will silently fail**.  You have been warned!

# Provided Functions
| Function Name | Description |
| --- | --- |
| `print(msg)` | wrapper around `std::cout << msg << std::endl` |
| `get_id()` | returns your plugin's id as an integer |
| `send_module(uuid, script)` | sends `script` to the participant specified with `uuid` which is then executed as JavaScript |
| `send_msg(uuid, msg)` | sends a WebSocket to the participant specified with `uuid` that contains your plugin's id and `msg` |

# Minimal Example
```lua
-- print a participant's uuid when they join
function on_join(uuid)
  print(uuid)
end
```