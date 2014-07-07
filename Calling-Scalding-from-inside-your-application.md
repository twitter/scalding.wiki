Starting in scalding 0.11, there is a clear API for doing this. See ExecutionContext and Execution. Below is an example.

```scala
// Running in local mode:
import ExecutionContext._ // needed to get FlowDef and Mode implicitly from ExecutionContext
val (result, tryJobStats) = Execution.waitFor(Config.default, Local(true)) { implicit ec: ExecutionContext =>
  TypedPipe.from(TextLine("input"))
    .flatMap(_.split("\\s+"))
    .map { word => (word, 1L) }
    .sumByKey
    .write(TypedTsv("output"))
  "this values goes into result"
}
assert(result == "this values goes into result", "oh no")

// Or for Hadoop:
val jobConf = new JobConf
val (result, tryJobStats) = Execution.waitFor(Config.hadoopWithDefaults(jobConf), Hdfs(jobConf, true)) { implicit ec: ExecutionContext =>
  TypedPipe.from(TextLine("input"))
    .flatMap(_.split("\\s+"))
    .map { word => (word, 1L) }
    .sumByKey
    .write(TypedTsv("output"))
  42
}
println(result) // prints 42
// If you want to be asynchronous, use run instead of waitFor and get a Future in return
```

You can also just run existing Jobs in your own code. For instance:

## Working example:
**WordCountJob.scala**
```scala 
class WordCountJob(args: Args) extends Job(args) {
  TextLine(args("input"))
    .read
    .flatMap('line -> 'word) { line: String => line.split("\\s+") }
    .groupBy('word) { _.size }
    .write(Tsv(args("output")))
}
```

**Runner.scala**
```scala 
object Runner extends App {
  val hadoopConfiguration: Configuration = new Configuration
  hadoopConfiguration.set("mapred.job.tracker","hadoop-master:8021")
  hadoopConfiguration.set("fs.defaultFS","hdfs://hadoop-master:8020")

  val hdfsMode = Hdfs(strict = true, hadoopConfiguration)
  val arguments = Mode.putMode(hdfsMode, Args("--input in.txt --output counts.tsv"))

  // Now create the job after the mode is set up properly.
  val job: WordCountJob = new WordCountJob(arguments)
  val flow = job.buildFlow
  flow.complete()
}
```

And then you can run your App on any server, that have access to Hadoop cluster