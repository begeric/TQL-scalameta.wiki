TQL provides a way to query data structures in a way similar to Scala collections via expansion methods.
This page assume complete knowledge of the [TQL combinator library](https://github.com/begeric/TQL-scalameta/wiki/Combinators).

The libray is implemented through two different evaluation stategies:
* Methods which return an Evaluator, which mean that they only define a traversal strategy and so can be queried afterward. 
* Methods which return a result.

Those function allow to chose the traversal strategy.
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
val l:List[A] = tree.downBreak.collect{case Lit.Int(a) => a}
val l:List[A] = tree.up.collect{case Lit.Int(a) => a}
val l:List[A] = tree.upBreak.collect{case Lit.Int(a) => a}
```

__Definition__
```scala
def collect[A](f: PartialFunction[T, A]): List[A]
```

__Example__
```scala
val l: List[Int] = tree.collect{case Lit.Int(a) => a}
```

__Definition__
```scala
def collectIn[C[_]] = new {
      def apply[A](f: PartialFunction[T, A]): C[A]
}
```
__Example__
```scala
val l: Set[String] = tree.collectIn[Set]{case Lit.String(a) => a}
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

__Example__
```scala
val Some((t, a)) = tree.transformWithResult[Term.Var, Term.Val]{case Term.Var(a..) => Term.Val(a..)}
```

__Alias__: transform

__Example__
```scala
val Some((t, a)) = tree.transform{case Term.Var(a..) => Term.Val(a..)}
```

__Definition__
```scala
def visit[A : Monoid](f: PartialFunction[T, A]): A
```

__Example__
```scala
val l:List[A] = tree.visit{case Lit.Int(a) => List(a)}
```