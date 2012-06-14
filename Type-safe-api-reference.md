There are two main concepts in the type-safe API: a ```TypedPipe[T]``` which is kind of a distributed list of objects of type ```T``` and a ```KeyedList[K,V]``` which represents some sharding of objects of key ```K``` and value ```V```.  There are two KeyedList objects: ```Grouped[K,V]``` and subclasses of ```CoGrouped```.  The former represents usual groupings, and the later is used for cogroupings or joins.

Generally, all the methods from the [[Fields-based API Reference]] are present with the following exceptions.  First, your mapping functions always replace the input with the output, as is the case in scala's ```Iterable.map``` and ```Iterable.flatMap```.  Compare to the fields API, this is similar to the mapTo or flatMapTo variants.  Secondly, due to the previous statement, there is never a need to name fields.

Methods:
* [map/flatMap/filter](#mapfn)
* [Creating Groups and Joining (CoGrouping)](#cogroup)
* [Aggregation and Stream processing](#aggregation)
* [Interoperating between Fields API and Type-safe API](#fieldsinterop)

## <a id="mapfn">**Map-like** functions</a>

## <a id="cogroup">**Creating Groups and Joining (CoGrouping)**</a>

## <a id="aggregation">**Aggregation and Stream Processing**</a>

## <a id="fieldsinterop">**Interoperating between Fields API and Type-safe API**</a>