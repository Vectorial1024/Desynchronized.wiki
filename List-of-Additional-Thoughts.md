This mod introduces additional Thoughts for Colonists as part of the objective to change how Colonists react to the outside world.

# Kidnap Thoughts
These Thoughts, along with the new "Colonist Kidnapped" Letter, are given whenever a kidnapped Colonist leaves the Map with the kidnapper.

These Thoughts are designed to mirror those Thoughts about Colonist deaths. Generally, when compared to their corresponding Died Thoughts counterparts, Kidnapped Thoughts are less severe, but last longer. This is based on my belief that the denial of the victim's death in a kidnap is much stronger than the denial in a passing since you can't shake away the thought that perhaps the victim is alive somewhere. That self-comforting thought would be an unprovable hypothesis permanently hanging above your head, torturing your mind in every moment imaginable.

## Colonist Kidnapped (-2)
Since v1.2.0. Generic thought given to every other Colonist in the same Map as where the kidnap occurs.

## My Friend Was Kidnapped (-5 max.)
Since v1.2.1. Given to other Colonists in the same Map who has >= 20 relations to the victim. Actual mood offset is scaled just like in the "My Friend Died" Thought. The scaling factor is given by:

`factor = (17/1600) * (opinion - 20) + 0.15`

## My Rival Was Kidnapped (+5 max.)
Since v1.2.1. Given to other Colonists in the same Map who has <=-20 relations to the victim. Actual mood offset is scaled just like in the "My Rival Died" Thought, and the scaling factor is given by:

`factor = (-17/1600) * (opinion + 20) + 0.15`

## My Son/Daughter Was Kidnapped (-12)
Since v1.2.1. Quite obvious, this is given to parents of the kidnap victim.

# Banishment Thoughts
These Thoughts are given whenever a Pawn is banished, be it a Colonist, a Prisoner, or an animal.

The base game already has Colonist Banished, Colonist Banished to Die, Prisoner Banished to Die, and Bonded Animal Banished under this category.

## Prisoner Released Dangerously (-3)
Since v1.2.1. Whenever a Prisoner is Banished (why would you want to do that anyways), all Colonists who are in the same map as the Prisoner will get this thought.

* Psychopaths will get a Psychopath variant, which still gives -3 mood offset; the flavour texts are different, though.
* Bloodlust Pawns will get a Bloodlust variant, which gives +1 mood offset; the flavour text is also different.
* The Bloodlust variant has a higher priority over the Psychopath variant.

_Why the heck is this not even in the base game I swear to God_

(The Bloodlust +1 offset is due to technical limitations; I can't seem to make it show up with 0 offset)

## My Friend Was Banished
???

## My Rival Was Banished
???