 - [[Commands]]
 - [[Util]]
 - [[Hooks]]

# Commands
##### command.add(String name, Function callback)
```lua
command.add("test", function(self, fromID, args)


end)
```

#Util
##### util.getOwnID(Number optionalServerID)
```lua
local myID = util.getOwnID()
```

# Hooks

##### hook.add("ClientDisconnected", String uniqueIdentifier function(Number serverID, Number clientData)
```lua
hook.add("ClientDisconnected", "clientDisconnect", function(serverID, clientData

	print("Disconnected: " .. clientData.username)

end
```
