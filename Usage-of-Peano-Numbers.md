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

The type constructers included in the `Nat` trait are unlikely to be useful in practice. The companion object provided type constructors that implement common operations. Supported operations are:

* Addition
* Multiplication
* Exponentiation
* Factorial
* Comparators

Subtraction is implemented by a marker typeclass.  