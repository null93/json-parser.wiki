### How to use the Ant build file
This page will go over the different commands that can be executed using the *Ant* build system.  These commands are defined in the _build.xml_ file.  Below is a table of commands and their descriptions.

| Command          | Description                                             |
| :--------------- | :------------------------------------------------------ |
| `ant init`       | Initializes project directories                         |
| `ant build-main` | Builds the project (_build/classes/main/java/_)         |
| `ant jar-main`   | Makes .jar file from project class files (_build/jar/_) |
| `ant build-test` | Builds the test files (_build/classes/test/java/_)      |
| `ant run-test`   | Runs and saves the JUnit tests (_results/_)             |