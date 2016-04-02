# Install Dependencies

A development environment for KeYmaera X depends on:

 * The JRE
 * The JDK
 * Scala
 * The Scala Build Tool (SBT),  available here: http://www.scala-sbt.org/
 * Mathematica

Additionally, we recommend the IntelliJ IDE and its Scala plugin.

## Ubuntu

 * Install the JRE, the JDK, and Scala `sudo apt-get install default-jre default-jdk scala`

 * Install the Scala Build Tool (SBT)

     echo "deb https://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list;
     sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 642AC823;
     sudo apt-get update;
     sudo apt-get install sbt
 
 * Download, install, and activate Mathematica. (CMU students, staff, and faculty may download Mathematica from CMU.)

 * From the root of the repository (the directory containing build.sbt), run `sbt compile`
