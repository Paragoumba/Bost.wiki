# Create your first plugin
## Setting up the project
Start by creating a Maven project. Install the bot in the local repo by following [Compile the bot](#compile-the-bot) then add Bost as a
dependency to your project. Here's an example of pom.xml:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <packaging>jar</packaging>
    <version>1.0</version>
    <modelVersion>4.0.0</modelVersion>

    <groupId>your.groupid</groupId>
    <artifactId>yourArtifactId</artifactId>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-assembly-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

    <dependencies>
        <dependency>
            <groupId>fr.paragoumba.bost</groupId>
            <artifactId>Bot</artifactId>
            <scope>provided</scope>
        </dependency>
    </dependencies>
</project>
```
Your main class must extend Plugin. The entrypoint of each plugin is onEnable. For your plugin to be valid, there must
be a file named plugin.yml containing at least the name of your plugin and the name of the main class with its package.
Here's an example of plugin.yml:
```yaml
name: YourPlugin
main: your.package.MainClassOfYourPlugin
version: "0.1"
author: Paragoumba
```
You can validate your file plugin.yml with the JSON schema [bost-schema.json](bost-schema.json).

## Create a command
To add commands to Bost, you need to register them.
```java
import fr.paragoumba.bost.api.Plugin;

import static fr.paragoumba.bost.CommandManager.registerCommand;

class TestPlugin extends Plugin {

    @Override
    public void onEnable(){

        registerCommand("test", new Command(){
            
            @Override
            public boolean execute(String command, String[] args, Member sender, MessageChannel channel){
                
                return false;
            
            }
        });
    }
}
```
This command will be executed when someone will send a message starting with `;test`. **Be careful**, `;` is the default prefix it can be anything else depending on the config.

### Command example
If a user type the command `;test 1 2 3`, the values of the parameters will be as follow:

- `command` contains the executed command. Will be equal to `test` in this example.
- `args` contains the parameters following the command. Will contain the following array ["1", "2", "3"].
- `sender` contains an instance of [Member][1] representing the user who sent the command.
- `channel` contains an instance of [MessageChannel][2] in which the command has been sent. Useful for replying.

[1]: https://ci.dv8tion.net/job/JDA/javadoc/net/dv8tion/jda/api/entities/Member.html
[2]: https://ci.dv8tion.net/job/JDA/javadoc/net/dv8tion/jda/api/entities/MessageChannel.html