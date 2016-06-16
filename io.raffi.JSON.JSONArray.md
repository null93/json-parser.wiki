### Using the JSONArray class:
###### Add method (Overloaded Parameters):
These functions are overloaded and simply create a new JSONData object in the overloaded contructors.  For this reason, if you call `array.get ( 0 )`, given that array is an instance of JSONArray and 0 is a valid index, will return a JSONData object.
```java
import io.raffi.JSON.JSONArray

JSONArray array = new JSONArray ();
array.add ( true );
array.add ( 3 );
array.add ( 3.0 );
array.add ( "3" );
array.add ( new JSONArray () );
array.add ( new JSONObject () );
```
###### Get methods (Returns data):
These methods simply call the similar get method in the stored JSONData object. An example of how to use these methods can be seen in the code snippet below:
```java
import io.raffi.JSON.JSONData;
import io.raffi.JSON.JSONArray;
import io.raffi.JSON.JSONObject;

Parser parser = new Parser ( "[true,2,\"test\",{},[]]" );
JSONArray array = parser.getResult ().getArray ();

System.out.println ( array.get ( 0 ) );          // Returns a JSONData object and prints "true"
System.out.println ( array.getBool ( 0 ) );      // Returns true and prints "true"
System.out.println ( array.getInt ( 1 ) );       // Returns 2 and prints "2"
System.out.println ( array.getDouble ( 1 ) );    // Returns 2.0 and prints "2.0"
System.out.println ( array.getString ( 2 ) );    // Returns "test" and prints "test"
System.out.println ( array.getArray ( 4 ) );     // Returns [] and prints "[]"
System.out.println ( array.getObject ( 3 ) );    // Returns {} and prints "{}"
```
###### Traversing in foreach array:
```java
import io.raffi.JSON.JSONData;
import io.raffi.JSON.JSONArray;

JSONArray array = new JSONArray ();
array.add ( 1 );
array.add ( "2" );
array.add ( 3 );

for ( JSONData element : array ) {
	System.out.println ( element );
}
```