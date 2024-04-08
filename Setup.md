# Software and Prerequisite

1. Java 21
2. VS Code
3. PostgreSQL


***

## Java 21 Setup 
1. Download the JDK 21 from official Microsoft site [Microsoft - openjdk-21](https://learn.microsoft.com/en-gb/java/openjdk/download#openjdk-21)
2. Open environment variables ->System variable
3. We have to make changes in two properties Path and JAVA_HOME 
> PATH-” C:\Program Files\Java\jdk-21\bin”

> JAVA_HOME: - parent Path of bin “C:\Program Files\Java\jdk-21”

4. Note: If You have previous version of the JDK in system you must put JDK21 path before the previous version path only then it will take JDK21.


***
## VS Code Setup
1. Download VS Code for windows 64 [VS Code](https://code.visualstudio.com/download)
2. While installing the VS code make Sure that you checked the open with code option. 
3. After Installation we must make some configuration as followed

* Required plugins for the development of the java code 

> Extension Pack for Java (test runner, intellicode ,debugger , maven all plugin comes along with it). 

> Gradle for Java

Image

* Java settings in VS Code

After Plugins installation You can see the options Enable for creating java project

![Plugin](https://github.com/yogeshwar-vhatkar-bnt/BNTTestWiki/blob/main/images/Ext1.jpg)

Select New Java Project and you can see all the framework are available for the development, for example.

Image


If you select Spring framework then you must install plugins from marketplace same for Quarkus as well as Micronaut.

Image

Also, in VS Code we have to set a classpath of JDK version so for that we must go

Settings Gear Icon-> settings ->search for “Java Home”->put JDK Path in Java Home bar Or open edit in settings.json options and insert path as follows in java.home

Imqges

***
