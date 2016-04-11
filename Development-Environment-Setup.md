#  Platform-Agnostic Instructions

First, install all dependencies. A development environment for KeYmaera X depends on:

 * The JRE
 * The JDK
 * Scala
 * The Scala Build Tool (SBT),  available here: http://www.scala-sbt.org/
 * Mathematica

Second, you will need to set your `JLINK_JAR_LOCATION` environmental variable to the location of Mathematica's `JLink.jar`. 

Third, if you are not using a Mac or if you installed Mathematica to a non-default location, copy `default.properties` to `local.properties` and then modify the path in `local.properties`

After installing all dependencies and setting your environmental variable and `local.properties`, we strongly recommend installing the IntelliJ IDE and its Scala plugin.

## Ubuntu-specific Instructions

First, install the JRE, the JDK, Scala, and the Scala Build Tool (SBT)

    sudo apt-get install default-jre default-jdk scala
    echo "deb https://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list;
    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 642AC823;
    sudo apt-get update;
    sudo apt-get install sbt
 
Second, Download, install, and activate Mathematica. (CMU students, staff, and faculty may download Mathematica from CMU.)

Third, set the `JLINK_JAR_LOCATION` environmental variable in your .bashrc file and then source your .bashrc. To do so, add the line `export JLINK_JAR_LOCATION="/usr/local/Wolfram/Mathematica/10.0/SystemFiles/Links/JLink/JLink.jar"` to your .bashrc and then run `. .bashrc`

Fourth, create a file called `local.properties` and insert `mathematica.jlink.path=/usr/local/Wolfram/Mathematica/10.0/SystemFiles/Links/JLink/JLink.jar` or similar.

To test your installation, from the root of the repository (the directory containing build.sbt), run `sbt compile`


# Common Errors

## "File name too long" when running `sbt compile`

This is a known issue that occurs when trying to run `sbt compile` on projects with large file names on a project located in an encrypted home directory. The easiest work-around is to create a new user account that does not have an encrypted home directory, or else place your KeYmaera X project somewhere outside of your home directory.

## Something about JLINK_JAR_LOCATION

Make sure you've set the JLINK_JAR_LOCATION environmental variable. If you have set this variable but problems persist, try logging out and logging back in to ensure that your `.bashrc` gets sourced.