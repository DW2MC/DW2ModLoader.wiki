# Description

The content definition document context.

This is the start of a content patch YAML document. This is where you pick which definition root context to work in.

Each definition root context is named after it's [content definition type](./Content-definition-types) in Distant Worlds 2.

## Instructions

Inside of a definition context, you have access to some instructions.

### `state:`
Modify the shared global state, either creating or modifying variables.

### `add:`
Add a new definition object.

### `remove:`
Remove an existing definition object by its ID.

### `remove-all:`
***Not yet implemented.***
Remove existing definition objects by matching a `$where` clause.
Use a `$where` clause to describe which to remove by resolving as true or non-zero.

### `update:`
Modify an existing definition object by its ID.

Only in the case of [EmpirePolicy](./DistantWorlds.Types.EmpirePolicy), this may look similar to `update-all:`.
- You must use a `$where` clause to describe which to update by resolving as true or non-zero similar to `update-all:`, however you have access to `empire`.
- This is applied at the creation of an `EmpirePolicy` so will occur when empires are generated, which may theoretically occur even while the game is running.

### `update-all:`
Modify existing definition objects by matching a `$where` clause.
Use a `$where` clause to describe which to update by resolving as true or non-zero.

### `template:`
***Not yet implemented.***
Make a new copy of a definition object but with a new ID.

## Supported definition root contexts
The following are all of the content definitions contexts currently supported.
 - [ArmyTemplate](./DistantWorlds.Types.ArmyTemplate#Content-definition-root-context)
 - [Artifact](./DistantWorlds.Types.Artifact#Content-definition-root-context)
 - [CharacterAnimation](./DistantWorlds.Types.CharacterAnimation#Content-definition-root-context)
 - [CharacterRoom](./DistantWorlds.Types.CharacterRoom#Content-definition-root-context)
 - [ColonyEventDefinition](./DistantWorlds.Types.ColonyEventDefinition#Content-definition-root-context)
 - [ComponentDefinition](./DistantWorlds.Types.ComponentDefinition#Content-definition-root-context)
 - [CreatureType](./DistantWorlds.Types.CreatureType#Content-definition-root-context)
 - [DesignTemplate](./DistantWorlds.Types.DesignTemplate#Content-definition-root-context)
 - [EmpirePolicy](./DistantWorlds.Types.EmpirePolicy#Content-definition-root-context)
 - [FleetTemplate](./DistantWorlds.Types.FleetTemplate#Content-definition-root-context)
 - [GameEvent](./DistantWorlds.Types.GameEvent#Content-definition-root-context)
 - [Government](./DistantWorlds.Types.Government#Content-definition-root-context)
 - [LocationEffectGroupDefinition](./DistantWorlds.Types.LocationEffectGroupDefinition#Content-definition-root-context)
 - [OrbType](./DistantWorlds.Types.OrbType#Content-definition-root-context)
 - [PlanetaryFacilityDefinition](./DistantWorlds.Types.PlanetaryFacilityDefinition#Content-definition-root-context)
 - [Race](./DistantWorlds.Types.Race#Content-definition-root-context)
 - [ResearchProjectDefinition](./DistantWorlds.Types.ResearchProjectDefinition#Content-definition-root-context)
 - [Resource](./DistantWorlds.Types.Resource#Content-definition-root-context)
 - [ShipHull](./DistantWorlds.Types.ShipHull#Content-definition-root-context)
 - [TroopDefinition](./DistantWorlds.Types.TroopDefinition#Content-definition-root-context)
