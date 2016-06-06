Hooks allow you to add a function callback on a certain event

```lua
hook.add(hookName, uniqueIdentifier, callback)
```

Adding a hook that will fire on a certain event.
```lua
hook.add("ClientDisconnected", "clientDisconnect", function(serverID, clientData

	print("Disconnected: " .. clientData.username)

end
```

Calling a hook that would execute the callback of any hook that was added via hook.add and has the same hookName.
```lua
hook.call("MuchWow")
```