KeYmaera X is implemented in Scala. You can use KeYmaera X as a Scala library in your project by using the [Scala Build Tool](https://www.scala-sbt.org/). Simply include the following line in your `build.sbt` file:

    libraryDependencies += "edu.cmu.cs.ls" % "keymaerax" % "4.4.2" from "http://keymaerax.org/keymaerax.jar"

You may want to update `4.4.2` to the [latest released version](https://github.com/LS-Lab/KeYmaeraX-release/releases). Notice that **The keymaerax.org/keymaerax.jar file will always contain the latest point release**.

Notice that you may need to initialize printers, parser, databases, tools, etc. See [Nathan's example project](https://github.com/nrfulton/kyxAsLibraryExample) for boilerplate code.