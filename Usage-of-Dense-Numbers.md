Many typelevel constructs like [heterogenous lists](https://github.com/harshad-deo/typequux/wiki/Usage-of-HLists) (and in this library, also [type sets](https://github.com/harshad-deo/typequux/wiki/Usage-of-Type-Sets), [type maps](https://github.com/harshad-deo/typequux/wiki/Usage-of-Type-Maps), [literal singleton types](https://github.com/harshad-deo/typequux/wiki/Usage-of-Singleton-Types-for-Literals) and other constructs derived from them) rely on an encoding of natural numbers at the type level. While [Peano numbers](https://github.com/harshad-deo/typequux/wiki/Usage-of-Singleton-Types-for-Literals) are simple, their construction is too cumbersome and performance too poor for them to be suitable for most of the more complex constructs provided by the library.

Functionally, dense numbers encode a numeric type in binary. A number is either 0 or a heterogenous list of digits. For non zero numbers, the `head` of the list is the least significant bit and the last element is always `1`. 

```scala
sealed trait Dense 
trait DCons[d <: Dense.Digit, T <: Dense] extends Dense
trait DNil extends Dense 

object Dense {

  sealed trait Digit 
  trait D0 extends Digit 
  trait D1 extends Digit 

  type ::[H <: Digit, T <: Dense] = DCons[H, T]

  type _0 = DNil
  type _1 = D1 :: DNil
  type _2 = D0 :: D1 :: DNil
  type _3 = D1 :: D1 :: DNil
  type _4 = D0 :: D0 :: D1 :: DNil
  type _5 = D1 :: D0 :: D1 :: DNil
  type _6 = D0 :: D1 :: D1 :: DNil
  type _7 = D1 :: D1 :: D1 :: DNil
  type _8 = D0 :: D0 :: D0 :: D1 :: DNil
  type _9 = D1 :: D0 :: D0 :: D1 :: DNil
}
```

By construction, left shift and right shift are constant time operations while all other times are log-time or worse. Therefore, in theory, indexers that use dense numbers are less efficient than those that use Peano numbers. In practice, the difference can be ignored and is compensated several times over by the performance gained in other operations. This is why typequux exclusively uses dense numbers to encode natural numbers into types. 