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
val britishBirds =
  birds.map { x : (Float, Float) =>
    val (weightInLbs, heightInFt) = x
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
val words = books.flatMap { text : String => text.split("\s+") }
```

### filter

```scala
def filter( f : T => Boolean) : TypedPipe[T]
```

Filters out rows.

```scala
val birds = animals.filter { type : String => type == "bird" }
```

## <a id="cogroup">**Creating Groups and Joining (CoGrouping)**</a>

Mention: cross, groupBy, group (implicitly grouping), join, leftJoin, rightJoin, outerJoin.

## <a id="aggregation">**Aggregation and Stream Processing**</a>

Mention: prefer reduce/mapValues.  Using mapValueStream always forces all the data to reducers.  Realizing the entire stream of values at once (i.e. manually reversing or rescanning the data) can explode the memory.

Describe the:
```scala
val myMon = new Monoid[MyObject] { def zero : Empty; def plus(MyObject, MyObject) : MyObject }
```
pattern to enable parallel aggregation inside tuples ```(Long, MyObject)``` with sum.  This regains most of the features of GroupBuilder using the implicit monoids on ```TupleN```.

## <a id="fieldsinterop">**Interoperating between Fields API and Type-safe API**</a>

Mention: pipe.typed, and TypedPipe.from.