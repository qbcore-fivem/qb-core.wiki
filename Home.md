# <img src="https://i.imgur.com/qTgl1XP.png" width="50" height="50"> Welcome To The QBCore-Framework

## Config File

```
QBConfig = {} -- Don't Touch

QBConfig.MaxPlayers = GetConvarInt('sv_maxclients', 64) -- Gets max players from config file, default 32

QBConfig.IdentifierType = "steam" -- Set the identifier type (can be: steam, license)

QBConfig.DefaultSpawn = {x=-1035.71,y=-2731.87,z=12.86,a=0.0}

QBConfig.Money = {} -- Don't Touch

QBConfig.Money.MoneyTypes = {['cash'] = 500, ['bank'] = 5000, ['crypto'] = 0 } -- ['type'] = startamount - You can add more money types as well, for example: ['blackmoney'] = 0

QBConfig.Money.DontAllowMinus = {'cash', 'crypto'} -- Money types that the core won't allow to go negative

QBConfig.Player = {} -- Don't Touch

QBConfig.Player.MaxWeight = 120000 -- Max weight a player can carry (currently 120kg, written in grams)

QBConfig.Player.MaxInvSlots = 41 -- Max inventory slots for a player

QBConfig.Player.Bloodtypes = {
    "A+",
    "A-",
    "B+",
    "B-",
    "AB+",
    "AB-",
    "O+",
    "O-",
}

QBConfig.Server = {} -- Don't Touch

QBConfig.Server.closed = false -- Set server closed (no one can join except people with ace permission 'qbadmin.join')

QBConfig.Server.closedReason = "Server Closed" -- Reason message to display when people can't join the server

QBConfig.Server.uptime = 0 -- Time the server has been up.

QBConfig.Server.whitelist = false -- Enable or disable whitelist on the server

QBConfig.Server.discord = "add discord link here" -- Discord invite link

QBConfig.Server.PermissionList = {} -- permission list
```
