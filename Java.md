## Java SDK

https://wiki.debian.org/Java

* `apt-cache search --names-only 'java.*runtime'` lists Java runtime packages.
* `apt-cache search --names-only 'jdk'` lists the available JDKs:

```
openjdk-7-jdk
openjdk-7-source
openjdk-7-doc
openjdk-8-jdk
openjdk-8-source
openjdk-8-doc
```

1. `sudo apt-get install openjdk-7-jdk`
    1. `which java`
    2. `java -version`
2. `sudo apt-get install openjdk-7-source`
    * Installs at `/usr/lib/jvm/java-7-openjdk-amd64/src.zip`. In rare cases, you will need to look at the source code of the exact same version to help debugging.
3. `sudo apt-get -t jessie-backports install openjdk-8-jdk openjdk-8-source`
4. Can install multiple versions of Java. Install Java 8, if needed, following the above steps. Run `sudo update-alternatives --config java` to set the default Java.

## Notes of Java Applications

All of the Java tools can be self-contained. Instead of installing them via `apt-get`, do the following for each app:

1. Download the latest release version
2. Save the download in `~/Packages`
3. Unpack it in `~/Applications`
4. Customize the app configuration (optional)
5. Add the executable to the `PATH` environment variable

Install the following Java apps following the above steps:

* [Ant](http://www.google.com/search?q=apache+ant+download)
* [Maven](http://www.google.com/search?q=apache+maven+download)
* [Groovy](http://www.google.com/search?q=groovy+download)
* [Gradle](http://www.google.com/search?q=gradle+download)
* [Grails](http://www.google.com/search?q=grails+download)
* [JMeter](http://www.google.com/search?q=apache+jmeter+download)
* [Scala](http://www.google.com/search?q=scala+download)
* [sbt](http://www.google.com/search?q=sbt+download)
* [Play Framework](http://www.google.com/search?q=play+framework+download)

## bash Environment

Add the following to `~/.bashrc`:

```bash
# $JAVA_HOME is needed by certain Java apps.
# But no need to add $JAVA_HOME on $PATH; Java should already be on $PATH
export JAVA_HOME="/usr/lib/jvm/java-8-openjdk-amd64"

export ANT_HOME="${HOME}/Applications/apache-ant-1.9.4"
PATH="${ANT_HOME}/bin:${PATH}"

export MAVEN_HOME="${HOME}/Applications/apache-maven-3.3.9"
PATH="${MAVEN_HOME}/bin:${PATH}"

export GROOVY_HOME="{HOME}/Applications/groovy-2.4.0"
PATH="${GROOVY_HOME}/bin:${PATH}"

export GRADLE_HOME="${HOME}/Applications/gradle-3.0"
PATH="${GRADLE_HOME}/bin:${PATH}"

export SCALA_HOME="${HOME}/Applications/scala-2.11.6"
PATH="${SCALA_HOME}/bin:${PATH}"

export SBT_HOME="${HOME}/Applications/sbt-0.13.7"
PATH="${SBT_HOME}/bin:${PATH}"

export PLAY_HOME="${HOME}/Applications/play-2.2.6"
PATH="${PLAY_HOME}:${PATH}"
```

Remember to source `~/.bashrc` in `~/.bash_profile` if you haven't done so already (see 
https://wiki.debian.org/EnvironmentVariables):

```bash
if [ -r "${HOME}/.profile" ]; then
    . "${HOME}/.profile"
fi

if [ -r "${HOME}/.bashrc" ]; then
    . "${HOME}/.bashrc"
fi
```

## Eclipse

1. Download Eclipse Standard Edition, save it to `~/Packages`, unpack it in `~/Applications`.

2. The unpacked Eclipse is in folder `eclipse`. Rename it to the full name of that of the downloaded package, e.g. eclipse-java-neon-1a, so that a) we can track the version of Eclipse and b) multiple distributions of Eclipse can coexist.

3. `vim [eclipse-folder]/eclipse.ini`, add:

    ```
    -XX:MaxPermSize=512m
    -Xss1m
    -Xms1024m
    -Xmx4096m
    ```

    Note, for Luna SR2 on Debian, also add the following lines in `eclipse.ini` before `launcher.appendVmargs`

    ```
    --launcher.GTK_version
    2
    ```

    Note, on a Mac, the `ini` file is located at `Eclipse.app/Contents/MacOS/eclipse.ini`.

4. Add the file `~/.local/share/applications/eclipse-java.desktop`. This should add the Eclipse app to the desktop menu.

    ```
    [Desktop Entry]
    Name=Eclipse Java
    Comment=Java IDE
    Exec=/home/<usr>/Applications/eclipse-java-neon-1a/eclipse
    Icon=/home/<usr>/Applications/eclipse-java-neon-1a/icon.xpm
    Terminal=false
    Type=Application
    Categories=Development;Programming;IDE;
    StartupNotify=true
    ```

5. Note we can install multiple distributions of Eclipse. We can even customize the same distribution of Eclipse and keep the customized copies for different purposes. For example, make a copy of the Eclipse folder at step 2 and give it a different configuration at step 4. This is how I keep two Eclipse, one for Java, one for Scala. Here is the Eclipse Scala desktop entry file (`~/.local/share/applications/eclipse-scala.desktop`):

    ```
    [Desktop Entry]
    Name=Eclipse Scala
    Comment=Scala IDE
    Exec=/home/<usr>/Applications/eclipse-scala-SDK-4.0.0-vfinal-2.11/eclipse
    Icon=/home/<usr>/Applications/eclipse-scala-SDK-4.0.0-vfinal-2.11/icon.xpm
    Terminal=false
    Type=Application
    Categories=Development;Programming;IDE;
    StartupNotify=true
    ```

6. Install the Gradle plugin (optional if you prefer the Gradle command-line)
    * [Eclipse Integration Gradle at GitHub](https://github.com/spring-projects/eclipse-integration-gradle/)
    * Eclipse update site: http://dist.springsource.com/release/TOOLS/gradle
    * Install only `Gradle IDE`
    * Eclipse -> Preferences -> Gradle
        1. Change Gradle Distribution to point to the folder of the Gradle just installed (e.g. `/home/<usr>/Apps/gradle-1.12`).
        2. Change Gradle User Home to the user's home (e.g. /home/<usr>).
        3. Change Java Home to that of the Workspace JRE

7. Install the Scala plugin (alternatively there is a customized distribution of Eclipse for Scala)
    * Eclipse update site: `http://download.scala-ide.org/sdk/helium/e38/scala211/stable/site`
    * Installed the following
        * Scala IDE for Eclipse
        * ScalaTest
    * When Eclipse restarts, it will run `Setup Diagnostics`
        * Make sure `JDT Weaving` is checked

8. Customization
    * At startup, it asks for the default work space folder. Point it at `/home/<usr>/Workspace`.
    * Font: Window -> Preferences -> General > Appearance -> Colors and Fonts -> Basic -> Text Font. Choose `Droid Sans Mono`.
    * If `Droid Sans Mono` is chosen as above, bold fonts can mess up the spacing. Window -> Preferences -> Java -> Editor -> Syntax Coloring, uncheck all the bold fonts.
    * Spaces-Only: Window -> Preferences -> Java -> Code Style -> Formatter.