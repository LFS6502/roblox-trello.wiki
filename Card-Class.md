# Functions

### _string_ **GetId()**
Returns the id of the card.

***

### _table_ **GetData( _string_ suffix)**
Returns data about the card.  
This function is used by other functions.  
The usage of this function is discouraged.

***

### _string_ **GetName()**
Returns the name of the card.

***

### _[Board](https://github.com/HypheX/trello-v1/wiki/Board-Class)_ **GetBoard()**
Returns the card's board as a Board object.

***

### _[List](https://github.com/HypheX/trello-v1/wiki/List-Class)_ **GetList()**
Returns the card's list as a List object.

***

### _bool_ **isSubscribed()**
Returns whether the user is subscribed to the card.

***

### _bool_ **isClosed()**
Returns whether the card is closed (archived).

***

### _int_ **GetPosition()**
Returns the position of the card in the list.
***
### _string_ **ClassName()**
Returns "Card"

***

### _void_ **SetProperty( _string_ property, _Variant_ value)**
Sets properties of the card.  
This function is used by other functions.  
The usage of this function is discouraged.

***
### _void_ **SetName( _string_ name)**
Sets the name of the card.

***
### _void_ **SetDesc( _string_ desc)**
Sets the description of the card.

***

### _void_ **Move( _[List](https://github.com/HypheX/trello-v1/wiki/List-Class)_  list)**
Moves the card to the specified list.

***
### _void_ **Comment( _string_ text)**
Posts a comment to the card.

***
### _void_ **Delete()**
Deletes the card.  
**NOT REVERSIBLE!**

