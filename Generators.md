Ratatool provides support for generating data using [ScalaCheck](https://github.com/rickynils/scalacheck)'s `Gen[T]` based on provided schema. Currently Avro, Protobuf, and BigQuery TableRow are supported. Generators are typically used to create input data to property based tests but can be used to generate data for arbitrary purposes.

Recommended reading:
* [ScalaCheck User Guide](https://github.com/rickynils/scalacheck/blob/master/doc/UserGuide.md#generators)
* [Scala Exercises](https://www.scala-exercises.org/scalacheck/generators)
* [ScalaCheck Cookbook](https://github.com/oscarrenalias/scalacheck-cookbook/blob/master/markdown/generators.md)
