## Using the Fields-API outside of a Job constructor

Talk about `import Dsl._` and taking `(implicit flow: FlowDef, mode: Mode)` in any function doing reading or writing of a source.

## Using the Typed-API outside of a Job constructor

Talk about `import TDsl._` and taking `(implicit flow: FlowDef, mode: Mode)` in any function doing reading or writing of a source.

## Customizing Job execution

Mention specialized Job examples (CascadeJob for instance).

## Using scalding outside of a Job

Just do what you would with cascading:
```scala
        implicit val mode = Hdfs(new JobConf()) 
        implicit val flowDef = new FlowDef
        flowDef.setName(jobName)
        val result = myFunctionThatTakesFlowDefAndMode(flowDef, mode))
        // Now we have a populated flowDef, time to let Cascading do it's thing:
        mode.newFlowConnector(config).connect(flowDef).complete
```