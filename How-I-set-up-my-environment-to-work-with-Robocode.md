Unfortunately, Robocode comes with its own "IDE" and you have to look a bit before you can start working with your IDE of choice. Fortunately, once you know how to, it's rather easy.

## Requirements
- Maven
- IDE (I predictably picked IntelliJ IDEA)
- Robocode 1.9.3.0

## Setting up Maven
Unfortunately, the Robocode people haven't uploaded the latest Maven build to maven central yet, forcing us to either use an outdated dependency or to install it locally. You can also just include the sources in your own project, but let's not be lazy.

Download the [sources](https://sourceforge.net/projects/robocode/files/).
In the root folder, where the ```pom.xml``` is situated, run the following command:  
```mvn clean install```

Then, after a successful build, add the dependency to your project's ```pom.xml```:  
```xml
<dependencies>
    <dependency>
        <groupId>net.sf.robocode</groupId>
        <artifactId>robocode.api</artifactId>
        <version>1.9.3.0</version>
    </dependency>
</dependencies>
```

## Code Code Code
Write your bot! Here's a simple implementation:  
```java
package net.mymilkedeek.robocopter;

import robocode.Robot;

/**
 * @author MyMilkedEek <Michael>
 */
public class Robocopter extends Robot {

    @Override
    public void run() {
        while (true) {
            ahead(1.0d);
        }
    }
}
```

Let maven build this project. You should have a target folder somewhere. Good!

However, we're not done yet! We need to add a properties file to our Robot to add metadata for Robocode to use. I added mine in the ```src/main/resources``` directory. The content should be structured like:  

```properties
#Robocode Robot
#Tue Feb 20 19:48:15 CET 2018
robot.description=Test
robot.webpage=http\://mymilkedeek.net
robot.include.source=true
robocode.version=1.9.3.0
robot.version=0.1.0
robot.author.name=Michael
robot.codesize=58
robot.classname=Robocopter
```

Once you added this properties file, we still need to tell maven to include it in the build:  

```xml
<build>
    <resources>
        <resource>
            <directory>src/main/resources</directory>
            <includes>
                <include>**/*.properties</include>
            </includes>
        </resource>
    </resources>
</build>
```

After building, make sure the properties file is included in the build.

To reiterate:  

### Complete Code Samples

#### pom.xml
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>net.mymilkedeek</groupId>
    <artifactId>robocopter</artifactId>
    <version>0.1.0-SNAPSHOT</version>

    <dependencies>
        <dependency>
            <groupId>net.sf.robocode</groupId>
            <artifactId>robocode.api</artifactId>
            <version>1.9.3.0</version>
        </dependency>
    </dependencies>

    <build>
        <resources>
            <resource>
                <directory>src/main/resources</directory>
                <includes>
                    <include>**/*.properties</include>
                </includes>
            </resource>
        </resources>
    </build>
</project>
```

#### Robot
```java
package net.mymilkedeek.robocopter;

import robocode.Robot;

/**
 * @author MyMilkedEek <Michael>
 */
public class Robocopter extends Robot {

    @Override
    public void run() {
        while (true) {
            ahead(1.0d);
        }
    }
}
```

#### properties
```properties
#Robocode Robot
#Tue Feb 20 19:48:15 CET 2018
robot.description=Test
robot.webpage=http\://mymilkedeek.net
robot.include.source=true
robocode.version=1.9.3.0
robot.version=0.1.0
robot.author.name=Michael
robot.codesize=58
robot.classname=Robocopter
```

Everything looks good and maven built it correctly? Good!

## Set up Robocode!
Open the Robocode program. Got to ```Options``` > ```Preferences``` > ```Development Options```. On this screen click ```Add``` and navigate to the target folder created by Maven or your IDE.

## Bringing it all in
Start a new battle and your robot should be there! If it isn't, tough luck, I don't know how to resolve your issue...

