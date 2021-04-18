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

## Server.cfg
```
# FiveM Core Resources
ensure mapmanager
ensure spawnmanager
ensure sessionmanager
ensure debug
ensure baseevents
ensure chat

# Dependencies
ensure ghmattimysql
ensure bob74_ipl
ensure connectqueue
ensure LegacyFuel
ensure warmenu

# QBCore Core Resources
ensure qb-core
ensure qb-logs
ensure qb-multicharacter
ensure qb-spawn
ensure qb-inventory
ensure qb-hud
ensure qb-weapons
ensure qb-garages
ensure qb-smallresources

# # QBCore resources
ensure qb-admin
ensure qb-afk
ensure qb-ambulancejob
ensure qb-anticheat
ensure qb-apartments
ensure qb-banking
ensure qb-bankrobbery
ensure qb-blackjack
ensure qb-bossmenu
ensure qb-builderjob
#ensure qb-busjob -- Currently Broken
ensure qb-carwash
ensure qb-casino
ensure qb-cityhall
ensure qb-clothing
ensure qb-coke
ensure qb-commandbinding
ensure qb-companies
ensure qb-crafting
ensure qb-crypto
ensure qb-customs
ensure qb-diving
ensure qb-doorlock
ensure qb-drugs
ensure qb-fitbit
ensure qb-gangs
ensure qb-garages
ensure qb-garbagejob
ensure qb-hotdogjob
ensure qb-houserobbery
ensure qb-houses
ensure qb-hud
ensure qb-ifruitstore
ensure qb-interior
ensure qb-jewelery
ensure qb-keyminigame
ensure qb-lapraces
ensure qb-lawyerjob
ensure qb-lockpick
ensure qb-mechanicjob
ensure qb-methlab
ensure qb-moneysafe
ensure qb-newsjob
ensure qb-oxyrun
ensure qb-pawnshop
ensure qb-phone
ensure qb-ping
ensure qb-policejob
#ensure qb-printer -- Currently Broken
ensure qb-radialmenu
ensure qb-recyclejob
ensure qb-scoreboard
ensure qb-scrapyard
ensure qb-shops
ensure qb-skillbar
ensure qb-storerobbery
ensure qb-streetraces
ensure qb-taxijob
ensure qb-towjob
ensure qb-traphouse
ensure qb-truckerjob
ensure qb-truckrobbery
ensure qb-tunerchip
ensure qb-vehiclefailure
ensure qb-vehiclekeys
ensure qb-vehiclepush
ensure qb-vehiclesales
ensure qb-vehicleshop
ensure qb-vineyard
ensure qb-weathersync
ensure qb-weed
```