## Word Count

### Pig
```pig
tweets = LOAD 'tweets.tsv' AS (text:chararray);
words = FOREACH tweets GENERATE FLATTEN(TOKENIZE(text)) AS word;
word_groups = GROUP words BY word;
word_counts = FOREACH word_groups GENERATE COUNT(words) AS count, GROUP AS word;

STORE word_counts INTO 'word_counts.tsv';
```

### Scalding
```scala
Tsv("tweets.tsv", 'text)
  .flatMap('text -> 'word) { line : String => line.split("\\s+") }
  .groupBy('word) { _.size }
  .write(Tsv("word_counts.tsv"))
```

## Distributed Grep

The map function emits a line if it matches a given pattern. The reduce function is an identity function that just copies the supplied intermediate data to the output. (Example taken from [Google Code University](http://code.google.com/edu/parallel/mapreduce-tutorial.html#MRExamples).)

### Pig
```pig
%declare PATTERN '.*hello.*';

tweets = LOAD 'tweets.tsv' AS (text:chararray);
results = FILTER tweets BY (text MATCHES '$PATTERN');
```

### Scalding
```scala
val Pattern = ".*hello.*";

Tsv("tweets.tsv", 'text)
  .filter('text) { text : String => text.matches(Pattern) }
```