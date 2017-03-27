# Events
Name = Event name  
Arguments = Arguments the function need 

## Engine/Script Triggered
Name | Arguments | Locality | Description | Additional Informations
-- | -- | ---- | - | -
missionStarted | None | local to client |  | code gets instanted executed when missionStarted allready run.
playerChanged | 0: New Player `Object` <br> 1: Old Player `Object` (if not exist objNull) | local to client
playerInventoryChanged | None | local to client
visibleMapChanged | Map Visible `Bool` | local to client
playerSideChanged | 0: New Player `Side` <br> 1: Old Player `Side` | local to client
cursorTargetChanged | cursorTarget `Object` | local to client
cursorObjectChanged | cursorObject `Object` | local to client
groupUnitsChanged | Array of Units in current players Group `Array<Objects>` | local to client
playerJoined | Joined Player `Object` | global
currentThrowableChanged | 0: New currentThrowable <br> 1: Old currentThrowable
currentWeaponChanged | 0: New currentWeapon <br> 1: Old currentWeapon
vehicleChanged | 0: New Vehicle <br> 1: Old Vehicle
assignedVehicleRoleChanged | 0: New assignedVehicleRole <br> 1: Old assignedVehicleRole
sideChanged | 0: New Side <br> 1: Old Side
groupChanged | 0: New `Group` <br> 1: Old `Group`
leaderChanged | 0: New Leader `Object` 1: Old Leader `Object`
getConnectedUAVChanged | 0: New UAV `Object` 1: Old UAV `Object`
currentVisionModeChanged |  0: New VisionMode 1: Old VisionMode
InventoryOpened | Vanilla InventoryOpen Arguments
Killed | Vanilla Killed Arguments
Respawn | Vanilla Respawn Arguments 
AnimStateChanged | Vanilla AnimStateChanged Arguments

## User Triggerable
Name | Arguments | Parameter | Description | Extra
-------| --------- | -------- | ----------- | -----

