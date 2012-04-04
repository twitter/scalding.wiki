# Word Count

## Pig

```pig
tweets = LOAD 'tweets.tsv' AS (text:chararray);
words = FOREACH tweets GENERATE FLATTEN(TOKENIZE(text)) AS word;
word_groups = GROUP words BY word;
word_counts = FOREACH word_groups GENERATE COUNT(words) AS count, GROUP AS word;

STORE word_counts INTO 'word_counts.tsv';
```

## Scalding
```scala
Tsv("tweets.tsv", 'text)
  .flatMap('text -> 'word) { line : String => line.split("\\s+") }
  .groupBy('word) { _.size }
  .write(Tsv("word_counts.tsv"))
```