# <img src="https://i.imgur.com/qTgl1XP.png" width="50" height="50"> Server-Side Functions and Usage

## QBCore.Functions.ExecuteSql

This is an alternative to using the ghmattimysql export

```
QBCore.Functions.ExecuteSql = function(wait, query, cb)
	local rtndata = {}
	local waiting = true
	exports['ghmattimysql']:execute(query, {}, function(data)
		if cb ~= nil and wait == false then
			cb(data)
		end
		rtndata = data
		waiting = false
	end)
	if wait then
		while waiting do
			Citizen.Wait(5)
		end
		if cb ~= nil and wait == true then
			cb(rtndata)
		end
	end
	return rtndata
end
```

## QBCore.Functions.GetIdentifier

Returns the players identifier (depends on config whether steam or license)

```
QBCore.Functions.GetIdentifier = function(source, idtype)
	local idtype = idtype ~=nil and idtype or QBConfig.IdentifierType
	for _, identifier in pairs(GetPlayerIdentifiers(source)) do
		if string.find(identifier, idtype) then
			return identifier
		end
	end
	return nil
end
```

## QBCore.Functions.GetSource

Checks for players in the server and matches them up by identifier

```
QBCore.Functions.GetSource = function(identifier)
	for src, player in pairs(QBCore.Players) do
		local idens = GetPlayerIdentifiers(src)
		for _, id in pairs(idens) do
			if identifier == id then
				return src
			end
		end
	end
	return 0
end
```

## QBCore.Functions.GetPlayer

Gets the designated player and returns them (used for getting player data)

```
QBCore.Functions.GetPlayer = function(source)
	if type(source) == "number" then
		return QBCore.Players[source]
	else
		return QBCore.Players[QBCore.Functions.GetSource(source)]
	end
end
```

## QBCore.Functions.GetPlayerByCitizenId

Finds a specific player from the list of players in the server by their citizen id

```
QBCore.Functions.GetPlayerByCitizenId = function(citizenid)
	for src, player in pairs(QBCore.Players) do
		local cid = citizenid
		if QBCore.Players[src].PlayerData.citizenid == cid then
			return QBCore.Players[src]
		end
	end
	return nil
end
```

## QBCore.Functions.GetPlayerByPhone

Finds a specific player from the list of players in the server by phone number

```
QBCore.Functions.GetPlayerByPhone = function(number)
	for src, player in pairs(QBCore.Players) do
		local cid = citizenid
		if QBCore.Players[src].PlayerData.charinfo.phone == number then
			return QBCore.Players[src]
		end
	end
	return nil
end
```

## QBCore.Functions.GetPlayers

Returns a table of players currently in the server (use for onesync)

```
QBCore.Functions.GetPlayers = function()
	local sources = {}
	for k, v in pairs(QBCore.Players) do
		table.insert(sources, k)
	end
	return sources
end
```

## QBCore.Functions.CreateCallback

Creates a useable callback

```
QBCore.Functions.CreateCallback = function(name, cb)
	QBCore.ServerCallbacks[name] = cb
end
```

## QBCore.Functions.TriggerCallback

Triggers a useable callback that has been created

```
QBCore.Functions.TriggerCallback = function(name, source, cb, ...)
	if QBCore.ServerCallbacks[name] ~= nil then
		QBCore.ServerCallbacks[name](source, cb, ...)
	end
end
```

## QBCore.Functions.CreateUseableItem

Makes an item useable

```
QBCore.Functions.CreateUseableItem = function(item, cb)
	QBCore.UseableItems[item] = cb
end
```

##

```

```

##

```

```

##

```

```

##

```

```

##

```

```

##

```

```

##

```

```

##

```

```

##

```

```

##

```

```

##

```

```

##

```

```

##

```

```

##

```

```
