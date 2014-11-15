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

# Simple Count
## SQL
```sql
pwagle=> select count(1) from test.allsales;
 count 
-------
     3
```

```scala
## Scalding
scala> salesPipe.groupAll.size.values.dump
3
```

# Count distinct
## SQL
```sql
pwagle=> select count(distinct state) from test.allsales;
 count 
-------
     2
```

```scala
## Scalding
scala> scala> salesPipe.map{x => x.state}.distinct.groupAll.size.values.dump
2
```
