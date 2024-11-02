WAX allows modders to add/remove or modify model entity behaviors.

Behaviors can be viewed as any functionality of an entity. Without a behavior, a model entity will just be a static prop.

Modifying existing, base game model entity behaviours can be done by modifying the `base.json` config file in `NieRAutomata/wax/behaviors/`.

Modders can isolate their mods by creating new JSON config files in `NieRAutomata/wax/behaviors/` to add behaviours to their mod's model entities, or to overwrite other's existing behaviours.

It is important to know that JSON config files are loaded alphabetically, from top to bottom. So a single file (or multiple) adding multiple behaviors with the same `object_id`, will be overwritten in that order. E.g. you have 2 behavior files; `a_behavior.json` & `b_behavior.json`. Both files declare behaviors to be added to `object_id` `c0610`. Only the last behavior in `b_behavior.json` with that `object_id` will be loaded into the game. (Note: Wildcard `object_id`s will always be loaded at the very end, with lowest priority. Read further to understand more.).

<p align='center'>
  :fire: Behaviour files are hot-reloaded for your convenience, however changes can only be seen after entities are reloaded, which in most instances requires reloading a save or returning to the main menu. :fire:
</p>

## Behavior JSON Format
```json
[
  {
    "object_id": "",
    "behavior": "",
    "group_id": 0
  }
]
```

As you can see, the Behaviour JSON files all contain an array, denoted by the initial opening `[` and final `]`.

The array contains Behavior objects, their data contained within the `{`curly braces`}`, and objects are separated by `,`.

The fields and values inside the Behaviour object contain all the data:
* `object_id` is a 5 digit hexadecimal string, referencing the filename of the model entity this behavior maps to. The first digit prefix is mapped from filename prefix (see [the mapping table](https://github.com/WoefulWolf/wax/wiki/Filename-Prefix-to-Object-Id-Prefix)). The `object_id` string also supports `*` wildcards for mapping multiple `object_id`s to the same Behavior using a single object. Wildcard `object_id`s always have the lowest priority when being loaded.
* `behavior` is a string, selecting the behavior for the given model entity matching this object. It has to match an existing behavior from the [behaviors list](#behaviors-list).
* `group_id` is a signed 32-bit integer, which current use isn't exactly known. For most cases I recommend just copying the `group_id` of another model entity with the same behavior in `base.json`.

**I highly recommend modders to take a look at the `base.json` config file in `NieRAutomata/wax/behaviors/` for an example config of every model entity behavior in the game.**

## Behaviors List
```
Ba0011
Ba0012
Ba0014
Ba0104
Ba0105
Ba0106
Ba0108
Ba0109
Ba0110
Ba0200
Ba0202
Ba0210
Ba0410
Ba0420
Ba0430
Ba0435
Ba0601
Ba0630
Ba0800
Ba1004
Ba1005
Ba1110
Ba2000
Ba2014
Ba2017
Ba2018
Ba3000
Ba3010
Ba3100
Ba4220
BaAccess
Baa000
Baa010
Baa020
Bab000
Bab200
Behavior
BehaviorAnim
BehaviorAppBase
BehaviorAutoDoor
BehaviorBa
BehaviorBed
BehaviorBeltConveyor
BehaviorBg
BehaviorBgOnMove
BehaviorBh
BehaviorBreakableLane
BehaviorBullet
BehaviorC4Bomb
BehaviorCelestialSphere
BehaviorCommunChara
BehaviorCommunHair
BehaviorDoor
BehaviorDrop
BehaviorDropItem
BehaviorElevDoor
BehaviorFish
BehaviorFishChair
BehaviorFishingArea
BehaviorFlightUnit
BehaviorFloatMine
BehaviorFunnel
BehaviorFunnelSkillExecutionSpear
BehaviorFunnelSkillHandModel
BehaviorFunnelSkillNetModel
BehaviorGate
BehaviorHacking
BehaviorHackingBa
BehaviorHackingCelestialSphere
BehaviorHackingGroundCircle
BehaviorHackingGroundCube
BehaviorHackingGroundCylinder
BehaviorHackingGroundFlat
BehaviorHackingGroundHex
BehaviorHackingGroundOct
BehaviorHackingGroundSphere
BehaviorHackingItem
BehaviorHackingStage
BehaviorInstance
BehaviorInterceptArtillery
BehaviorLadder
BehaviorLibraryAccessPoint
BehaviorManualAutoDoor
BehaviorMovableBlock
BehaviorParentedBa
BehaviorPlSitChair
BehaviorPodLaser
BehaviorScaffolding
BehaviorScr
BehaviorSetItem
BehaviorSetItemCorpse
BehaviorSetItemFeed
BehaviorSteamPipe
BehaviorStgBg
BehaviorStgBgItem
BehaviorStgWorld
BehaviorTowerBlock
BehaviorTowerControl
BehaviorTowerElevator
BehaviorTransporter
BehaviorTransporterBa
BehaviorUmMap
BehaviorWeapon
BehaviorWeaponMask
BehaviorWpParent
Bg000a
Bg0082
Bg0090
Bg0110
Bg0130
Bg0150
Bg0151
Bg0210
Bg1100
Bg1610
Bg2041
Bg4002
Bg4021
Bg4222
Bg4440
Bg5032
Bg503a
Bg6000
Bg6001
Bg6004
BgAccess
BgInVisible
BgLegendalyWp
Bga010
Bga100
Bga106
Bga107
Bga200
Bga201
Bgb001
Bgb006
Bgb100
Bgd004
Bgff0f
Bunker
Em0000
Em0010
Em0020
Em0030
Em0030Parts
Em0040
Em0050
Em0060
Em0061
Em0080
Em0090
Em0101
Em0110
Em0110Container
Em0110Parts
Em011e
Em0120
Em1000
Em1010
Em1050
Em1080
Em1090
Em1100
Em2000
Em2000Parts
Em2001
Em2100
Em2100Parts
Em3000
Em3000Parts
Em3004
Em4000
Em4000Core
Em4000Gun
Em4100
Em5000
Em5000Arm
Em5000ArmBig
Em5000Block
Em5000Block2
Em5000FloatFloor
Em5000FloatRubble
Em5000HealBlock
Em7000
Em8000
Em8001
Em8002
Em8800
Em8800Parts
Em9000
Em9000Parts
Em9010
EmBase
EmParts
EndRollEnemy
Es0001
Es4000
EsBase
Et0005
Et000a
Et001a
Et001b
Et001c
Et0020
Et0021
Et0022
Et0023
Et0024
Et0025
Et002c
Et002e
Et1000
Et2000
Et2010
Et2020
HackingBomb
HackingEnemy
It0004
NPC
Pl0000
Pl0013
Pl1010
PlFaceMask
PlParts
PodMask
ef0000
```
