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

# matrix.binarizeAs[Type]
<a name="map" href="#wiki-binarizeAs">#</a> mat.**binarizeAs[NewValT]** : Matrix

Sets all of the non-zero values of the matrix to the one element of the type
```scala
// The new matrix contains ones as integers for all non-zero values from the matri
val binMatrix = matrix.binarizeAs[Int]
```



## <a name="vector-operations" href="#wiki-vector-operations"> **Vector** operations</a>
## <a name="matrix-operations" href="#wiki-matrix-operations"> **Matrix** operations</a>
## <a name="conversionfrom-functions" href="#wiki-conversionfrom-functions"> **ConversionFrom** functions</a>
## <a name="conversionto-functions" href="#wiki-conversionto-functions"> **ConversionTo** functions</a>
## <a name="other-functions" href="#wiki-other-functions"> **Other** functions</a>