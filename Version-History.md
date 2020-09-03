# Version 0.1.3 (9/3/2020)

* Added an event system to deal with cards from base set

# Version 0.1.2 (8/26/2020)

* Indexing cards is now done by a vector<int> rather than by a double
* Fixed a bug (I forget which one)

# Version 0.1.1 (8/26/2020)

* Fixed some bugs Jacob found
> * You now must be in the 'buy - buy cards' phase to... well... buy cards
> * Added a check to make sure the pile you are trying to buy from exists (so the game doesn't crash)
* Changed around aspects of the interface
> * You can now view other players' decks and such
> * "info deck" changed to "info player deck" and similarly for other functions
> * Added "info phase" to check which phase of the turn you are in
* Preparation for version 0.1.2 (where I hopefully will introduce better card indexing than doubles)

# Version 0.1.0 (8/26/2020)

* Basic simulator functionality
> * Finished functions for buying, playing, and some other things with cards
> * Added a way to interact with the simulator
> * Added default constructors for the player states, board, and game state
> * Added a utilities file for commonly used functions
> * Fixed a bug where only the Card class's onPlay function would be called

# Version 0.0.1 (8/23/2020)

* Basic simulator functionality
> * Finished function for drawing cards
> * Added functions for various card effects
> * Started work on adding base game base cards (i.e.- copper, silver, provinces, curses, etc.)
> * Added the action cards "village" and "laboratory"
* Pushed files to github
> * Took one and a half hours due to it being a while since I last used git


# Version 0.0.0 (8/21/2020)

* Created project and added some basic functionality for simulator
> * Basic class definitions
> * Started work on a function for drawing cards