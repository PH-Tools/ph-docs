# thermal_bridge_collection

The Thermal Bridges assigned to an HB Room, shared safely between HB Rooms.

**Source**: `honeybee_ph/thermal_bridge_collection.py`

---

## ThermalBridgeCollection

The set of Thermal Bridges assigned to an HB Room.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `identifier` | `Optional[str]` | The identifier of this set of runs, or None when it is empty. |

### Methods

#### values()

The read-only runs, ordered by identifier.

**Returns**: `Tuple[PhThermalBridge, ...]`

#### items()

The (identifier, run) pairs, ordered by identifier.

**Returns**: `Tuple[Tuple[str, PhThermalBridge], ...]`

#### with_added(bridges)

Return the collection with the runs added. Return this collection if nothing changes.

| Arg | Type | Description |
|-----|------|-------------|
| `bridges` | `Iterable[PhThermalBridge] | ThermalBridgeCollection` | The runs to add. |

**Returns**: `ThermalBridgeCollection`

#### without(identifiers)

Return the collection without the named runs. Return this collection if nothing changes.

| Arg | Type | Description |
|-----|------|-------------|
| `identifiers` | `Iterable[Any]` | The identifiers of the runs to remove. An identifier that is not in the collection is ignored. |

**Returns**: `ThermalBridgeCollection`

#### *classmethod* union(collections)

Return every distinct run in the collections, reusing an input that already holds them all.

| Arg | Type | Description |
|-----|------|-------------|
| `collections` | `Iterable[ThermalBridgeCollection]` | The collections to combine. Many HB Rooms usually share a few collections; each is read once. |

**Returns**: `ThermalBridgeCollection`

#### *classmethod* for_rooms(rooms)

Return the distinct runs assigned to a group of HB Rooms, such as one Building Segment.

| Arg | Type | Description |
|-----|------|-------------|
| `rooms` | `Iterable[Any]` | — |

**Returns**: `ThermalBridgeCollection`

#### transformed(method, *args)

Return the collection with a Honeybee geometry transform applied to every run.

| Arg | Type | Description |
|-----|------|-------------|
| `method` | `str` | One of 'move', 'rotate', 'rotate_xy', 'reflect' or 'scale'. |
| `*args` | `Any` | The arguments of that PhThermalBridge method. |

**Returns**: `ThermalBridgeCollection`

#### prefixed(prefix)

Return a physical copy of every run, with identifiers derived from the prefix.

| Arg | Type | Description |
|-----|------|-------------|
| `prefix` | `str` | The Honeybee prefix of the copied HB Rooms. |

**Returns**: `ThermalBridgeCollection`

---
