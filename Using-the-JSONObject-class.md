### About the JSONObject class:
This class warps the **HashMap <String, JSONData>** class.  For this reason, you can always use the `get ()` method, and it will return a *JSONData* object.  For the same reason, one can use the `put ()` method to add a **JSONData** entry into the hash map table.  That being said, this classes, `put ()` method has been overloaded, to automatically create and put the passed data, wrapped in a JSONData object, into the hash table as an entry.

###### Put method (Overloaded Parameters):
These functions are overloaded and simply create a new JSONData object in the overloaded contractors.  For this reason.  An example of all the constructors being used can be found in the following code snippet:
```java
import io.raffi.JSON.JSONData;
import io.raffi.JSON.JSONArray;
import io.raffi.JSON.JSONObject;

public class Example {

    public static void main ( String [] args ) {
        JSONObject object = new JSONObject ();
        object.put ( "key_1", new JSONData ( "test" ) );
        object.put ( "key_2", true );
        object.put ( "key_3", 3 );
        object.put ( "key_4", 3.0 );
        object.put ( "key_5", "3" );
        object.put ( "key_6", new JSONArray () );
        object.put ( "key_7", new JSONObject () );
    }

}
```

###### Get methods (Returns data):
These methods simply call the similarly named _get_ method in the stored JSONData object. All the _get_ methods take in one parameter, which represents which index to get.  An example of how to use these methods can be seen in the code snippet below:
```java
import io.raffi.JSON.JSONData;
import io.raffi.JSON.JSONArray;
import io.raffi.JSON.JSONObject;
import io.raffi.JSON.Parser;

public class Example {

    public static void main ( String [] args ) {
        Parser parser = new Parser ("{" +
            "\"key_1\":    true," +
            "\"key_2\":    2," +
            "\"key_3\":    \"test\"," +
            "\"key_4\":    {}," +
            "\"key_5\":    []" +
        "}");

        JSONObject array = parser.getResult ().getObject ();

        System.out.println ( array.get ( "key_1" ) );          // Returns a JSONData object and prints 'true'
        System.out.println ( array.getBool ( "key_1" ) );      // Returns true and prints 'true'
        System.out.println ( array.getInt ( "key_2" ) );       // Returns 2 and prints '2'
        System.out.println ( array.getDouble ( "key_2" ) );    // Returns 2.0 and prints '2.0'
        System.out.println ( array.getString ( "key_3" ) );    // Returns 'test' and prints 'test'
        System.out.println ( array.getArray ( "key_5" ) );     // Returns [] and prints '[]'
        System.out.println ( array.getObject ( "key_4" ) );    // Returns {} and prints '{}'
    }

}
```

###### Chaining the put command
It is possible to chain the put method, in order to add multiple values into the object in one line.  An example of this functionality can be seen in the code snippet below.
```java
import io.raffi.JSONObject;

public class Example {

    public static void main ( String [] args ) {
        JSONObject array = new JSONObject ().put ( "these", "values" ).put ( "are", "chained!" );
    }

}
```