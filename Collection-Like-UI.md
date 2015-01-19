##### Table of Contents  
* [Presentation](#presentation)  
* [topDown](#topDown)
* [topDownBreak](#topDownBreak)
* [bottomUp](#bottomUp)
* [bottomUpBreak](#bottomUpBreak)
* [collect](#collect)
* [focus](#focus)
* [transform](#transform)
* [visit](#visit)

<a name="presentation"/>
TQL provides a way to query data structures in a way similar to Scala collections via expansion methods.
This page assume complete knowledge of the [TQL combinator library](https://github.com/begeric/TQL-scalameta/wiki/Combinators).

The libray is implemented through two different evaluation stategies:
* Methods which return an Evaluator, which mean that they only define a traversal strategy and so can be queried afterward. 
* Methods which return a result.

<a name="topDown"/>
<a name="topDownBreak"/>
<a name="bottomUp"/>
<a name="bottomUpBreak"/>
Those function allow to chose the traversal strategy, if none is specified _topDown_ is used by default.

__Definition__
```scala
def topDown: EvaluatorMeta
def topDownBreak: EvaluatorMeta
def bottomUp: EvaluatorMeta
def bottomUpBreak: EvaluatorMeta
```

__Example__
```scala
val l:List[A] = tree.topDown.collect{case Lit.Int(a) => a}
val l:List[A] = tree.collect{case Lit.Int(a) => a} //equiv to the above
val l:List[A] = tree.topDownBreak.collect{case Lit.Int(a) => a}
val l:List[A] = tree.bottomUp.collect{case Lit.Int(a) => a}
val l:List[A] = tree.bottomUpBreak.collect{case Lit.Int(a) => a}
```


<a name="collect"/>
__Definition__
```scala
def collect[C[_]] = new {
      def apply[A](f: PartialFunction[T, A]): C[A] //or List[A] if C[_] is infered to Nothing
}
```
__Example__
```scala
val l: Set[String] = tree.collect[Set]{case Lit.String(a) => a}
val l: List[Int] = tree.collect{case Lit.Int(a) => a}
```

<a name="focus"/>
__Definition__
```scala
def focus(f: PartialFunction[T, Boolean]):EvaluatorAndThen[U] //where U <: T
```

__Example__
```scala
val l: EvaluatorAndThen[Term.If] = tree.focus{case Term.If(a, b, c) => true}
```

Collect all Integer literals inside a Term.If.
```scala
val l: List[Int] = tree.focus{case Term.If(a, b, c) => true}
                       .topDown
                       .collect{case Lit.Int(a) => a}
```

__Expands to__: 
```scala 
def guard[U <: T : ClassTag](f: PartialFunction[U, Boolean]):EvaluatorAndThen[U]
```

<a name="transform"/>
__Definition__
```scala
def transform(f: PartialFunction[T, (T, A)]): MatcherResult[(T, A)]
```

As with the combinators a transformation can go with a result.

__Example__
```scala
val (t: scala.meta.Tree, a: List[String]) = tree.transform{
    case Defn.Val(a, b, c, d) => 
      Defn.Var(a,b,c,Some(d) andCollect b.toString)
}
val t: scala.meta.Tree = tree.transform{
    case Lit.Int(a) => Lit.Int(a * 2)
}
```

__Expands to__: 
```scala
def transformWithResult[I <: T : ClassTag, O <: T, A : Monoid]
                       (f: PartialFunction[I, (O, A)]): MatcherResult[(T, A)]
```

<a name="visit"/>
__Definition__
```scala
def visit[A : Monoid](f: PartialFunction[T, A]): A
```

__Example__
```scala
val l:List[A] = tree.visit{case Lit.Int(a) => List(a)}
```