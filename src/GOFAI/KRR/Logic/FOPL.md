# 3.4 Predicate Logic and First-Order Predicate Logic

## 1. Introduction

Propositional logic represents knowledge using complete statements such as:

\\[ P = \text{“Ram is a student.”} \\]

However, propositional logic cannot directly represent:

* Objects and their properties
* Relationships between objects
* Statements involving all objects
* Statements involving some objects
* General rules such as “All humans are mortal”

Predicate logic extends propositional logic by introducing:

* Predicates
* Variables
* Constants
* Functions
* Quantifiers

It provides a more expressive method for representing real-world knowledge.

---

# 2. Predicate Logic

## 2.1 Definition

**Predicate logic** is a formal system in which statements are represented using predicates, objects, variables, functions, and quantifiers.

A predicate expresses a property of an object or a relationship among objects.

### Examples

\\[ Student(Ram) \\]

means:

> Ram is a student.

\\[ Likes(Ram, Music) \\]

means:

> Ram likes music.

\\[ Greater(10,5) \\]

means:

> 10 is greater than 5.

---

## 2.2 Predicate

A **predicate** is a symbolic representation of a property or relation.

Examples:

| Predicate      | Meaning                 |
| -------------- | ----------------------- |
| (Human(x))     | (x) is a human          |
| (Student(x))   | (x) is a student        |
| (Likes(x,y))   | (x) likes (y)           |
| (Parent(x,y))  | (x) is a parent of (y)  |
| (Greater(x,y)) | (x) is greater than (y) |

The number of arguments accepted by a predicate is called its **arity**.

### Predicate arity

| Predicate        | Arity |
| ---------------- | ----: |
| (Human(x))       |     1 |
| (Likes(x,y))     |     2 |
| (Between(x,y,z)) |     3 |

---

# 3. First-Order Predicate Logic

## 3.1 Definition

**First-Order Predicate Logic**, abbreviated as **FOPL** or **FOL**, is a logical representation system in which quantification is performed over individual objects.

FOPL allows us to represent:

* Properties of objects
* Relationships between objects
* General rules
* Existential statements
* Universal statements

### Example

The sentence:

> All humans are mortal.

is represented as:

\\[ \forall x(Human(x)\rightarrow Mortal(x)) \\]

The sentence:

> Some student is intelligent.

is represented as:

\\[ \exists x(Student(x)\land Intelligent(x)) \\]

---

## 3.2 Why Is It Called First-Order Logic?

It is called **first-order** because variables represent individual objects only.

For example:

\\[ \forall x Human(x) \\]

Here, (x) represents an object.

First-order logic generally does not quantify directly over:

* Predicates
* Functions
* Sets
* Relations

Quantification over predicates or relations belongs to **higher-order logic**.

---

# 4. Propositional Logic versus FOPL

| Feature            | Propositional Logic        | First-Order Predicate Logic       |
| ------------------ | -------------------------- | --------------------------------- |
| Basic unit         | Proposition                | Predicate                         |
| Internal structure | Not represented            | Represented                       |
| Objects            | Not explicitly represented | Explicitly represented            |
| Relations          | Difficult to represent     | Directly represented              |
| Variables          | Not available              | Available                         |
| Quantifiers        | Not available              | Available                         |
| Expressiveness     | Limited                    | High                              |
| Example            | (P\rightarrow Q)           | (\forall x(P(x)\rightarrow Q(x))) |

### Example

In propositional logic:

\\[ P = \text{All humans are mortal} \\]

The internal structure is hidden.

In FOPL:

\\[ \forall x(Human(x)\rightarrow Mortal(x)) \\]

The objects, properties, and rule structure are explicitly represented.

---

# 5. Components of FOPL

The major components of FOPL are:

1. Constants
2. Variables
3. Predicates
4. Functions
5. Connectives
6. Quantifiers
7. Equality

---

## 5.1 Constants

A **constant** represents a particular object in the domain.

Examples:

\\[ Ram,\ Nepal,\ Kathmandu,\ 5 \\]

In:

\\[ Student(Ram) \\]

(Ram) is a constant.

Constants usually begin with lowercase letters in logic programming:

```text
ram
nepal
kathmandu
```

---

## 5.2 Variables

A **variable** represents an unspecified object.

Common variable symbols include:

\\[ x,\ y,\ z,\ u,\ v \\]

Example:

\\[ Student(x) \\]

This means that (x) is a student, but the exact identity of (x) is not yet specified.

---

## 5.3 Predicates

Predicates represent properties or relationships.

### Unary predicate

\\[ Student(x) \\]

### Binary predicate

\\[ Teaches(x,y) \\]

### Ternary predicate

\\[ Gives(x,y,z) \\]

which may mean:

> (x) gives (y) to (z).

---

## 5.4 Functions

A **function** maps one or more objects to another object.

Examples:

\\[ FatherOf(x) \\]

\\[ CapitalOf(x) \\]

\\[ Sum(x,y) \\]

Functions return objects, whereas predicates return truth values.

### Example

\\[ Human(FatherOf(Ram)) \\]

Here, (FatherOf(Ram)) refers to a particular person.

---

## 5.5 Logical Connectives

FOPL uses the same logical connectives as propositional logic.

| Symbol            | Name          | Meaning        |
| ----------------- | ------------- | -------------- |
| (\neg)            | Negation      | Not            |
| (\land)           | Conjunction   | And            |
| (\lor)            | Disjunction   | Or             |
| (\rightarrow)     | Implication   | If–then        |
| (\leftrightarrow) | Biconditional | If and only if |

Example:

\\[ Student(x)\land Intelligent(x) \\]

means:

> (x) is a student and (x) is intelligent.

---

## 5.6 Quantifiers

Quantifiers specify how many objects satisfy a predicate.

The two principal quantifiers are:

1. Universal quantifier
2. Existential quantifier

---

## 5.7 Equality

Equality expresses that two terms refer to the same object.

\\[ FatherOf(Ram)=Hari \\]

\\[ x=y \\]

Inequality can be represented as:

\\[ x\neq y \\]

or:

\\[ \neg(x=y) \\]

---

# 6. Syntax of FOPL

## 6.1 Definition

The **syntax** of FOPL specifies the legal symbols and rules used to construct valid expressions.

It answers:

> How can a valid FOPL expression be formed?

---

## 6.2 Terms

A **term** refers to an object.

A term may be:

1. A constant
2. A variable
3. A function applied to terms

### Examples

Constants:

\\[ Ram,\ Nepal \\]

Variables:

\\[ x,\ y \\]

Function terms:

\\[ FatherOf(x) \\]

\\[ CapitalOf(Nepal) \\]

\\[ Add(x,5) \\]

---

## 6.3 Atomic Formula

An **atomic formula** consists of a predicate applied to a list of terms.

\\[ Predicate(term_1,term_2,\ldots,term_n) \\]

Examples:

\\[ Human(Ram) \\]

\\[ Likes(Ram,Mango) \\]

\\[ Parent(FatherOf(Ram),Ram) \\]

Atomic formulas do not contain logical connectives.

---

## 6.4 Well-Formed Formula

A **well-formed formula**, or WFF, is a syntactically correct expression in FOPL.

If (P) and (Q) are formulas, then the following are also formulas:

\\[ \neg P \\]

\\[ P\land Q \\]

\\[ P\lor Q \\]

\\[ P\rightarrow Q \\]

\\[ P\leftrightarrow Q \\]

\\[ \forall xP \\]

\\[ \exists xP \\]

### Example

\\[ \forall x(Student(x)\rightarrow Intelligent(x)) \\]

is a well-formed formula.

---

## 6.5 Sentence

A **sentence** is a well-formed formula with no free variables.

Example:

