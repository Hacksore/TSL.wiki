Hooks allow you to add a function callback on a certain event

```lua
hook.add("ClientDisconnected", String uniqueIdentifier function(Number serverID, Number clientData)
```

```lua
hook.add("ClientDisconnected", "clientDisconnect", function(serverID, clientData

	print("Disconnected: " .. clientData.username)

end
```
