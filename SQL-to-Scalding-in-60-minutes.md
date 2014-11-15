# Create dataset
## SQL
```sql
pwagle=> select * from test.allsales;
 state | name | sales 
-------+------+-------
 CA    | A    |    60
 VA    | B    |    15
 CA    | A    |    20
(3 rows)
```
## Scalding
```scala
scala> case class Sale(state: String, name: String, sale: Int)
defined class Sale

scala> val salesList = List(Sale("CA", "A", 60), Sale("CA", "A", 15), Sale("VA", "B", 20))
salesList: List[Sale] = List(Sale(CA,A,60), Sale(CA,A,15), Sale(VA,B,20))

scala> val salesPipe = TypedPipe.from(salesList)
salesPipe: com.twitter.scalding.typed.TypedPipe[Sale] = IterablePipe(List(Sale(CA,A,60), Sale(CA,A,15), Sale(VA,B,20)))
```

# Count, count distinct, sum
```sql
pwagle=> select count(1), sum(sales), count(distinct state) from test.allsales;
 count | sum | count 
-------+-----+-------
     3 |  95 |     2
(1 row)
```

```scala
## Scalding
scala> salesPipe.groupAll.size.values.dump
3
```
