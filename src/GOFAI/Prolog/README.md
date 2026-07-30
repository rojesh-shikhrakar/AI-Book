# Modern Prolog

## 1. Introduction

Prolog—**Programming in Logic**—is a declarative programming language designed around:

* Facts
* Rules
* Relations
* Logical inference
* Unification
* Backtracking
* Constraint solving

Instead of describing a sequence of instructions, a Prolog program usually describes **what relationships must hold**. The Prolog system searches for values that satisfy those relationships.

Modern Prolog combines the traditional logic-programming model with practical features such as:

* Constraint Logic Programming
* Tabled evaluation
* Modules
* Definite Clause Grammars
* Dictionaries and JSON
* Unit testing
* HTTP services
* Multithreading
* Package management
* Foreign-language interfaces

The ISO Prolog core remains defined by ISO/IEC 13211-1, with modules covered by ISO/IEC 13211-2. A dedicated specification for Definite Clause Grammars was published as ISO/IEC TS 13211-3:2025.

---

# Part I: Getting Started

## 2. Choosing a Prolog Implementation

### 2.1 SWI-Prolog

This tutorial primarily uses **SWI-Prolog** because it includes:

* An interactive development environment
* Extensive standard libraries
* Constraint solvers
* Tabling
* HTTP and JSON libraries
* Unit testing
* Multithreading
* Debugging and profiling
* A package system called “packs”

SWI-Prolog provides stable installers for Windows and macOS, along with Linux installation options such as Ubuntu packages, PPAs, Flatpak, and source builds.

### 2.2 Scryer Prolog

**Scryer Prolog** is another modern implementation with a strong emphasis on:

* ISO compatibility
* Declarative programming
* Constraint programming
* Research-oriented language development
* Tabling
* CLP(ℤ), CLP(B), and related libraries

Scryer describes itself as an ISO Prolog system intended both for production use and as a testbed for logic- and constraint-programming research.

### 2.3 Starting SWI-Prolog

After installation, start the interpreter:

```bash
swipl
```

The prompt appears as:

```prolog
?-
```

You can now enter queries:

```prolog
?- write('Hello, Prolog!').
Hello, Prolog!
true.
```

Exit with:

```prolog
?- halt.
```

---

## 3. Creating and Loading a Program

Create a file named `family.pl`:

```prolog
parent(alice, bob).
parent(bob, carol).
parent(carol, david).
```

Load it from the Prolog prompt:

```prolog
?- [family].
true.
```

Equivalent form:

```prolog
?- consult('family.pl').
true.
```

Run a query:

```prolog
?- parent(alice, bob).
true.
```

Ask Prolog to find a value:

```prolog
?- parent(alice, Child).
Child = bob.
```

Reload modified source files with:

```prolog
?- make.
```

---

# Part II: The Prolog Language Model

## 4. Terms

Everything in Prolog is represented as a **term**.

The main categories are:

1. Atoms
2. Numbers
3. Variables
4. Compound terms

---

## 4.1 Atoms

Atoms are symbolic constants.

```prolog
alice
computer
nepal
hello_world
```

Atoms beginning with uppercase letters or containing spaces require quotes:

```prolog
'Alice'
'Artificial Intelligence'
'New York'
```

Examples:

```prolog
country(nepal).
subject('Artificial Intelligence').
```

---

## 4.2 Numbers

Prolog supports integers and floating-point numbers:

```prolog
42
-7
3.14159
```

Examples:

```prolog
age(alice, 30).
temperature(kathmandu, 24.5).
```

---

## 4.3 Variables

Variables begin with an uppercase letter or underscore:

```prolog
X
Person
Result
_Total
```

Examples:

```prolog
parent(alice, Child).
```

`Child` means: find a term that makes the relationship true.

The anonymous variable `_` means that the value is intentionally ignored:

```prolog
?- parent(_, carol).
true.
```

Named underscore variables can improve readability:

```prolog
process(_UnusedInput, Result).
```

---

## 4.4 Compound Terms

A compound term contains a functor and arguments:

```prolog
person(alice, 30)
point(10, 20)
book(101, 'Modern Prolog', available)
```

The general structure is:

```text
functor(argument1, argument2, ...)
```

Examples:

```prolog
employee(sita, engineering, 75000).
location(point(27.7172, 85.3240)).
```

A compound term represents structured symbolic data. It does not automatically call a function.

---

## 4.5 Arity

The number of arguments is the term’s **arity**.

```prolog
parent(alice, bob).
```

Here:

* Predicate name: `parent`
* Arity: `2`
* Predicate indicator: `parent/2`

These are different predicates:

```prolog
person/1
person/2
person/3
```

---

## 5. Facts, Rules, and Queries

### 5.1 Facts

A fact states that something is true:

```prolog
human(socrates).
likes(alice, coffee).
capital(nepal, kathmandu).
```

Each clause ends with a period.

---

### 5.2 Rules

A rule expresses a conditional relationship:

```prolog
mortal(X) :-
    human(X).
```

Read it as:

> X is mortal if X is human.

The symbol `:-` means “if.”

Another example:

```prolog
grandparent(X, Z) :-
    parent(X, Y),
    parent(Y, Z).
```

The comma means logical conjunction:

> X is the grandparent of Z if X is the parent of Y and Y is the parent of Z.

---

### 5.3 Queries

A query asks whether a relationship can be proven:

```prolog
?- human(socrates).
true.
```

A query can ask Prolog to find values:

```prolog
?- grandparent(X, david).
X = bob.
```

A semicolon requests another solution:

```prolog
?- parent(X, Y).
X = alice,
Y = bob ;
X = bob,
Y = carol ;
X = carol,
Y = david.
```

---

## 6. Declarative and Procedural Meanings

A Prolog clause has two useful interpretations.

Consider:

```prolog
ancestor(X, Y) :-
    parent(X, Y).

ancestor(X, Y) :-
    parent(X, Z),
    ancestor(Z, Y).
```

### Declarative reading

* X is an ancestor of Y when X is a parent of Y.
* X is an ancestor of Y when X is a parent of Z and Z is an ancestor of Y.

### Procedural reading

To prove `ancestor(X, Y)`:

1. Try proving `parent(X, Y)`.
2. If that fails, find a `Z` for which `parent(X, Z)` is true.
3. Recursively prove `ancestor(Z, Y)`.

Good Prolog programming requires understanding both readings:

* The declarative reading determines correctness.
* The procedural reading affects termination and performance.

---

# Part III: Unification and Backtracking

## 7. Unification

**Unification** determines whether two terms can be made identical by assigning values to variables.

### 7.1 Basic examples

```prolog
?- X = alice.
X = alice.
```

```prolog
?- person(Name, Age) = person(alice, 30).
Name = alice,
Age = 30.
```

```prolog
?- point(X, 20) = point(10, Y).
X = 10,
Y = 20.
```

---

## 7.2 Failed Unification

Different atoms do not unify:

```prolog
?- alice = bob.
false.
```

Different functors do not unify:

```prolog
?- person(alice) = employee(alice).
false.
```

Different arities do not unify:

```prolog
?- person(alice) = person(alice, 30).
false.
```

---

## 7.3 Variables Become Bound

```prolog
?- X = alice, Y = X.
X = Y,
Y = alice.
```

A variable is not an ordinary mutable variable. Once unified within a particular proof branch, its value cannot be reassigned.

This fails:

```prolog
?- X = alice, X = bob.
false.
```

Prolog does not overwrite `alice` with `bob`. It determines that the two requirements are inconsistent.

---

## 7.4 Pattern Matching Through Unification

Suppose:

```prolog
employee(person(Name, Age), Department).
```

A structured value can be decomposed directly:

```prolog
?- employee(person(Name, Age), Department)
   = employee(person(sita, 29), engineering).

Name = sita,
Age = 29,
Department = engineering.
```

This makes unification one of Prolog’s most important mechanisms for:

* Destructuring
* Pattern matching
* Parameter passing
* Type-like structural validation
* Rule selection

---

## 8. Backtracking

Prolog searches clauses from top to bottom and goals from left to right.

