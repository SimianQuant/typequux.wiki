Church booleans are the simplest typelevel constructs and are mostly used to establish invariants of more complex constructs. Functionally, they are an alias for a single type constructor that chooses from one of two alternatives. 

```scala
sealed trait Bool {
  type If [T <: Up, F <: Up, Up] <: Up
}
trait True extends Bool {
  override type If[T <: Up, F <: Up, Up] = T
}
trait False extends Bool {
  override type If[T <: Up, F <: Up, Up] = F
}
```

The usage is pretty straightforward
```scala
scala> import typequux._
import typequux._

scala> type Rep[B <: Bool] = B#If[Int, String, Any]
defined type alias Rep

scala> implicitly[Rep[True] =:= Int]
res1: =:=[Rep[typequux.True],Int] = <function1>

scala> implicitly[Rep[False] =:= String]
res2: =:=[Rep[typequux.False],String] = <function1>
```

The companion object implements type constructors for common operations. Supported operations are:
* Conjunction

```scala
scala> import Bool._
import Bool._

scala> implicitly[False && False =:= False]
res3: =:=[typequux.Bool.&&[typequux.False,typequux.False],typequux.False] = <function1>

scala> implicitly[False && True =:= False]
res5: =:=[typequux.Bool.&&[typequux.False,typequux.True],typequux.False] = <function1>

scala> implicitly[True && False =:= False]
res6: =:=[typequux.Bool.&&[typequux.True,typequux.False],typequux.False] = <function1>

scala> implicitly[True && True =:= True]
res7: =:=[typequux.Bool.&&[typequux.True,typequux.True],typequux.True] = <function1>
```
* Disjunction

```scala
scala> implicitly[False || False =:= False]
res8: =:=[typequux.Bool.||[typequux.False,typequux.False],typequux.False] = <function1>

scala> implicitly[True || False =:= True]
res9: =:=[typequux.Bool.||[typequux.True,typequux.False],typequux.True] = <function1>

scala> implicitly[False || True =:= True]
res10: =:=[typequux.Bool.||[typequux.False,typequux.True],typequux.True] = <function1>

scala> implicitly[True || True =:= True]
res11: =:=[typequux.Bool.||[typequux.True,typequux.True],typequux.True] = <function1>
```
* Negation

```scala
scala> implicitly[Not[True] =:= False]
res12: =:=[typequux.Bool.Not[typequux.True],typequux.False] = <function1>

scala> implicitly[Not[False] =:= True]
res14: =:=[typequux.Bool.Not[typequux.False],typequux.True] = <function1>

scala> implicitly[Not[Not[True]] =:= True]
res15: =:=[typequux.Bool.Not[typequux.Bool.Not[typequux.True]],typequux.True] = <function1>
```
* Exclusive Or

```scala
scala> implicitly[False Xor False =:= False]
res16: =:=[typequux.Bool.Xor[typequux.False,typequux.False],typequux.False] = <function1>

scala> implicitly[True Xor False =:= True]
res17: =:=[typequux.Bool.Xor[typequux.True,typequux.False],typequux.True] = <function1>

scala> implicitly[False Xor True =:= True]
res18: =:=[typequux.Bool.Xor[typequux.False,typequux.True],typequux.True] = <function1>

scala> implicitly[True Xor True =:= False]
res19: =:=[typequux.Bool.Xor[typequux.True,typequux.True],typequux.False] = <function1>
```
* Material Implication

```scala
scala> implicitly[True ->> True =:= True]
res20: =:=[typequux.Bool.->>[typequux.True,typequux.True],typequux.True] = <function1>

scala> implicitly[True ->> False =:= False]
res21: =:=[typequux.Bool.->>[typequux.True,typequux.False],typequux.False] = <function1>

scala> implicitly[False ->> True =:= True]
res23: =:=[typequux.Bool.->>[typequux.False,typequux.True],typequux.True] = <function1>

scala> implicitly[False ->> False =:= True]
res24: =:=[typequux.Bool.->>[typequux.False,typequux.False],typequux.True] = <function1>
```
* Equivalence

