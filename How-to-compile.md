In windows operating systems with maven installed, navigate to the project folder in command prompt and type:

`mvn package
java -cp target/PSP-1.0.jar application.Main
`

Optionally it is also possible to add path to levels.dat file as launch arguments. To do that type

`
java -cp target/PSP-1.0.jar application.Main c:/parking/park_1.dat
`

instead of the last line in previous command example segment. 

After closing, you should also type

`mvn clean`

if you want to delete the temporary test build you just made.