Consider:

```prolog
color(apple, red).
color(banana, yellow).
color(grape, green).
color(cherry, red).
```

Query:

```prolog
?- color(Fruit, red).
Fruit = apple ;
Fruit = cherry.
```

Execution conceptually works as follows:

1. Try the first `color/2` fact.
2. Unify `Fruit` with `apple`.
3. Return the solution.
4. When another solution is requested, return to the most recent choice point.
5. Continue searching.
6. Find `cherry`.

---

## 8.1 Failure Drives Search

```prolog
likes(alice, tea).
likes(alice, coffee).
available(coffee).

can_order(Person, Drink) :-
    likes(Person, Drink),
    available(Drink).
```

Query:

```prolog
?- can_order(alice, Drink).
Drink = coffee.
```

Prolog first tries `tea`, but `available(tea)` fails. It backtracks and tries `coffee`.

This pattern is often called **generate and test**:

```prolog
solution(X) :-
    generate(X),
    valid(X).
```

Constraint programming improves this approach by propagating restrictions before enumerating complete candidates.

---

## 9. Clause and Goal Ordering

These clauses are logically related but operationally different:

```prolog
ancestor(X, Y) :-
    parent(X, Y).

ancestor(X, Y) :-
    parent(X, Z),
    ancestor(Z, Y).
```

Placing the recursive clause first may cause unnecessary recursion:

```prolog
ancestor(X, Y) :-
    parent(X, Z),
    ancestor(Z, Y).

ancestor(X, Y) :-
    parent(X, Y).
```

Similarly, goal order matters:

```prolog
safe_employee(Name) :-
    employee(Name),
    authorized(Name).
```

This may be better than:

```prolog
safe_employee(Name) :-
    authorized(Name),
    employee(Name).
```

when `employee/1` greatly narrows the search space.

A useful guideline is:

> Place goals that constrain variables strongly and cheaply before goals that create large search spaces.

---

# Part IV: Lists and Recursion

## 10. Lists

Lists are fundamental Prolog data structures.

```prolog
[apple, banana, orange]
[1, 2, 3, 4]
[]
```

The empty list is:

```prolog
[]
```

A list can be decomposed into a head and tail:

```prolog
[Head|Tail]
```

Example:

```prolog
?- [Head|Tail] = [a, b, c].
Head = a,
Tail = [b, c].
```

A list is internally equivalent to nested list constructors:

```prolog
[a, b, c]
```

Conceptually:

```prolog
[a | [b | [c | []]]]
```

---

## 10.1 Membership

A simple definition of membership is:

```prolog
member_of(X, [X|_]).

member_of(X, [_|Tail]) :-
    member_of(X, Tail).
```

Queries:

```prolog
?- member_of(b, [a, b, c]).
true.
```

```prolog
?- member_of(X, [a, b, c]).
X = a ;
X = b ;
X = c.
```

Notice that the same predicate supports both:

* Checking membership
* Generating members

This is relational programming.

---

## 10.2 Appending Lists

```prolog
append_lists([], Ys, Ys).

append_lists([X|Xs], Ys, [X|Zs]) :-
    append_lists(Xs, Ys, Zs).
```

Use it to concatenate:

```prolog
?- append_lists([a, b], [c, d], Result).
Result = [a, b, c, d].
```

Use it in reverse to split a list:

```prolog
?- append_lists(Left, Right, [a, b, c]).
Left = [],
Right = [a, b, c] ;

Left = [a],
Right = [b, c] ;

Left = [a, b],
Right = [c] ;

Left = [a, b, c],
Right = [].
```

---

## 10.3 List Length

```prolog
list_length([], 0).

list_length([_|Tail], Length) :-
    list_length(Tail, TailLength),
    Length is TailLength + 1.
```

A more relational version uses finite-domain constraints:

```prolog
:- use_module(library(clpfd)).

list_length_fd([], 0).

list_length_fd([_|Tail], Length) :-
    Length #= TailLength + 1,
    list_length_fd(Tail, TailLength).
```

For ordinary applications, use the standard `length/2` predicate:

```prolog
?- length([a, b, c], N).
N = 3.
```

It can also construct a list skeleton:

```prolog
?- length(List, 3).
List = [_, _, _].
```

---

## 10.4 Mapping

SWI-Prolog provides higher-order predicates such as `maplist/2`, `maplist/3`, and `foldl/4`.

```prolog
double(X, Y) :-
    Y is X * 2.
```

```prolog
?- maplist(double, [1, 2, 3], Result).
Result = [2, 4, 6].
```

Constraint-based version:

```prolog
double_fd(X, Y) :-
    Y #= X * 2.
```

```prolog
?- maplist(double_fd, [1, 2, 3], Result).
Result = [2, 4, 6].
```

---

## 10.5 Filtering

```prolog
positive(X) :-
    X > 0.
```

Using `include/3`:

```prolog
?- include(positive, [-2, 3, 0, 5, -1], Positives).
Positives = [3, 5].
```

---

# Part V: Arithmetic and Constraints

## 11. Traditional Arithmetic

Arithmetic expressions are not automatically evaluated by unification.

```prolog
?- X = 2 + 3.
X = 2+3.
```

This binds `X` to the symbolic term `2+3`.

Use `is/2` to evaluate:

```prolog
?- X is 2 + 3.
X = 5.
```

The right side of `is/2` must be sufficiently instantiated:

```prolog
?- X is Y + 1.
ERROR: Arguments are not sufficiently instantiated
```

---

## 11.1 Arithmetic Comparison

Traditional arithmetic predicates include:

| Predicate | Meaning               |
| --------- | --------------------- |
| `=:=`     | Numerically equal     |
| `=\=`     | Numerically unequal   |
| `<`       | Less than             |
| `=<`      | Less than or equal    |
| `>`       | Greater than          |
| `>=`      | Greater than or equal |

Examples:

```prolog
?- 2 + 3 =:= 5.
true.
```

```prolog
?- 10 =\= 7.
true.
```

Do not confuse:

```prolog
=
```

with:

```prolog
=:=
```

Example:

```prolog
?- 2 + 3 = 5.
false.
```

The first side is the unevaluated term `2+3`; the second is the integer `5`.

---

## 12. Constraint Logic Programming

Modern Prolog programming frequently uses constraints instead of low-level arithmetic.

Constraint Logic Programming allows variables to retain possible values while constraints narrow their domains.

SWI-Prolog provides `library(clpfd)` for finite-domain integer constraints. It includes domain declarations, arithmetic constraints, global constraints such as `all_distinct/1`, scheduling constraints, and enumeration through `labeling/2`.

Load it:

```prolog
:- use_module(library(clpfd)).
```

---

## 12.1 CLP(FD) Operators

| Constraint | Meaning                              |
| ---------- | ------------------------------------ |
| `#=`       | Equality                             |
| `#\=`      | Disequality                          |
| `#<`       | Less than                            |
| `#=<`      | Less than or equal                   |
| `#>`       | Greater than                         |
| `#>=`      | Greater than or equal                |
| `in`       | One variable belongs to a domain     |
| `ins`      | Several variables belong to a domain |

Examples:

```prolog
?- X #= 2 + 3.
X = 5.
```

```prolog
?- X #> 3, X #< 7.
X in 4..6.
```

```prolog
?- X in 1..10, X #> 7.
X in 8..10.
```

The variable is constrained without immediately selecting a single value.

---

## 12.2 Enumeration with `labeling/2`

```prolog
?- X in 1..5, X #\= 3, labeling([], [X]).
X = 1 ;
X = 2 ;
X = 4 ;
X = 5.
```

Constraint solving often has two phases:

1. **Modeling:** declare variables and constraints.
2. **Search:** enumerate concrete solutions.

Keeping these phases separate generally produces clearer and more reusable programs.

---

## 12.3 A Simple Equation

```prolog
equation(X, Y) :-
    X in 0..10,
    Y in 0..10,
    X + Y #= 10,
    X #> Y.
```

Query:

