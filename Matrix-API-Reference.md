Matrix library functions can be divided into three types:

* <a href="#wiki-value-operations">**Value** operations</a>
* <a href="#wiki-vector-operations">**Vector** operations</a>
* <a href="#wiki-matrix-functions">**Matrix** operations</a>

In addition, matrix library contains
* <a href="#wiki-conversionfrom-functions">**ConversionFrom** functions</a>
* <a href="#wiki-conversionto-functions">**ConversionTo** functions</a>
* <a href="#wiki-other-functions">**Other** functions</a>



## <a name="value-operations" href="#wiki-value-operations"> **Value** operations</a>

Value operations work over individual values in a matrix, usually transforming them in some way. 



<a name="map" href="#wiki-mapValues">#</a>  mat.**mapValues**( *mapping function* ): Matrix

Maps the values of the matrix to new values using a function

```scala
// The new matrix contains the squares of the elements from the original matrix
val squaredMatrix = matrix.mapValues{ value : Int => value * value }
```


<a name="map" href="#wiki-filterValues">#</a> mat.**filterValues**( *filter function* ) : Matrix

Keep only the values of the matrix that set the function to true

```scala
// The new matrix contains only the positive non-zero elements from the matrix
val filteredMatrix = matrix.filterValues{ _ > 0 }
```


<a name="map" href="#wiki-binarizeAs">#</a> mat.**binarizeAs[NewValT]** : Matrix

Sets all of the non-zero values of the matrix to the one element of the type

```scala
// The new matrix contains ones as integers for all non-zero values from the matri
val binMatrix = matrix.binarizeAs[Int]
```



## <a name="vector-operations" href="#wiki-vector-operations"> **Vector** operations</a>


<a name="map" href="#wiki-getRow">#</a> mat.**getRow**( rowNumber ) : RowVector

Returns the row indexed with the specified value from the original matrix

```scala
// Returns the 3-rd row from the matrix
val row = matrix.getRow(3)
// Returns the row from the matrix that is indexed with “France”
val row = matrix.getRow(“France”)
```


<a name="map" href="#wiki-reduceRowVectors">#</a> matrix.**reduceRowVectors**{ *reduce function* } : RowVector

Reduces all row vectors into a single row vector using a associative pairwise aggregation function

```scala
// Returns the row vector of all column-wise products of the matrix
// matrix = 1 1 1
//         2 2 1
//         3 0 1
// rowProd = 6 0 1
val rowProd = matrix.reduceRowVectors { (x,y) => x * y }
```

<a name="map" href="#wiki-sumRowVectors">#</a> matrix.**sumRowVectors** : RowVector

Reduces all row vectors into the sum row vector

```scala
// Returns the row vector of all column-wise sums of the matrix
val rowSum = matrix.sumRowVectors
```

<a name="map" href="#wiki-mapRows">#</a> matrix.**mapRows**{ *mapping function* } : Matrix

Maps all row vectors into new row vector using a function over the list of non-zero elements in the original rows

```scala
// Returns the row vector of all column-wise sums of the matrix
val rowSum = matrix.mapRows{ fn }
def fn( list : List[(Int,Double)]) : List[(Int,Double)]  
```

<a name="map" href="#wiki-topRowElems">#</a> matrix.**topRowElems**( numberOfElements ) : Matrix

Returns the matrix containing only the top K elements in each row

```scala
// Returns the matrix with top 10 elements
val topkMatrix = matrix.topRowElems(10)
```

<a name="map" href="#wiki-rowL1Normalize">#</a> matrix.**rowL1Normalize** : Matrix

Returns the matrix containing the L1 row-normalized elements of the original matrix
```scala
// Returns the adjacency matrix of the follow graph normalized by outdegree
// matrix = 1 0 1
//          1 1 1
//          1 0 0
// matrixL1Norm = 0.5 0 0.5
//                0.33 0.33 0.33
//                1 0 0
val matrixL1Norm = matrix.rowL1Normalize
```

<a name="map" href="#wiki-rowL2Normalize">#</a> matrix.**rowL2Normalize** : Matrix

Returns the matrix containing the L2 row-normalized elements of the original matrix

```scala
// Returns the adjacency matrix of the follow graph normalized by outdegree
val matrixL2Norm = matrix.rowL2Normalize
```

<a name="map" href="#wiki-rowMeanCentering">#</a> matrix.**rowMeanCentering** : Matrix

Returns the matrix containing the row-mean centered elements of the original matrix
```scala
// Substracts all of the row-wise means from all the elements
val matrixCentered = matrix.rowMeanCentering
```


<a name="map" href="#wiki-rowSizeAveStdev">#</a> matrix.**rowSizeAveStdev** : Matrix

Computes the row size, ave and stdev and returns a k x 3 matrix containing the stats
```scala
// Computes the row stats
val matrixRowStats = matrix.rowSizeAveStdev
def rowColValSymbols : List[Symbol] = List(rowSym, colSym, valSym)
```


## <a name="matrix-operations" href="#wiki-matrix-operations"> **Matrix** operations</a>
## <a name="conversionfrom-functions" href="#wiki-conversionfrom-functions"> **ConversionFrom** functions</a>
## <a name="conversionto-functions" href="#wiki-conversionto-functions"> **ConversionTo** functions</a>
## <a name="other-functions" href="#wiki-other-functions"> **Other** functions</a>