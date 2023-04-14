# Usage Instructions

After ensuring that you have properly setup your environment on your machine, following the [Setup & Installation](https://github.com/vikiru/CodeSmell/wiki/Setup-&-Installation) section of the wiki, the CodeSmell tool can be started in a number of different ways.


1. Start the tool via the command line using the following command (this is typically what will be used):

```bash
mvn clean javafx:run
```

2. Start the tool via the executable JAR file 

In order to do this, first you must execute the following command to clean and package the project which will create the executable JAR:

```bash
mvn clean package
``` 

Once this is done, you can run the JAR file using the following command:

```bash
java -jar ./target/CodeSmell-1.0-SNAPSHOT-shaded.jar
```

3. It is possible to skip the invocation of Joern, however for this to work, there must be an existing backup file present for the desired project (this is used **ONLY** in cases where one wishes to run the program more than once on the same project). To do this, the following command can be used:

```bash
mvn -Dskip=true javafx:run
```

# Running the CodeSmell tool 

![WikiDemo](https://user-images.githubusercontent.com/72267229/232156630-f96d09e5-90dc-4b5c-8bb8-1cb3721eb61c.gif)
 