```prolog
?- equation(X, Y), labeling([], [X, Y]).
X = 6,
Y = 4 ;

X = 7,
Y = 3 ;

X = 8,
Y = 2 ;

X = 9,
Y = 1 ;

X = 10,
Y = 0.
```

---

## 12.4 Send More Money

Solve:

```text
  SEND
+ MORE
------
 MONEY
```

Each letter represents a distinct decimal digit.

```prolog
:- use_module(library(clpfd)).

send_more_money([S,E,N,D,M,O,R,Y]) :-
    Vars = [S,E,N,D,M,O,R,Y],
    Vars ins 0..9,

    all_distinct(Vars),

    S #\= 0,
    M #\= 0,

              1000*S + 100*E + 10*N + D
            + 1000*M + 100*O + 10*R + E
    #= 10000*M + 1000*O + 100*N + 10*E + Y,

    labeling([ff], Vars).
```

Query:

```prolog
?- send_more_money(Vars).
Vars = [9, 5, 6, 7, 1, 0, 8, 2].
```

Therefore:

```text
9567 + 1085 = 10652
```

---

## 12.5 N-Queens

Place `N` queens on an `N × N` chessboard so that no queen attacks another.

Representation:

```prolog
[2, 4, 1, 3]
```

means:

* Column 1: row 2
* Column 2: row 4
* Column 3: row 1
* Column 4: row 3

Implementation:

```prolog
:- use_module(library(clpfd)).

n_queens(N, Queens) :-
    length(Queens, N),
    Queens ins 1..N,
    all_distinct(Queens),
    safe_queens(Queens),
    labeling([ff], Queens).

safe_queens([]).

safe_queens([Queen|Queens]) :-
    safe_from(Queens, Queen, 1),
    safe_queens(Queens).

safe_from([], _, _).

safe_from([Queen|Queens], Current, Distance) :-
    abs(Current - Queen) #\= Distance,
    NextDistance #= Distance + 1,
    safe_from(Queens, Current, NextDistance).
```

Query:

```prolog
?- n_queens(4, Queens).
Queens = [2, 4, 1, 3] ;
Queens = [3, 1, 4, 2].
```

---

## 12.6 Constraint Libraries

Depending on the implementation, Prolog may provide:

* `CLP(FD)` or `CLP(ℤ)` for integers
* `CLP(Q)` for rational numbers
* `CLP(R)` for real numbers
* `CLP(B)` for Boolean constraints

Scryer Prolog’s documentation explicitly recommends introducing integer constraints before low-level arithmetic because constraints provide more declarative and general alternatives.

---

# Part VI: Pure Relational Programming

## 13. Disequality with `dif/2`

The predicate:

```prolog
\=
```

means “these terms cannot unify now.”

```prolog
?- a \= b.
true.
```

But:

```prolog
?- X \= a.
false.
```

This fails because an unbound `X` could unify with `a`.

For relational code, use:

```prolog
dif/2
```

```prolog
?- dif(X, a).
dif(X, a).
```

The system records the constraint that `X` must not become `a`. Scryer and SWI-Prolog provide `dif/2` as a declarative disequality constraint.

Example:

```prolog
different_people(X, Y) :-
    person(X),
    person(Y),
    dif(X, Y).
```

---

## 14. Logical Negation

Prolog commonly provides negation as failure:

```prolog
\+ Goal
```

It succeeds when `Goal` cannot be proven.

```prolog
bird(tweety).
bird(polly).
can_fly(tweety).

cannot_fly(Bird) :-
    bird(Bird),
    \+ can_fly(Bird).
```

Query:

```prolog
?- cannot_fly(Bird).
Bird = polly.
```

However, negation as failure is not classical logical negation.

This is problematic:

```prolog
?- \+ can_fly(Bird).
false.
```

Why? Because Prolog can find at least one bird-like value—`tweety`—for which `can_fly/1` succeeds.

A safer pattern is:

```prolog
?- bird(Bird), \+ can_fly(Bird).
Bird = polly.
```

### Groundness guideline

Use negation when the relevant variables are already instantiated:

```prolog
safe_check(X) :-
    candidate(X),
    \+ forbidden(X).
```

---

## 15. Monotonic and Non-Monotonic Code

A relation is broadly **monotonic** when adding more information does not invalidate previous logical conclusions.

Pure unification and constraints are generally monotonic.

Operational constructs such as these are non-monotonic:

```prolog
\+/1
!/0
var/1
nonvar/1
assertz/1
retract/1
```

They are sometimes necessary, but they make code more dependent on:

* Instantiation state
* Execution order
* Database state
* Search strategy

A modern Prolog design usually keeps the logical core pure and places operational behavior around the boundaries.

---

# Part VII: Control Constructs

## 16. Conjunction and Disjunction

### Conjunction

```prolog
Goal1, Goal2
```

Both goals must succeed.

```prolog
eligible(Person) :-
    adult(Person),
    registered(Person).
```

### Disjunction

```prolog
Goal1 ; Goal2
```

At least one goal must succeed.

```prolog
weekend(saturday).
weekend(sunday).
```

Equivalent form:

```prolog
weekend(Day) :-
    Day = saturday ;
    Day = sunday.
```

Parenthesize complex disjunctions:

```prolog
access_allowed(User) :-
    authenticated(User),
    (
        administrator(User)
    ;
        resource_owner(User)
    ).
```

---

## 17. If-Then-Else

Syntax:

```prolog
Condition -> Then ; Else
```

Example:

```prolog
status_message(Age, Message) :-
    (
        Age >= 18
    ->
        Message = adult
    ;
        Message = minor
    ).
```

This construct commits to the first successful solution of `Condition`.

For logic-heavy code, separate clauses are often clearer:

```prolog
age_group(Age, adult) :-
    Age >= 18.

age_group(Age, minor) :-
    Age < 18.
```

---

## 18. The Cut

The cut is written:

```prolog
!
```

It commits to choices made since entering the current predicate.

Example:

```prolog
maximum(X, Y, X) :-
    X >= Y,
    !.

maximum(_, Y, Y).
```

Once `X >= Y` succeeds, the cut prevents Prolog from considering the second clause.

### Green cut

A green cut improves efficiency without changing the logical solutions.

### Red cut

A red cut changes the logical meaning and may produce incorrect behavior for unexpected argument patterns.

Use cuts sparingly. Before introducing one, consider:

* Separate clauses
* Constraints
* `once/1`
* If-then-else
* Better indexing
* More precise data structures

---

## 18.1 `once/1`

```prolog
once(Goal)
```

Runs `Goal` and keeps only its first solution.

```prolog
first_parent(Child, Parent) :-
    once(parent(Parent, Child)).
```

This explicitly communicates that only one answer is required.

---

# Part VIII: Predicate Modes and Determinism

## 19. Modes

A predicate’s mode describes how its arguments are intended to be used.

Common mode notation:

| Symbol | Meaning                             |
| ------ | ----------------------------------- |
| `+`    | Input; expected to be instantiated  |
| `-`    | Output                              |
| `?`    | Input or output                     |
| `:`    | Module-sensitive goal               |
| `@`    | Input that will not be instantiated |

Example documentation:

```prolog
%! full_name(+First, +Last, -Full) is det.
%
%  Construct Full from First and Last.

full_name(First, Last, Full) :-
    atomic_list_concat([First, Last], ' ', Full).
```

---

## 19.1 Determinism Categories

### Deterministic: `det`

Succeeds exactly once.

```prolog
square(X, Y) :-
    Y is X * X.
```

### Semideterministic: `semidet`

Succeeds at most once.

```prolog
adult(Person) :-
    age(Person, Age),
    Age >= 18.
```

### Nondeterministic: `nondet`

May produce multiple solutions.

```prolog
parent_of(Parent, Child) :-
    parent(Parent, Child).
```

### Multi

Succeeds at least once and may produce more answers.

Declaring intended modes and determinism helps with:

* API design
* Testing
* Debugging
* Performance analysis
* Documentation

---

# Part IX: Definite Clause Grammars

## 20. What Is a DCG?

A **Definite Clause Grammar**, or DCG, is a notation for describing sequences.

