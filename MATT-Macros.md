- [How to Use](#how-to-use)
- [Included Macros](#included-macros)
  - [Adjust Ability Clock](#adjust-ability-clock)
  - [Adjust Resource Points](#adjust-resource-points)
  - [Apply Damage](#apply-damage)
  - [Generic Resource Adjustment](#generic-resource-adjustment)
  - [Increment ZP](#increment-zp)
  - [Remove Status Effects](#remove-status-effects)
  - [Reset ZP](#reset-zp)
  - [Resources To Max](#resources-to-max)


This is a collection of macros intended to be triggered by [Advanced Macros](https://foundryvtt.com/packages/advanced-macros), such as with [Monk's Active Tile Triggers](https://foundryvtt.com/packages/monks-active-tiles/) in order to perform some basic operations on tokens in a scene.

Each of these macros is compatible with both 2.3.11 and the 2.4.x branch of Project FU.

# How to Use
![image](https://github.com/user-attachments/assets/27114731-af68-4cf7-93c9-ca2fc596714b)

When configuring the MATT action (or calling it via Advanced Macros), simply add the list of arguments in the `Args` field as appropriate to the actual macro.

> [!NOTE]  
> Each of these macros allows for specifying one or more actors via UUID, name, or id for the actor itself or an associated token or token document.
> When using a name with spaces in it, put the name in quotation marks.  ie: `"Blair Clarimonde"`

# Included Macros

## Adjust Ability Clock
Will adjust an ability with an associated clock by some specified operation. This macro expects 2 or 3 arguments:
- Actor.  See above
- Ability.  Follows the same conventions as specifying an actor as above (ie name, id, or UUID)
- Optionally, you may provide a 3rd argument to specify HOW to adjust the clock.  Examples include:
  - `#` Fill `#` segments of the clock
  - `+#` Will also fill `#` segments of the clock
  - `-#` Will erase `#` segments of the clock
  - `=#` Will set the number of segments filled on the clock to `#`
  - `max` Will set the number of segments of the clock to its maximum value
  - `0` Will set the number of segments filled on the clock to `0`
  - `step` Will fill a number of segments on the clock equal to its step value, as configured on the feature.  This is usually 1.
  - If omitted, the clock will be incremented by 1

## Adjust Resource Points
Will handle adjusting the resource points associated with a Misc Ability.  This macro expects 2 or 3 arguments:
- Actor.  See above
- Ability.  Follows the same conventions as specifying an actor as above (ie name, id, or UUID)
- Optionally, you may provide a 3rd argument to specify HOW to adjust the clock.  Examples include:
  - `#` Add `#` Resource Points
  - `-#` Remove `#` Resource Points
  - `=#` Set Resource Points to `#`
  - `max` Set the number of Resource Points to their maximum
  - `0` Set the number of Resource Points to 0.
  - `step` Add a number of Resource Points equal to the ability's step value (usually 1)
  - `-step` Remove a number of Resource Points equal to the ability's step value (usually 1)
  - If omitted, the macro will add 1 point.

## Apply Damage
Will apply an amount of damage of a given type to a given actor.  This will respect damage affinities, but does not provide a way to bypass those affinities.  If you need to be able to bypass affinities, see my [ProjectFU Resource Modification Macro](https://gist.github.com/Unarekin/1847b3e1821aaa638b047a64899fefb7).

This macro expects the following arguments:
- Actor.  See above
- Damage amount.
- Damage type.  A valid damage type: `physical`, `air`, `bolt`, `dark`, `earth`, `fire`, `ice`, `light`, `poison`, `untyped`.  If none is provided, `physical` will be assumed.

## Generic Resource Adjustment
This macro will adjust an actor's resource (hp, mp, or ip if a PC) by some given value.

This macro expects the following arguments:
- Actor.  This can be provided as a UUID, ID, or name for the actor, token, or token document.
- Resource.  The abbreviation for a resource: `hp`, `mp`, or `ip`.
- Adjustment.  How to adjust the resource.  This can come in the following formats:
  - `#` Add the given number to the resource's current value.  This can be positive or negative.  ie: `-10` will reduce the resource by 10.
  - `=#` Will set the resource to the given value.  ie: `=10` will set it to 10.
  - `max` Will set the resource to its maximum value.
  - `crisis` Will set the resource to its maximum value / 2, rounded down.

## Increment ZP
Increment a set of actors' Zero Power clocks if any are found.

This macro expects a list of names, UUIDs, or ids for an actor, token, or token document.

## Remove Status Effects
Remove all status effects from a set of actors.  By default, this will simply disable the ActiveEffect that applies the status effect, which currently will leave the icon on the actor's character sheet enabled, indicating the effect is active.  it does not, however, actually affect the actor's attributes.  It can be configured to instead delete these ActiveEffects.

This macro expects a list of names, UUIDs, or ids for an actor, token, or token document.

## Reset ZP
Reset a list of actors' Zero Power clocks, if any.

This macro expects a list of names, UUIDs, or ids for an actor, token, or token document.

## Resources To Max
Set a list of actors' HP, MP, and IP (if applicable) to their maximum values.

This macro expects a list of names, UUIDs, or ids for an actor, token, or token document.