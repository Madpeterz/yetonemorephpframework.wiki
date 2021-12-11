

[Switching]
- makedisabled [noUpdates]
"disables SQL save for this object"

[Non data filling]
- hasAny 
"Checks if the database has any entrys at all of this"

[Loading]
-loadMatching
A basic key value load using AND 

-loadOnField [also known as loadByField]
loads a object based on a fieldname and value (You should use the named version of this)
example if the table has a field called username then **loadByUsername**

-loadID
loads a object based only on the **id** field

-loadWithConfig
loads a object using a SQL config array [Link here]

[Create/Remove/Update]
- removeEntry

- createEntry

- updateEntry


[Helper functions]
-hasField
is this string a field in the object

-getFieldType
what data type is the field

-getFields
returns an array of fields

-isLoaded
returns if this object is loaded or not

-getTable
returns what table this object is assigned to

-attachCache
attachs a cache driver to the object


[Self loading]
on the construct of a object you can pass in a key value array and have the object populate from that.


[After being loaded]

- getField
- get[Fieldname]
- getId

- set[Fieldname]

-bulkChange
"Updates multiple fields in one go vs multiple set calls"


- fieldsHash
lumps loaded data for the object into a sha256 hash.

- objectToMappedArray
returns a key value array for the object's values

- objectToValueArray
returns an array of only the values of a object




[Example usage]
```
$user = new User(); // Clear a new user object
$user->loadByUsername("James Bond");