DCGs can be used for:

* Natural-language parsing
* Token parsing
* File formats
* Protocols
* Command languages
* Code generation
* Serialization
* List processing

DCG rules use:

```prolog
-->
```

instead of:

```prolog
:-
```

They are translated into ordinary Prolog predicates with hidden difference-list arguments. SWI-Prolog supports DCGs for parsing and generation, and the 2025 ISO technical specification standardizes their representation and logical expansion.

---

## 20.1 Basic Grammar

```prolog
sentence --> noun_phrase, verb_phrase.

noun_phrase --> determiner, noun.
verb_phrase --> verb, noun_phrase.

determiner --> [the].
determiner --> [a].

noun --> [cat].
noun --> [dog].
noun --> [mouse].

verb --> [chases].
verb --> [sees].
```

Parse with `phrase/2`:

```prolog
?- phrase(sentence, [the, cat, chases, a, mouse]).
true.
```

Invalid sentence:

```prolog
?- phrase(sentence, [cat, the, mouse]).
false.
```

---

## 20.2 Constructing a Parse Tree

```prolog
sentence(sentence(NP, VP)) -->
    noun_phrase(NP),
    verb_phrase(VP).

noun_phrase(noun_phrase(Det, Noun)) -->
    determiner(Det),
    noun(Noun).

verb_phrase(verb_phrase(Verb, NP)) -->
    verb(Verb),
    noun_phrase(NP).

determiner(determiner(the)) --> [the].
determiner(determiner(a))   --> [a].

noun(noun(cat))   --> [cat].
noun(noun(dog))   --> [dog].
noun(noun(mouse)) --> [mouse].

verb(verb(chases)) --> [chases].
verb(verb(sees))   --> [sees].
```

Query:

```prolog
?- phrase(
       sentence(Tree),
       [the, cat, chases, a, mouse]
   ).
```

Result:

```prolog
Tree =
sentence(
    noun_phrase(
        determiner(the),
        noun(cat)
    ),
    verb_phrase(
        verb(chases),
        noun_phrase(
            determiner(a),
            noun(mouse)
        )
    )
).
```

---

## 20.3 Grammar Parameters

DCG nonterminals can carry ordinary arguments.

```prolog
sentence(Number) -->
    noun_phrase(Number),
    verb_phrase(Number).

noun_phrase(Number) -->
    determiner,
    noun(Number).

verb_phrase(Number) -->
    verb(Number).

determiner --> [the].

noun(singular) --> [cat].
noun(plural)   --> [cats].

verb(singular) --> [runs].
verb(plural)   --> [run].
```

Queries:

```prolog
?- phrase(sentence(singular), [the, cat, runs]).
true.
```

```prolog
?- phrase(sentence(plural), [the, cats, run]).
true.
```

```prolog
?- phrase(sentence(_), [the, cats, runs]).
false.
```

---

## 20.4 Embedding Prolog Goals

Use braces to execute an ordinary Prolog goal inside a DCG:

```prolog
integer_token(N) -->
    [N],
    { integer(N) }.
```

Example:

```prolog
?- phrase(integer_token(N), [42]).
N = 42.
```

---

## 20.5 Expression Grammar

```prolog
expression(A + B) -->
    term(A),
    [+],
    expression(B).

expression(A) -->
    term(A).

term(N) -->
    [N],
    { integer(N) }.
```

Parse:

```prolog
?- phrase(expression(AST), [2, +, 3, +, 4]).
AST = 2+(3+4).
```

Generate:

```prolog
?- phrase(expression(2+3), Tokens).
Tokens = [2, +, 3].
```

This bidirectionality is one of the major advantages of DCGs.

---

# Part X: Tabling

## 21. The Problem with Recursive Graph Search

Consider a cyclic graph:

```prolog
edge(a, b).
edge(b, c).
edge(c, a).
edge(c, d).
```

Ordinary recursive reachability:

```prolog
path(X, Y) :-
    edge(X, Y).

path(X, Y) :-
    edge(X, Z),
    path(Z, Y).
```

Some queries may:

* Recompute the same subproblems
* Generate duplicate answers
* Loop because of cycles

---

## 21.1 Tabled Predicates

Add a table declaration:

```prolog
:- table path/2.
```

Complete program:

```prolog
:- table path/2.

edge(a, b).
edge(b, c).
edge(c, a).
edge(c, d).

path(X, Y) :-
    edge(X, Y).

path(X, Y) :-
    edge(X, Z),
    path(Z, Y).
```

Query:

```prolog
?- path(a, X).
X = b ;
X = c ;
X = a ;
X = d.
```

Tabling memoizes calls and answers. It can prevent many forms of infinite recursion caused by variant recursive calls and can substantially reduce repeated computation. It is especially useful for recursive inference over highly interconnected rules.

---

## 21.2 Left Recursion

Without tabling, this form commonly loops:

```prolog
path(X, Y) :-
    path(X, Z),
    edge(Z, Y).

path(X, Y) :-
    edge(X, Y).
```

With:

```prolog
:- table path/2.
```

the repeated recursive call can be suspended until new answers are available.

---

## 21.3 When to Use Tabling

Tabling is appropriate for:

* Graph reachability
* Recursive knowledge bases
* Program analysis
* Parsing ambiguous grammars
* Dynamic programming
* Deductive databases
* Game-state analysis
* Recursive authorization rules

Do not table every predicate automatically. Tables consume memory and can retain stale results when their dependencies change. SWI-Prolog also provides incremental tabling for selected dynamic-data use cases.

---

## 21.4 Constraints and Tabling

Recent SWI-Prolog releases support selected combinations of tabled execution and attributed-variable constraints. Because constraint identity and answer reuse can be subtle, this should be applied carefully and tested against the specific constraint library being used.

---

# Part XI: Modules and Project Organization

## 22. Defining a Module

A module creates a namespace and defines a public interface.

File: `geometry.pl`

```prolog
:- module(geometry, [
    rectangle_area/3,
    circle_area/2
]).

rectangle_area(Width, Height, Area) :-
    Area is Width * Height.

circle_area(Radius, Area) :-
    Area is pi * Radius * Radius.
```

The module declaration contains:

1. Module name
2. Exported predicate indicators

SWI-Prolog’s module syntax follows the Quintus module tradition and supports explicit interfaces through exported predicates.

---

## 22.1 Importing a Module

```prolog
:- use_module(geometry).
```

Import selected predicates:

```prolog
:- use_module(geometry, [
    rectangle_area/3
]).
```

Query:

```prolog
?- rectangle_area(10, 5, Area).
Area = 50.
```

---

## 22.2 Module Qualification

Call a predicate through its module:

```prolog
?- geometry:rectangle_area(10, 5, Area).
Area = 50.
```

Avoid unnecessary module qualification inside ordinary application code. Prefer explicit imports.

---

## 22.3 Suggested Project Structure

```text
modern_prolog_project/
├── README.md
├── app.pl
├── prolog/
│   ├── domain.pl
│   ├── rules.pl
│   ├── solver.pl
│   └── api.pl
├── test/
│   ├── test_domain.pl
│   ├── test_rules.pl
│   └── test_solver.pl
└── data/
    └── knowledge.pl
```

Responsibilities:

* `domain.pl`: domain entities and basic relations
* `rules.pl`: business or inference rules
* `solver.pl`: search and constraints
* `api.pl`: HTTP or external interface
* `test/`: automated tests
* `data/`: declarative facts or fixtures

---

# Part XII: Modern Data Structures

## 23. Dictionaries

SWI-Prolog provides dictionaries—called **dicts**—for named key-value data.

```prolog
Person = person{
    name: "Sita",
    age: 29,
    department: engineering
}.
```

SWI-Prolog introduced dicts as a modern key-value structure with concrete syntax and member-access facilities. Dicts are an SWI-Prolog extension rather than portable ISO-core syntax.

---

## 23.1 Reading a Field

```prolog
?- Person = person{name:"Sita", age:29},
   get_dict(name, Person, Name).

Name = "Sita".
```

---

## 23.2 Updating a Field

