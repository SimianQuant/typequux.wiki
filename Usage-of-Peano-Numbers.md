Many typelevel constructs like [heterogenous lists](https://github.com/harshad-deo/typequux/wiki/Usage-of-HLists) (an in the case of this library, also [type sets](https://github.com/harshad-deo/typequux/wiki/Usage-of-Type-Sets), [type maps](https://github.com/harshad-deo/typequux/wiki/Usage-of-Type-Maps), [literal singleton types](https://github.com/harshad-deo/typequux/wiki/Usage-of-Singleton-Types-for-Literals) and other constructs derived from them) rely on an encoding of natural numbers at the type level. Peano numbers are the simplest encodings of natural numbers - a numeric type is either 0 or a successor of another. 

```scala
sealed trait Nat 
trait Nat0 extends Nat
trait Succ[N <: Nat] extends Nat

object Nat {
  type _0 = Nat0
  type _1 = Succ[_0]
  type _2 = Succ[_1]
  type _3 = Succ[_2]
  type _4 = Succ[_3]
  type _5 = Succ[_4]
  type _6 = Succ[_5]
  type _7 = Succ[_6]
  type _8 = Succ[_7]
  type _9 = Succ[_8]
}
```

Finding the successor or the predecessor is a constant time operation for peano numbers which is why they are often used as indexers. However, they are cumbersome to construct (since every preceding number needs to be constructed first) and every other operation requires linear time or worse. This makes them unsuitable for most of the more complex constructs included in the library, which is why typequux exclusively uses [dense numbers](https://github.com/harshad-deo/typequux/wiki/Usage-of-Dense-Numbers). A rich implementation of Peano numbers is provided nonetheless because it is an important primitive that may find utility in the code that you write. 

The type constructers that are a part of the `Nat` trait are unlikely to be useful in practice. The companion object provided type constructors that implement common operations. Supported operations are:

* Addition

```scala
scala> import typequux._; import Nat._
import typequux._
import Nat._

scala> implicitly[_2 + _3 =:= _5]
res0: =:=[typequux.Nat.+[typequux.Nat._2,typequux.Nat._3],typequux.Nat._5] = <function1>

scala> implicitly[_4 + _0 =:= _4]
res1: =:=[typequux.Nat.+[typequux.Nat._4,typequux.Nat._0],typequux.Nat._4] = <function1>
```
* Multiplication

```scala
scala> implicitly[_5 * _0 =:= _0]
res2: =:=[typequux.Nat.*[typequux.Nat._5,typequux.Nat._0],typequux.Nat._0] = <function1>

scala> implicitly[_1 * _6 =:= _6]
res3: =:=[typequux.Nat.*[typequux.Nat._1,typequux.Nat._6],typequux.Nat._6] = <function1>

scala> implicitly[_2 * _3 =:= _6]
res4: =:=[typequux.Nat.*[typequux.Nat._2,typequux.Nat._3],typequux.Nat._6] = <function1>
```
* Exponentiation

```scala
scala> implicitly[_6 ^ _0 =:= _1]
res5: =:=[typequux.Nat.^[typequux.Nat._6,typequux.Nat._0],typequux.Nat._1] = <function1>

scala> implicitly[_7 ^ _1 =:= _7]
res6: =:=[typequux.Nat.^[typequux.Nat._7,typequux.Nat._1],typequux.Nat._7] = <function1>

scala> implicitly[_1 ^ _4 =:= _1]
res8: =:=[typequux.Nat.^[typequux.Nat._1,typequux.Nat._4],typequux.Nat._1] = <function1>

scala> implicitly[_2 ^ _3 =:= _8]
res10: =:=[typequux.Nat.^[typequux.Nat._2,typequux.Nat._3],typequux.Nat._8] = <function1>

scala> implicitly[_3 ^ _2 =:= _9]
res11: =:=[typequux.Nat.^[typequux.Nat._3,typequux.Nat._2],typequux.Nat._9] = <function1>
```
* Factorial

```scala
scala> implicitly[Fact[_0] =:= _1]
res12: =:=[typequux.Nat.Fact[typequux.Nat._0],typequux.Nat._1] = <function1>

scala> implicitly[Fact[_1] =:= _1]
res13: =:=[typequux.Nat.Fact[typequux.Nat._1],typequux.Nat._1] = <function1>

scala> implicitly[Fact[_3] =:= _6]
res14: =:=[typequux.Nat.Fact[typequux.Nat._3],typequux.Nat._6] = <function1>
```
* Comparators

```scala
scala> implicitly[_0 < _3 =:= True]
res15: =:=[typequux.Nat.<[typequux.Nat._0,typequux.Nat._3],typequux.True] = <function1>

scala> implicitly[_5 <= _5 =:= True]
res16: =:=[typequux.Nat.<=[typequux.Nat._5,typequux.Nat._5],typequux.True] = <function1>

scala> implicitly[_5 === _5 =:= True]
res17: =:=[typequux.Nat.===[typequux.Nat._5,typequux.Nat._5],typequux.True] = <function1>

scala> implicitly[_6 >= _4 =:= True]
res18: =:=[typequux.Nat.>=[typequux.Nat._6,typequux.Nat._4],typequux.True] = <function1>

scala> implicitly[_6 > _4 =:= True]
res19: =:=[typequux.Nat.>[typequux.Nat._6,typequux.Nat._4],typequux.True] = <function1>
```

Subtraction is implemented by a marker typeclass.  

```scala
scala> implicitly[NatDiff[_0, _0, _0]]
res22: typequux.NatDiff[typequux.Nat._0,typequux.Nat._0,typequux.Nat._0] = typequux.NatDiff$$anon$1@4f833b8a

scala> implicitly[NatDiff[_3, _0, _3]]
res24: typequux.NatDiff[typequux.Nat._3,typequux.Nat._0,typequux.Nat._3] = typequux.NatDiff$$anon$1@734bee82

scala> implicitly[NatDiff[_6, _2, _4]]
res25: typequux.NatDiff[typequux.Nat._6,typequux.Nat._2,typequux.Nat._4] = typequux.NatDiff$$anon$2@3ae254c2
```

You can obtain a value level representation of a type level boolean.

```scala
scala> Nat.toInt[_0]
res26: Int = 0

scala> Nat.toInt[_4]
res27: Int = 4

scala> Nat.toInt[_5 + _9]
res28: Int = 14

scala> Nat.toInt[_5 * _9]
res29: Int = 45
```

Peano numbers can be shown to satisfy:

* Additive Commutativity: `+[A, B] =:= +[B, A]`
* Multiplicative Commutativity: `*[A, B] =:= *[B, A]`
* Additive Associativity: `+[A, +[B, C]] =:= +[+[A, B], C]`
* Multiplicative Associativity: `*[A, *[B, C]] =:= *[*[A, B], C]`
* Distributivity: `*[+[A, B], C] =:= +[*[A, C], *[B, C]]`
* Additive Identity: `+[A, _0] =:= A, +[_0, A] =:= A`
* Multiplicative Identity: `*[A, _1] =:= A, *[_1, A] =:= A`
* Exponent Zero: `^[A, _0] =:= _1`
* Exponent Identity: `^[A, _1] =:= A`
* Exponent One: `^[_1, A] =:= _1`
* Total Order

Refer to the [test cases](https://github.com/harshad-deo/typequux/blob/master/src/test/scala/typequux/NatSpec.scala) for examples. 

### See Also
* [Source](https://github.com/harshad-deo/typequux/blob/master/src/main/scala/typequux/Nat.scala)