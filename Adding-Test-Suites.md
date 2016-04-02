We are using the ScalaTest framework, which you can read about at [scalatest.org](http://www.scalatest.org/).

# Suites

Our tests suites live in src/test/scala. These are the tests executed by `sbt test`.

Tests are organized into suites, each of which may have many tests. I put suites into their own files (e.g. ParserTests is a suite). ScalaTest Suites can do fancy things; I keep it simple and always use this boilerplate for a new suite:

    import collection.mutable.Stack
    import org.scalatest._
    class MySuite extends FlatSpec with Matchers {
      ...
    }

# Subjects

Tests within a suite are organized by _subject_. For instance, `"The Parser"` and `"The ALP Parser"` are two _subjects_ in the `ParserTests` suite. You can declare a new test for a new subject like this:

    "x + y" should "be 3 when x=1 and y=2" in {
      val x = 1
      val y = 2
      x+y should be (3) //the parens around the 3 are necessary!
    }

You can add multiple tests about the same subject using `it`:

    it should "return x when y=0" in {
      val x = 4
      val y = 0
      x+y should be (4) //the parens around the 4 are necessary!
    }

A test can contain multiple `should be` assertions; the test fails if any assertion fails. 

# Tests

## Vanilla Assertions

Assertions look like ``thing should be (otherThing)``. I think ScalaTest just calls ``equals``.

## Should throw something tests

You can test that an exception is thrown like this:

    "Division by 0" should "fail" in {
      a [java.lang.ArithmeticException] should be thrownBy {
        1/0 //divide by 0
      }
    }

## Ignoring tests

To ignore a test, replace its subject with `ignore`.

# The Example Test Suite

So all together, our dummy test suite looks like:


    import collection.mutable.Stack
    import org.scalatest._

    class MySuite extends FlatSpec with Matchers {
      "x + y" should "be 3 when x=1 and y=2" in {
        val x = 1
        val y = 2
        x+y should be (3) //the parens around the 3 are necessary!
      }

      it should "return x when y=0" in {
        val x = 4
        val y = 0
        x+y should be (4) //the parens around the 4 are necessary!
      }
    
      "Division by 0" should "fail" in {
        a [java.lang.ArithmeticException] should be thrownBy {
          1/0 //divide by 0
        }
      }
    }

The output of this test suite is:

    [info] MySuite:
    [info] x+y
    [info] - should be 3 when x=1 and y=2
    [info] - should return x when y=0
    [info] Division by 0
    [info] - should fail

# More examples

The following files are nice examples of test suites:

    src/test/scala/ParserTests.scala
    src/test/scala/MathematicaConversionTests.scala

# Other Resources

[scalatest.org](http://www.scalatest.org/).