```prolog
?- Person = person{name:"Sita", active:true},
   put_dict(active, Person, false, Updated).

Updated = person{name:"Sita", active:false}.
```

The original dict is not mutated. A new dict is constructed.

---

## 23.3 Pattern Matching Dicts

```prolog
adult_person(Person) :-
    Person = person{age:Age},
    Age >= 18.
```

This can match a dict containing additional fields:

```prolog
?- adult_person(person{
       name:"Hari",
       age:22,
       city:"Kathmandu"
   }).
true.
```

---

## 23.4 Dict Tags

The term before `{...}` is the tag:

```prolog
person{name:"Sita"}
employee{name:"Sita"}
```

Tags can distinguish domain objects.

---

## 24. Strings, Atoms, and Character Data

These representations are related but distinct:

```prolog
hello
"hello"
[104, 101, 108, 108, 111]
[h, e, l, l, o]
```

Depending on implementation and flags, double-quoted text may be represented differently.

In modern SWI-Prolog applications:

* Use atoms for identifiers and symbolic constants.
* Use strings for user-facing text.
* Use lists of character codes or characters when parsing with DCGs.
* Convert explicitly at system boundaries.

Useful predicates include:

```prolog
atom_string/2
string_codes/2
atom_codes/2
number_string/2
atomic_list_concat/3
```

Example:

```prolog
?- atom_string(hello, String).
String = "hello".
```

---

# Part XIII: Testing

## 25. Unit Testing with PlUnit

SWI-Prolog includes the `plunit` testing framework. Tests are enclosed in `begin_tests/1` and `end_tests/1`, and can be run with `run_tests/0` or `run_tests/1`.

Example:

```prolog
:- begin_tests(arithmetic).

test(addition) :-
    2 + 3 =:= 5.

test(square, true(Result =:= 25)) :-
    Result is 5 * 5.

test(division_by_zero, [error(evaluation_error(zero_divisor))]) :-
    _ is 10 / 0.

:- end_tests(arithmetic).
```

Run:

```prolog
?- run_tests.
```

---

## 25.1 Testing Expected Answers

```prolog
parent(alice, bob).
parent(bob, carol).

grandparent(X, Z) :-
    parent(X, Y),
    parent(Y, Z).

:- begin_tests(family).

test(grandparent_relationship) :-
    grandparent(alice, carol).

test(grandparent_answer, true(Person == alice)) :-
    grandparent(Person, carol).

test(not_grandparent, [fail]) :-
    grandparent(carol, alice).

:- end_tests(family).
```

---

## 25.2 Testing Multiple Solutions

```prolog
color(apple, red).
color(cherry, red).
color(banana, yellow).

:- begin_tests(colors).

test(red_fruits, set(Fruit == [apple, cherry])) :-
    color(Fruit, red).

:- end_tests(colors).
```

Use `set(...)` when answer order should not matter.

---

## 25.3 Testing Constraints

```prolog
:- use_module(library(clpfd)).

sum_ten(X, Y) :-
    X in 0..10,
    Y in 0..10,
    X + Y #= 10.

:- begin_tests(constraints).

test(sum_ten_solution) :-
    sum_ten(7, 3).

test(sum_ten_failure, [fail]) :-
    sum_ten(7, 4).

:- end_tests(constraints).
```

---

# Part XIV: Errors and Resource Management

## 26. Validation

Prefer explicit validation at external interfaces.

```prolog
:- use_module(library(error)).

square_number(Number, Result) :-
    must_be(number, Number),
    Result is Number * Number.
```

Query:

```prolog
?- square_number(hello, Result).
ERROR: Type error: `number' expected, found `hello'
```

This is generally better than allowing a distant arithmetic operation to fail unexpectedly.

---

## 26.1 Throwing Exceptions

```prolog
withdraw(Balance, Amount, NewBalance) :-
    (
        Amount < 0
    ->
        throw(error(domain_error(non_negative, Amount), withdraw/3))
    ;
        Amount > Balance
    ->
        throw(error(insufficient_funds(Balance, Amount), withdraw/3))
    ;
        NewBalance is Balance - Amount
    ).
```

---

## 26.2 Catching Exceptions

```prolog
safe_withdraw(Balance, Amount, Result) :-
    catch(
        withdraw(Balance, Amount, NewBalance),
        Error,
        Result = error(Error)
    ),
    (
        var(Result)
    ->
        Result = success(NewBalance)
    ;
        true
    ).
```

---

## 26.3 Resource Cleanup

Use:

```prolog
setup_call_cleanup(Setup, Goal, Cleanup)
```

Example:

```prolog
read_first_term(File, Term) :-
    setup_call_cleanup(
        open(File, read, Stream),
        read_term(Stream, Term, []),
        close(Stream)
    ).
```

Cleanup runs whether the goal:

* Succeeds
* Fails
* Throws an exception
* Is cut

This is the Prolog equivalent of structured resource-management constructs such as `try/finally`.

---

# Part XV: State and Dynamic Predicates

## 27. Dynamic Predicates

Declare a predicate dynamic when clauses will be added or removed at runtime:

```prolog
:- dynamic task/2.
```

Add data:

```prolog
?- assertz(task(1, pending)).
true.
```

Query:

```prolog
?- task(1, Status).
Status = pending.
```

Remove data:

```prolog
?- retract(task(1, pending)).
true.
```

Remove every matching clause:

```prolog
?- retractall(task(_, _)).
true.
```

---

## 27.1 Use Dynamic State Carefully

Dynamic predicates are useful for:

* Caches
* Session state
* Runtime configuration
* Small in-memory databases
* Interactive knowledge bases

They should not be the default mechanism for passing information.

Prefer explicit arguments:

```prolog
process(InputState, OutputState).
```

rather than global mutable predicates when practical.

Explicit state:

* Is easier to test
* Supports backtracking naturally
* Avoids hidden dependencies
* Improves concurrency safety
* Preserves relational reasoning

---

# Part XVI: JSON and HTTP Services

## 28. JSON

SWI-Prolog provides JSON libraries that convert between JSON and Prolog representations, including dict-based representations.

```prolog
:- use_module(library(http/json)).
```

Convert a dict to JSON text:

```prolog
?- atom_json_dict(
       Atom,
       _{name:"Sita", age:29},
       []
   ).

Atom = '{"age":29, "name":"Sita"}'.
```

Convert JSON to a dict:

```prolog
?- atom_json_dict(
       '{"name":"Sita","age":29}',
       Dict,
       []
   ).

Dict = _{age:29, name:"Sita"}.
```

---

## 29. Minimal HTTP API

```prolog
:- module(server, [
    start_server/1
]).

:- use_module(library(http/thread_httpd)).
:- use_module(library(http/http_dispatch)).
:- use_module(library(http/http_json)).

:- http_handler(root(health), health_handler, []).
:- http_handler(root(add), add_handler, []).

start_server(Port) :-
    http_server(http_dispatch, [port(Port)]).

health_handler(_Request) :-
    reply_json_dict(_{
        status: ok,
        service: "modern-prolog-api"
    }).

add_handler(Request) :-
    http_read_json_dict(Request, Input),
    validate_add_request(Input, A, B),
    Result is A + B,
    reply_json_dict(_{
        a: A,
        b: B,
        result: Result
    }).

validate_add_request(Input, A, B) :-
    get_dict(a, Input, A),
    get_dict(b, Input, B),
    must_be(number, A),
    must_be(number, B).
```

Start it:

```prolog
?- start_server(8080).
true.
```

The SWI-Prolog HTTP libraries support dispatching requests, reading posted JSON into dicts, and producing JSON responses, making them suitable for implementing REST-style services.

---

## 29.1 Separate Domain Logic from Transport Logic

Avoid placing all logic in HTTP handlers.

Better architecture:

```text
HTTP request
     ↓
Input validation
     ↓
Domain predicate
     ↓
Result term
     ↓
JSON serialization
```

Example domain predicate:

```prolog
addition(A, B, Result) :-
    must_be(number, A),
    must_be(number, B),
    Result is A + B.
