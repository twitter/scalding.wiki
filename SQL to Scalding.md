## Motivation

SQL is a popular language for data analytics. Scalding is a relative newcomer that is more powerful and complex. The goal of this document is to translate commonly used SQL idioms to Scalding.

## Create dataset
### SQL
```sql
pwagle=> select * from test.allsales;
 state | name | sales 
-------+------+-------
 CA    | A    |    60
 VA    | B    |    15
 CA    | A    |    20
(3 rows)
```
### Scalding
```scala
scala> case class Sale(state: String, name: String, sale: Int)
defined class Sale

scala> val salesList = List(Sale("CA", "A", 60), Sale("CA", "A", 15), Sale("VA", "B", 20))
salesList: List[Sale] = List(Sale(CA,A,60), Sale(CA,A,15), Sale(VA,B,20))

scala> val salesPipe = TypedPipe.from(salesList)
salesPipe: com.twitter.scalding.typed.TypedPipe[Sale] = IterablePipe(List(Sale(CA,A,60), Sale(CA,A,15), Sale(VA,B,20)))
```

## Simple Count
### SQL
```sql
pwagle=> select count(1) from test.allsales;
 count 
-------
     3
```

```scala
### Scalding
scala> salesPipe.groupAll.size.values.dump
3
```

## Count distinct
### SQL
```sql
pwagle=> select count(distinct state) from test.allsales;
 count 
-------
     2
```

```scala
### Scalding
scala> scala> salesPipe.map{x => x.state}.distinct.groupAll.size.values.dump
2
```

## Count, Count distinct, Sum in one query
### SQL
```sql
pwagle=> select count(1), count(distinct state), sum(sales) from test.allsales;
 count | count | sum 
-------+-------+-----
     3 |     2 |  95
```

```scala
### Scalding
scala> scala> salesPipe.map{x => x.state}.distinct.groupAll.size.values.dump
scala> salesPipe.map{x => (1, Set(x.state), x.sale) }.groupAll.sum.values.map{ case(count, set, sum) => (count, set.size, sum) }.dump
(3,2,95)
```

## TODO

### Group and Aggregate

### Join

### Analytic / Window Functions (Rank, Ntile, Lag/Lead)
Running Total, Moving Average, Sessionization


