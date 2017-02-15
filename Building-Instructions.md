# How to Build

1. Install the Scala Build Tool (SBT) on your system. It is available here: http://www.scala-sbt.org/

2. From the **root of the repository** (the directory containing build.sbt), run `sbt`

3. Make sure the tests pass: `sbt test`

# Running the Interpreter

Short solution:

`sbt clean;
sbt compile;
scala -classpath target/Scala<version>/Classes/`

Explanation: SBT creates class files in target/scala<version>/classes, where <version> is the Scala version specified in build.sbt (e.g. scala-2.10). This is your classpath. Note that tests are in a different location, so you won't have tests from within the interpreter.

# Common Errors

## Out of Memory Error

See the README for a fix.

## The Ubuntu Encrypted Home Directory Problem

Scala doesn't play well with encrypted home directories on Ubuntu. I have no idea how to fix this. My work-around is to work from a directory outside of my home directory (e.g., I cloned the source into /var/keymaera).

Here's the sort of error text you will see when trying to `sbt compile`:

> [info] Set current project to keymaera4 (in build file:/home/nfulton/Dropbox/research/KeYmaera4/)
> [info] Updating {file:/home/nfulton/Dropbox/research/KeYmaera4/}keymaera4...
> [info] Resolving org.fusesource.jansi#jansi;1.4 ...
> [info] Done updating.
> [info] Compiling 15 Scala sources to /home/nfulton/Dropbox/research/KeYmaera4/target/scala-2.10/classes...
> [error] 
> [error]      while compiling: /home/nfulton/Dropbox/research/KeYmaera4/src/main/scala/edu/cmu/cs/ls/keymaera/tests/TermTests.scala
> [error]         during phase: jvm
> [error]      library version: version 2.10.4
> [error]     compiler version: version 2.10.4
> [error]   reconstructed args: -bootclasspath /usr/lib/jvm/java-7-openjdk-amd64/jre/lib/resources.jar:/usr/lib/jvm/java-7-openjdk-amd64/jre/lib/rt.jar:/usr/lib/jvm/java-7-openjdk-amd64/jre/lib/sunrsasign.jar:/usr/lib/jvm/java-7-openjdk-amd64/jre/lib/jsse.jar:/usr/lib/jvm/java-7-openjdk-amd64/jre/lib/jce.jar:/usr/lib/jvm/java-7-openjdk-amd64/jre/lib/charsets.jar:/usr/lib/jvm/java-7-openjdk-amd64/jre/lib/netx.jar:/usr/lib/jvm/java-7-openjdk-amd64/jre/lib/plugin.jar:/usr/lib/jvm/java-7-openjdk-amd64/jre/lib/rhino.jar:/usr/lib/jvm/java-7-openjdk-amd64/jre/lib/jfr.jar:/usr/lib/jvm/java-7-openjdk-amd64/jre/classes:/home/nfulton/.ivy2/cache/org.scala-lang/scala-library/jars/scala-library-2.10.4.jar -classpath /home/nfulton/Dropbox/research/KeYmaera4/target/scala-2.10/classes:/home/nfulton/.ivy2/cache/org.scala-lang/scala-swing/jars/scala-swing-2.10.4.jar
> [error] 
> [error]   last tree to typer: TypeTree(class Byte)
> [error]               symbol: class Byte in package scala (flags: final abstract)
> [error]    symbol definition: final abstract class Byte extends 
> [error]                  tpe: Byte
> [error]        symbol owners: class Byte -> package scala
> [error]       context owners: anonymous class anonfun$print -> package tests
> [error] 
> [error] == Enclosing template or block ==
> [error] 
> [error] Template( // val <local $anonfun>: <notype>, tree.tpe=edu.cmu.cs.ls.keymaera.tests.anonfun$print
> [error]   "scala.runtime.AbstractFunction1", "scala.Serializable" // parents
> [error]   ValDef(
> [error]     private
> [error]     "_"
> [error]     <tpt>
> [error]     <empty>
> [error]   )
> [error]   // 3 statements
> [error]   DefDef( // final def apply(p: edu.cmu.cs.ls.keymaera.core.ProofNode): String
> [error]     <method> final <triedcooking>
> [error]     "apply"
> [error]     []
> [error]     // 1 parameter list
> [error]     ValDef( // p: edu.cmu.cs.ls.keymaera.core.ProofNode
> [error]       <param> <synthetic> <triedcooking>
> [error]       "p"
> [error]       <tpt> // tree.tpe=edu.cmu.cs.ls.keymaera.core.ProofNode
> [error]       <empty>
> [error]     )
> [error]     <tpt> // tree.tpe=String
> [error]     Apply( // def print(p: edu.cmu.cs.ls.keymaera.core.ProofNode): String in object TermTests, tree.tpe=String
> [error]       TermTests.this."print" // def print(p: edu.cmu.cs.ls.keymaera.core.ProofNode): String in object TermTests, tree.tpe=(p: edu.cmu.cs.ls.keymaera.core.ProofNode)String
> [error]       "p" // p: edu.cmu.cs.ls.keymaera.core.ProofNode, tree.tpe=edu.cmu.cs.ls.keymaera.core.ProofNode
> [error]     )
> [error]   )
> [error]   DefDef( // final def apply(v1: Object): Object
> [error]     <method> final <bridge>
> [error]     "apply"
> [error]     []
> [error]     // 1 parameter list
> [error]     ValDef( // v1: Object
> [error]       <param> <triedcooking>
> [error]       "v1"
> [error]       <tpt> // tree.tpe=Object
> [error]       <empty>
> [error]     )
> [error]     <tpt> // tree.tpe=Object
> [error]     Apply( // final def apply(p: edu.cmu.cs.ls.keymaera.core.ProofNode): String, tree.tpe=String
> [error]       TermTests$$anonfun$print.this."apply" // final def apply(p: edu.cmu.cs.ls.keymaera.core.ProofNode): String, tree.tpe=(p: edu.cmu.cs.ls.keymaera.core.ProofNode)String
> [error]       Apply( // final def $asInstanceOf[T0 >: ? <: ?](): T0 in class Object, tree.tpe=edu.cmu.cs.ls.keymaera.core.ProofNode
> [error]         TypeApply( // final def $asInstanceOf[T0 >: ? <: ?](): T0 in class Object, tree.tpe=()edu.cmu.cs.ls.keymaera.core.ProofNode
> [error]           "v1"."$asInstanceOf" // final def $asInstanceOf[T0 >: ? <: ?](): T0 in class Object, tree.tpe=[T0 >: ? <: ?]()T0
> [error]           <tpt> // tree.tpe=edu.cmu.cs.ls.keymaera.core.ProofNode
> [error]         )
> [error]         Nil
> [error]       )
> [error]     )
> [error]   )
> [error]   DefDef( // def <init>(): edu.cmu.cs.ls.keymaera.tests.anonfun$print
> [error]     <method> <triedcooking>
> [error]     "<init>"
> [error]     []
> [error]     List(Nil)
> [error]     <tpt> // tree.tpe=edu.cmu.cs.ls.keymaera.tests.anonfun$print
> [error]     Block( // tree.tpe=Unit
> [error]       Apply( // def <init>(): scala.runtime.AbstractFunction1 in class AbstractFunction1, tree.tpe=scala.runtime.AbstractFunction1
> [error]         TermTests$$anonfun$print.super."<init>" // def <init>(): scala.runtime.AbstractFunction1 in class AbstractFunction1, tree.tpe=()scala.runtime.AbstractFunction1
> [error]         Nil
> [error]       )
> [error]       ()
> [error]     )
> [error]   )
> [error] )
> [error] 
> [error] == Expanded type of tree ==
> [error] 
> [error] TypeRef(TypeSymbol(final abstract class Byte extends ))
> [error] 
> [error] uncaught exception during compilation: java.io.IOException
> [error] File name too long
> [error] two errors found
> [error] (compile:compile) Compilation failed