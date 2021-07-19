# Introduction
When build with `USE_LUA_PLUGINS` (enabled by default), koinonia will load all files in `./plugins` as Lua plugins.  Plugins are run on the server, they enable koinonia to be tweaked to the admin's content.  Koinonia will call your plugin's callback methods when their corresponding events occur.  Plugins have the ability to send WebSocket messages, and arbitrary JavaScript to clients.

### pitfall warning: Lua Restrictions
It should be noted that plugins don't have access to all standard Lua functions for security.  Currently, only `table` and `string` are exposed to plugins.  This may change in the future.

# Callback Functions
| Function Name | Callback Condition |
| --- | --- |
| on_join | called when the WebSocket is created (page load/reload) |
| on_leave | called when the WebSocket is closed (page close/reload) |
| on_msg | called when a WebSocket is sent to the server where `type` is `plugin` AND `id` is your plugin's id |

# Minimal Example
```lua
function on_join(uuid)
  print(uuid)
end
```