\\[ \forall x(Human(x)\rightarrow Mortal(x)) \\]

This is a sentence because (x) is bound by (\forall).

By contrast:

\\[ Human(x)\rightarrow Mortal(x) \\]

is not a complete sentence because (x) is free.

---

# 7. Free and Bound Variables

## 7.1 Bound Variable

A variable is **bound** when it occurs within the scope of a corresponding quantifier.

Example:

\\[ \forall x Human(x) \\]

Here, (x) is bound.

---

## 7.2 Free Variable

A variable is **free** when it is not controlled by a quantifier.

Example:

\\[ Human(x)\land Student(y) \\]

Both (x) and (y) are free.

In:

\\[ \forall x(Human(x)\rightarrow Likes(x,y)) \\]

* (x) is bound.
* (y) is free.

---

## 7.3 Scope of a Quantifier

The **scope** of a quantifier is the part of the expression controlled by that quantifier.

Example:

\\[ \forall x(Human(x)\rightarrow Mortal(x)) \\]

The scope of (\forall x) is:

\\[ Human(x)\rightarrow Mortal(x) \\]

---

# 8. Semantics of FOPL

## 8.1 Definition

The **semantics** of FOPL defines the meaning and truth conditions of expressions.

It answers:

> What does an FOPL expression mean, and when is it true?

---

## 8.2 Domain of Discourse

The **domain of discourse** is the collection of objects being discussed.

Examples:

* All human beings
* All integers
* All students in a college
* All cities in Nepal

The truth of an FOPL statement may depend on the selected domain.

### Example

\\[ \forall x(x>0) \\]

This is true if the domain contains only positive integers.

It is false if the domain contains all integers.

---

## 8.3 Interpretation

An **interpretation** assigns meaning to:

* Constants
* Predicates
* Functions

For example, in a domain of people:

* (ram) refers to Ram.
* (Student(x)) is true when (x) is a student.
* (FatherOf(x)) returns the father of (x).

---

## 8.4 Model

A **model** is an interpretation under which a formula is true.

For example, an interpretation is a model of:

\\[ Student(Ram) \\]

when Ram belongs to the set of students.

---

## 8.5 Satisfiable, Valid, and Unsatisfiable

### Satisfiable

A formula is **satisfiable** if it is true under at least one interpretation.

\\[ Student(Ram) \\]

may be satisfiable.

### Valid

A formula is **valid** if it is true under every interpretation.

\\[ \forall x(P(x)\lor\neg P(x)) \\]

is valid.

### Unsatisfiable

A formula is **unsatisfiable** if it is false under every interpretation.

\\[ \exists x(P(x)\land\neg P(x)) \\]

is unsatisfiable.

---

# 9. Quantification

## 9.1 Universal Quantifier

The universal quantifier is represented by:

\\[ \forall \\]

It means:

> For all

or:

> For every

### Example

> All students study.

\\[ \forall x(Student(x)\rightarrow Studies(x)) \\]

The implication is important. It says that every object that is a student studies.

### Incorrect representation

\\[ \forall x(Student(x)\land Studies(x)) \\]

This incorrectly states that every object in the entire domain is both a student and studies.

---

## 9.2 Existential Quantifier

The existential quantifier is represented by:

\\[ \exists \\]

It means:

> There exists

or:

> At least one

### Example

> Some student is intelligent.

\\[ \exists x(Student(x)\land Intelligent(x)) \\]

Conjunction is normally used when translating existential statements involving multiple properties.

---

## 9.3 Common Translation Patterns

### All (A) are (B)

\\[ \forall x(A(x)\rightarrow B(x)) \\]

### No (A) is (B)

\\[ \forall x(A(x)\rightarrow\neg B(x)) \\]

Equivalent form:

\\[ \neg\exists x(A(x)\land B(x)) \\]

### Some (A) is (B)

\\[ \exists x(A(x)\land B(x)) \\]

### Some (A) is not (B)

\\[ \exists x(A(x)\land\neg B(x)) \\]

### Only (A) are (B)

\\[ \forall x(B(x)\rightarrow A(x)) \\]

The sentence “Only students are eligible” means:

\\[ \forall x(Eligible(x)\rightarrow Student(x)) \\]

It does not mean:

\\[ \forall x(Student(x)\rightarrow Eligible(x)) \\]

---

## 9.4 Quantifier Negation

The negation of a universal statement becomes an existential statement:

\\[ \neg\forall xP(x)\equiv\exists x\neg P(x) \\]

The negation of an existential statement becomes a universal statement:

\\[ \neg\exists xP(x)\equiv\forall x\neg P(x) \\]

### Example

\\[ \neg\forall xPassed(x) \\]

means:

\\[ \exists x\neg Passed(x) \\]

That is:

> At least one person did not pass.

---

## 9.5 Order of Quantifiers

The order of quantifiers can change the meaning.

### Statement 1

\\[ \forall x\exists y Loves(x,y) \\]

Meaning:

> Everyone loves someone.

The loved person may be different for each individual.

### Statement 2

\\[ \exists y\forall x Loves(x,y) \\]

Meaning:

> There is one particular person whom everyone loves.

Therefore:

\\[ \forall x\exists yP(x,y) \\]

is generally not equivalent to:

\\[ \exists y\forall xP(x,y) \\]

---

# 10. Translating Natural Language into FOPL

Assume the following predicates:

* (Human(x)): (x) is human
* (Mortal(x)): (x) is mortal
* (Student(x)): (x) is a student
* (Course(y)): (y) is a course
* (Studies(x,y)): (x) studies (y)

---

## Example 1: Every human is mortal

\\[ \forall x(Human(x)\rightarrow Mortal(x)) \\]

---

## Example 2: Some humans are intelligent

\\[ \exists x(Human(x)\land Intelligent(x)) \\]

---

## Example 3: Every student studies at least one course

\\[ \forall x\left(Student(x)\rightarrow
\exists y(Course(y)\land Studies(x,y))\right) \\]

---

## Example 4: There is a course studied by every student

\\[ \exists y\left(Course(y)\land
\forall x(Student(x)\rightarrow Studies(x,y))\right) \\]

---

## Example 5: No student is lazy

\\[ \forall x(Student(x)\rightarrow\neg Lazy(x)) \\]

Equivalent:

\\[ \neg\exists x(Student(x)\land Lazy(x)) \\]

---

## Example 6: Every student who studies AI passes

\\[ \forall x((Student(x)\land StudiesAI(x))\rightarrow Passes(x)) \\]

---

# 11. Horn Clauses

## 11.1 Definition

A **Horn clause** is a clause containing at most one positive literal.

A literal is:

* A positive atomic formula, such as (Human(x))
* A negated atomic formula, such as (\neg Human(x))

### Examples

\\[ \neg Human(x)\lor Mortal(x) \\]

This is a Horn clause because it contains one positive literal, (Mortal(x)).

\\[ \neg Parent(x,y)\lor\neg Parent(y,z)\lor Grandparent(x,z) \\]

This is also a Horn clause.

---

## 11.2 Types of Horn Clauses

### 1. Definite clause

A Horn clause with exactly one positive literal.

\\[ \neg P_1\lor\neg P_2\lor Q \\]

Equivalent implication:

\\[ P_1\land P_2\rightarrow Q \\]

Example:

\\[ Human(x)\rightarrow Mortal(x) \\]

Clause form:

\\[ \neg Human(x)\lor Mortal(x) \\]

---

### 2. Fact

A definite clause with no negative literals.

\\[ Human(Ram) \\]

It can be understood as a rule with an empty body.

---

### 3. Goal clause

A Horn clause with no positive literal.

\\[ \neg P_1\lor\neg P_2 \\]

Equivalent to:

\\[ P_1\land P_2\rightarrow False \\]

