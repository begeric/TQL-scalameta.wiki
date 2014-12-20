TQL provides a way to query data structures in a way similar to Scala collections via expansion methods.
This page assume complete knowledge of the [TQL combinator library](https://github.com/begeric/TQL-scalameta/wiki/Combinators).

The libray is implemented through two different evaluation stategies:
* Methods which return an Evaluator, which mean that they only define a traversal strategy and so can be queried afterward. 
* Methods which return a result.

Those function allow to chose the traversal strategy, if none is specified _down_ is used by default.

__Definition__
```scala
def down: EvaluatorMeta
def downBreak: EvaluatorMeta
def up: EvaluatorMeta
def upBreak: EvaluatorMeta
```

__Example__
```scala
val l:List[A] = tree.down.collect{case Lit.Int(a) => a}
val l:List[A] = tree.collect{case Lit.Int(a) => a} //equiv to the above
val l:List[A] = tree.downBreak.collect{case Lit.Int(a) => a}
val l:List[A] = tree.up.collect{case Lit.Int(a) => a}
val l:List[A] = tree.upBreak.collect{case Lit.Int(a) => a}
```


__Definition__
```scala
def collect[C[_]] = new {
      def apply[A](f: PartialFunction[T, A]): C[A]
}
```
__Example__
```scala
val l: Set[String] = tree.collect[Set]{case Lit.String(a) => a}
val l: List[Int] = tree.collect{case Lit.Int(a) => a}
```

__Definition__
```scala
def guard[U <: T : ClassTag](f: PartialFunction[U, Boolean]):EvaluatorAndThen[U]
```

__Example__
```scala
val l: EvaluatorAndThen[Term.If] = tree.guard[Term.If]{case Term.If(a, b, c) => true}
```

__Alias__: filter 

__Example__
```scala
val l: EvaluatorAndThen[Term.If] = tree.filter{case Term.If(a, b, c) => true}
```

Collect all Integer literals inside a Term.If.
```scala
val l: List[Int] = tree.filter{case Term.If(a, b, c) => true}.down.collect{case Lit.Int(a) => a}
```

__Definition__
```scala
def transformWithResult[I <: T : ClassTag, O <: T, A : Monoid](f: PartialFunction[I, (O, A)]): MatcherResult[(T, A)]
```

As with the combinators a transformation can go with a result.

__Example__
```scala
val (t, a) = tree.transformWithResult[Term.Var, Term.Val]{
    case Defn.Val(a, b, c, d) => Defn.Var(a,b,c,Some(d)) andCollect(b)}
val t = tree.transformWithResult[Lit.Int, Lit.Int]{case Lit.Int(a) => Lit.Int(a * 2)}
```

__Alias__: transform

__Example__
```scala
val Some(t, a) = tree.transform{
    case Defn.Val(a, b, c, d) => Defn.Var(a,b,c,Some(d))}
val t = tree.transform{case Lit.Int(a) => Lit.Int(a * 2)}
```

__Definition__
```scala
def visit[A : Monoid](f: PartialFunction[T, A]): A
```

__Example__
```scala
val l:List[A] = tree.visit{case Lit.Int(a) => List(a)}
```