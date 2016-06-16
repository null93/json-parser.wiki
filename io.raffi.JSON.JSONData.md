### Using the JSONData class:
This class wraps all the possible data types that JSON can encode, whether it is a boolean, int, double, string, object, array, or null.  Below you can find all the different methods that are public  for this object.
###### Constructors:
The following is an example code snippet showing how to initialize all the different types of data that are valid in the JSON protocol:
```java
import io.raffi.JSONData;
import io.raffi.JSONArray;
import io.raffi.JSONObject;

// Initializing with simple data types
JSONData boolValue = new JSONData ( false );
JSONData intValue = new JSONData ( 3e-2 );
JSONData doubleValue = new JSONData ( 3.0E4 );
JSONData stringValue = new JSONData ( "test" );
JSONData nullValue = new JSONData ( JSONData.Type.NULL );
// Initializing with a JSONArray
JSONArray array = new JSONArray ();
array.add ( "Some data" );
JSONData arrayValue = new JSONData ( array );
// Initializing with a JSONObject
JSONObject object = new JSONObject ();
object.put ( "Some", "data" );
JSONData objectValue = new JSONData ( object );
```
###### Get Type Methods (Returns Boolean):
These methods return a boolean that specifies whether the actual data type saved within the JSONData object matches the one in the method name.  Below is a chart that descibes the behavior of the methods.  A '✓' symbol means it returns true, while the '✗' symbol means it returns false.

               | Boolean | Integer | Double | String | JSONArray | JSONObject | NULL
-------------- | :-----: | :-----: | :----: | :----: | :-------: | :--------: | :--: 
`isBool ()`    |    ✓    |    ✗    |   ✗    |   ✗    |     ✗     |     ✗      |  ✗
`isInt ()`     |    ✗    |    ✓    |   ✗    |   ✗    |     ✗     |     ✗      |  ✗
`isDouble ()`  |    ✗    |    ✗    |   ✓    |   ✗    |     ✗     |     ✗      |  ✗
`isString ()`  |    ✗    |    ✗    |   ✗    |   ✓    |     ✗     |     ✗      |  ✗
`isArray ()`   |    ✗    |    ✗    |   ✗    |   ✗    |     ✓     |     ✗      |  ✗
`isObject ()`  |    ✗    |    ✗    |   ✗    |   ✗    |     ✗     |     ✓      |  ✗
`isNull ()`    |    ✗    |    ✗    |   ✗    |   ✗    |     ✗     |     ✗      |  ✓


###### Get Data Methods (Returns Data):
These function return the data in whatever format you want.  If the actual data type doesn't match the requested data type, then the function tries to cast the the original data type into the requested on.  Below is a quick reference table showing which data types can be converted to which data types.

               | Boolean | Integer | Double | String | JSONArray | JSONObject | NULL
-------------- | :-----: | :-----: | :----: | :----: | :-------: | :--------: | :--: 
`getBool ()`   |    ✓    |    ✓    |   ✓    |   ✓    |     ✗     |     ✗      |  ✓
`getInt ()`    |    ✓    |    ✓    |   ✓    |   ✓    |     ✗     |     ✗      |  ✗
`getDouble ()` |    ✓    |    ✓    |   ✓    |   ✓    |     ✗     |     ✗      |  ✗
`getString ()` |    ✓    |    ✓    |   ✓    |   ✓    |     ✓     |     ✓      |  ✓
`getArray ()`  |    ✗    |    ✗    |   ✗    |   ✗    |     ✓     |     ✗      |  ✗
`getObject ()` |    ✗    |    ✗    |   ✗    |   ✗    |     ✗     |     ✓      |  ✗
###### Using the JSONData class:
This class' `toString ()` function is overwritten, so one can easily us this class in a print statment like this:
```java
import io.raffi.JSON.JSONData;

JSONData data = new JSONData ( 3 );
System.out.println ( data );
```