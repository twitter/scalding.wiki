There are two main concepts in the type-safe API: a ```TypedPipe[T]``` which is kind of a distributed list of objects of type ```T``` and a ```KeyedList[K,V]``` which represents some sharding of objects of key ```K``` and value ```V```.  There are two KeyedList objects: ```Grouped[K,V]``` and subclasses of ```CoGrouped```.  The former represents usual groupings, and the later is used for cogroupings or joins.

Generally, all the methods from the [[Fields-based API Reference]] are present with the following exceptions.  First, your mapping functions always replace the input with the output, as is the case in scala's ```Iterable.map``` and ```Iterable.flatMap```.  Compare to the fields API, this is similar to the mapTo or flatMapTo variants.  Secondly, due to the previous statement, there is never a need to name fields.

Methods:
* [map/flatMap/filter](#mapfn)
* [Creating Groups and Joining (CoGrouping)](#cogroup)
* [Aggregation and Stream processing](#aggregation)
* [Interoperating between Fields API and Type-safe API](#fieldsinterop)

## <a id="mapfn">**Map-like** functions</a>

### map

```scala
def map[U](f : T => U) : TypedPipe[U]
```

Converts a ```TypedPipe[T]``` to a ```TypedPipe[U]``` via ```f : T => U```

```scala
case class Bird(name : String, winLb : Float, hinFt : Float, color : String)
val birds : TypedPipe[Bird] = getBirdPipe
val britishBirds =
  birds.map { bird =>
    val (weightInLbs, heightInFt) = (bird.winLb, bird.hinFt)
    (0.454 * weightInLbs, 0.305 * heightInFt)
  }
```

### flatMap

```scala
def flatMap[U](f : T => Iterable[U]) : TypedPipe[U]
```

Converts a ```TypedPipe[T]``` to a ```TypedPipe[U]``` 
by applying ```f : T => Iterable[U]``` followed by flattening.

```scala
case class Book(title : String, author : String, text : String)
val books : TypedPipe[Book] = getBooks
val words = books.flatMap { _.text.split("\s+") }
```

### filter

```scala
def filter( f : T => Boolean) : TypedPipe[T]
```

Filters out rows.

```scala
case class Animal(name : String, type : String)
val animals : TypedPipe[Animal] = getAnimals
val birds = animals.filter { _.type == "bird" }
```

## <a id="cogroup">**Creating Groups and Joining (CoGrouping)**</a>

### Grouping

These are all methods on ```TypedPipe[T]```

<a id="groupBy">groupBy</a>
```scala
def groupBy[K](g : (T => K))(implicit  ord : Ordering[K]) : Grouped[K,T]
```

Call ```g : T => K``` on a ```TypedPipe[K]``` to create a ```Grouped[K,T]```.
Subsequent aggregation methods use ```K``` as the type of the grouping key.

<a id="group">group (implicit grouping)</a>
```scala
def group[K,V](implicit ev : =:=[T,(K,V)], ord : Ordering[K]) : Grouped[K,V]
```

Special case of ```groupBy``` that can be called on ```TypedPipe[(K,V)]```. Uses ```K``` as the grouping key.

<a id="groupAll">groupAll (send everything to one reducer)</a>

```scala
def groupAll : Grouped[Unit,T]
```

Uses ```Unit``` as the grouping key. Useful to send all tuples to 1 reducer.

### Joining/CoGrouping

These are all methods on ```Grouped[K,V]```.  *ALWAYS put the smaller grouping
on the right* (to improve performance, but correctness is not impacted).

<a id="join">join (inner-join)</a>
```scala
def join[W](smaller : Grouped[K,W]) : CoGrouped2[K,V,W,(V,W)]
```

<a id="join">leftJoin</a>
```scala
def leftJoin[W](smaller : Grouped[K,W]) : CoGrouped2[K,V,W,(V,Option[W])]
```

<a id="join">rightJoin</a>
```scala
def rightJoin[W](smaller : Grouped[K,W]) : CoGrouped2[K,V,W,(Option[V],W)]
```

<a id="join">outerJoin</a>
```scala
def outerJoin[W](smaller : Grouped[K,W]) : CoGrouped2[K,V,W,(Option[V],Option[W])]
```

### Map-side (replicated) joins:
These methods are actually on ```TypedPipe[T]``` and do not require a reduce step, but
should only used on extremely small arguments since each mapper will read the entire
argument to do the join.

<a id="cross">cross</a>
```scala
// Implements a cross project.  The right side should be tiny
def cross[U](tiny : TypedPipe[U]) : TypedPipe[(T,U)]
```
Suppose we want to send every value from one ```TypedPipe[U]``` to each value of a ```TypedPipe[T]```.  For instance: ```List(1,2,3) cross List(4,5)``` would give ```List((1,4),(1,5),(2,4),(2,5),(3,4),(3.5))```.  Obviously the final size
 is ```left.size * right.size```.  *ONLY use this for TINY pipes on the right side*.


## <a id="aggregation">**Aggregation and Stream Processing**</a>

Mention: prefer reduce/mapValues.  Using mapValueStream always forces all the data to reducers.  Realizing the entire stream of values at once (i.e. manually reversing or rescanning the data) can explode the memory.

Describe the:
```scala
val myMon = new Monoid[MyObject] { def zero : Empty; def plus(MyObject, MyObject) : MyObject }
```
pattern to enable parallel aggregation inside tuples ```(Long, MyObject)``` with sum.  This regains most of the features of GroupBuilder using the implicit monoids on ```TupleN```.

## <a id="fieldsinterop">**Interoperating between Fields API and Type-safe API**</a>

Mention: pipe.typed, and TypedPipe.from.