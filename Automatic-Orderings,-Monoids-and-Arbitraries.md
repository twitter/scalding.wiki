# Ordering

Scalding uses `implicit Ordering[K]` instances to do the sort for keys. If your key type is a case class, primitive, collection, or recursion of these types you can automatically generate the `Ordering` using a macro:
```scala
import com.twitter.scalding.serialization.macros.impl.BinaryOrdering._`
```
If you are working with [scrooge](https://github.com/twitter/scrooge) thrift data, you might *instead* use:
```scala
import com.twitter.scalding.thrift.macros.Macros._
```
from the `scalding-thrift-macros` package.

# Semigroup, Monoid, Group, Ring, Arbitrary

Algebird has similar macros to provide automatic instances for case classes:
```scala
import com.twitter.algebird.macros.caseclass._ // get the algebras if all the elements of the case class have one
```
If you add then `algebird-test` package to your dependencies you can also access:
```scala
import com.twitter.algebird.ArbitraryCaseClassMacro

case class Foo(i: Int, s: String)
implicit val fooArb: Arbitrary[Foo] = ArbitraryCaseClassMacro.arbitrary[Foo]
```