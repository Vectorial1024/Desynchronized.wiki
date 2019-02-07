The Tale-News Database System (abbreviated as TNDBS) is a new mechanics that is introduced in the v1.4 update of Desynchronized.
# Terminology
## Tales
A Tale in RimWorld represents a certain event that has happened in the past.

While Tales are good representation of what happened, they are not good representation of what _exactly_ happened. There is no way RimWorld can determine the underlying events of any arbitrarily chosen Tale among the list of "all Tales". Thus, a new data structure is required to represent the past events in the game.

## Tale-News
A Tale-News (TN) in Desynchronized also represents a certain event that has happened in the past.

While intuitively a TN is equivalent to a Tale, the type of event(s) that a TN denotes can be easily determined simply by checking it against a list of implemented types in the `Desynchronized.TNDBS` namespace.

## News Spread Tendency
News spread tendency (NST) represents the base chance of a socially-capable pawn to spread news.

Each socially-capable pawn has a default 0.02 (2%) NST. The NST is further adjusted for pawns with the following traits:
* Gossiper: +0.03 NST (overall 5% NST)
* Secret-keeper: -0.015 NST (overall 0.5% NST)

# Overview
The TNDBS under the `Desynchronized.TNDBS` namespace handles most (if not all) work for spreading news from one pawn to another.

## News Spread: How it works
Currently, news spread can only occur when two pawns engage in a social interaction. News are spread from the initiator to the receiver of the interaction.

There are two modes of news spread: `RANDOM` and `DISTINCT`.
* `RANDOM`: A random news is chosen from the list of news that the initiator knows; the news is then transmitted to the receiver, regardless of whether the receiver has heard of the news before
* `DISTINCT`: A random news (the receiver has never heard of such news yet) is chosen from the list of news that the initiator knows; the chosen news is then transmitted to the receiver

News spreading in Desynchronized is based on the following scenario of rolling dices:

First define `P` as the process of rolling `n` fair dices. `P` is successful whenever any one of the `n` dices has the number `1` facing upwards; in any other cases, `P` fails. The probability of `P` succeeding can then be represented as a function of its base success chance (which is around `16.6667%`) and `n`.

In our case, `P` is the occurrence of spreading news. The probability of `P` succeeding (i.e., news being spread) is a function of NST (which depends on the socially-capable pawn) and `n`.

It should be made clear that, for small `n`, the probability of spreading news can be estimated by the simple formula `NST * n`; this formula will give an over-estimate, though.

TN is currently spread in two ways:

### Social Interaction: Chit-Chat
* `RANDOM` mode
* Probability formula: `n = 1`
### Social Interaction: Deep Talk
* `DISTINCT` mode
* Probability formula: `n = 3`