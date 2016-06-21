TypeQuux ships with a rich API for operating on heterogenous lists and subsumes operations typically associated with klists. Operations that would result in runtime errors (mostly) do not compile. All indexed operations (`apply`, `drop`, `take` etc) are 0-based and can be indexed from the left or the right.

The type signatures for hlists can be quite long and are not terribly informative in the examples presented below. `/**/` represents an omitted (for clarity) type signature. 

* They are covariant

```scala
import typequux._ // package
import typequux._ // package object

type LT = String :+: AnyVal :+: AnyRef :+: Traversable[_] :+: Option[Int] :+: HNil
type ST = String :+: Long :+: Set[Double] :+: List[Int] :+: None.type :+: HNil

implicitly[ST <:< LT] // compiles

val a =  "mmm" :+: 42L :+: Set(3.14, 2.718) :+: List(1, 2, 3) :+: None :+: HNil
val l: AT = a
val s: ST = a
```
* They support value level length

```scala
scala> val hl1 = true :+: "foo" :+: 2 :+: Some("one is waiting for you") :+: HNil
hl1: /**/ = true :+: foo :+: 2 :+: Some(one is waiting for you) :+: HNil

scala> hl1.length
res1: Long = 4

scala> HNil.length
res2: Long = 0
```
* You can select an element
* You can drop elements
* You can take elements
* You can update individual elements
* You can remove an element
* You can map an element
* You can flatmap an element
* You can insert an element
* You can insert a hlist
* You can split at an index
* You can zip two hlists together. The length of the resulting list is the minimum of the length of the originals
* If each element of a hlist is a tuple2, you can unzip it
* You can split hlists
* You can apply natural transformations on hlists
* You can down convert an hlist
* You can apply an hlist of functions to a hlist of arguments. Or you could yoda-apply it for kicks
* You can perform arbitrary arity zips and zipwiths on traversables with hlists
* Provided that there exists an implicit conversion exists to a common type for each element type of a hlist, you can use foreach, count, exists, forall and foldleft as you would with a standard library list

### See also
* [Arity index constraints](https://github.com/harshad-deo/typequux/wiki/Usage-of-Arity-Index-Constraints)
* [Arity zip constraints](https://github.com/harshad-deo/typequux/wiki/Usage-of-Arity-Zip-Constraints)