```

Handler:

```prolog
add_handler(Request) :-
    http_read_json_dict(Request, Input),
    get_dict(a, Input, A),
    get_dict(b, Input, B),
    addition(A, B, Result),
    reply_json_dict(_{result:Result}).
```

This makes domain logic reusable from:

* Unit tests
* The Prolog console
* HTTP APIs
* Command-line tools
* Other Prolog modules

---

# Part XVII: Command-Line Applications

## 30. Program Entry Point

Use:

```prolog
:- initialization(main, main).
```

Example `greet.pl`:

```prolog
:- initialization(main, main).

main(Argv) :-
    (
        Argv = [Name]
    ->
        format('Hello, ~w!~n', [Name])
    ;
        format(user_error, 'Usage: swipl greet.pl NAME~n', []),
        halt(1)
    ).
```

Run:

```bash
swipl greet.pl Alice
```

Output:

```text
Hello, Alice!
```

SWI-Prolog provides script-oriented initialization and a `library(main)` facility for command-line program entry points.

---

# Part XVIII: Concurrency

## 31. Threads

SWI-Prolog supports multithreaded applications using native operating-system threads. Prolog thread stacks are separate, and communication can be performed through queues and synchronization primitives.

Simple example:

```prolog
worker(Name) :-
    format('Worker ~w started.~n', [Name]),
    sleep(1),
    format('Worker ~w finished.~n', [Name]).

run_workers :-
    thread_create(worker(a), ThreadA, []),
    thread_create(worker(b), ThreadB, []),
    thread_join(ThreadA, _),
    thread_join(ThreadB, _).
```

Query:

```prolog
?- run_workers.
```

---

## 31.1 Message Queues

```prolog
producer(Queue) :-
    thread_send_message(Queue, data(42)),
    thread_send_message(Queue, done).

consumer(Queue) :-
    repeat,
    thread_get_message(Queue, Message),
    (
        Message == done
    ->
        !
    ;
        format('Received: ~q~n', [Message]),
        fail
    ).

run_queue_example :-
    message_queue_create(Queue),
    setup_call_cleanup(
        true,
        (
            thread_create(producer(Queue), Producer, []),
            thread_create(consumer(Queue), Consumer, []),
            thread_join(Producer, _),
            thread_join(Consumer, _)
        ),
        message_queue_destroy(Queue)
    ).
```

Use concurrency primarily for:

* Independent requests
* I/O-bound services
* Worker pools
* Background processing
* Parallelizable computations

Avoid using threads merely to compensate for poorly constrained search.

---

# Part XIX: Packages

## 32. SWI-Prolog Packs

SWI-Prolog extensions are distributed as **packs**.

Command-line installation:

```bash
swipl pack install pack_name
```

Interactive installation:

```prolog
?- pack_install(pack_name).
```

List installed packs:

```prolog
?- pack_list_installed.
```

SWI-Prolog supports shared and project-specific pack installations. Project-local packs can be attached through `attach_packs/2`, helping applications control their dependency environment.

A project-local setup may begin with:

```prolog
:- attach_packs(packs, [replace(true)]).
```

Command:

```bash
swipl pack install --dir=packs pack_name
```

For reproducible projects:

* Record required packs.
* Pin versions or commits where necessary.
* Keep installation instructions in the repository.
* Run tests against the supported Prolog implementation.
* Distinguish portable code from implementation extensions.

---

# Part XX: Debugging

## 33. Tracing

Enable tracing:

```prolog
?- trace.
true.
```

Run a query:

```prolog
?- ancestor(alice, david).
```

The debugger presents execution ports such as:

* `Call`
* `Exit`
* `Redo`
* `Fail`

SWI-Prolog uses the traditional Byrd box model for tracing logical predicate execution rather than a purely line-oriented imperative debugger.

Disable tracing:

```prolog
?- notrace.
```

---

## 33.1 Spy Points

Set a breakpoint on a predicate:

```prolog
?- spy(ancestor/2).
```

Remove it:

```prolog
?- nospy(ancestor/2).
```

Remove all spy points:

```prolog
?- nospyall.
```

---

## 33.2 Inspecting Predicates

List the clauses:

```prolog
?- listing(ancestor/2).
```

Check whether a predicate exists:

```prolog
?- current_predicate(ancestor/2).
```

Inspect help:

```prolog
?- help(member/2).
```

Open documentation:

```prolog
?- doc_browser.
```

---

## 33.3 Debug Messages

```prolog
:- use_module(library(debug)).

process(Item) :-
    debug(processing, 'Processing ~q', [Item]),
    perform_processing(Item).
```

Enable the topic:

```prolog
?- debug(processing).
```

Disable it:

```prolog
?- nodebug(processing).
```

This is preferable to leaving uncontrolled `write/1` calls throughout application code.

---

# Part XXI: Performance

## 34. Search-Space Management

Most Prolog performance problems are search problems rather than arithmetic problems.

Suppose:

```prolog
candidate(X),
expensive_check(X),
cheap_check(X).
```

If `cheap_check/1` rejects most candidates, reorder:

```prolog
candidate(X),
cheap_check(X),
expensive_check(X).
```

General principles:

1. Constrain variables early.
2. Avoid generating values that will immediately fail.
3. Use indexed arguments effectively.
4. Separate modeling from enumeration.
5. Use tabling for repeated recursive subproblems.
6. Avoid unnecessary `findall/3` materialization.
7. Remove unintended choice points.
8. Profile before optimizing.

---

## 34.1 Index-Friendly Predicate Design

A call with an instantiated early argument is often easier to index.

Less selective:

```prolog
record(Value, Type, Identifier).
```

Often better for lookup by identifier:

```prolog
record(Identifier, Type, Value).
```

Design argument order around the most common access patterns, while preserving logical clarity.

---

## 34.2 Avoid Accidental Choice Points

Consider:

```prolog
category(score, numeric).
category(name, text).
```

Query:

```prolog
?- category(score, Type).
Type = numeric.
```

A system may still retain a choice point because another clause exists.

For performance-sensitive deterministic predicates, make clause selection structurally distinct or use appropriate determinism checks. Do not insert cuts blindly.

---

## 34.3 Accumulators

Naive sum:

```prolog
sum_list_naive([], 0).

sum_list_naive([X|Xs], Sum) :-
    sum_list_naive(Xs, Rest),
    Sum is X + Rest.
```

Accumulator version:

```prolog
sum_list_acc(List, Sum) :-
    sum_list_acc(List, 0, Sum).

sum_list_acc([], Acc, Acc).

sum_list_acc([X|Xs], Acc0, Sum) :-
    Acc1 is Acc0 + X,
    sum_list_acc(Xs, Acc1, Sum).
```

The second version is tail-recursive.

For ordinary code, use library predicates such as:

```prolog
sum_list/2
foldl/4
```

when available.

---

## 34.4 Profiling

Use:

```prolog
?- time(Goal).
```

For detailed profiling in SWI-Prolog:

```prolog
?- profile(Goal).
```

Inspect:

* Number of calls
* Reductions
* Time spent per predicate
* Excessive recursion
* Repeated failure
* Unnecessary nondeterminism

---

# Part XXII: A Modern Prolog Mini-Project

## 35. Constraint-Based Meeting Scheduler

We will build a small scheduler that:

* Represents participants as dicts
* Uses CLP(FD)
* Separates model construction from search
* Exposes a module interface
* Includes unit tests

---

## 35.1 Requirements

A meeting must:

* Start between 9:00 and 17:00.
* Last one hour.
* Start at an integer hour.
* Fit every participant’s available interval.
* Avoid lunch from 12:00 to 13:00.

Example participant:

```prolog
person{
    name: "Sita",
    available_from: 9,
    available_to: 15
}
```

---

## 35.2 Scheduler Module

File: `scheduler.pl`

```prolog
:- module(scheduler, [
    meeting_time/3,
    all_meeting_times/3
]).

:- use_module(library(clpfd)).
:- use_module(library(error)).

%! meeting_time(+Participants:list, +Duration:integer, -Start:integer)
%  is nondet.
%
%  Start is a valid meeting start time for all Participants.