```scala
scala> implicitly[False Eqv False =:= True]
res26: =:=[typequux.Bool.Eqv[typequux.False,typequux.False],typequux.True] = <function1>

scala> implicitly[False Eqv True =:= False]
res27: =:=[typequux.Bool.Eqv[typequux.False,typequux.True],typequux.False] = <function1>

scala> implicitly[True Eqv False =:= False]
res28: =:=[typequux.Bool.Eqv[typequux.True,typequux.False],typequux.False] = <function1>

scala> implicitly[True Eqv True =:= True]
res29: =:=[typequux.Bool.Eqv[typequux.True,typequux.True],typequux.True] = <function1>
```

These type constructors can be used to prove properties about other constructs. For example, total order transitivity of [dense numbers](https://github.com/harshad-deo/typequux/wiki/Usage-of-Dense-Numbers):

```scala
scala>  class TotalOrderTransitivity[A, B, C]
defined class TotalOrderTransitivity

scala> import Dense._
import Dense._

scala> :paste
// Entering paste mode (ctrl-D to finish)

  implicit def toToTr[A <: Dense, B <: Dense, C <: Dense](
      implicit ev: =:=[True, &&[A <= B, B <= C] ->> <=[A, C]]): TotalOrderTransitivity[A, B, C] =
    new TotalOrderTransitivity[A, B, C]


// Exiting paste mode, now interpreting.

toToTr: [A <: typequux.Dense, B <: typequux.Dense, C <: typequux.Dense](implicit ev: =:=[typequux.True,typequux.Bool.->>[typequux.Bool.&&[typequux.Dense.<=[A,B],typequux.Dense.<=[B,C]],typequux.Dense.<=[A,C]]])TotalOrderTransitivity[A,B,C]

scala> implicitly[TotalOrderTransitivity[Dense._3, Dense._0, Dense._12]]
res32: TotalOrderTransitivity[typequux.Dense._3,typequux.Dense._0,typequux.Dense._12] = TotalOrderTransitivity@69df79fe

scala> implicitly[TotalOrderTransitivity[Dense._3, Dense._0, Dense._2]]
res33: TotalOrderTransitivity[typequux.Dense._3,typequux.Dense._0,typequux.Dense._2] = TotalOrderTransitivity@563bfb44
```

You can obtain a value level representation of a type level boolean.
```scala
scala> Bool.toBoolean[True]
res30: Boolean = true

scala> Bool.toBoolean[False]
res31: Boolean = false
```

Church booleans can be shown to satisfy the following laws:
* Associativity of Or: `||[A, B || C] =:= ||[A || B, C]`
* Associativity of And: `&&[A, B && C] =:= &&[A && B, C]`
* Commutativity of Or: `||[A, B] =:= ||[B, A]`
* Commutativity of And: `&&[A, B] =:= &&[B, A]`
* Distributivity of Or over And: `||[A, B && C] =:= &&[A || B, A || C]`
* Distributivity of And over Or: `&&[A, B || C] =:= ||[A && B, A && C]`
* Identity for Or: `||[A, False] =:= A`
* Identity for And: `&&[A, True] =:= A`
* Annhilator for Or: `||[A, True] =:= True`
* Annhilator for And: `&&[A, False] =:= False`
* Idempotence of Or: `||[A, A] =:= A`
* Idempotence of And: `&&[A, A] =:= A`
* Absorption 1: `&&[A, A || B] =:= A`
* Absorbtion 2: `||[A, A && B] =:= A`
* Complementation 1: `&&[A, Not[A]] =:= False`
* Complementation 2: `||[A, Not[A]] =:= True`
* Double Negation: `Not[Not[A]] =:= A`
* De Morgan 1: `&&[Not[A], Not[B]] =:= Not[A || B]`
* De Morgan 2: `||[Not[A], Not[B]] =:= Not[A && B]`

Refer to the [test cases](https://github.com/harshad-deo/typequux/blob/master/src/test/scala/typequux/BoolSpec.scala) for the proofs. 

### See Also
* [Source](https://github.com/harshad-deo/typequux/blob/master/src/main/scala/typequux/Bool.scala)