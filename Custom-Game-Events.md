> \-----------------------------------------------------------------------------
>
> 🚧 Warning: This page is under construction and has incomplete information!
>
> \-----------------------------------------------------------------------------

OCAP2 supports the addition of calls to integrated functions that will add custom events to the Events feed during playback, alongside kills/connection events.

To record a custom event, we use a CBA server event handler containing a Type along with a Message.
```sqf
["ocap_handleCustomEvent", ["eventType", "eventMessage"]] call CBA_fnc_serverEvent;
```
[Result image x 2 as examples]

---

# Special variables

## color
type of [string](https://community.bistudio.com/wiki/String)

This can be either a side like "WEST", "EAST" (from [`str side _unit`](https://community.bistudio.com/wiki/side)) or a hex code like `#a2b3c4`

# Game types

## Objective Capture

### Captured (`captured`)
Introduced in v1.1.0, 🚧 Work in Progress

Event to show a captured objective, e.g. a flag, vehicle or sector

```sqf
["ocap_handleCustomEvent", ["captured", [
    "flag",
    name _unit,
    str side group _unit,
    "#a2b3c4",
    getPosATL _flag
]]] call CBA_fnc_serverEvent;
```

**Variables**:
- [string](https://community.bistudio.com/wiki/String), objective type (this will define the text & icon, values: `flag`)
- [string](https://community.bistudio.com/wiki/String), unit name
- [color](#color) (optional, default: `""`), unit color (the pulse animation color is defined by this too)
- [color](#color) (optional, default: `""`), objective color
- [position](https://community.bistudio.com/wiki/getPosATL) (optional, default: `nil`), objective position (needed to show the location on the map)

![event preview](https://raw.githubusercontent.com/OCAP2/web/main/docs/customevent_captured.gif "Preview")

## Terminal hacking

### Started terminal hack (`terminalHackStarted`)
Introduced in v1.1.0, 🚧 Work in Progress

Event to show a terminal hack has started.

**Variables**:
- [string](https://community.bistudio.com/wiki/String), unit name
- [color](#color) (optional, default: `""`), unit color
- [color](#color) (optional, default: `""`), terminal icon color
- [string](https://community.bistudio.com/wiki/String) (optional, default: `""`), terminal identifier (needed for `terminalHackCanceled` or `TBD`)
- [position](https://community.bistudio.com/wiki/getPosATL) (optional, default: `nil`), terminal position (needed to show the "active hack" location on the map)
- [number](https://community.bistudio.com/wiki/Number) (optional, default: `0`), count down until hack will be completed, if position is present the marker on the map will disappear once it ran out.

[Result image x 2 as examples]

### Update terminal hack (`terminalHackUpdate`)
Introduced in v1.1.0, 🚧 Work in Progress

Event to update the previous `terminalHackStarted` event

**Variables**:
- [string](https://community.bistudio.com/wiki/String), unit name
- [color](#color) (optional, default: `""`), unit color
- [color](#color) (optional, default: `""`), terminal icon color
- [string](https://community.bistudio.com/wiki/String), terminal identifier (needed to control `terminalHackStarted`)
- [string](https://community.bistudio.com/wiki/String), state (`"interrupted"` to stop it and mark it as failed)

[Result image x 2 as examples]