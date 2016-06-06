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
