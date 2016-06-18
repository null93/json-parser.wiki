### Initializing a JSONData object:
This class wraps all the possible data types that JSON can encode, whether it is a _boolean_, _int_, _double_, _string_, _object_, _array_, or _null_.  The following is an example code snippet showing how to initialize all the different types of data that are valid in the JSON protocol:
```java
import io.raffi.JSONData;
import io.raffi.JSONArray;
import io.raffi.JSONObject;

public class Example {

    public static void main ( String [] args ) {
        JSONData boolValue = new JSONData ( false );
        JSONData intValue = new JSONData ( 3e2 );
        JSONData doubleValue = new JSONData ( 3.5E-4 );
        JSONData stringValue = new JSONData ( "test" );
        JSONData nullValue = new JSONData ( JSONData.Type.NULL );
        JSONData arrayValue = new JSONData ( new JSONArray () );
        JSONData objectValue = new JSONData ( new JSONObject );
    }

}
```
###### Get Type Methods (Returns Boolean):
These methods return a boolean that specifies whether the actual data type saved within the JSONData object matches the one in the method name.  Below is a chart that describes the behavior of the methods.  A '✓' symbol means it returns true, while the '✗' symbol means it returns false.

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

###### Printing with a JSONData object:
This class' `toString ()` function is overwritten, so one can easily use this class in a print statement like the following code snippet does:
```java
import io.raffi.JSON.JSONData;
import io.raffi.JSON.JSONArray;

public class Example {

    public static void main ( String [] args ) {
        JSONData data = new JSONData ( new JSONArray () );
        System.out.println ( data ); // Will output "[]"
    }

}
```