# Welcome to the Game Search wiki!

This only covers the Game.py file

<br>

## The Game Class
```
A class that represents scrapped data for a searched game

Attributes
-----------
name : str
    the name of the game after a search has completed
shop : str
    the shop: steam, epic game store, etc. that sells the game for the cheapest price after a search has completed
shops : [str]
    the shops: steam, epic game store, etc. that sells the game after a search has completed
price : str
    the price of the game from the shop with the lowest price after a search has completed
prices : [str]
    the prices that all the shops that sell the game have after a search has completed
link : str
    the TinyUrl link to the shop that has the game for the lowest price after a search has completed
links : [str]
    the TinyUrl links to the shops that have the game for the lowest price after a search has completed
found : bool
    if the game was found then True, if not found or Error then False
keyshops_shops : [str]
    the key shops: G2A, CDKeys, etc. that sells the game after a search has completed
keyshops_prices : [str]
    the prices of the game in the key shops
keyshops_links : [str]
    the links of the game in the key shops
keyshops_found : bool
    if keyshops sell the game then True, if not found or Error then False

Methods
-------
search(game_name:str) -> tuple
    returns (True, Game) if search was successful, otherwise returns (False, Game)

list_shops -> [dict]
    returns an array of dict objects of the shop, price, and link to the shop where the game is sold

link_to_lowest_price -> str
    returns the link of the game with the lowest price

store(store:str) -> dict
    returns a dict of the shop, price, and link if the store sells the game or None if the shop does not sell the game

less_than_price(price:int) - > [dict]
    returns a list of dict objects where price is >= price, empty list if none found
```

<br>

## Attributes
```
name : str
    the name of the game after a search has completed
shop : str
    the shop: steam, epic game store, etc. that sells the game for the cheapest price after a search has completed
shops : [str]
    the shops: steam, epic game store, etc. that sells the game after a search has completed
price : str
    the price of the game from the shop with the lowest price after a search has completed
prices : [str]
    the prices that all the shops that sell the game have after a search has completed
link : str
    the TinyUrl link to the shop that has the game for the lowest price after a search has completed
links : [str]
    the TinyUrl links to the shops that have the game for the lowest price after a search has completed
found : bool
    if the game was found then True, if not found or Error then False
keyshops_shops : [str]
    the key shops: G2A, CDKeys, etc. that sells the game after a search has completed
keyshops_prices : [str]
    the prices of the game in the key shops
keyshops_links : [str]
    the links of the game in the key shops
keyshops_found : bool
    if keyshops sell the game then True, if not found or Error then False
```

<br>

## Methods
### search
```
Given the game name, returns a tuple of (True, Game) if search was successful
returns (False, Game) if search was not successful
        
Parameters
----------
    game_name : str
        the name of the game to search
```
### list_shops
```
returns an array of dict objects of the shop, price, and link to the shop where the game is sold
```

### link_to_lowest_price
```
returns the link of the game with the lowest price
```

### store
```
returns a dict of the shop, price, and link if the store sells the game or None if the shop does not sell the game

Parameters
----------
store : str
    the store name to search for

Raises
------
Warning
    if no game has been searched for, a warning is raised
```

### less_than_price
```
returns a list of dict objects where price is <= game_price, empty list if none found

Parameters
----------
price : int
    the price to compare

Raises
------
Warning
    if no game has been searched for, a warning is raised
```

<br>

### Future updates
* clean up some code
* maybe add functions to show free games, etc.