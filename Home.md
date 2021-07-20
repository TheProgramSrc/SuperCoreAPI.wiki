# Welcome
Welcome to the SuperCoreAPI wiki!

# Plugins Using SuperCoreAPI:
- [SuperAuth](/TheProgramSrc/SuperAuth)

# Installation

Repository
> Feel free to change the comment and the id of the repo.
```xml
<!-- TheProgramSrc -->
<repository>
    <id>theprogramsrc</id>
    <url>https://repo.theprogramsrc.xyz/repository/maven-public/</url>
</repository>
```
<br>

![Latest Version](https://img.shields.io/badge/dynamic/xml?label=Version&query=%2F%2Fversioning%2Flatest&url=https%3A%2F%2Frepo.theprogramsrc.xyz%2Frepository%2Fmaven-public%2Fxyz%2Ftheprogramsrc%2FSuperCoreAPI%2Fmaven-metadata.xml)


Dependency:
> Replace `$VERSION` with the latest version
```xml
<!-- DiscordBotBase -->
<dependency>
    <groupId>xyz.theprogramsrc</groupId>
    <artifactId>SuperCoreAPI</artifactId>
    <version>$VERSION</version>
    <scope>compile</scope>
</dependency>
```

Avoiding Bugs:
> To avoid bugs with other plugins using SuperCoreAPI is recommended to use this maven shade plugin (using relocation settings):
```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.1.0</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>shade</goal>
            </goals>
            <configuration>
                <createDependencyReducedPom>false</createDependencyReducedPom>
                <relocations>
                    <relocation>
                        <pattern>xyz.theprogramsrc.supercoreapi</pattern>
                        <shadedPattern>com.example.myplugin.supercoreapi</shadedPattern>
                    </relocation>
                </relocations>
            </configuration>
        </execution>
    </executions>
</plugin>
```
Make sure to replace `com.example.myplugin` with your own package.

# Reporting Issues
Feel free to open a ticket or ask to the community in our [discord server](https://go.theprogramsrc.xyz/discord), you may also create a [new issue](https://github.com/TheProgramSrc/SuperCoreAPI/issues).

# Contributions
We're happy to see that you wanna contribute to the repo! Feel free to fork it and open a new pull request anytime! If you want to you can also donate using the Sponsor button :)