# Notes


## Self loading
Sets do not support self loading via **__construct**

## Loading
 - [loadMatching](#)
"A basic key value load using AND "

 - [loadOnFields](#)
"load using multiple fields and customizable join word"

- [loadOnField](#)  [loadByField]
"Load using a single field - Please use **loadBy {Fieldname}]**"

- [loadNewest](#) [loadLimited]
"Loads a limited amount of objects that match the request
has page support, good for getting only what is needed"

- [loadAll](#)
"Loads everything, good for tiny tables very bad for
large tables"

- [loadFromIds](#)
"Loads only the requests objects matching the given id's"

- [loadBy {Fieldname}](#)
"Loads objects matching the value given for the field

- [loadFrom {Fieldname}s](#)
"Loads objects matching the values given in the array for the selected field"




## Bulk changes
 - [purgeCollection](#)

 - [updateFieldInCollection](#)

 - [updateMultipleFieldsForCollection](#)


## Helper functions
 - [getCount](#)
Returns the number of DBobjects in the collection

 - [getCollection](#)
Returns an array of DBobjects that are in the collection, please
avoid using this and use **getAllIds** and **getObjectByID**

 - [getLinkedArray](#)
returns a key value array from the collection for the 2 selected fields

 - [getUniqueArray](#) [getAllByField] [getAllIds]
returns a filtered array of only Unique values for the selected field

 - [getTable](#)
returns what table this object is assigned to

  - [getIdsMatchingField](#)
"returns a list of object ids that match the selected field and value checks"

 - [getFirst](#)
"returns the first DBobject in the collection"

- [findObjectByField](#)  [getObjectByField]
"returns a DBobject that matchs the check if multiple are found the last is used"

- [getObjectByID](#)
"returns a DBobject that matchs the id"

- [addToCollected](#)
"Adds a DBobject into a set's collection"


## After being loaded

After the collection has data loaded you can foreach over it
to get entrys one by one.

### Example usage
```
$toBeUnbanned = new UsersSet(); // empty collection

$users = new UsersSet();
$users->loadByIsBanned(true); // load only banned users
foreach($users as $user)
{
    if(rand(0,1) == 0)
    {
	    continue;
    }
    $toBeUnbanned->addToCollected($user); // lucky
}
if($toBeUnbanned->getCount() > 0)
{
     $toBeUnbanned->updateFieldInCollection("isBanned",false); 
     // make 1 db update vs multiple single updates
}
```