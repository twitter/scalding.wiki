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

### mapValues{element-wise function}

<a name="map" href="#wiki-mapValues">#</a>  mat.**mapValues**( *mapping function* ): Matrix

Maps the values of the matrix to new values using a function

```scala
// The new matrix contains the squares of the elements from the original matrix
val squaredMatrix = matrix.mapValues{ value : Int => value * value }
```

## <a name="vector-operations" href="#wiki-vector-operations"> **Vector** operations</a>
## <a name="matrix-operations" href="#wiki-matrix-operations"> **Matrix** operations</a>
## <a name="conversionfrom-functions" href="#wiki-conversionfrom-functions"> **ConversionFrom** functions</a>
## <a name="conversionto-functions" href="#wiki-conversionto-functions"> **ConversionTo** functions</a>
## <a name="other-functions" href="#wiki-other-functions"> **Other** functions</a>