The idea is that spells will have a sequence with the following rules:
* The first element defines the effect of the spell.
* Successive elements of the same kind increase the power level of the spell.
* The last element defines the shape of the spell.
  * Only one last element is allowed, the rest count as modifiers.
* Elements between the first and the last are modifiers.

## Fire
* Sets things on fire.
* Gives Shape: call (around player)
* As Modifier: intensity at the expense of duration

## Water
* Flows.
* Gives Shape: ball (thrown)
* As Modifier: lingers at the expense of intensity

## Air
* Moves things around.
* Gives Shape: cone (forward)
* As Modifier: lightens (changes effect)
  * Fire -> ?
  * Air -> Levitation
  * Water -> Mist
  * Light -> ?
  * Darkness -> ?
  * Life -> ?
  * Death -> ?

## Earth
* Moves things around.
* Gives Shape: line (in front of player)
* As Modifier: hardens (changes effect)
  * Fire -> Lava
  * Air -> Dust
  * Water -> nothing, not applicable to opposites
  * Light -> Creates glowing blocks
  * Darkness -> ?
  * Life -> ?
  * Death -> ?

## Light
* Illuminates.
* Gives Shape: beam
* As Modifier: radiates (secondary sub-spells based on primary element)
  * ? -> creates small spheres around the target
  * ? -> throws small orbs in random directions
  * ? -> creates secondary beams that chain to nearby entities

## Darkness
* Illuminates.
* Gives Shape: ?
* As Modifier: compacts (reduces aoe range)

## Life
* Heals.
* Gives Shape: self-cast
* As Modifier: augments (adds extra effect)

## Death
* Illuminates.
* Gives Shape: curse
* As Modifier: negates (applies opposing effect)
