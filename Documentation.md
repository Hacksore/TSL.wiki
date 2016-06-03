# Commands
###command.add(String name, Function callback)
```lua
command.add("test", function(self, fromID, args)


end)
```

#Util
####util.getOwnID (Number optionalServerID)
```lua
local myID = util.getOwnID()
```

# Events

####TSL:onClientDisconnected (Number serverID, Number clientData)
```lua
function TSL:onClientDisconnected(sid, clientData)

	print("Disconnected: " .. clientData.username)

end
```
