Tuples support the same operations as hlists. This is achieved by converting the tuple to an hlist, performing the corresponding operation on the hlist and converting back the result. Therefore the performance of an operation on a tuple will be strictly worse than that of the operation on the corresponding hlist. However, tuples *are* a part of the standard scala library and will be more interoperable with the rest of your codebase and code that uses tuples is, by virtue of familiarity, easier to parse. So unless profiling shows that an hlist-style operation is the bottleneck (which will almost never be the case), feel free to use the operations listed. 

As with hlists, all indexed operations (`apply`, `drop`, `take` etc) are 0-based and can be indexed from the left or the right. The type signatures for the tuples aren't terribly informative in the examples presented below. For clarity, `/**/` represents an omitted type signature. 

* You can "cons" an element onto a tuple.

```scala
scala> import typequux._; import TupleOps._
import typequux._
import TupleOps._

scala> 22l :*: ("str", true, 1, Some(3.14))
res0: /**/ = (22,str,true,1,Some(3.14))

scala> 3.14 :*: None :*: res0
res1: /**/ = (3.14,None,22,str,true,1,Some(3.14))
```
* You can append two tuples.

```scala
scala> val t1 = (Some(3.14), 1, true, "str"); val t2 = ('3', 2, "sdfg")
t1: /**/ = (Some(3.14),1,true,str)
t2: /**/ = (3,2,sdfg)

scala> val t3 = t1 :**: t2
t3: /**/ = (Some(3.14),1,true,str,3,2,sdfg)
```
* You can reverse tuples.

```scala
scala> t1.reverse
res3: /**/ = (str,true,1,Some(3.14))

scala> t2.reverse
res4: /**/ = (sdfg,2,3)

scala> t3.reverse
res5: /**/ = (sdfg,2,3,str,true,1,Some(3.14))

scala> t1.reverse.reverse == t1
res10: Boolean = true

scala> t2.reverse.reverse == t2
res11: Boolean = true

scala> t3.reverse.reverse == t3
res12: Boolean = true
```
* You can get an integer representation of its arity.

```scala
scala> t1.length
res13: Long = 4

scala> t2.length
res14: Long = 3

scala> t3.length
res15: Long = 7
```
* You can select an element using an integer index.

```scala
scala> val p = (3, true, "asdf", false, 'k', (), 13, 9.3)
p: /**/ = (3,true,asdf,false,k,(),13,9.3)

scala> p(0)
res21: Int = 3

scala> p(3)
res22: Boolean = false

scala> p.right(0)
res23: Double = 9.3

scala> p.right(1)
res25: Int = 13
```
* You can drop elements. The argument is the number of elements to drop.

```scala
scala> p.drop(3)
res26: (Boolean, Char, Unit, Int, Double) = (false,k,(),13,9.3)

scala> p.dropRight(2)
res27: (Int, Boolean, String, Boolean, Char, Unit) = (3,true,asdf,false,k,())
```
* You can take elements. The argument is the number of elements to take.

```scala
scala> p.take(2)
res28: (Int, Boolean) = (3,true)

scala> p.takeRight(4)
res29: (Char, Unit, Int, Double) = (k,(),13,9.3)
```
* You can update individual elements

```scala
scala> p.updated(0, None)
res30: /**/ = (None,true,asdf,false,k,(),13,9.3)

scala> p.updated(2, List(true, false))
res31: /**/ = (3,true,List(true, false),false,k,(),13,9.3)

scala> p.updatedRight(0, "oogachaka")
res32: /**/ = (3,true,asdf,false,k,(),13,oogachaka)

scala> p.updatedRight(3, 42)
res33: /**/ = (3,true,asdf,false,42,(),13,9.3)
```
* You can remove an element

```scala
scala> p.remove(0)
res34: /**/ = (true,asdf,false,k,(),13,9.3)

scala> p.remove(4)
res35: /**/ = (3,true,asdf,false,(),13,9.3)

scala> p.removeRight(0)
res36: /**/ = (3,true,asdf,false,k,(),13)

scala> p.removeRight(2)
res37: /**/ = (3,true,asdf,false,k,13,9.3)
```
* You can map an element
* You can flatmap an element (so long as a tuple of the resulting arity can be constructed)
* You can insert an element. The index is the position at which the inserted element will go.
* You can insert a tuple. The index is the position at which the first element of the inserted tuple will go. 
* You can split at an index
* You can zip two tuples together. The arity of the resulting tuple is the minimum of the arity of the originals
* If each element of a tuple is a tuple2, you can unzip it
* You can apply natural transformations on tuples
* You can down convert tuples
* You can apply a tuple of functions to a tuple of arguments (provided that they have the same arity)
* You can perform arbitrary arity zips and zipwiths
* Provided that there exists an implicit conversion to a common type for each element of a tuple, you can `foreach`, `count`, `exists`, `forall` and `foldleft` as you would use with a standard library collection. 

### See also
* [Arity index constraints](https://github.com/harshad-deo/typequux/wiki/Usage-of-Arity-Index-Constraints)
* [Arity zip constraints](https://github.com/harshad-deo/typequux/wiki/Usage-of-Arity-Zip-Constraints)