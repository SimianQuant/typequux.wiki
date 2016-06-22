Type maps are implemented as binary trees of key-value pairs in which the keys are dense numbers. 

```scala
sealed trait DenseMap
trait EmptyDenseMap extends DenseMap
trait NonEmptyDenseMap[KT <: Dense, VT, L <: DenseMap, R <: DenseMap] extends DenseMap
```

You can use the type constructors that are a part of the DenseMap trait or (more conveniently), use the aliases defined in the companion object. Supported operations are: 

* Add
* Contains
* Get
* Remove
* Union
* KeySet
* Size

Since the specific type signature of a dense map depends on the path by which it was constructed, `=:=` should not be used to check whether two dense maps are equivalent. For the same reason, if you take the union of two dense sets that have a different value associated with the same key, the value associated with a key in the resultant map will depend on the history of the two maps. Therefore, it is not possible to establish the sort of general laws regarding the union of two dense maps as it was for dense sets. 

### See Also
* [Source](https://github.com/harshad-deo/typequux/blob/master/src/main/scala/typequux/DenseMap.scala)
* [Type Sets](https://github.com/harshad-deo/typequux/blob/master/src/main/scala/typequux/DenseSet.scala)