Goal clauses are frequently used in theorem proving and logic programming.

---

## 11.3 Horn Clause Representation

The statement:

> If (x) is a parent of (y), and (y) is a parent of (z), then (x) is a grandparent of (z).

can be represented as:

\\[ Parent(x,y)\land Parent(y,z)\rightarrow Grandparent(x,z) \\]

Clause form:

\\[ \neg Parent(x,y)\lor\neg Parent(y,z)\lor Grandparent(x,z) \\]

Logic-programming form:

```prolog
grandparent(X,Z) :-
    parent(X,Y),
    parent(Y,Z).
```

---

## 11.4 Importance of Horn Clauses

Horn clauses are important because:

* They support efficient inference.
* They are used in rule-based systems.
* They form the basis of Prolog.
* They support forward chaining.
* They support backward chaining.
* Resolution on Horn clauses is computationally simpler than unrestricted resolution.

---

# 12. Inference in FOPL

## 12.1 Definition

**Inference** is the process of deriving new logically valid statements from existing facts and rules.

An inference system normally consists of:

* Knowledge base
* Inference rules
* Query or goal
* Inference mechanism

---

## 12.2 Example Knowledge Base

1. All humans are mortal.

\\[ \forall x(Human(x)\rightarrow Mortal(x)) \\]

2. Ram is human.

\\[ Human(Ram) \\]

From these statements, infer:

\\[ Mortal(Ram) \\]

---

# 13. Converting FOPL into Propositional Logic

One way to perform inference in FOPL is to replace quantified variables with constants and generate propositional instances.

This process is called **grounding** or **propositionalization**.

---

## 13.1 Ground Term

A **ground term** contains no variables.

Examples:

\\[ Ram \\]

\\[ FatherOf(Ram) \\]

A ground atomic formula also contains no variables:

\\[ Human(Ram) \\]

---

## 13.2 Universal Instantiation

Universal instantiation allows a universally quantified statement to be applied to any specific object.

From:

\\[ \forall xP(x) \\]

infer:

\\[ P(c) \\]

for any ground term (c).

### Example

Given:

\\[ \forall x(Human(x)\rightarrow Mortal(x)) \\]

We may infer:

\\[ Human(Ram)\rightarrow Mortal(Ram) \\]

We may also infer:

\\[ Human(Sita)\rightarrow Mortal(Sita) \\]

---

## 13.3 Existential Instantiation

Existential instantiation replaces an existentially quantified variable with a new constant that has not been used previously.

From:

\\[ \exists xP(x) \\]

infer:

\\[ P(k) \\]

where (k) is a new constant called a **Skolem constant**.

### Example

Given:

\\[ \exists x(Student(x)\land Intelligent(x)) \\]

introduce a new constant (k):

\\[ Student(k)\land Intelligent(k) \\]

We cannot automatically replace (x) with an existing constant such as Ram because the existential statement does not specify that Ram is the required object.

---

## 13.4 Example: Conversion into PL

Given:

\\[ \forall x(Student(x)\rightarrow Passed(x)) \\]

Suppose the domain contains only:

\\[ Ram,\ Sita \\]

The formula can be expanded into:

\\[ (Student(Ram)\rightarrow Passed(Ram))
\land
(Student(Sita)\rightarrow Passed(Sita)) \\]

Each grounded predicate can be treated as a propositional symbol:

\\[ S_R\rightarrow P_R \\]

\\[ S_S\rightarrow P_S \\]

---

## 13.5 Limitations of Propositionalization

Converting FOPL into propositional logic may be impractical because:

* The domain may be very large.
* The domain may be infinite.
* Function symbols may generate infinitely many ground terms.
* A large number of irrelevant instances may be generated.
* The internal generality of predicates is lost.

Therefore, direct FOPL inference methods such as unification and lifted resolution are preferred.

---

# 14. Rules of Inference in FOPL

## 14.1 Universal Instantiation

\\[ \frac{\forall xP(x)}{P(c)} \\]

Example:

\\[ \frac{\forall x(Human(x)\rightarrow Mortal(x))}
{Human(Ram)\rightarrow Mortal(Ram)} \\]

---

## 14.2 Existential Instantiation

\\[ \frac{\exists xP(x)}{P(k)} \\]

where (k) is a new constant.

---

## 14.3 Universal Generalization

If (P(x)) has been proved for an arbitrary object (x), infer:

\\[ \forall xP(x) \\]

Symbolically:

\\[ \frac{P(x)}{\forall xP(x)} \\]

This rule must be applied carefully. The object must be arbitrary and must not depend on special assumptions.

---

## 14.4 Existential Generalization

From a statement about a specific object, infer that at least one such object exists.

\\[ \frac{P(c)}{\exists xP(x)} \\]

Example:

\\[ Student(Ram) \\]

Therefore:

\\[ \exists xStudent(x) \\]

---

## 14.5 Generalized Modus Ponens

Generalized Modus Ponens extends propositional modus ponens to predicates containing variables.

Given:

\\[ P_1,\ P_2,\ldots,P_n \\]

and:

