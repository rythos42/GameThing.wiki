# Terms
* A _player_ is a person holding a device and playing the game.
* A _character_ is a little game person who has a deck of cards and moves around a little game board.
* The _playing character_ is the character using a particular card.
* A _locked in character_ is the only character that can be moved or use cards this turn.
* _Conditions_ are buffs or debuffs applied to a character for a length of time. Sometimes a number of turns, sometimes until the end of turn and sometimes until the next attack.

# Game Play
There is only PVP available at this time. The player who creates the match starts play first. Each player has 5 characters on their team (2 Apprentices, 2 Squires and 1 Pickpocket), 8 card decks of cards depending on class, a hand of 4 random cards. 

Each turn, a player picks a character to activate. Characters have 5 movement available and can play up to 2 of their 4 available cards. After a character has moved any distance or played any card, that character is _locked in_. 

## Initiative Debuff
Characters receive a 50% debuff to healing and damage immediately after they play, called an _initiative debuff_. This debuff is gradually lessened the more characters that go, until every possible character goes and your character can go again at 100% effectiveness. The point of this is to reduce the effect of last/first, and to provide some more nuances to choosing who's turn it is to play.

## Miss Chance
By default, there is a 2.5% chance of missing with any damaging card. Heal and conditions don't have a miss chance unless it is explicitly noted by the card.

## Map
The map is 30x30 squares, and teams are deployed randomly within a set rectangle near their side of the board.

## Unable to play card
There are two situations where you will be unable to play a card, and the interface won't tell you.

1. If you are playing a condition on a character that has that condition already applied.
2. If you have been successfully targeted with Lame Taunt and have only a single target available.

The second situation in particular will be hard to manage, as there is no indication of what your only valid target is. This is not a desirable situation and will be fixed when I have a chance!

# Classes
There are 3 character classes currently in the game: 

1. Squire
2. Pickpocket
3. Apprentice

Each character starts with 6 of the same cards, and 2 others based on their class.

The Squire gains a stronger attack and a health buff.
The Pickpocket gains 2 stronger attacks based on Agility.
The Apprentice gains a card that does nothing (but which will have "meta" abilities in future releases) and a long range moderate damage attacker.

# Ability Scores

There are 6 ability scores:

1. Strength, used entirely for damage of "physical" cards.
2. Agility, used for damage in "physical" cards, and in the near future some cards hit chance.
3. Intelligence, used entirely for damage of "magical" cards.
4. Stamina, which reduces the effect of the initiative debuff. Stamina is applied in an asymptotic curve, so it gets less effective the more is applied.
5. Evade, which increases the chance of damage missing entirely. Evade is applied in a quadratic curve, so it gets more effective the more is applied.
6. Defense, which gives a decrease in damage caused. Defense is applied linearly, so more is as effective to apply as less.

# Cards

There are 12 cards currently in the game:

1. 100% Strength damage at range 1.
2. 100% Intelligence heal to self.
3. A _condition_, applicable at range 1, that says if the next attack on the target character is from a character other than the casting character, the attack gains +200% strength.
4. A _condition_, applicable at range 5, that says there is a 70% chance that the target character is forced to attack the casting character on their next attack.
5. A _condition_, applicable to the casting character, that gives that character +1 movement.
6. A _condition_, applicable at range 3, that gives another character +100% strength for 3 turns. 
7. *Squire*: 120% Strength damage at range 1.
8. *Squire*: A _condition_, applicable to the casting character, that gives that character +3 Health for 5 turns. It will kill the character after 5 turns if they are below 0!
9. *Pickpocket*: 120% Agility damage at range 1.
10. *Pickpocket*: 150% Agility damage at range 1.
11. *Apprentice*: Nothing at all. 
12. *Apprentice*: 100% Intelligence damage at range 5.