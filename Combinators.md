This page presents the different combinators along with some examples.
##### Table of Contents  
* [Glue combinators](#glue)  
 * [andThen](#andThen)
 * [andThenLeft](#andThenLeft)
 * [tupled](#tupled)
 * [aggregate](#aggregate)
 * [aggregateResults](#aggregateResults)
 * [orElse](#orElse)
 * [feed](#feed)
 * [map](#map)
* [Traversal combinators](#traversal) 
 * [children](#children)
 * [topDownBreak](#topDownBreak)
 * [bottomUpBreak](#bottomUpBreak)
 * [topDown](#topDown)
 * [bottomUp](#bottomUp)
* [Modifier combinators](#modifier)  
 * [focus](#focus)
 * [transform](#transform)
 * [collect](#collect)

<a name="glue"/>
# Glue combinators
Those combinators are used to put two combinators together and to decide how to transfer or aggregate their results and how to compose the transformation they have done on the data structure.
They are defined as method inside a Matcher[A].

<a name="andThen"/>
__Definition__
```scala
def andThen[B : Monoid](m: => Matcher[B]):Matcher[B]
```
_b_ is 'executed' only if _a_ succeeded.
We discard the result of _a_ returning only the one from _b_

__Example__
```scala
focus{case Term.If(Lit.Int(a), _, _) => a > 0} andThen 
down(collect{case Lit.Int(a) => a})
```
__alias__: ~>

<a name="andThenLeft"/>
__Definition__
```scala
def andThenLeft[B : Monoid](m: => Matcher[B]): Matcher[A]
```
_b_ is 'executed' only if _a_ succeeded.
We discard the result of _b_ and only keep the result of _a_.

__Example__
```scala
collect{case Lit.Int(a) => a} andThenLeft 
update{case Lit.Int(a) => Lit.Int(a * 2)}
```
__alias__: <~

<a name="tupled"/>
__Definition__
```scala
def tupled[B : Monoid, C >: A : Monoid](m: => Matcher[B]): Matcher[(C,B)]
```
Combine the result of two TreeMappers in a tuple2.
The order is important, as the the second transformation is applied on the
result of the first one.

__Example__
```scala
collect{case Lit.Int(a) if a > 1  => true} tupled
collect{case Lit.Int(a) if a <= 1 => false}
```
__alias__: ~

<a name="aggregate"/>
__Definition__
```scala
def aggregate[B >: A : Monoid](m: => Matcher[B]): Matcher[B]
```
Apply _a_ and then apply _b_ on the result of the application of _a_. This means:
- _b_ is applied on the transformed T from _a_
- the results of _a_ and _b_ are composed

If _a_ fails then _b_ is applied

If _b_ fails then only the result of a is used

__Example__

```scala
update{case Lit.String(a) if isNumber(a) => Lit.Int(toNumber(a)} aggregate 
collect{case Lit.Int(a) => a}
```
__alias__: +

<a name="aggregateResults"/>
__Definition__
```scala
def aggregateResults[B >: A : Monoid](m: => Matcher[B]): Matcher[B]
```
Same as 'aggregate' but discard the transformed trees of _a_ and _b_.
_b_ operates on the origin tree, not the one transformed by _a_.

__Example__
```scala
update{case Lit.String(a) if isNumber(a) => Lit.Int(toNumber(a)} 
aggregateResults 
collect{case Lit.Int(a) => a}
```
__alias__: +>

<a name="orElse"/>
__Definition__
```scala
def orElse[B >: A : Monoid](m: => Matcher[B]): Matcher[B]
```
_a_ orElse _b_.

Apply _b_ only if _a_ failed

__Example__
```scala
m | children(downBreak[A](m))
```
__alias__: |

<a name="feed"/>
__Definition__
```scala
def feed[B : Monoid](m: => A => Matcher[B]): Matcher[B]
```
_a_ feed {resa => _b_}

Combinator _b_ can use the result (_resa_) of _a_.

__Example__
```scala
downBreak(collect{case Lit.Int(a) if a > 1  => a}) feed { res =>
  downBreak(collect{case Lit.Int(a) if a < 5 && res.contains(a) => a})
}
```

<a name="map"/>
__Definition__
```scala
def map[B](f: A => B): Matcher[B]
```
_a_ map (x => y)
Transform the result of _a_.

__Example__
```scala
focus{case Lit.Int(a) => if a > 10} map(x => 1) // count the number of int literals > 10 (assuming there is a Monoid counter for Int)
```

<a name="traversal"/>
# Traversal combinators
Those combinators are used to determine the traversal policy of the data structure.

<a name="children"/>
__Definition__
```scala
def children[A : Monoid](f: Matcher[A]): Matcher[A]
```
children(_a_)
Apply the combinator _a_ to the children/next level of the current element e.g. the children of a Tree.

__Example__
```scala
m | children(topDownBreak[A](m))
```

<a name="topDownBreak"/>
__Definition__
```scala
def topDownBreak[A : Monoid](m: Matcher[A]): Matcher[A]
```
Traverse the tree in a TopDown manner, stop when a transformation/traversal has succeeded.

__Example__
```scala
m | children(topDownBreak[A](m))
```

<a name="bottomUpBreak"/>
__Definition__
```scala
def bottomUpBreak[A : Monoid](m: Matcher[A]): Matcher[A]
```
Traverse the tree in a BottomUp manner, stop when a transformation/traversal has succeeded.

__Example__
```scala
def bottomUpBreak[A : Monoid](m: Matcher[A]): Matcher[A] =
    children(bottomUpBreak[A](m)) | m
```

<a name="topDown"/>
__Definition__
```scala
def topDown[A : Monoid](m: Matcher[A]): Matcher[A]
```
Same as downBreak, but does not stop when a transformation/traversal has succeeded.

__Example__
```scala
def topDown[A : Monoid](m: Matcher[A]): Matcher[A] =
    m + children(topDown[A](m))
```

<a name="bottomUp"/>
__Definition__
```scala
def bottomUp[A : Monoid](m: Matcher[A]): Matcher[A]
```
Same as bottomUpBreak, but does not stop when a transformation/traversal has succeeded.


<a name="modifier"/>
# Modifier combinators
Those combinators are used to determine how and when to collect a result or to transform the data structure.

<a name="focus"/>
__Definition__
```scala
def focus(f: PartialFunction[T, Boolean]): Matcher[U] //where U <: T
```
Succeed if the partial function f applied on the tree is defined and return true.

__Example__
```scala
focus{case x: Term.If => x} map(x => 1)
```
__Expands to:__
```scala
def guard[U <: T : ClassTag](f: PartialFunction[U, Boolean]) = Matcher[U]
```

<a name="transform"/>
__Definition__
```scala
def transform[A](f: PartialFunction[T, (T, A)]): Matcher[A]
```
Transform a T into a T and a return result of type A (which can be Unit) at the same time. 

There exists two ways to make the tupled result generation simplier:
 ```scala
  implicit def TWithResult[U <: T](t: U): (U, Unit)
  ```
to return just a transformation without any result.

```scala
  implicit class CTWithResult[U <: T](t: U) {
    def withResult[A](a: A): (U, A)
    def andCollect[A](a: A): (U, List[A])
  }
  ```
to return a transformation and a result.

__Example__
```scala
transform{
  case Defn.Var(a, (b: Term.Name) :: Nil, c, Some(d)) if (!assign.contains(b)) =>
    Defn.Val(a, b :: Nil, c, d)} : Matcher[A]
}
```

```scala
transform{
  case Lit.Int(a) => Lit.Int(a * 3) andCollect a} : Matcher[Tree, List[Int]]
}
```
__Expands to__: 
```scala
transformWithResult[I <: T : ClassTag, O <: T, A]
                   (f: PartialFunction[I, (O, A)])
                   (implicit x: AllowedTransformation[I, O])
```
Transform a I into a T where both I and O are subtypes of T and where a transformation from I to O is authorized.

<a name="collect"/>
__Definition__
```scala
def collect[C[_]]{
  def apply[A](f: PartialFunction[T, A]): Matcher[C[A]] //or Matcher[List[A]] if C[_] is not specified
}
```
Filter an element and put it into a C[_] where CanBuildFrom[C[A], A, C[A]] exists.
If the type parameter is not specified it put it in a List.

__Example__
```scala
collect[Set]{case x: Defn.Val => x.pats.head.toString} //get all val names.
```

```scala
collect{case Lit.Int(a) if a > 10 => a} //put every Int literal > 10 in a List
```

__Remark__ collectIn2[C[A,B]] also exists (used for Map[K, V])

<!---__Definition__
```scala
def flatMap[B](f: T => MatcherResult[B])
```
Allow to choose a path.

__Example__
```scala
flatMap{_ match {
    case Term.If(_, thn, _) => down(collect{case Lit.Int(a) => a})(thn)
    case _ => None
}
```
-->