meeting_time(Participants, Duration, Start) :-
    validate_duration(Duration),
    maplist(validate_participant, Participants),
    meeting_model(Participants, Duration, Start),
    labeling([min(Start)], [Start]).

%! all_meeting_times(+Participants:list, +Duration:integer, -Starts:list)
%  is det.

all_meeting_times(Participants, Duration, Starts) :-
    findall(
        Start,
        meeting_time(Participants, Duration, Start),
        Starts
    ).

validate_duration(Duration) :-
    must_be(integer, Duration),
    (
        Duration > 0
    ->
        true
    ;
        domain_error(positive_integer, Duration)
    ).

validate_participant(Participant) :-
    must_be(dict, Participant),
    get_dict(name, Participant, _),
    get_dict(available_from, Participant, From),
    get_dict(available_to, Participant, To),
    must_be(integer, From),
    must_be(integer, To),
    (
        From < To
    ->
        true
    ;
        domain_error(valid_availability_interval, From-To)
    ).

meeting_model(Participants, Duration, Start) :-
    Start in 9..17,
    End #= Start + Duration,
    End #=< 18,
    maplist(available_for(Start, End), Participants),
    outside_lunch(Start, End).

available_for(Start, End, Participant) :-
    get_dict(available_from, Participant, From),
    get_dict(available_to, Participant, To),
    Start #>= From,
    End #=< To.

outside_lunch(Start, End) :-
    End #=< 12 #\/ Start #>= 13.
```

---

## 35.3 Using the Scheduler

```prolog
?- Participants = [
       person{
           name:"Sita",
           available_from:9,
           available_to:16
       },
       person{
           name:"Hari",
           available_from:10,
           available_to:15
       }
   ],
   all_meeting_times(Participants, 1, Starts).

Starts = [10, 11, 13, 14].
```

The lunch interval excludes a meeting starting at 12.

---

## 35.4 Scheduler Tests

File: `test_scheduler.pl`

```prolog
:- begin_tests(scheduler).

:- use_module(scheduler).

sample_participants([
    person{
        name:"Sita",
        available_from:9,
        available_to:16
    },
    person{
        name:"Hari",
        available_from:10,
        available_to:15
    }
]).

test(all_valid_times, true(Times == [10, 11, 13, 14])) :-
    sample_participants(Participants),
    all_meeting_times(Participants, 1, Times).

test(first_solution, true(Start == 10)) :-
    sample_participants(Participants),
    once(meeting_time(Participants, 1, Start)).

test(no_two_hour_slot_at_14, [fail]) :-
    sample_participants(Participants),
    meeting_time(Participants, 2, 14).

test(invalid_duration, [error(domain_error(positive_integer, 0))]) :-
    sample_participants(Participants),
    meeting_time(Participants, 0, _).

:- end_tests(scheduler).
```

Run:

```prolog
?- [test_scheduler].
true.

?- run_tests.
```

---

## 35.5 What Makes This “Modern Prolog”?

The project uses:

* Modules for encapsulation
* Explicit public predicate interfaces
* Dicts for named application data
* CLP(FD) for scheduling constraints
* Reified disjunction through `#\/`
* Input validation
* PlDoc-style documentation
* Automated tests
* Separate modeling and enumeration phases

The logical core remains compact because the program describes valid schedules rather than implementing a manual scheduling algorithm.

---

# Part XXIII: Common Mistakes

## 36. Treating Prolog as an Imperative Language

Imperative mindset:

```text
Set X to 1.
Increment X.
Loop over all employees.
Break when a match is found.
```

Prolog mindset:

```prolog
eligible_employee(Employee) :-
    employee(Employee),
    satisfies_requirements(Employee).
```

Describe the relationship and allow search to find solutions.

---

## 37. Using `=` for Arithmetic

Incorrect:

```prolog
X = 2 + 3.
```

when the intended result is `5`.

Traditional arithmetic:

```prolog
X is 2 + 3.
```

Constraint arithmetic:

```prolog
X #= 2 + 3.
```

---

## 38. Calling `is/2` Too Early

Incorrect for insufficiently instantiated variables:

```prolog
sum(X, Y, Z) :-
    Z is X + Y.
```

This only works when `X` and `Y` are numbers.

More relational:

```prolog
sum(X, Y, Z) :-
    Z #= X + Y.
```

Now multiple modes are possible:

```prolog
?- sum(2, 3, Z).
Z = 5.
```

```prolog
?- sum(X, 3, 5).
X = 2.
```

---

## 39. Using Negation with Unbound Variables

Risky:

```prolog
not_registered(Person) :-
    \+ registered(Person).
```

Better:

```prolog
not_registered(Person) :-
    person(Person),
    \+ registered(Person).
```

Generate or instantiate the domain before applying negation.

---

## 40. Confusing `\=` with `dif/2`

Potentially incorrect:

```prolog
different(X, Y) :-
    X \= Y.
```

Relational version:

```prolog
different(X, Y) :-
    dif(X, Y).
```

---

## 41. Adding Cuts to Hide Design Problems

A cut may appear to fix:

* Duplicate answers
* Poor clause ordering
* Excessive search
* Unexpected backtracking

But it can also hide an incorrect relation.

First investigate:

* Are clauses overlapping unnecessarily?
* Should a constraint be added?
* Should data be normalized?
* Is a predicate intended to be deterministic?
* Would tabling solve repeated recursion?
* Is only the first answer actually required?

---

## 42. Performing Side Effects During Nondeterministic Search

Example:

```prolog
print_person :-
    person(Person),
    writeln(Person).
```

On backtracking, output is not undone.

For controlled output:

```prolog
print_all_people :-
    forall(
        person(Person),
        writeln(Person)
    ).
```

Keep search and side effects separate whenever possible:

```prolog
all_people(People) :-
    findall(Person, person(Person), People).

print_people(People) :-
    maplist(writeln, People).
```

---

# Part XXIV: Prolog Design Guidelines

## 43. Prefer Relations Over One-Way Functions

Less relational:

```prolog
full_name(First, Last, Full) :-
    atomic_list_concat([First, Last], ' ', Full).
```

This may be intended only for constructing `Full`.

A relational design may expose separate operations when parsing and construction have different requirements:

```prolog
construct_full_name(First, Last, Full).
parse_full_name(Full, First, Last).
```

Do not claim unrestricted bidirectionality unless all supported modes are tested.

---

## 44. Separate Pure and Impure Layers

Recommended architecture:

```text
┌──────────────────────────────┐
│ HTTP / CLI / Database / Files│
├──────────────────────────────┤
│ Validation and conversion    │
├──────────────────────────────┤
│ Pure domain relations        │
├──────────────────────────────┤
│ Constraints and inference    │
└──────────────────────────────┘
```

The center of the application should ideally operate on Prolog terms without directly performing:

* Printing
* HTTP responses
* File access
* Database updates
* Global mutation

---

## 45. Make Invalid States Hard to Represent

Instead of loosely related values:

```prolog
schedule(Name, Start, End, Status).
```

use structured terms:

```prolog
schedule{
    participant: Name,
    interval: interval(Start, End),
    status: Status
}
```

Then centralize validation:

```prolog
valid_interval(interval(Start, End)) :-
    must_be(integer, Start),
    must_be(integer, End),
    Start < End.
```

---

## 46. Use Existing Library Predicates

Prefer standard library predicates such as:

```prolog
member/2
append/3
length/2
maplist/2
maplist/3
foldl/4
include/3
exclude/3
partition/4
list_to_set/2
sort/2
keysort/2
group_pairs_by_key/2
```

Reimplement them while learning, but use trusted library versions in production unless specialized behavior is required.

---

## 47. Document Supported Modes

A predicate may be logically meaningful in several modes but operationally terminate in only some of them.

Example:

```prolog
factorial(0, 1).

factorial(N, F) :-
    N #> 0,
    N1 #= N - 1,
    factorial(N1, F1),
    F #= N * F1.
```

This works well for:

```prolog
?- factorial(5, F).
F = 120.
```

But an unconstrained query such as:

