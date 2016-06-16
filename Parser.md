### Initializing the Parser
The parser class can be imported using the following class path, `io.raffi.JSON.Parser`.  The parser class overloads the constructor and has three different constructors.  One is for a JSON **String**, the second is for a JSON **File** object, and finally the third is for a JSON **InputStream** object.  The last one is there in order to pass in a JSON resource from a package.  If the parser fails to parse the data due to syntactic errors, then it will throw a **SyntacticError** exception that extends the **RuntimeException** throwable.  If an issue arrises with the parser itself, for example a file is passed that doesn't exist, then a **JSONException** is thrown.  This class also extends the **RuntimeException** throwable.  Please note, that the parser class only has one public method, that method being `getResult ()`.  This returns a **JSONData** object, this object is the root element in the passed JSON data.
###### Using a JSON data string:
```java
import io.raffi.JSON.Parser;
import io.raffi.JSON.JSONData;
import io.raffi.JSON.JSONObject;

public class Example {

    public static void main ( String [] args ) {
        // Initialize the parser by passing in a JSON data string
        Parser parser = new Parser ( "{\"test\":\"data\"}" );
        // Get the results from the parser (JSONData) and then extract the JSONObject
        JSONData result = parser.getResult ();
        JSONObject root = result.getObject ();
    }

}
```
###### Using a JSON File:
```java
import io.raffi.JSON.Parser;
import io.raffi.JSON.JSONData;
import io.raffi.JSON.JSONObject;

public class Example {

    public static void main ( String [] args ) {
        // Initialize the parser by passing in a File object
        Parser parser = new Parser ( new File ( "test.json" ) );
        // Get the results from the parser (JSONData) and then extract the JSONObject
        JSONData result = parser.getResult ();
        JSONObject root = result.getObject ();
    }

}
```
###### Using an Input Stream:
```java
package com.example.package;

import io.raffi.JSON.Parser;
import io.raffi.JSON.JSONData;
import io.raffi.JSON.JSONObject;

public class Example {

    public static void main ( String [] args ) {
        // Initialize the parser by passing in an Input Stream
        Parser parser = new Parser ( Example.class.getClassLoader ().getResourceAsStream ( "test.json" ) );
        // Get the results from the parser (JSONData) and then extract the JSONObject
        JSONData result = parser.getResult ();
        JSONObject root = result.getObject ();
    }

}
```