# Functions

### _string_ **GetId()**
Returns the id of the board.


***

### _table_ **GetData( _string_ suffix)**
Returns data about the board.  
This function is used by other functions.  
The usage of this function is discouraged.

***

### _string_ **GetUrl()**
Returns the full URL of the board.

***

### _string_ **GetShortUrl()**
Returns the short URL of the board.


***

### _string_ **GetName()**
Returns the name of the board.

***

### _string_ **GetDesc()**
Returns the description of the board.


***

### _bool_ **isClosed()**
Returns whether the board is closed (archived).

***

### _table_ **GetLists()**
Returns a table of List objects, with numerical indexes.

***
### _table_ **GetCards()**
Returns a table of Card objects, with numerical indexes.

***
### _[List](https://github.com/HypheX/trello-v1/wiki/List-Class)_ **GetListByName( _string_ name)**
Returns the first list which name matches the argument.

***
### _[Card](https://github.com/HypheX/trello-v1/wiki/Card-Class)_ **GetCardByName( _string_ name)**
Returns the first card which name matches the argument.

***
### _string_ **ClassName()**
Returns "Board"
***

### _void_ **SetProperty( _string_ property, _Variant_ value)**
Sets the Board's properties.  
This function is used by other functions.  
The usage of this function is discouraged.

***

### _void_ **SetName( _string_ name)**
Renames the board.

***

### _void_ **SetDesc( _string_ desc)**
Sets the description of the board.

***

### _void_ **SetClosed( _bool_ closed)**
Opens or closes (archiving) the board.

***

### _void_ **Delete()**
Deletes the board.  
**NOT REVERSIBLE!**






