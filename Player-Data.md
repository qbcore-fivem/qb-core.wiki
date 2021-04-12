# <img src="https://i.imgur.com/qTgl1XP.png" width="50" height="50"> How To Use/Retrieve Player Data

## Client Side
```
local Player = QBCore.Functions.GetPlayerData() <-- Client is automatically the source so no need to specify
local citizenid = Player.citizenid  <-- See here I do NOT have to put "PlayerData"
```

## Server Side
```
local Player = QBCore.Functions.GetPlayer(source) <-- Have to specify the source
local citizenid = Player.PlayerData.citizenid  <-- See here i DO have to put "PlayerData"
```

## Available Data To Retrieve

* **PlayerData.citizenid** -> _Returns player's citizen id_

* **PlayerData.steam** -> _Returns player's steam id_

* **PlayerData.license** -> _Returns player's rockstar id_

* **PlayerData.name** -> _Returns player's name_

* **PlayerData.cid** -> _Returns player's in-game id_

* **PlayerData.money['cash']** -> _Returns the player's cash amount_

* **PlayerData.money['bank']** -> _Returns the player's bank amount_

* **PlayerData.charinfo** -> _Returns a table of the player's character info_

* **PlayerData.charinfo.firstname** -> _Returns player's characters first name_

* **PlayerData.charinfo.lastname** -> _Returns player's characters last name_

* **PlayerData.charinfo.birthdate** -> _Returns player's characters birth date_

* **PlayerData.charinfo.gender** -> _Returns player's characters gender_

* **PlayerData.charinfo.nationality** -> _Returns player's characters nationality_

* **PlayerData.charinfo.phone** -> _Returns player's characters phone number_

* **PlayerData.charinfo.account** -> _Returns player's characters bank account number_

* **PlayerData.metadata** -> _Returns a table of the player's metadata_

* **PlayerData.metadata["hunger"]** -> _Returns player's hunger level_

* **PlayerData.metadata["thirst"]** -> _Returns player's thirst level_

* **PlayerData.metadata["stress"]** -> _Returns player's stress level_

* **PlayerData.metadata["isdead"]** -> _Returns player's death status_

* **PlayerData.metadata["inlaststand"]** -> _Returns player's last stand status_

* **PlayerData.metadata["armor"]** -> _Returns player's armor level_

* **PlayerData.metadata["ishandcuffed"]** -> _Returns player's handcuff status_
   
* **PlayerData.metadata["tracker"]** -> _Returns if player is wearing a tracker_

* **PlayerData.metadata["injail"]** -> _Returns player's jail status_

* **PlayerData.metadata["jailitems"]** -> _Returns a table of the player's jail items_

* **PlayerData.metadata["status"]** -> _Returns a table of the player's status_

* **PlayerData.metadata["phone"]** -> _Returns a table of the player's phone data_

* **PlayerData.metadata["fitbit"]** -> _Returns a table of the player's fitbit data_

* **PlayerData.metadata["commandbinds"]** -> _Returns a table of the player's binds_

* **PlayerData.metadata["bloodtype"]** -> _Returns the player's blood type_

* **PlayerData.metadata["dealerrep"]** -> _Returns the player's dealer rep amount_

* **PlayerData.metadata["craftingrep"]** -> _Returns the player's crafting rep amount_

* **PlayerData.metadata["attachmentcraftingrep"]** -> _Returns the player's attachment crafting rep amount_

* **PlayerData.metadata["currentapartment"]** -> _Returns the player's current apartment_

* **PlayerData.metadata["jobrep"]** -> _Returns the player's job rep amount_

* **PlayerData.metadata["callsign"]** -> _Returns the player's callsign_

* **PlayerData.metadata["fingerprint"]** -> _Returns the player's fingerprint_

* **PlayerData.metadata["walletid"]** -> _Returns the player's wallet id_

* **PlayerData.metadata["criminalrecord"]** -> _Returns a table of the player's criminal record_

* **PlayerData.metadata["licences"]** -> _Returns a table of the player's licenses_

* **PlayerData.metadata["inside"]** -> _Returns a table of the player's inside info_

* **PlayerData.metadata["phonedata"]** -> _Returns a table of the player's phone data (installed apps)_

* **PlayerData.job** -> _Returns a table of the player's job info_

* **PlayerData.job.name** -> _Returns the player's job name_

* **PlayerData.job.label** -> _Returns the player's job label_

* **PlayerData.job.payment** -> _Returns the player's job payment amount_

* **PlayerData.job.onduty** -> _Returns the player's duty status_

* **PlayerData.gang** -> _Returns a table of the player's gang info_

* **PlayerData.gang.name** -> _Returns the player's gang name_

* **PlayerData.gang.label** -> _Returns the player's gang label_

* **PlayerData.position** -> _Returns the player's position_