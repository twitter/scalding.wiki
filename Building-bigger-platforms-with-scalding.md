You might want to see: [[Calling-Scalding-from-inside-your-application]]

You can implement methods on `object`s or on `class`es that do scalding computations.

## Using the Typed-API outside of a Job constructor
This is the recommended approach because you can see the types going in and out, and the compiler can help you get it right.

Talk about `import TDsl._` and taking `(implicit flow: FlowDef, mode: Mode)` in any function doing reading or writing of a source.

## Using the Fields-API outside of a Job constructor
This is bit challenging because you have to be careful about what fields you leave in the Pipe and there is little help from the compiler.

Talk about `import Dsl._` and taking `(implicit flow: FlowDef, mode: Mode)` in any function doing reading or writing of a source.

## Customizing Job execution

Mention specialized Job examples (CascadeJob for instance).

## Using scalding outside of a com.twitter.scalding.Job (or Tool)

Just do what you would with cascading:
```scala
        implicit val mode = Hdfs(new JobConf()) 
        implicit val flowDef = new FlowDef
        flowDef.setName(jobName)
        val result = myFunctionThatTakesFlowDefAndMode(flowDef, mode)
        // Now we have a populated flowDef, time to let Cascading do it's thing:
        mode.newFlowConnector(config).connect(flowDef).complete
```

## Required settings outside of a com.twitter.scalding.Job (or Tool)

com.twitter.scalding.Job makes changes to the config passed into the Cascading FlowConnector for scalding to function properly. When using scalding outside of a com.twitter.scalding.Job you need to set these.
```scala
val config: Map[AnyRef, AnyRef] = Map(
  "io.serializations" -> "org.apache.hadoop.io.serializer.WritableSerialization,cascading.tuple.hadoop.TupleSerialization,com.twitter.chill.hadoop.KryoSerialization",
  "com.twitter.chill.config.configuredinstantiator" -> "com.twitter.scalding.serialization.KryoHadoop",
  "cascading.flow.tuple.element.comparator" -> "com.twitter.scalding.IntegralComparator")
mode.newFlowConnector(config).connect(flowDef).complete
```