\\[ P_1'\land P_2'\land\cdots\land P_n'\rightarrow Q \\]

If there is a substitution (\theta) such that:

\\[ P_i\theta=P_i'\theta \\]

then infer:

\\[ Q\theta \\]

### Example

Facts:

\\[ Human(Ram) \\]

Rule:

\\[ Human(x)\rightarrow Mortal(x) \\]

Substitution:

\\[ \theta={x/Ram} \\]

Conclusion:

\\[ Mortal(Ram) \\]

---

## 14.6 Generalized Modus Tollens

Given:

\\[ P(x)\rightarrow Q(x) \\]

and:

\\[ \neg Q(a) \\]

infer:

\\[ \neg P(a) \\]

provided the necessary substitution is valid.

---

# 15. Substitution

## 15.1 Definition

A **substitution** is a mapping from variables to terms.

Example:

\\[ \theta={x/Ram,\ y/Sita} \\]

Applying (\theta) to:

\\[ Likes(x,y) \\]

produces:

\\[ Likes(Ram,Sita) \\]

---

## 15.2 Notation

The substitution:

\\[ {x/Ram} \\]

means:

> Replace every relevant occurrence of (x) with (Ram).

For:

\\[ Parent(x,FatherOf(x)) \\]

applying:

\\[ \theta={x/Ram} \\]

gives:

\\[ Parent(Ram,FatherOf(Ram)) \\]

---

# 16. Unification

## 16.1 Definition

**Unification** is the process of finding a substitution that makes two logical expressions identical.

### Example

Unify:

\\[ Likes(x,Mango) \\]

and:

\\[ Likes(Ram,y) \\]

A unifier is:

\\[ \theta={x/Ram,\ y/Mango} \\]

After substitution, both become:

\\[ Likes(Ram,Mango) \\]

---

## 16.2 Unifier

A substitution (\theta) is a **unifier** of expressions (E_1) and (E_2) if:

\\[ E_1\theta=E_2\theta \\]

---

## 16.3 Most General Unifier

A **Most General Unifier**, or **MGU**, is a unifier that makes the fewest commitments.

### Example

Unify:

\\[ P(x) \\]

and:

\\[ P(y) \\]

Possible unifier:

\\[ {x/Ram,\ y/Ram} \\]

But the MGU is:

\\[ {x/y} \\]

The MGU is more general because it does not unnecessarily select a particular constant.

---

## 16.4 Examples of Unification

### Example 1

Unify:

\\[ Knows(x,Ram) \\]

and:

\\[ Knows(Sita,y) \\]

MGU:

\\[ {x/Sita,\ y/Ram} \\]

---

### Example 2

Unify:

\\[ Parent(x,FatherOf(x)) \\]

and:

\\[ Parent(Ram,y) \\]

MGU:

\\[ {x/Ram,\ y/FatherOf(Ram)} \\]

---

### Example 3: Failure due to different predicates

\\[ Likes(x,y) \\]

and:

\\[ Hates(x,y) \\]

These cannot be unified because the predicate names differ.

---

### Example 4: Failure due to different constants

\\[ Student(Ram) \\]

and:

\\[ Student(Sita) \\]

These cannot be unified if (Ram) and (Sita) are distinct constants.

---

### Example 5: Failure due to arity

\\[ P(x) \\]

and:

\\[ P(x,y) \\]

These cannot be unified because the predicates have different arities.

---

## 16.5 Occurs Check

The **occurs check** prevents a variable from being replaced by a term containing the same variable.

Attempt to unify:

\\[ x \\]

with:

\\[ FatherOf(x) \\]

would require:

\\[ x=FatherOf(x) \\]

This creates an infinite self-reference:

\\[ x=FatherOf(FatherOf(FatherOf(\cdots))) \\]

Therefore, unification fails.

---

## 16.6 Basic Unification Algorithm

To unify expressions (E_1) and (E_2):

1. If both expressions are identical, return the empty substitution.
2. If one expression is a variable, substitute it with the other expression, subject to the occurs check.
3. If both are constants:

   * Succeed if they are identical.
   * Fail if they are different.
4. If both are compound expressions:

   * Check that predicate or function names match.
   * Check that arities match.
   * Recursively unify corresponding arguments.
5. Combine the substitutions consistently.
6. Fail if conflicting substitutions are required.

---

## 16.7 Unification Pseudocode

```text
UNIFY(x, y, substitution):

    if substitution is failure:
        return failure

    if x = y:
        return substitution

    if x is a variable:
        return UNIFY-VARIABLE(x, y, substitution)

    if y is a variable:
        return UNIFY-VARIABLE(y, x, substitution)

    if x and y are compound expressions:
        substitution =
            UNIFY(operator(x), operator(y), substitution)

        return UNIFY(arguments(x),
                     arguments(y),
                     substitution)

    return failure
```

---

# 17. Lifting

## 17.1 Definition

**Lifting** is the process of performing inference directly with variables rather than generating all possible ground instances.

A lifted inference represents many propositional inferences with one first-order inference.

---

## 17.2 Example

Suppose:

\\[ \forall x(Human(x)\rightarrow Mortal(x)) \\]

and:

\\[ Human(Ram) \\]

A ground method first creates:

\\[ Human(Ram)\rightarrow Mortal(Ram) \\]

Then applies propositional modus ponens.

A lifted method directly unifies:

\\[ Human(x) \\]

with:

\\[ Human(Ram) \\]

using:

\\[ \theta={x/Ram} \\]

and concludes:

\\[ Mortal(Ram) \\]

---

## 17.3 Lifting Theorem

The **lifting theorem** states that if a conclusion can be obtained through propositional resolution on ground instances, then a corresponding first-order resolution proof can be obtained using unification.

The theorem establishes a connection between:

* Ground propositional resolution
* First-order resolution

### Importance

Lifting:

* Avoids unnecessary grounding.
* Reduces the search space.
* Preserves generality.
* Supports efficient theorem proving.
* Enables FOPL resolution.

---

# 18. Conjunctive Normal Form for FOPL

## 18.1 Definition

A formula is in **Conjunctive Normal Form**, or CNF, when it is a conjunction of clauses, where each clause is a disjunction of literals.

General structure:

\\[ C_1\land C_2\land\cdots\land C_n \\]

where each (C_i) is a clause.

Example:

\\[ (\neg P(x)\lor Q(x))\land(R(x)\lor S(x)) \\]

---

# 19. Steps for Converting FOPL into CNF

The standard conversion procedure is:

1. Eliminate biconditionals.
2. Eliminate implications.
3. Move negations inward.
4. Standardize variables apart.
5. Move quantifiers to the front if required.
6. Eliminate existential quantifiers using Skolemization.
7. Drop universal quantifiers.
8. Distribute disjunction over conjunction.
9. Simplify and separate clauses.

---

## 19.1 Step 1: Eliminate Biconditionals

Replace:

\\[ P\leftrightarrow Q \\]

with:

\\[ (P\rightarrow Q)\land(Q\rightarrow P) \\]

---

## 19.2 Step 2: Eliminate Implications

Replace:

\\[ P\rightarrow Q \\]

with:

\\[ \neg P\lor Q \\]

### Example

\\[ \forall x(Human(x)\rightarrow Mortal(x)) \\]

becomes:

\\[ \forall x(\neg Human(x)\lor Mortal(x)) \\]

---

## 19.3 Step 3: Move Negations Inward

Use:

\\[ \neg(P\land Q)\equiv\neg P\lor\neg Q \\]

\\[ \neg(P\lor Q)\equiv\neg P\land\neg Q \\]

\\[ \neg\forall xP(x)\equiv\exists x\neg P(x) \\]

\\[ \neg\exists xP(x)\equiv\forall x\neg P(x) \\]

\\[ \neg\neg P\equiv P \\]

Negation should finally apply only to atomic formulas.

---

## 19.4 Step 4: Standardize Variables Apart

Different quantifiers should use different variable names.

Example:

\\[ \forall xP(x)\lor\exists xQ(x) \\]

should be rewritten as:

\\[ \forall xP(x)\lor\exists yQ(y) \\]

This avoids accidental interaction between unrelated variables.

---

## 19.5 Step 5: Skolemization

Skolemization removes existential quantifiers.

### Case 1: No preceding universal quantifier

\\[ \exists xP(x) \\]

becomes:

\\[ P(k) \\]

where (k) is a new Skolem constant.

---

### Case 2: Existential variable depends on universal variable

\\[ \forall x\exists yLoves(x,y) \\]

becomes:

\\[ \forall xLoves(x,f(x)) \\]

where (f) is a new Skolem function.

The value of (y) may depend on (x), so a function is required.

---

### Case 3: Multiple preceding universal variables

\\[ \forall x\forall z\exists yP(x,y,z) \\]

becomes:

\\[ \forall x\forall zP(x,f(x,z),z) \\]

---

## 19.6 Step 6: Drop Universal Quantifiers

After Skolemization, all remaining variables are assumed to be universally quantified.

Thus:

\\[ \forall x(\neg Human(x)\lor Mortal(x)) \\]

is written as:

\\[ \neg Human(x)\lor Mortal(x) \\]

---

## 19.7 Step 7: Distribute OR over AND

Use:

\\[ P\lor(Q\land R) \\]

equivalent to:

\\[ (P\lor Q)\land(P\lor R) \\]

---

## 19.8 Step 8: Separate Clauses

The formula:

\\[ (P\lor Q)\land(\neg R\lor S) \\]

produces two clauses:

\\[ {P,Q} \\]

\\[ {\neg R,S} \\]

---

# 20. Worked CNF Conversion Examples

## Example 1

Convert:

\\[ \forall x(Human(x)\rightarrow Mortal(x)) \\]

### Eliminate implication

\\[ \forall x(\neg Human(x)\lor Mortal(x)) \\]

### Drop universal quantifier

\\[ \neg Human(x)\lor Mortal(x) \\]

Clause:

\\[ {\neg Human(x),Mortal(x)} \\]

---

## Example 2

Convert:

\\[ \exists x(Student(x)\land Intelligent(x)) \\]

### Skolemize

Introduce Skolem constant (a):

\\[ Student(a)\land Intelligent(a) \\]

Clauses:

\\[ {Student(a)} \\]

\\[ {Intelligent(a)} \\]

---

## Example 3

Convert:

\\[ \forall x(Student(x)\rightarrow\exists y(Course(y)\land Studies(x,y))) \\]

### Eliminate implication

\\[ \forall x(\neg Student(x)\lor
\exists y(Course(y)\land Studies(x,y))) \\]

### Move existential dependency

Because (y) depends on (x), replace (y) with (f(x)):

\\[ \forall x(\neg Student(x)\lor
(Course(f(x))\land Studies(x,f(x)))) \\]

### Distribute OR over AND

\\[ \forall x[
(\neg Student(x)\lor Course(f(x)))
\land
(\neg Student(x)\lor Studies(x,f(x))) \\]
]

### Drop universal quantifier

Clauses:

\\[ \neg Student(x)\lor Course(f(x)) \\]

\\[ \neg Student(x)\lor Studies(x,f(x)) \\]

---

## Example 4

Convert:

\\[ \neg\exists x(Human(x)\land Mortal(x)) \\]

### Move negation inward

\\[ \forall x\neg(Human(x)\land Mortal(x)) \\]

Apply De Morgan’s law:

\\[ \forall x(\neg Human(x)\lor\neg Mortal(x)) \\]

Drop universal quantifier:

\\[ \neg Human(x)\lor\neg Mortal(x) \\]

---

## Example 5

Convert:

\\[ \forall x(P(x)\rightarrow(Q(x)\land R(x))) \\]

Eliminate implication:

\\[ \forall x(\neg P(x)\lor(Q(x)\land R(x))) \\]

Distribute:

\\[ \forall x[
(\neg P(x)\lor Q(x))
\land
(\neg P(x)\lor R(x)) \\]
]

Clauses:

\\[ \neg P(x)\lor Q(x) \\]

\\[ \neg P(x)\lor R(x) \\]

---

# 21. Resolution in FOPL

## 21.1 Definition

**Resolution** is a single inference rule used to derive new clauses by eliminating complementary literals.

In FOPL, complementary literals may need to be unified before they can be eliminated.

---

## 21.2 Propositional Resolution

Given:

\\[ P\lor Q \\]

and:

\\[ \neg P\lor R \\]

resolve on (P):

\\[ Q\lor R \\]

---

## 21.3 First-Order Resolution Rule

Given:

\\[ L_1\lor C_1 \\]

and:

\\[ \neg L_2\lor C_2 \\]

If (L_1) and (L_2) have an MGU (\theta), infer:

\\[ (C_1\lor C_2)\theta \\]

---

## 21.4 Example of FOPL Resolution

Clauses:

\\[ \neg Human(x)\lor Mortal(x) \\]

\\[ Human(Ram) \\]

Complementary literals:

\\[ Human(x) \\]

and:

\\[ Human(Ram) \\]

MGU:

\\[ \theta={x/Ram} \\]

Resolvent:

\\[ Mortal(Ram) \\]

---

## 21.5 Another Example

Clauses:

\\[ \neg Parent(x,y)\lor Ancestor(x,y) \\]

\\[ Parent(Ram,Sita) \\]

Unifier:

\\[ \theta={x/Ram,\ y/Sita} \\]

Resolvent:

\\[ Ancestor(Ram,Sita) \\]

---

## 21.6 Standardizing Variables Apart Before Resolution

Suppose the clauses are:

\\[ P(x)\lor Q(x) \\]

\\[ \neg P(x)\lor R(x) \\]

The two occurrences of (x) may have come from independent quantified statements. Therefore, rename one variable:

\\[ P(x)\lor Q(x) \\]

\\[ \neg P(y)\lor R(y) \\]

Then unify:

\\[ P(x) \\]

with:

\\[ P(y) \\]

using:

\\[ {x/y} \\]

---

# 22. Factoring

## 22.1 Definition

**Factoring** removes redundant literals within the same clause by unifying them.

Example:

\\[ P(x)\lor P(Ram) \\]

The literals unify with:

\\[ \theta={x/Ram} \\]

The factor is:

\\[ P(Ram) \\]

Factoring can simplify clauses and support completeness in first-order resolution.

---

# 23. Resolution Refutation System

## 23.1 Definition

A **Resolution Refutation System**, or **RRS**, proves a goal by showing that the negation of the goal is inconsistent with the knowledge base.

The central idea is:

\\[ KB\models G \\]

if and only if:

\\[ KB\land\neg G \\]

is unsatisfiable.

Resolution derives the empty clause:

\\[ \Box \\]

The empty clause represents contradiction or falsehood.

---

## 23.2 Resolution Refutation Procedure

To prove a query (G):

1. Write all knowledge-base statements in FOPL.
2. Negate the query.
3. Add the negated query to the knowledge base.
4. Convert every statement into clause form.
5. Standardize variables apart.
6. Apply unification where necessary.
7. Apply the resolution rule repeatedly.
8. Derive the empty clause.
9. Conclude that the original query is true.

---

# 24. Worked Resolution Refutation Example

## Problem

Given:

1. All humans are mortal.
2. Socrates is human.

Prove:

> Socrates is mortal.

---

## Step 1: Represent in FOPL

\\[ \forall x(Human(x)\rightarrow Mortal(x)) \\]

\\[ Human(Socrates) \\]

Goal:

\\[ Mortal(Socrates) \\]

---

## Step 2: Negate the Goal

\\[ \neg Mortal(Socrates) \\]

---

## Step 3: Convert to Clauses

From:

\\[ \forall x(Human(x)\rightarrow Mortal(x)) \\]

we get:

\\[ C_1:\neg Human(x)\lor Mortal(x) \\]

Fact:

\\[ C_2:Human(Socrates) \\]

Negated goal:

\\[ C_3:\neg Mortal(Socrates) \\]

---

## Step 4: Resolve (C_1) and (C_2)

Unify:

\\[ Human(x) \\]

with:

\\[ Human(Socrates) \\]

Substitution:

\\[ \theta={x/Socrates} \\]

Resolvent:

\\[ C_4:Mortal(Socrates) \\]

---

## Step 5: Resolve (C_4) and (C_3)

\\[ Mortal(Socrates) \\]

\\[ \neg Mortal(Socrates) \\]

Resolvent:

\\[ \Box \\]

The empty clause has been derived.

Therefore:

\\[ KB\models Mortal(Socrates) \\]

Hence, Socrates is mortal.

---

# 25. Resolution Refutation with Multiple Rules

## Problem

Given:

1. Every student studies.
2. Everyone who studies passes.
3. Ram is a student.

Prove:

> Ram passes.

---

## Step 1: FOPL Representation

\\[ \forall x(Student(x)\rightarrow Studies(x)) \\]

\\[ \forall x(Studies(x)\rightarrow Passes(x)) \\]

\\[ Student(Ram) \\]

Goal:

\\[ Passes(Ram) \\]

---

## Step 2: Convert to Clauses

\\[ C_1:\neg Student(x)\lor Studies(x) \\]

\\[ C_2:\neg Studies(y)\lor Passes(y) \\]

\\[ C_3:Student(Ram) \\]

Negated goal:

\\[ C_4:\neg Passes(Ram) \\]

---

## Step 3: Resolve (C_1) and (C_3)

Substitution:

\\[ {x/Ram} \\]

Resolvent:

\\[ C_5:Studies(Ram) \\]

---

## Step 4: Resolve (C_2) and (C_5)

Substitution:

\\[ {y/Ram} \\]

Resolvent:

\\[ C_6:Passes(Ram) \\]

---

## Step 5: Resolve with Negated Goal

Resolve:

\\[ Passes(Ram) \\]

and:

\\[ \neg Passes(Ram) \\]

Result:

\\[ \Box \\]

Therefore:

\\[ KB\models Passes(Ram) \\]

---

# 26. Resolution Example with Binary Predicates

## Problem

Given:

1. Every parent is an ancestor.
2. Ram is the parent of Sita.

Prove:

> Ram is an ancestor of Sita.

---

## FOPL Representation

\\[ \forall x\forall y(Parent(x,y)\rightarrow Ancestor(x,y)) \\]

\\[ Parent(Ram,Sita) \\]

Goal:

\\[ Ancestor(Ram,Sita) \\]

---

## Clause Form

\\[ C_1:\neg Parent(x,y)\lor Ancestor(x,y) \\]

\\[ C_2:Parent(Ram,Sita) \\]

Negated goal:

\\[ C_3:\neg Ancestor(Ram,Sita) \\]

---

## Resolution

Resolve (C_1) and (C_2) using:

\\[ \theta={x/Ram,\ y/Sita} \\]

Obtain:

\\[ C_4:Ancestor(Ram,Sita) \\]

Resolve (C_4) with (C_3):

\\[ \Box \\]

Therefore, Ram is an ancestor of Sita.

---

# 27. Resolution Algorithm for FOPL

```text
FOL-RESOLUTION(KB, Goal):

    1. Add the negation of Goal to KB.

    2. Convert all formulas in KB into clause form:
       a. Eliminate biconditionals.
       b. Eliminate implications.
       c. Move negations inward.
       d. Standardize variables.
       e. Skolemize existential variables.
       f. Drop universal quantifiers.
       g. Distribute OR over AND.
       h. Separate clauses.

    3. Repeat:
       a. Select two clauses.
       b. Find complementary literals.
       c. Compute their most general unifier.
       d. Generate the resolvent.
       e. Apply factoring if needed.
       f. Add the resolvent to the clause set.

    4. If the empty clause is derived:
           return TRUE

    5. If no new clauses can be generated:
           return FAILURE
```

---

# 28. Soundness and Completeness

## 28.1 Soundness

An inference method is **sound** if it derives only conclusions that logically follow from the knowledge base.

If:

\\[ KB\vdash G \\]

then:

\\[ KB\models G \\]

Resolution is sound.

---

## 28.2 Completeness

An inference method is **complete** if it can derive every conclusion that logically follows from the knowledge base.

For first-order logic, resolution is **refutation-complete**.

This means that if:

\\[ KB\land\neg G \\]

is unsatisfiable, resolution can, in principle, derive the empty clause.

However, first-order resolution may not terminate when the target conclusion does not follow.

---

# 29. Challenges of FOPL Resolution

FOPL resolution faces several practical difficulties:

* The search space can be extremely large.
* Many irrelevant clauses may be generated.
* Function symbols may generate infinitely many terms.
* Selection of clauses affects efficiency.
* Incorrect standardization causes variable conflicts.
* Skolemization must preserve dependencies.
* Unification can fail due to conflicting substitutions.
* Resolution may continue indefinitely when no proof exists.

---

# 30. Strategies for Improving Resolution

Common resolution strategies include:

## 30.1 Unit Preference

Prefer clauses containing a single literal.

Unit clauses frequently produce shorter resolvents.

---

## 30.2 Set of Support

Select at least one parent clause from a designated set, normally containing the negated query.

This focuses the proof on the goal.

---

## 30.3 Input Resolution

At least one parent clause must be an original input clause.

---

## 30.4 Subsumption

Remove a clause if it is logically covered by a more general clause.

For example:

\\[ P(x) \\]

subsumes:

\\[ P(Ram)\lor Q(Sita) \\]

under a suitable interpretation of clause redundancy.

---

## 30.5 Tautology Elimination

Remove clauses that are always true.

Example:

\\[ P(x)\lor\neg P(x)\lor Q(x) \\]

Such clauses do not help derive a contradiction.

---

# 31. Important Differences

## 31.1 Universal versus Existential Instantiation

| Universal Instantiation                | Existential Instantiation            |
| -------------------------------------- | ------------------------------------ |
| Applies to (\forall)                   | Applies to (\exists)                 |
| Can use any ground term                | Must use a new symbol                |
| May generate many instances            | Introduces a witness                 |
| Example: (P(Ram)) from (\forall xP(x)) | Example: (P(k)) from (\exists xP(x)) |

---

## 31.2 Constant versus Variable

| Constant                       | Variable                            |
| ------------------------------ | ----------------------------------- |
| Represents a particular object | Represents an unspecified object    |
| Example: (Ram)                 | Example: (x)                        |
| Fixed interpretation           | Value may change under substitution |

---

## 31.3 Predicate versus Function

| Predicate              | Function           |
| ---------------------- | ------------------ |
| Produces true or false | Produces an object |
| Used as a formula      | Used as a term     |
| (Student(Ram))         | (FatherOf(Ram))    |

---

## 31.4 Ground Resolution versus Lifted Resolution

| Ground Resolution                | Lifted Resolution                     |
| -------------------------------- | ------------------------------------- |
| Uses variable-free formulas      | Uses formulas containing variables    |
| Requires propositionalization    | Uses unification                      |
| May produce many instances       | One step may represent many instances |
| Less efficient for large domains | Usually more efficient                |

---

# 32. Common Examination Mistakes

## Mistake 1: Using conjunction in universal statements

Incorrect:

\\[ \forall x(Student(x)\land Intelligent(x)) \\]

for “All students are intelligent.”

Correct:

\\[ \forall x(Student(x)\rightarrow Intelligent(x)) \\]

---

## Mistake 2: Using implication in existential statements

Incorrect:

\\[ \exists x(Student(x)\rightarrow Intelligent(x)) \\]

This formula may be true merely because a non-student exists.

Correct:

\\[ \exists x(Student(x)\land Intelligent(x)) \\]

---

## Mistake 3: Reversing “only”

“Only students are eligible” means:

\\[ \forall x(Eligible(x)\rightarrow Student(x)) \\]

---

## Mistake 4: Ignoring quantifier order

\\[ \forall x\exists yP(x,y) \\]

and:

\\[ \exists y\forall xP(x,y) \\]

do not generally have the same meaning.

---

## Mistake 5: Reusing Skolem constants

Each independent existential statement should normally receive a fresh Skolem symbol.

---

## Mistake 6: Using a Skolem constant when a function is required

For:

\\[ \forall x\exists yP(x,y) \\]

(y) may depend on (x). Therefore, use:

\\[ P(x,f(x)) \\]

not:

\\[ P(x,k) \\]

---

## Mistake 7: Resolving non-complementary literals

Resolution requires one positive and one negative literal after unification.

---

## Mistake 8: Ignoring the occurs check

The substitution:

\\[ {x/f(x)} \\]

is invalid in standard first-order unification.

---

## Mistake 9: Failing to negate the query in RRS

Resolution refutation proves a conclusion by adding its negation.

---

## Mistake 10: Stopping before deriving the empty clause

A successful refutation proof must end with:

\\[ \Box \\]

---

# 33. Exam-Focused Summary

## Predicate Logic

Represents objects, properties, and relations using predicates.

## FOPL

Allows variables and quantification over individual objects.

## Syntax

Defines legal terms, atomic formulas, connectives, quantifiers, and well-formed formulas.

## Semantics

Defines domains, interpretations, models, and truth conditions.

## Universal Quantifier

\\[ \forall xP(x) \\]

means (P) holds for every object.

## Existential Quantifier

\\[ \exists xP(x) \\]

means (P) holds for at least one object.

## Horn Clause

A clause with at most one positive literal.

## Universal Instantiation

\\[ \forall xP(x)\Rightarrow P(c) \\]

## Existential Instantiation

\\[ \exists xP(x)\Rightarrow P(k) \\]

where (k) is new.

## Unification

Finds a substitution that makes two expressions identical.

## MGU

The least restrictive unifier.

## Lifting

Performs inference directly with variables rather than all ground instances.

## FOPL CNF

Requires implication elimination, negation movement, variable standardization, Skolemization, distribution, and clause separation.

## Resolution

Combines clauses by eliminating complementary unifiable literals.

## Resolution Refutation

Negates the goal and derives the empty clause.

---

# 34. Practice Questions

## Part A: Very Short-Answer Questions

1. Define predicate logic.
2. What is FOPL?
3. What is a predicate?
4. Define the arity of a predicate.
5. What is a term?
6. What is an atomic formula?
7. Define a bound variable.
8. Define a free variable.
9. What is a domain of discourse?
10. What is an interpretation?
11. What is a model?
12. Define a universal quantifier.
13. Define an existential quantifier.
14. What is a ground term?
15. What is a Horn clause?
16. Define a definite clause.
17. What is a goal clause?
18. Define unification.
19. What is an MGU?
20. What is the occurs check?
21. Define lifting.
22. What is Skolemization?
23. What is a Skolem constant?
24. What is a Skolem function?
25. What does the empty clause represent?
26. What is resolution refutation?
27. State the lifting theorem.
28. What is factoring?
29. What is universal instantiation?
30. What is existential instantiation?

---

# 35. Practice: Translate into FOPL

Use suitable predicates to represent the following statements.

1. All birds can fly.
2. Some birds cannot fly.
3. Every student reads a book.
4. Some student reads every book.
5. No teacher is lazy.
6. Every doctor treats some patient.
7. There is a doctor who treats every patient.
8. Everyone loves someone.
9. Someone is loved by everyone.
10. Every person has a mother.
11. Only registered students can enter the examination.
12. All intelligent students pass.
13. Some students are neither intelligent nor hardworking.
14. Every person who exercises is healthy.
15. No healthy person is permanently inactive.

---

# 36. Suggested Answers: Translation

## 1. All birds can fly

\\[ \forall x(Bird(x)\rightarrow CanFly(x)) \\]

## 2. Some birds cannot fly

\\[ \exists x(Bird(x)\land\neg CanFly(x)) \\]

## 3. Every student reads a book

\\[ \forall x\left(Student(x)\rightarrow
\exists y(Book(y)\land Reads(x,y))\right) \\]

## 4. Some student reads every book

\\[ \exists x\left(Student(x)\land
\forall y(Book(y)\rightarrow Reads(x,y))\right) \\]

## 5. No teacher is lazy

\\[ \forall x(Teacher(x)\rightarrow\neg Lazy(x)) \\]

## 6. Every doctor treats some patient

\\[ \forall x\left(Doctor(x)\rightarrow
\exists y(Patient(y)\land Treats(x,y))\right) \\]

## 7. There is a doctor who treats every patient

\\[ \exists x\left(Doctor(x)\land
\forall y(Patient(y)\rightarrow Treats(x,y))\right) \\]

## 8. Everyone loves someone

\\[ \forall x\exists yLoves(x,y) \\]

## 9. Someone is loved by everyone

\\[ \exists y\forall xLoves(x,y) \\]

## 10. Every person has a mother

\\[ \forall x(Person(x)\rightarrow
\exists y(Mother(y,x))) \\]

## 11. Only registered students can enter the examination

\\[ \forall x(CanEnterExam(x)\rightarrow RegisteredStudent(x)) \\]

## 12. All intelligent students pass

\\[ \forall x((Student(x)\land Intelligent(x))\rightarrow Passes(x)) \\]

## 13. Some students are neither intelligent nor hardworking

\\[ \exists x(Student(x)\land
\neg Intelligent(x)\land
\neg Hardworking(x)) \\]

## 14. Every person who exercises is healthy

\\[ \forall x((Person(x)\land Exercises(x))\rightarrow Healthy(x)) \\]

## 15. No healthy person is permanently inactive

\\[ \forall x(Healthy(x)\rightarrow\neg PermanentlyInactive(x)) \\]

---

# 37. Practice: Identify Free and Bound Variables

For each formula, identify the free and bound variables.

1. (\forall xP(x,y))
2. (\exists y(P(x,y)\land Q(y,z)))
3. (\forall x\exists yR(x,y))
4. (P(x)\lor\forall yQ(x,y))
5. (\exists xP(x)\land Q(x))

## Answers

1. Bound: (x); free: (y)
2. Bound: (y); free: (x,z)
3. Bound: (x,y); free: none
4. Bound: (y); free: (x)
5. The (x) inside (P(x)) is bound, but the (x) inside (Q(x)) is free if the scope is only (\exists xP(x)).

---

# 38. Practice: Unification

Find the MGU or state why unification fails.

1. (P(x)) and (P(Ram))
2. (Likes(x,Mango)) and (Likes(Sita,y))
3. (Parent(x,FatherOf(x))) and (Parent(Ram,y))
4. (P(x,x)) and (P(Ram,Sita))
5. (Knows(x,f(y))) and (Knows(g(z),f(Ram)))
6. (Student(Ram)) and (Student(Sita))
7. (P(x)) and (Q(x))
8. (P(x,f(x))) and (P(y,y))
9. (R(x,y,y)) and (R(a,b,z))
10. (Owns(x,Car(x))) and (Owns(Ram,y))

---

# 39. Suggested Answers: Unification

## 1

\\[ {x/Ram} \\]

## 2

\\[ {x/Sita,\ y/Mango} \\]

## 3

\\[ {x/Ram,\ y/FatherOf(Ram)} \\]

## 4

Unification fails because (x) would need to equal both (Ram) and (Sita).

## 5

\\[ {x/g(z),\ y/Ram} \\]

## 6

Fails because (Ram) and (Sita) are different constants.

## 7

Fails because the predicate names differ.

## 8

Unification would eventually require a variable to contain itself. It fails by the occurs check.

## 9

\\[ {x/a,\ y/b,\ z/b} \\]

## 10

\\[ {x/Ram,\ y/Car(Ram)} \\]

---

# 40. Practice: Convert into CNF

Convert the following formulas into clause form.

1. (\forall x(P(x)\rightarrow Q(x)))
2. (\exists x(P(x)\land Q(x)))
3. (\forall x(P(x)\rightarrow(Q(x)\land R(x))))
4. (\neg\exists x(P(x)\lor Q(x)))
5. (\forall x\exists y(P(x)\rightarrow R(x,y)))
6. (\exists x\forall y(P(x,y)\rightarrow Q(y)))
7. (\forall x((P(x)\land Q(x))\rightarrow R(x)))
8. (\forall x(P(x)\leftrightarrow Q(x)))

---

# 41. Suggested Answers: CNF

## 1

\\[ \neg P(x)\lor Q(x) \\]

## 2

Using Skolem constant (a):

\\[ P(a) \\]

\\[ Q(a) \\]

## 3

\\[ \neg P(x)\lor Q(x) \\]

\\[ \neg P(x)\lor R(x) \\]

## 4

\\[ \neg P(x) \\]

\\[ \neg Q(x) \\]

## 5

Using Skolem function (f(x)):

\\[ \neg P(x)\lor R(x,f(x)) \\]

## 6

Using Skolem constant (a):

\\[ \neg P(a,y)\lor Q(y) \\]

## 7

\\[ \neg P(x)\lor\neg Q(x)\lor R(x) \\]

## 8

The biconditional becomes two implications:

\\[ \neg P(x)\lor Q(x) \\]

\\[ \neg Q(x)\lor P(x) \\]

---

# 42. Practice: Resolution

## Question 1

Given:

\\[ \forall x(Cat(x)\rightarrow Animal(x)) \\]

\\[ Cat(Tom) \\]

Use resolution to prove:

\\[ Animal(Tom) \\]

---

## Question 2

Given:

\\[ \forall x(Student(x)\rightarrow Learner(x)) \\]

\\[ \forall x(Learner(x)\rightarrow Curious(x)) \\]

\\[ Student(Ram) \\]

Prove:

\\[ Curious(Ram) \\]

---

## Question 3

Given:

\\[ \forall x\forall y(Parent(x,y)\rightarrow Related(x,y)) \\]

\\[ Parent(Hari,Gita) \\]

Prove:

\\[ Related(Hari,Gita) \\]

---

## Question 4

Given:

\\[ \forall x((Bird(x)\land Healthy(x))\rightarrow Flies(x)) \\]

\\[ Bird(Tweety) \\]

\\[ Healthy(Tweety) \\]

Prove:

\\[ Flies(Tweety) \\]

---

## Question 5

Given:

\\[ \forall x(Employee(x)\rightarrow Works(x)) \\]

\\[ \forall x(Works(x)\rightarrow Earns(x)) \\]

\\[ Employee(Sita) \\]

Prove:

\\[ Earns(Sita) \\]

---

# 43. Worked Answer: Practice Resolution Question 4

Given:

\\[ \forall x((Bird(x)\land Healthy(x))\rightarrow Flies(x)) \\]

Clause form:

\\[ \neg Bird(x)\lor\neg Healthy(x)\lor Flies(x) \\]

Facts:

\\[ Bird(Tweety) \\]

\\[ Healthy(Tweety) \\]

Negated goal:

\\[ \neg Flies(Tweety) \\]

Resolve the rule with (Bird(Tweety)):

\\[ \neg Healthy(Tweety)\lor Flies(Tweety) \\]

Resolve with (Healthy(Tweety)):

\\[ Flies(Tweety) \\]

Resolve with the negated goal:

\\[ \Box \\]

Therefore:

\\[ Flies(Tweety) \\]

is proved.

---

# 44. Multiple-Choice Questions

## 1. Which symbol represents the universal quantifier?

A. (\exists)
B. (\forall)
C. (\land)
D. (\rightarrow)

**Answer:** B

---

## 2. Which statement means “Some students are intelligent”?

A. (\forall x(Student(x)\rightarrow Intelligent(x)))
B. (\exists x(Student(x)\land Intelligent(x)))
C. (\exists x(Student(x)\rightarrow Intelligent(x)))
D. (\forall x(Student(x)\land Intelligent(x)))

**Answer:** B

---

## 3. A Horn clause contains:

A. Exactly two positive literals
B. At most one positive literal
C. At least one negative literal
D. No variables

**Answer:** B

---

## 4. Which process removes existential quantifiers?

A. Factoring
B. Grounding
C. Skolemization
D. Distribution

**Answer:** C

---

## 5. The substitution that makes the fewest commitments is called:

A. Ground substitution
B. Skolem substitution
C. Most General Unifier
D. Existential substitution

**Answer:** C

---

## 6. The empty clause represents:

A. A fact
B. A tautology
C. A contradiction
D. A quantifier

**Answer:** C

---

## 7. Which substitution violates the occurs check?

A. ({x/Ram})
B. ({x/y})
C. ({x/f(x)})
D. ({x/f(Ram)})

**Answer:** C

---

## 8. In resolution refutation, the query is first:

A. Generalized
B. Negated
C. Skolemized independently
D. Converted into a predicate name

**Answer:** B

---

## 9. Which is a ground formula?

A. (P(x))
B. (Likes(x,Ram))
C. (Student(Ram))
D. (\forall xP(x))

**Answer:** C

---

## 10. Which statement is generally correct?

A. Every existential variable is replaced by the same constant.
B. Universal quantifiers must remain in clause notation.
C. Unification supports lifted inference.
D. Resolution does not require complementary literals.

**Answer:** C

---

# 45. Long-Answer Examination Questions

1. Explain the syntax and semantics of First-Order Predicate Logic with examples.
2. Compare propositional logic and First-Order Predicate Logic.
3. Explain universal and existential quantification with suitable examples.
4. Discuss free variables, bound variables, and quantifier scope.
5. Explain Horn clauses and their types.
6. Explain universal and existential instantiation.
7. Describe the major rules of inference used in FOPL.
8. Explain unification and the Most General Unifier with examples.
9. Describe the unification algorithm and the role of the occurs check.
10. Explain grounding and the limitations of converting FOPL into propositional logic.
11. Explain lifting and state the lifting theorem.
12. Describe the complete procedure for converting an FOPL formula into CNF.
13. Explain Skolem constants and Skolem functions.
14. Explain first-order resolution with suitable examples.
15. Describe the Resolution Refutation System.
16. Discuss soundness and completeness of FOPL resolution.
17. Explain factoring and standardization apart.
18. Prove a conclusion using resolution refutation from a given knowledge base.
19. Discuss the advantages and limitations of FOPL.
20. Compare ground resolution and lifted resolution.

---

# 46. Model Answer Outline: “Explain Resolution Refutation”

A strong answer should contain the following points:

1. Definition of resolution refutation.
2. Relationship:

\\[ KB\models G
\iff
KB\land\neg G\text{ is unsatisfiable} \\]

3. Negation of the goal.
4. Conversion of formulas into CNF.
5. Standardization of variables.
6. Skolemization.
7. Unification of complementary literals.
8. Repeated resolution.
9. Derivation of the empty clause.
10. A complete worked example.
11. Statement about soundness and refutation completeness.
12. Practical limitations such as a large search space and possible nontermination.

---

# 47. Final Revision Checklist

Before the examination, ensure that you can:

* Define predicate logic and FOPL.
* Distinguish predicates, functions, variables, and constants.
* Explain syntax and semantics.
* Identify free and bound variables.
* Translate English statements into FOPL.
* Handle universal and existential quantifiers.
* Negate quantified expressions correctly.
* Identify Horn, definite, fact, and goal clauses.
* Apply universal and existential instantiation.
* Find substitutions and MGUs.
* Detect unification failure.
* Apply the occurs check.
* Explain grounding and lifting.
* Convert complex formulas into CNF.
* Select correct Skolem constants and functions.
* Standardize variables apart.
* Perform first-order resolution.
* Use resolution refutation to prove a query.
* Derive and interpret the empty clause.
* Explain soundness, completeness, and limitations.

---

# 48. One-Page Memory Guide

## Quantifier patterns

\\[ \text{All }A\text{ are }B:
\forall x(A(x)\rightarrow B(x)) \\]

\\[ \text{Some }A\text{ are }B:
\exists x(A(x)\land B(x)) \\]

\\[ \text{No }A\text{ is }B:
\forall x(A(x)\rightarrow\neg B(x)) \\]

\\[ \text{Some }A\text{ are not }B:
\exists x(A(x)\land\neg B(x)) \\]

## Quantifier negation

\\[ \neg\forall xP(x)\equiv\exists x\neg P(x) \\]

\\[ \neg\exists xP(x)\equiv\forall x\neg P(x) \\]

## Implication elimination

\\[ P\rightarrow Q\equiv\neg P\lor Q \\]

## Horn rule

\\[ P_1\land P_2\rightarrow Q \\]

becomes:

\\[ \neg P_1\lor\neg P_2\lor Q \\]

## Universal instantiation

\\[ \forall xP(x)\Rightarrow P(c) \\]

## Existential instantiation

\\[ \exists xP(x)\Rightarrow P(k) \\]

## Resolution rule

\\[ L\lor C_1 \\]

\\[ \neg L'\lor C_2 \\]

If (L) and (L') unify with (\theta), infer:

\\[ (C_1\lor C_2)\theta \\]

## Resolution refutation

\\[ KB\models G \\]

Prove by showing:

\\[ KB\land\neg G\vdash\Box \\]
