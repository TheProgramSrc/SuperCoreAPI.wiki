Welcome to the SuperCoreAPI wiki!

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

![Latest Snapshot](https://img.shields.io/nexus/s/xyz.theprogramsrc/SuperCoreAPI?label=Latest%20SNAPSHOT&server=https%3A%2F%2Frepo.theprogramsrc.xyz)
![Latest Release](https://img.shields.io/nexus/r/xyz.theprogramsrc/SuperCoreAPI?label=Latest%20RELEASE&nexusVersion=3&server=https%3A%2F%2Frepo.theprogramsrc.xyz)


Dependency:
> Replace `$VERSION` with the latest version (We recommend you to use the latest RELEASE but feel free to use any of those).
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