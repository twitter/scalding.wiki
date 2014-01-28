Feel free to add this doc.

See the code [here:](https://github.com/twitter/scalding/blob/develop/scalding-core/src/main/scala/com/twitter/scalding/Tool.scala#L99)

We've talked about making it easier to weave scalding into frameworks, but that will mostly be better docs.

Summingbird does what you want to do. See [here:](https://github.com/twitter/summingbird/blob/develop/summingbird-scalding/src/main/scala/com/twitter/summingbird/scalding/ScaldingPlatform.scala#L599)

The basic approach is this:

You create a FlowDef (mutable state of the job DAG) and Mode (wraps the config). Those should be either made implicit or passed explicitly to any read/write calls.

After you have prepared the FlowDef (scalding is just mutating that state).  Finally call:
```scala
mode.newFlowConnector(config).connect(flowDef).complete
```

(taken from Job.scala, buildFlow/run).

And you will have run this FlowDef run for this Mode.

## Working example:
**WordCountJob.scala**
```scala 
class WordCountJob(args: Args) extends Job(args) {
  TextLine(args("input")).read.
    flatMap('line -> 'word) {
    line: String => line.split("\\s+")
  }.groupBy('word) {
    _.size
  }.write(Tsv(args("output")))
}
```

**Runner.scala**
```scala 
object Runner extends App {
  val hadoopConfiguration: Configuration = new Configuration
  hadoopConfiguration.set("mapred.job.tracker","hadoop-master:8021")
  hadoopConfiguration.set("fs.defaultFS","hdfs://hadoop-master:8020")

  val hdfsMode = Hdfs(strict = true, hadoopConfiguration)
  val arguments = Mode.putMode(hdfsMode, Args("--input in.txt --output counts.tsv")) // in scalding 0.9.0, otherwise see below
  // the mode needs to be paired with the args in scalding 0.9.0, prior to that you need:
  // Mode.mode = hdfsMode to set a global static var.

  // Now create the job after the mode is set up properly.
  val job: WordCountJob = new WordCountJob(arguments)
  val flow = job.buildFlow
  // before scalding 0.9.0:
  // val flow = job.buildFlow(Mode.mode)
  flow.complete()
}
```

And then you can run your App on any server, that have access to Hadoop cluster