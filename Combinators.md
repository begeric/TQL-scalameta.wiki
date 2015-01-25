This page presents the different combinators along with some examples.
##### Table of Contents  
* [Base combinators](#base)  
 * [collect](#collect)
 * [transform](#transform)
 * [focus](#focus)
* [Traversal combinators](#traversal) 
 * [children](#children)
 * [topDownBreak](#topDownBreak)
 * [bottomUpBreak](#bottomUpBreak)
 * [topDown](#topDown)
 * [bottomUp](#bottomUp)
* [Glue combinators](#glue)  
 * [andThen](#andThen)
 * [andThenLeft](#andThenLeft)
 * [tupled](#tupled)
 * [aggregate](#aggregate)
 * [aggregateResults](#aggregateResults)
 * [orElse](#orElse)
 * [feed](#feed)
 * [map](#map)


__note__: All examples refer to the following code spinnet which we name _tree_:

```scala
val a = 5
val c = 3
c = 5
if (3 == 17) {
    val c = {
      val d = "hey"
      22
    }
}
else 
    "2"
5
```

<a name="base"/>
# Modifier combinators
Those combinators are used to determine how and when to collect a result or to transform the data structure.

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
val x: Matcher[Set[Term.Name]] = topDown(collect[Set]{ 
  case Defn.Val(_, List(name: Term.Name), _, _) => name 
}) //get all val names.

x(tree).result: List[Term.Name] = List(a, c, d)
```

```scala
val x: Matcher[List[Int]] = topDown(collect{
  case Lit.Int(a) if a < 10 => a
}) //put every Int literal < 10 in a List

x(tree).result: List[Int] = List(5, 3, 5, 3, 5)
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
val x: Matcher[Unit] = topDown(transform{
  case  Defn.Val(a, b, c, d)   =>
     Defn.Var(a, b, c, Some(d))  
})

x(tree).tree: scala.meta.Tree = {
  var a = 5
  var c = 3
  c = 5
  if (3 == 17) {
    var c = {
      var d = "hey"
      22
   }
 } else "2"
  5
}
```

```scala
val x: Matcher[List[Int]] = topDown(transform{
  case Lit.Int(a) => Lit.Int(a * 2) andCollect a}
})

val result: MatchResult[List[Int]] = x(tree)
x.tree: scala.meta.Tree = {
  val a = 10
  val c = 6
  c = 10
  if (6 == 34) {
    val c = {
      val d = "hey"
      44
    }
  } else "2"
  10
}

x.result: List[Int] = List(5,3,5,3,17,22,5)
```
__Expands to__: 
```scala
transformWithResult[I <: T : ClassTag, O <: T, A]
                   (f: PartialFunction[I, (O, A)])
                   (implicit x: AllowedTransformation[I, O])
```
Transform a I into a T where both I and O are subtypes of T and where a transformation from I to O is authorized.


<a name="focus"/>
__Definition__
```scala
def focus(f: PartialFunction[T, Boolean]): Matcher[U] //where U <: T
```
Succeed if the partial function f applied on the tree is defined and return true.

__Example__
```scala
val x: Matcher[List[Int]] = topDown(
  focus{case _: Term.If => true}
  andThen
  topDown(
    collect{case Lit.Int(a) => a}
  )
)

x(tree).result: List[Int] = List(3, 17, 22) 
```

__Expands to:__
```scala
def guard[U <: T : ClassTag](f: PartialFunction[U, Boolean]) = Matcher[U]
```

__Remark__ collectIn2[C[A,B]] also exists (used for Map[K, V])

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
val x: Matcher[List[Int]] = topDownBreak(
  focus{case _: Term.If => true}
  andThen
  topDown(
    collect{case Lit.Int(a) => a}
  )
)

x(tree).result: List[Int] = List(3, 17, 22) 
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
val x: Matcher[List[Int]] = topDown(
  collect{case Lit.Int(a) if a > 10 => a} 
  andThenLeft 
  transform{case Lit.Int(a) => Lit.Int(a * 2)}
)


val result: MatchResult[List[Int]] = x(tree)
x.tree: scala.meta.Tree = {
  val a = 5
  val c = 3
  c = 5
  if (3 == 34) {
    val c = {
      val d = "hey"
      44
    }
  } else "2"
  5
}

x.result: List[Int] = List(17,22)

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
val x: Matcher[(List[Int], List[Int])] = 
topDown(
  collect{case Lit.Int(a) if a > 10  => a}
  tupled
  collect{case Lit.Int(a) if a <= 10 => a}
)

x(tree).result: (List[Int], List[Int]) = 
  (List(17, 22), List(5, 3, 5, 3, 5))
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
val x: Matcher[List[Int]] = topDown(
  transform{case Lit.String(a) if isNumber(a) => Lit.Int(toNumber(a))} 
  aggregate 
  collect{case Lit.Int(a) => a}
)

val result: MatchResult[List[Int]] = x(tree)
result.tree: scala.meta.Tree = {
  val a = 5
  val c = 3
  c = 5
  if (3 == 17) {
    val c = {
      val d = "hey"
      22
    }
  } else 2
  5
}

result.result: List[Int] = List(5,3,5,3,17,22,2,5)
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

val x: Matcher[List[Int]] = topDown(
  transform{case Lit.String(a) if isNumber(a) => Lit.Int(toNumber(a))} 
  aggregate 
  collect{case Lit.Int(a) => a}
)

val result: MatchResult[List[Int]] = x(tree)
result.tree: scala.meta.Tree = {
  val a = 5
  val c = 3
  c = 5
  if (3 == 17) {
    val c = {
      val d = "hey"
      22
    }
  } else "2"
  5
}

result.result: List[Int] = List(5,3,5,3,17,22,5)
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
val x: Matcher[List[Int]] = topDown(
  collect{case Lit.Int(a) if a > 3  => a}
) feed { res =>
  topDown(
    collect{case Lit.Int(a) if a < 10 && res.contains(a) => a}
  )
}

x(tree).result: List[Int] = List(5,5,5) 
```

<a name="map"/>
__Definition__
```scala
def map[B](f: A => B): Matcher[B]
```
_a_ map (x => y) modifies the result of _a_.

__Example__
```scala
val x = topDown(
  collect[Set]{case Lit.Int(a) => a}
) map(x => x.toList)

x(tree).result: List[Int] = List(5,3,17,22)
```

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