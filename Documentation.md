# Commands
###command.add(String name, Function callback)
	command.add("test", function()


	end)

#Util
####util.getOwnID (Number optionalServerID)
	local myID = util.getOwnID()


# Events

####TSL:onClientDisconnected (Number serverID, Number clientData)
```lua
function TSL:onClientDisconnected(sid, clientData)

	print("Disconnected: " .. clientData.username)

end
```
