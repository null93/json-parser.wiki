## Java JSON Parser
This package is for Java and is able to parse JSON data using a parser and a lexer.  All data types are encapsulated within the JSONData object, this includes the JSONArray and JSONObject types.

### Initializing the JSON parser
The parser has three different constructors.  One is for a string, the second is with the File object, and finally the third is for an InputStream object.  The last one is there in order to pass in a resource file in a package.
###### Using a JSON data string:
```java
import io.raffi.JSON.Parser;
import io.raffi.JSON.JSONData;
import io.raffi.JSON.JSONObject;

Parser parser = new Parser ( "{\"test\":\"data\"}" );
JSONData result = parser.getResult ();
JSONObject root = result.getObject ();
```
###### Using a JSON File:
```java
import io.raffi.JSON.Parser;
import io.raffi.JSON.JSONData;
import io.raffi.JSON.JSONObject;

Parser parser = new Parser ( new File ( "test.json" ) );
JSONData result = parser.getResult ();
JSONObject root = result.getObject ();
```
###### Using an Input Stream:
```java
import io.raffi.JSON.Parser;
import io.raffi.JSON.JSONData;
import io.raffi.JSON.JSONObject;

Parser parser = new Parser ( MyClass.class.getClassLoader ().getResourceAsStream ( "test.json" ) );
JSONData result = parser.getResult ();
JSONObject root = result.getObject ();
```