```prolog
?- factorial(N, F).
```

attempts an unbounded search.

Document what callers may safely do:

```prolog
%! factorial(+N:nonneg, -F:integer) is det.
```

Relational syntax does not automatically guarantee useful termination in every direction.

---

# Part XXV: Where Prolog Is Particularly Effective

## 48. Suitable Application Areas

Modern Prolog is particularly useful for:

### Knowledge representation

```prolog
eligible(Person, Benefit) :-
    citizen(Person),
    income(Person, Income),
    Income #=< 30000,
    benefit_threshold(Benefit, 30000).
```

### Rule engines

```prolog
risk_level(Customer, high) :-
    overdue_payments(Customer, Count),
    Count #>= 3.
```

### Constraint solving

* Scheduling
* Rostering
* Timetabling
* Allocation
* Configuration
* Puzzles
* Routing

### Parsing and language processing

* DSLs
* Natural language
* Source code
* Configuration formats
* Protocol messages

### Program analysis

* Dependency analysis
* Call graphs
* Static analysis
* Type inference
* Security-policy analysis

### Explainable reasoning

Because conclusions are derived through explicit facts and rules, the system can often expose the proof path that produced an answer.

### Graph reasoning

* Reachability
* Dependency closure
* Hierarchies
* Semantic networks
* Authorization graphs

---

## 49. When Prolog May Not Be the Best Primary Language

Prolog may not be the most practical primary implementation language for:

* Graphics-intensive applications
* Low-level device drivers
* Numerically intensive tensor computation
* Highly conventional CRUD systems with little logical complexity
* Ecosystems where required libraries exist only in another language

A hybrid architecture is often appropriate:

```text
Frontend: JavaScript or TypeScript
API gateway: Python, Java, Go, or Prolog
Reasoning engine: Prolog
Machine learning: Python
Database: PostgreSQL
```

Prolog can serve as the symbolic reasoning or constraint-solving component.

---

# Part XXVI: Practice Exercises

## 50. Beginner Exercises

### Exercise 1: Family Relations

Define:

```prolog
sibling/2
grandparent/2
uncle_or_aunt/2
descendant/2
```

Ensure that a person is not considered their own sibling.

---

### Exercise 2: List Relations

Implement:

```prolog
last_element/2
reverse_list/2
list_prefix/2
list_suffix/2
sublist/2
```

Try to make each predicate usable in more than one mode.

---

### Exercise 3: Classification

Given:

```prolog
score(alice, 82).
score(bob, 67).
score(carol, 45).
```

Define:

```prolog
grade(Student, Grade).
```

using:

* `distinction` for 80 and above
* `pass` for 50–79
* `fail` below 50

---

## 51. Intermediate Exercises

### Exercise 4: Graph Reachability

Create a cyclic graph and implement:

```prolog
reachable/2
```

First test it without tabling, then add:

```prolog
:- table reachable/2.
```

Observe the change in termination behavior.

---

### Exercise 5: DCG Command Parser

Parse commands such as:

```text
move robot to room three
pick up red box
place box on table
```

Produce structures such as:

```prolog
move(robot, room(3))
pick_up(box(red))
place(box, table)
```

---

### Exercise 6: Constraint Scheduling

Schedule four classes across five time slots with these constraints:

* No two classes share a slot.
* AI must occur before Databases.
* Networks cannot use slot 1.
* Programming must use slot 2 or 3.

Use `library(clpfd)`.

---

## 52. Advanced Exercises

### Exercise 7: Authorization Engine

Represent:

* Users
* Roles
* Resources
* Permissions
* Role inheritance
* Explicit denials

Implement:

```prolog
allowed(User, Action, Resource).
explanation(User, Action, Resource, Proof).
```

Use tabling for recursive role inheritance.

---

### Exercise 8: Rule-Based Recommendation API

Build an HTTP endpoint that accepts:

```json
{
  "budget": 1200,
  "use": "development",
  "portable": true
}
```

and returns recommendations derived from Prolog rules.

Separate:

* HTTP handling
* Validation
* Product facts
* Recommendation rules
* Explanation generation

---

### Exercise 9: Mini Expert System

Create a troubleshooting expert system for computer-network problems.

Example rules:

```prolog
diagnosis(no_power) :-
    symptom(computer_will_not_start),
    symptom(no_indicator_lights).

diagnosis(dns_problem) :-
    symptom(internet_connected),
    symptom(websites_not_resolving).
```

Add:

* Interactive questioning
* Explanation generation
* Confidence or priority ordering
* Tests for each diagnosis

---

# Part XXVII: Suggested Learning Path

## 53. Stage 1: Core Foundations

Learn:

* Facts and rules
* Terms
* Unification
* Queries
* Backtracking
* Lists
* Recursion

Build:

* Family knowledge base
* List relations
* Small graph search

---

## 54. Stage 2: Declarative Programming

Learn:

* `dif/2`
* Negation as failure
* Predicate modes
* Determinism
* Goal ordering
* Pure versus impure predicates

Build:

* Authorization rules
* Product recommendation rules
* Eligibility checker

---

## 55. Stage 3: Constraints

Learn:

* CLP(FD)
* Domains
* Reification
* Global constraints
* Labeling strategies
* Optimization

Build:

* N-Queens
* Timetable
* Employee roster
* Resource allocator

---

## 56. Stage 4: Language Processing

Learn:

* Difference lists
* DCGs
* Parse trees
* Tokenization
* Semantic actions
* Bidirectional generation

Build:

* Arithmetic parser
* Command language
* Configuration parser
* Query DSL

---

## 57. Stage 5: Production Engineering

Learn:

* Modules
* Testing
* Documentation
* Error handling
* JSON
* HTTP
* Packages
* Profiling
* Concurrency

Build:

* Tested Prolog library
* CLI application
* REST API
* Symbolic microservice

---

# Part XXVIII: Modern Prolog Checklist

## 58. Code Quality Checklist

Before considering a Prolog module complete, check:

### Logical model

* Are facts and rules clearly separated?
* Does each predicate represent one coherent relation?
* Are structured terms used consistently?
* Are constraints used where they improve generality?

### Modes and termination

* Are intended argument modes documented?
* Does the predicate terminate in those modes?
* Are recursive calls moving toward a base case?
* Could tabling improve cyclic recursion?

### Search

* Are selective goals placed early?
* Are large candidate spaces constrained before labeling?
* Are duplicate answers intentional?
* Are unnecessary choice points removed?

### Purity

* Could `dif/2` replace `\=/2`?
* Is negation called with grounded arguments?
* Are cuts logically safe?
* Can dynamic state be replaced by explicit arguments?

### Architecture

* Is domain logic separated from I/O?
* Are modules exposing minimal interfaces?
* Are SWI-specific extensions isolated when portability matters?
* Are external inputs validated?

### Testing

* Are successful cases tested?
* Are failing cases tested?
* Are multiple-solution predicates tested?
* Are exceptions tested?
* Are constraint boundary cases tested?

### Production

* Are resources protected with `setup_call_cleanup/3`?
* Are debug messages controlled?
* Are package dependencies recorded?
* Has the application been profiled?
* Are all public predicates documented?

---

# Conclusion

Modern Prolog is best understood not merely as an older artificial-intelligence language, but as a contemporary declarative environment for:

* Symbolic reasoning
* Knowledge representation
* Constraint solving
* Recursive inference
* Parsing and generation
* Rule-based systems
* Explainable decision logic

The central shift is from imperative instruction sequences to relations:

```prolog
solution(Input, Output) :-
    constraints(Input, Output),
    valid(Output).
```

A strong modern Prolog program typically combines:

1. A clear logical model
2. Pure relations where practical
3. Constraints instead of premature enumeration
4. Tabling for recursive inference
5. DCGs for sequence processing
6. Modules for encapsulation
7. Tests for supported modes
8. Explicit validation at system boundaries
9. Minimal and controlled side effects
10. Careful attention to termination and search behavior

The most important practical principle is:

> Describe the valid relationships precisely, constrain the search space early, and let Prolog construct the solutions.

