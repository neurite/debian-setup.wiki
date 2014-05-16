## Java SDK

https://wiki.debian.org/Java

* `apt-cache search --names-only 'java.*runtime'` lists Java runtime packages.
* `apt-cache search --names-only 'jdk'` lists the JDKs:
    ```
    openjdk-6-jdk
    openjdk-6-source
    openjdk-6-doc
    openjdk-7-jdk
    openjdk-7-source
    openjdk-7-doc
    
    ```

1. `sudo apt-get -t wheezy-backports install openjdk-7-jdk`
    * `which java`
    * `java -version`
2. `sudo apt-get -t wheezy-backports install openjdk-7-source`
    * Installs at `/usr/lib/jvm/java-7-openjdk-common/src.zip`
3. `sudo apt-get -t wheezy-backports install openjdk-7-doc`.  Docs can be found at:
    * `file:///usr/share/doc/openjdk-7-doc/api/index.html` or
    * `file:///usr/share/doc/openjdk-7-jdk/api/index.html`

## Notes of Java Applications

All of the Java applications are self-contained. Instead of installing them via `apt-get`,

1. Download the latest release version
2. Save the downloads in `~/Packages`
3. Unpack them in `~/Apps`
4. Customize the app configuration
5. Set them up in the bash environment

## Ant

(See Notes)

## Maven

(See Notes)

## Gradle

(See Notes)

## Scala

(See Notes)

## sbt

(See Notes)

## Play Framework

(See Notes)

## Eclipse

## ***bash*** Environment

https://wiki.debian.org/EnvironmentVariables. But LXDE (or LighDM?) does not source `/etc/profile` or `~/.profile`. Let's edit `~/.bashrc`

Add the following to `~/.bashrc`

    ```
    export JAVA_HOME="/usr/lib/jvm/java-7-openjdk-amd64"
    PATH="$JAVA_HOME/bin:$PATH"
    
    export ANT_HOME="$HOME/Apps/apache-ant-1.9.4"
    PATH="$ANT_HOME/bin:$PATH"
    
    export MAVEN_HOME="$HOME/Apps/apache-maven-3.2.1"
    PATH="$MAVEN_HOME/bin:$PATH"
    
    export GRADLE_HOME="$HOME/Apps/gradle-1.12"
    PATH="$GRADLE_HOME/bin:$PATH"
    
    export SCALA_HOME="$HOME/Applications/scala-2.10.2"
    PATH="$SCALA_HOME/bin:$PATH"

    export SBT_HOME="$HOME/Applications/sbt"
    PATH="$SBT_HOME/bin:$PATH"

    export PATH
    
    ```