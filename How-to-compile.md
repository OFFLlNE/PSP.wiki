In windows operating systems with maven installed, navigate to the project folder in command prompt and type:

`mvn package`

***

1. After that the project is compiled and then you have a choice of how you want to launch it. Simplest way would be to type the following:

`java -cp target/PSP-1.0.jar application.Main`




2. Optionally it is also possible to add path to levels.dat file as launch arguments. If you do this the level will automatically open. To do that type

`
java -cp target/PSP-1.0.jar application.Main c:/parking/park_1.dat
`

instead, where "c:/parking/park_1.dat" is a path to your file.



3. As another option you can also add the expected number of parking spots as another argument like this

`
java -cp target/PSP-1.0.jar application.Main c:/parking/park_1.dat 400
`

this way application will open the park_1.dat, fill the park with robot parking spots, and will exit after that and will then compare the number of them to the number you entered as a second launch argument. This is useful for testing multiple files. As an example, have a look at [maven_thingy.bat](https://github.com/OFFLlNE/PSP/blob/master/maven_thingy.bat).

***

After you are finished, you should also type

`mvn clean`

if you want to delete the temporary test build you just made.