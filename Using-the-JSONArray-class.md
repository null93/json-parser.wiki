### About the JSONArray class:
This class warps the **ArrayList <JSONData>** class.  For this reason, you can always use the `get ()` method, and it will return a *JSONData* object.  For the same reason, one can use the `add ()` method to add a **JSONData** object to the array list.  That being said, this classes, `add ()` method has been overloaded, to automatically create and add the passed data wrapped in a JSONData object.

###### Add method (Overloaded Parameters):
These functions are overloaded and simply create a new JSONData object in the overloaded contractors.  For this reason.  An example of all the constuctors being used can be found in the following code snippet:
```java
import io.raffi.JSON.JSONData;
import io.raffi.JSON.JSONArray;
import io.raffi.JSON.JSONObject;

public class Example {

    public static void main ( String [] args ) {
        JSONArray array = new JSONArray ();
        array.add ( new JSONData ( "test" ) );
        array.add ( true );
        array.add ( 3 );
        array.add ( 3.0 );
        array.add ( "3" );
        array.add ( new JSONArray () );
        array.add ( new JSONObject () );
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
        Parser parser = new Parser ( "[true,2,\"test\",{},[]]" );
        JSONArray array = parser.getResult ().getArray ();

        System.out.println ( array.get ( 0 ) );          // Returns a JSONData object and prints 'true'
        System.out.println ( array.getBool ( 0 ) );      // Returns true and prints 'true'
        System.out.println ( array.getInt ( 1 ) );       // Returns 2 and prints '2'
        System.out.println ( array.getDouble ( 1 ) );    // Returns 2.0 and prints '2.0'
        System.out.println ( array.getString ( 2 ) );    // Returns 'test' and prints 'test'
        System.out.println ( array.getArray ( 4 ) );     // Returns [] and prints '[]'
        System.out.println ( array.getObject ( 3 ) );    // Returns {} and prints '{}'
    }

}
```

###### Traversing in foreach array:
```java
import io.raffi.JSON.JSONData;
import io.raffi.JSON.JSONArray;

public class Example {

    public static void main ( String [] args ) {
        JSONArray array = new JSONArray ();
        JSONArray array2 = new JSONArray ();
        array2.add ( 1 );
        array2.add ( "2" );
        array.add ( 3 );
        array.add ( array2 );

        for ( JSONData element : array ) {
            if ( element.isArray () ) {
                for ( JSONData sub : element.getArray () ) {
                    System.out.println ( sub );
                }
            }
            else {
                System.out.println ( element );
            }
        }
    }

} 
```

###### Chaining the add command
It is possible to chain the add method, in order to add multiple values into an array in one line.  An example of this functionality can be seen in the code snippet below.
```java
import io.raffi.JSONArray;

public class Example {

    public static void main ( String [] args ) {
        JSONArray array = new JSONArray ().add ("these").add ("values").add ("are").add ("chained!");
    }

}
```
