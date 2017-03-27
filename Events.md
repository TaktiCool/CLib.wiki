# Events

## Engine/Script Triggered
Name | Arguments | Informations
-- | -- | ----
missionStarted | None | Code gets executed immediately when missionStarted has already fired.
entityCreated | New Object
playerChanged | 0: New Player `Object` <br> 1: Old Player `Object` (objNull if it doesn't exist)
playerInventoryChanged | None
visibleMapChanged | Map Visible `Bool`
playerSideChanged | 0: New Player `Side` <br> 1: Old Player `Side`
cursorTargetChanged | cursorTarget `Object`
cursorObjectChanged | cursorObject `Object`
groupUnitsChanged | Array of Units in current players Group `Array<Objects>`
playerJoined | Joined Player `Object`
currentThrowableChanged | 0: New currentThrowable <br> 1: Old currentThrowable
currentWeaponChanged | 0: New currentWeapon <br> 1: Old currentWeapon
vehicleChanged | 0: New Vehicle <br> 1: Old Vehicle
assignedVehicleRoleChanged | 0: New assignedVehicleRole <br> 1: Old assignedVehicleRole
sideChanged | 0: New `Side` <br> 1: Old `Side`
groupChanged | 0: New `Group` <br> 1: Old `Group`
leaderChanged | 0: New Leader `Object` <br> 1: Old Leader `Object`
getConnectedUAVChanged | 0: New UAV `Object` <br> 1: Old UAV `Object`
currentVisionModeChanged |  0: New VisionMode <br> 1: Old VisionMode
InventoryOpened | Vanilla InventoryOpen Arguments
Killed | Vanilla Killed Arguments
Respawn | Vanilla Respawn Arguments 
AnimStateChanged | Vanilla AnimStateChanged Arguments
DrawMapGraphics | None | Require the `MapGraphics` Module

## User Triggerable
Name | Arguments | Description
-- | -- | ---- 
hideObject | 0: `Object` that should get un/hidden <br> 1: `Bool` Status of hiding | Event should get executed as a serverEvent
enableSimulation | 0: `Object` whose simulation should be toggled <br> 1: `Bool` Status of simulation | Event should get executed as a serverEvent
assignCurator | 0: Player `Object` <br> 1: Curator `Object` | Event should get executed as a serverEvent
unassignCurator | Curator `Object` | Event should get executed as a serverEvent
addCuratorEditableObjects | 0: Curator `Object` <br> 1: `[objects, addCrew]` | Event should get executed as a serverEvent
fixFloating | `Object` for Fixfloating | Event should get executed where the object is local
playMove | 0: `Object` that plays the Move <br> 1: Move to play as `String` |  Event should get executed where the object is local
playMoveNow | 0: `Object` that plays the Move <br> 1: Move to play as `String` | Event should get executed where the object is local
switchMove | 0: `Object` that play the Move <br> 1: Move to play as `String`
setVectorUp | 0: `Object` <br> 1: Vector | Event should get executed where the object is local
allowDamage | 0: `Object` <br> 1: Status as `Bool` | Event should get executed where the object is local
setFuel | 0: `Object` <br> 1: Value of Fuel as `Number` | Event should get executed where the object is local
removeMagazineTurret | 0: `Object` <br> 1: Args | Event should get executed where the object is local
addMagazineTurret | 0: `Object` <br> 1: Args | Event should get executed where the object is local
deleteGroup | `Group`| Event should get executed where the object is local
selectLeader | 0: `Group` <br> 1: New Leader `Object` | Event should get executed where the group is local
setMimic | 0: Unit `Object` <br> 1: Mimic as `String`
setVehicleVarName | 0: `Object` 1: Vehicle name as `String`
