Ratatool provides support for generating data using [ScalaCheck](https://github.com/rickynils/scalacheck)'s `Gen[T]` based on provided schema. Currently Avro, Protobuf, and BigQuery TableRow are supported. Generators are typically used to create input data to property based tests but can be used to generate data for arbitrary purposes. They are also generally useful for filling in Schema which has many fields when you only care about a few.

There are also some Ratatool specific examples on using Avro or TableRow generators with `.amend` located [here](https://github.com/spotify/ratatool/tree/master/ratatool-examples)

Recommended reading:
* [ScalaCheck User Guide](https://github.com/rickynils/scalacheck/blob/master/doc/UserGuide.md#generators)
* [Scala Exercises](https://www.scala-exercises.org/scalacheck/generators)
* [ScalaCheck Cookbook](https://github.com/oscarrenalias/scalacheck-cookbook/blob/master/markdown/generators.md)
