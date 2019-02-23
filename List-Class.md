# Functions
### _string_ **GetId()**
Returns the id of the List.


***

### _table_ **GetData( _string_ suffix)**
Returns data about the list.  
This function is used by other functions.  
The usage of this function is discouraged.


***

### _string_ **GetName()**
Returns the name of the list.

***

### _[Board](https://github.com/HypheX/trello-v1/wiki/Board-Class)_ **GetBoard()**
Returns the list's board as a Board object.

***

### _bool_ **isSubscribed()**
Returns whether the user is subscribed to the list.

***

### _bool_ **isClosed()**
Returns whether the list is closed (archived).

***

### _table_ **GetCards()**
Returns a table of Card objects, with numerical indexes.
***
### _int_ **GetPosition()**
Returns the position of the list in the board.
***
### _[Card](https://github.com/HypheX/trello-v1/wiki/Card-Class)_ **GetCardByName( _string_ name)**
Returns the first card which name matches the argument.
***
### _string_ **ClassName()**
Returns "List"
***

### _void_ **SetProperty( _string_ property, _Variant_ value)**
Sets properties on the list.  
This function is used by other functions.  
The usage of this function is discouraged.

***
### _void_ **SetName( _string_ name)**
Sets the name of the list.

***

### _void_ **Move( _[Board](https://github.com/HypheX/trello-v1/wiki/Board-Class)_  board)**
Moves the list to the specified board.



