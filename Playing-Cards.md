# Introduction
Write a small framework that is able to compare poker hands and pick a winner

# Solution Structure
This section describes the solution and project structure

* Cards.Core: Holds the domain model. Below are the main classes in this assembly
1. Deck
Represents a deck of cards. When initially created, the deck is a sorted order. Calling the Shuffle() method randomly shuffles the cards in the deck. A shuffling strategy can be injected into a deck.
### Behavior:
- A deck can be sorted
- A number of cards can be picked from the top of the deck
- A particular card can be searched in the deck and returned if found

2. Game
Represents a Poker game being played among a number of players. 
### Behavior:
- A game can have winner when there is one

3. Player
Represents a player engaging in a game of poker. The player holds a card collection (exposed through the CurrentCards property. 
###Behavior:
- A player might be holding a hand (or not)
- A player can be dealt a card collection (assigned a number of cards from the deck)
- A player can reset its cards

4. Hand
Represents a collection of cards that signify a hand. Refer here for some poker hands https://www.cardplayer.com/rules-of-poker/hand-rankings
A hand has a hand type (ex flush) and a rank (the number of points assigned to the hand type)

5. CardCollection
A collection of cards. Might or might not represent a hand. Use the method bool IsHand(ref hand) to check if the collection represent a hand. This method returns true if the collection is a hand and returns the hand. Otherwise it will return false and the hand that is passed as ref will be of type NullHand

6. IShuffleStrategy & FisherYatesStrategy
The framework supports adding additional shuffling strategies to the Fisher-Yates strategy that is provided by default. The strategy can be injected into the Deck before calling the Shuffle() method on it.

