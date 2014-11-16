This page presents the different combinators along with some examples.

# Combinators belonging to the _Matcher[A]_ abstract class

__Definition__
```scala
def andThen[B : Monoid](m: => Matcher[B])
```
_b_ is 'executed' only if _a_ succeeded.
We discard the result of _a_ returning only the one from _b_
__Example__
```scala
filter{case Term.If(Lit.Int(a), _, _) => a > 0} andThen 
down(collect{case Lit.Int(a) => a})
```
__alias__: ~>

__Definition__
```scala
def andThenLeft[B : Monoid](m: => Matcher[B])
```
_b_ is 'executed' only if _a_ succeeded.
We discard the result of _b_ and only keep the result of _a_.
__Example__
```scala
collect{case Lit.Int(a) => a} andThenLeft 
update{case Lit.Int(a) => Lit.Int(a * 2)}
```
__alias__: <~

__Definition__
```scala
def aggregate[B : Monoid, C >: A : Monoid](m: => Matcher[B])
```
Combine the result of two TreeMappers in a tuple2.
The order is important, as the the second transformation is applied on the
result of the first one.
__Example__
```scala
collect{case Lit.Int(a) if a > 1  => true} aggregate
collect{case Lit.Int(a) if a <= 1 => false}
```
__alias__: ~

__Definition__
```scala
def compose[B >: A : Monoid](m: => Matcher[B])
```
Apply _a_ and apply _b_ on the result of the application of _a_. This means:
- _b_ is applied on the transformed T from _a_
- the results of _a_ and _b_ are composed
If _a_ fails then _b_ is applied
If _b_ fails then only the result of a is used
__Example__
```scala
update{case Lit.String(a) if isNumber(a) => Lit.Int(toNumber(a)} compose 
collect{case Lit.Int(a) => a}
```
__alias__: +


__Definition__
```scala
def composeResults[B >: A : Monoid](m: => Matcher[B])
```
Same as 'compose' but discard the transformed trees of _a_ and _b_.
_b_ operates on the origin tree, not the one transformed by _a_.
__Example__
```scala
update{case Lit.String(a) if isNumber(a) => Lit.Int(toNumber(a)} composeResults 
collect{case Lit.Int(a) => a}
```
__alias__: +>

__Definition__
```scala
def orElse[B >: A : Monoid](m: => Matcher[B])
```
_a_ orElse _b_.

Apply _b_ only if _a_ failed
__Example__
```scala
def downBreak[A : Monoid](m: Matcher[A]): Matcher[A] = 
   m | children(downBreak[A](m))
```
__alias__: |

__Definition__
```scala
def feed[B : Monoid](m: => A => Matcher[B])
```
_a_ feed {resa => _b_}

Combinator _b_ can use the result (_resa_) of _a_.
__Example__
```scala
downBreak(collect{case Lit.Int(a) if a > 1  => a}) feed { res =>
  downBreak(collect{case Lit.Int(a) if a < 5 && res.contains(a) => a})
}
```

__Definition__
```scala
def map[B](f: A => B)
```
_a_ map (x => y)
Transform the result of _a_
__Example__
```scala
filter{case Lit.Int(a) => if a > 10} map(x => 1) // count the number of int literals > 10 (assuming there is a Monoid counter for Int)
```

# Orpheans combinators