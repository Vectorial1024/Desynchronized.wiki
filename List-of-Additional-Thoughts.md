This mod introduces additional Thoughts for Colonists as part of the objective to change how Colonists react to the outside world.

# Kidnap Thoughts
These Thoughts, along with the new Kidnapped Letter, are given whenever a kidnapped Colonist leaves the Map with the kidnapper.

These Thoughts are designed to mirror those Thoughts about Colonist deaths. Generally, when compared to their corresponding Died Thoughts counterparts, Kidnapped Thoughts are less severe, but last longer. This is based on my belief that denial of your fam's death is much more difficult to resolve (i.e. requiring more time to resolve) when your fam is kidnapped, compared to when your fam is dead.

## Colonist Kidnapped
Since v1.2.0. Generic thought given to everyone in the same Map as the kidnap occurs.

## My Friend Was Kidnapped
Since v1.2.1. Given to other Colonists who has >= 20 relations to the victim. Actual mood offset depends on the following formula:

`actualMoodOffset = baseMoodOffset * ((17/1600) * (opinion - 20) + 0.15), where baseMoodOffset = -5`

## My Rival Was Kidnapped
Since v1.2.1. Similar to the above "My Friend Was Kidnapped" Thought, but this one is given to those who has <=-20 relations to the victim. The formula:

`actualMoodOffset = baseMoodOffset * ((-17/1600) * (opinion + 20) + 0.15), where baseMoodOffset = 5`

## My Son/Daughter Was Kidnapped
Since v1.2.1. Quite obvious, this is given to parents of the kidnap victim.