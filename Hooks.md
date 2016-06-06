##### hook.add("ClientDisconnected", String uniqueIdentifier function(Number serverID, Number clientData)
```lua
hook.add("ClientDisconnected", "clientDisconnect", function(serverID, clientData

	print("Disconnected: " .. clientData.username)

end
```
