Due to prohibited or read-only code elements, there are certain definitions and fields that cannot be edited via this utility. Attempting to edit them will not result in any errors, the changes simply will not be made.

Below is a list of such items:

***

### Block Definition Fields
All blocks:
* Center
* MirroringCenter
* MirroringX
* MirroringY
* MirroringZ
* MirroringBlock
* Mirrored
* Rotation
* Direction
* RandomRotation
* PriorityModifier
* NotWorkingPriorityMultiplier
* UseNeighbourOxygenRooms
* DLC

Parachute:
* Subparts
* OpeningSequence

Assembler:
* AssemblySpeed

VendingMachine:
* ThrowOutItems

LargeTurretBase:
* SubpartPairing

While most of these can in theory be edited via mod script, it would require a lot of work to enable this for every possible block type. If you find yourself absolutely needing to edit one of these fields, get in touch with me and I might be able to spin you up a standalone script for the specific block type affected.

***

### Character Definition Fields
Basically anything to do with bones, ragdoll, or animation mappings. (Some of these could probably be done but I see no reason to bother.)

***

### Welder HandItem Definition fields
* FlameEffect

***

### Particle Definition Fields
* ParticleGenerations
* ParticleLights

Unlucky.

***

### Weapon Definition Fields
* RecoilMultiplierDataNames
* RecoilMultiplierDataVerticals
* RecoilMultiplierDataHorizontals

***

### Planet Generator Fields
There are a number of major fields in Planet Generator Definitions that are not accessible:
* CloudLayers
* AtmosphereSettings
* EnvironmentItems
* MesherPostprocessing

However! These fields *can* be copied from other definitions that exist in the game. So if you want to do this, you will need to create a second Planet Generator Definition with the settings to copy (make sure you define this in a proper sbc file so the game loads it); then add a new field to the ModAdjuster definition called one of the following (whichever is relevant):  
* InheritCloudLayersFrom
* InheritAtmosphereSettingsFrom
* InheritMesherPostprocessingFrom
* InheritEnvironmentItemsFrom

Put the subtypeId of the definition you want to copy from into this field, and you're set. For example:
`<InheritCloudLayersFrom>Triton</InheritCloudLayersFrom>`
