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
3. Unpack them in `~/Applications`
4. Set up the configuration
5. Set them up in the bash environment

## Ant

## Maven

## Gradle

## Scala

## sbt

## Play Framework

## Eclipse

## ***bash*** Environment