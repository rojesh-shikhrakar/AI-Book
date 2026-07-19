# 3.3 Propositional Logic and Inference Techniques

## Exam Preparation Notes

---

## 1. Introduction to Propositional Logic

**Propositional Logic**, also called **Sentential Logic** or **Boolean Logic**, is a formal system used to represent facts and reason about statements that are either:

* **True**, or
* **False**

A proposition cannot be partly true or partly false.

### Examples of propositions

| Statement                          | Proposition? | Reason                                    |
| ---------------------------------- | -----------: | ----------------------------------------- |
| Kathmandu is the capital of Nepal. |          Yes | It has a truth value.                     |
| (2 + 3 = 5)                        |          Yes | It is true.                               |
| The sun revolves around the Earth. |          Yes | It is false, but still has a truth value. |
| Close the door.                    |           No | It is a command.                          |
| What is your name?                 |           No | It is a question.                         |
| (x + 2 = 5)                        |           No | Its truth depends on the value of (x).    |

---

## 2. Importance of Propositional Logic in Artificial Intelligence

Propositional logic is used in AI for:

* Representing facts about a problem domain
* Representing rules and constraints
* Drawing conclusions from known facts
* Building rule-based systems
* Automated theorem proving
* Planning and decision-making
* Digital circuit design
* Knowledge-based systems
* Expert systems
* Constraint satisfaction problems

### Example

Let:

* (P): It is raining.
* (Q): The road is wet.

A rule may be represented as:

\\[ P \rightarrow Q \\]

This means:

> If it is raining, then the road is wet.

If (P) is true, the system can infer (Q).

---

# Part I: Syntax of Propositional Logic

## 3. Meaning of Syntax

The **syntax** of propositional logic defines the symbols and rules used to construct valid logical expressions.

Syntax tells us:

> Which expressions are grammatically valid?

It does not determine whether the expressions are true or false.

---

## 4. Propositional Symbols

A propositional symbol represents a simple statement.

Examples:

\\[ P,\ Q,\ R,\ A,\ B,\ C \\]

Each symbol has a truth value:

\\[ \text{True or False} \\]

### Example

Let:

* (P): Ram is a student.
* (Q): Ram studies AI.
* (R): Ram will pass the examination.

---

## 5. Logical Connectives

Logical connectives combine simple propositions to form compound propositions.

The main connectives are:

| Symbol                | Name          | Read as                |
| --------------------- | ------------- | ---------------------- |
| (\neg P)              | Negation      | Not (P)                |
| (P \land Q)           | Conjunction   | (P) and (Q)            |
| (P \lor Q)            | Disjunction   | (P) or (Q)             |
| (P \rightarrow Q)     | Implication   | If (P), then (Q)       |
| (P \leftrightarrow Q) | Biconditional | (P) if and only if (Q) |

---

## 6. Negation

The negation of (P) is written as:

\\[ \neg P \\]

It reverses the truth value of (P).

| (P) | (\neg P) |
| --: | -------: |
|   T |        F |
|   F |        T |

### Example

* (P): The server is active.
* (\neg P): The server is not active.

---

## 7. Conjunction

The conjunction of (P) and (Q) is written as:

\\[ P \land Q \\]

It is true only when both (P) and (Q) are true.

| (P) | (Q) | (P \land Q) |
| --: | --: | ----------: |
|   T |   T |           T |
|   T |   F |           F |
|   F |   T |           F |
|   F |   F |           F |

### Example

* (P): The user entered the correct username.
* (Q): The user entered the correct password.

\\[ P \land Q \\]

means both the username and password are correct.

---

## 8. Disjunction

The disjunction of (P) and (Q) is:

\\[ P \lor Q \\]

It is true if at least one proposition is true.

| (P) | (Q) | (P \lor Q) |
| --: | --: | ---------: |
|   T |   T |          T |
|   T |   F |          T |
|   F |   T |          T |
|   F |   F |          F |

In propositional logic, (\lor) normally represents **inclusive OR**.

### Example

\\[ P \lor Q \\]

means (P), (Q), or both may be true.

---

## 9. Implication

Implication is written as:

\\[ P \rightarrow Q \\]

It means:

> If (P) is true, then (Q) is true.

Here:

* (P) is the **antecedent** or premise.
* (Q) is the **consequent** or conclusion.

| (P) | (Q) | (P \rightarrow Q) |
| --: | --: | ----------------: |
|   T |   T |                 T |
|   T |   F |                 F |
|   F |   T |                 T |
|   F |   F |                 T |

An implication is false only when:

* The antecedent is true, and
* The consequent is false.

### Example

\\[ \text{Rain} \rightarrow \text{WetRoad} \\]

The rule is violated only when it is raining but the road is not wet.

### Important equivalence

\\[ P \rightarrow Q \equiv \neg P \lor Q \\]

---

## 10. Biconditional

A biconditional is written as:

\\[ P \leftrightarrow Q \\]

It means:

> (P) is true if and only if (Q) is true.

It is true when both propositions have the same truth value.

| (P) | (Q) | (P \leftrightarrow Q) |
| --: | --: | --------------------: |
|   T |   T |                     T |
|   T |   F |                     F |
|   F |   T |                     F |
|   F |   F |                     T |

### Important equivalence

\\[ P \leftrightarrow Q
\equiv
(P \rightarrow Q) \land (Q \rightarrow P) \\]

It can also be written as:

\\[ (P \land Q) \lor (\neg P \land \neg Q) \\]

---

## 11. Well-Formed Formulas

A **Well-Formed Formula**, or **WFF**, is a logically valid expression constructed according to the syntax rules of propositional logic.

### Rules for constructing WFFs

1. Every propositional symbol is a WFF.
2. If (P) is a WFF, then (\neg P) is a WFF.
3. If (P) and (Q) are WFFs, then the following are WFFs:

\\[ P \land Q \\]

\\[ P \lor Q \\]

\\[ P \rightarrow Q \\]

\\[ P \leftrightarrow Q \\]

### Examples of WFFs

\\[ P \\]

\\[ \neg P \\]

\\[ P \lor Q \\]

\\[ (P \land Q) \rightarrow R \\]

\\[ \neg(P \lor Q) \land R \\]

### Invalid expressions

\\[ P \land \lor Q \\]

\\[ \rightarrow P Q \\]

\\[ P Q \neg \\]

These expressions do not follow the formation rules.

---

## 12. Operator Precedence

When parentheses are absent, connectives are usually evaluated in the following order:

1. Negation: (\neg)
2. Conjunction: (\land)
3. Disjunction: (\lor)
4. Implication: (\rightarrow)
5. Biconditional: (\leftrightarrow)

For example:

\\[ \neg P \lor Q \land R \\]

is interpreted as:

\\[ (\neg P) \lor (Q \land R) \\]

Using parentheses is recommended to avoid ambiguity.

---

# Part II: Semantics of Propositional Logic

## 13. Meaning of Semantics

The **semantics** of propositional logic defines the meaning and truth values of logical expressions.

Semantics answers:

> Under which interpretation is a formula true or false?

---

## 14. Interpretation

An **interpretation** assigns a truth value to every propositional symbol.

### Example

For the symbols (P), (Q), and (R), one interpretation may be:

\\[ P = T,\quad Q = F,\quad R = T \\]

Under this interpretation:

\\[ P \land Q = F \\]

\\[ Q \lor R = T \\]

\\[ P \rightarrow R = T \\]

---

## 15. Model

A **model** of a sentence is an interpretation in which that sentence is true.

If a sentence (\alpha) is true under model (M), we write:

\\[ M \models \alpha \\]

### Example

Suppose:

\\[ P = T,\quad Q = T \\]

Then this interpretation is a model of:

\\[ P \land Q \\]

because (P \land Q) is true.

---

## 16. Satisfiable Formula

A formula is **satisfiable** if there is at least one interpretation under which it is true.

### Example

\\[ P \lor Q \\]

is satisfiable because it is true when:

\\[ P = T,\quad Q = F \\]

or under several other assignments.

---

## 17. Unsatisfiable Formula

A formula is **unsatisfiable** if it is false under every possible interpretation.

An unsatisfiable formula is also called a **contradiction**.

### Example

\\[ P \land \neg P \\]

This formula can never be true.

---

## 18. Valid Formula

A formula is **valid** if it is true under every possible interpretation.

A valid formula is also called a **tautology**.

### Example

\\[ P \lor \neg P \\]

This is always true.

Another example is:

\\[ (P \land Q) \rightarrow P \\]

---

## 19. Contingent Formula

A formula is **contingent** if it is true under some interpretations and false under others.

### Example

\\[ P \land Q \\]

It is true when both (P) and (Q) are true but false in other cases.

---

## 20. Logical Equivalence

Two formulas (\alpha) and (\beta) are logically equivalent if they have the same truth value under every interpretation.

This is written as:

\\[ \alpha \equiv \beta \\]

### Important logical equivalences

#### Double negation

\\[ \neg(\neg P) \equiv P \\]

#### Implication elimination

\\[ P \rightarrow Q \equiv \neg P \lor Q \\]

#### Biconditional elimination

\\[ P \leftrightarrow Q
\equiv
(P \rightarrow Q) \land (Q \rightarrow P) \\]

#### De Morgan's laws

\\[ \neg(P \land Q)
\equiv
\neg P \lor \neg Q \\]

\\[ \neg(P \lor Q)
\equiv
\neg P \land \neg Q \\]

#### Commutative laws

\\[ P \land Q \equiv Q \land P \\]

\\[ P \lor Q \equiv Q \lor P \\]

#### Associative laws

\\[ (P \land Q) \land R
\equiv
P \land (Q \land R) \\]

\\[ (P \lor Q) \lor R
\equiv
P \lor (Q \lor R) \\]

#### Distributive laws

\\[ P \lor (Q \land R)
\equiv
(P \lor Q) \land (P \lor R) \\]

\\[ P \land (Q \lor R)
\equiv
(P \land Q) \lor (P \land R) \\]

#### Idempotent laws

\\[ P \land P \equiv P \\]

\\[ P \lor P \equiv P \\]

#### Absorption laws

\\[ P \lor (P \land Q) \equiv P \\]

\\[ P \land (P \lor Q) \equiv P \\]

---

## 21. Logical Entailment

A knowledge base (KB) logically entails a sentence (\alpha) if (\alpha) is true in every model in which (KB) is true.

It is written as:

\\[ KB \models \alpha \\]

### Meaning

\\[ KB \models \alpha \\]

means:

> Whenever all statements in the knowledge base are true, (\alpha) must also be true.

### Example

Knowledge base:

\\[ P \rightarrow Q \\]

\\[ P \\]

Conclusion:

\\[ Q \\]

Therefore:

\\[ {P \rightarrow Q,\ P} \models Q \\]

---

## 22. Truth Table Method for Entailment

To determine whether:

\\[ KB \models \alpha \\]

perform the following steps:

1. List all propositional symbols.
2. Generate all possible truth assignments.
3. Find the rows in which (KB) is true.
4. Check whether (\alpha) is true in every such row.
5. If yes, (KB \models \alpha).

### Limitation

For (n) propositional symbols, the truth table contains:

\\[ 2^n \\]

rows.

This becomes computationally expensive as (n) increases.

---

# Part III: Conjunctive Normal Form

## 23. Literal

A **literal** is either:

* A propositional symbol, or
* Its negation.

Examples:

\\[ P,\quad \neg P,\quad Q,\quad \neg R \\]

---

## 24. Clause

A **clause** is a disjunction of literals.

Examples:

\\[ P \lor Q \\]

\\[ \neg P \lor Q \lor R \\]

\\[ \neg A \\]

A clause containing only one literal is called a **unit clause**.

Examples:

\\[ P \\]

\\[ \neg Q \\]

---

## 25. Conjunctive Normal Form

A formula is in **Conjunctive Normal Form**, or **CNF**, when it is expressed as a conjunction of clauses.

General form:

\\[ C_1 \land C_2 \land C_3 \land \cdots \land C_n \\]

where each (C_i) is a disjunction of literals.

### Example

\\[ (P \lor Q)
\land
(\neg P \lor R)
\land
(Q \lor \neg R) \\]

This formula is in CNF.

---

## 26. Examples of CNF and Non-CNF Expressions

### CNF expressions

\\[ P \\]

\\[ P \lor Q \\]

\\[ (P \lor Q) \land (\neg P \lor R) \\]

\\[ (P \lor \neg Q \lor R) \land (\neg P \lor Q) \\]

### Non-CNF expressions

\\[ P \rightarrow Q \\]

It contains an implication.

\\[ P \lor (Q \land R) \\]

A conjunction appears inside a disjunction.

\\[ \neg(P \lor Q) \\]

Negation is applied to a compound expression.

---

## 27. Steps for Converting a Formula into CNF

### Step 1: Eliminate biconditionals

Replace:

\\[ P \leftrightarrow Q \\]

with:

\\[ (P \rightarrow Q) \land (Q \rightarrow P) \\]

---

### Step 2: Eliminate implications

Replace:

\\[ P \rightarrow Q \\]

with:

\\[ \neg P \lor Q \\]

---

### Step 3: Move negations inward

Use De Morgan's laws:

\\[ \neg(P \land Q)
\equiv
\neg P \lor \neg Q \\]

\\[ \neg(P \lor Q)
\equiv
\neg P \land \neg Q \\]

Remove double negation:

\\[ \neg\neg P \equiv P \\]

After this step, negation should apply only to individual propositional symbols.

---

### Step 4: Distribute disjunction over conjunction

Use:

\\[ P \lor (Q \land R)
\equiv
(P \lor Q) \land (P \lor R) \\]

Repeat this step until the formula becomes a conjunction of disjunctions.

---

### Step 5: Simplify the clauses

Remove:

* Duplicate literals
* Duplicate clauses
* Unnecessary parentheses
* Tautological clauses where appropriate

---

## 28. CNF Conversion Example 1

Convert:

\\[ P \rightarrow Q \\]

### Solution

Eliminate implication:

\\[ P \rightarrow Q
\equiv
\neg P \lor Q \\]

Therefore, the CNF is:

\\[ \boxed{\neg P \lor Q} \\]

---

## 29. CNF Conversion Example 2

Convert:

\\[ \neg(P \lor Q) \rightarrow R \\]

### Step 1: Eliminate implication

\\[ \neg\neg(P \lor Q) \lor R \\]

### Step 2: Remove double negation

\\[ (P \lor Q) \lor R \\]

### Step 3: Simplify

\\[ \boxed{P \lor Q \lor R} \\]

This is a single CNF clause.

---

## 30. CNF Conversion Example 3

Convert:

\\[ P \rightarrow (Q \land R) \\]

### Step 1: Eliminate implication

\\[ \neg P \lor (Q \land R) \\]

### Step 2: Distribute (\lor) over (\land)

\\[ (\neg P \lor Q)
\land
(\neg P \lor R) \\]

Therefore:

\\[ \boxed{
(\neg P \lor Q)
\land
(\neg P \lor R)
} \\]

---

## 31. CNF Conversion Example 4

Convert:

\\[ (P \land Q) \rightarrow R \\]

### Step 1: Eliminate implication

\\[ \neg(P \land Q) \lor R \\]

### Step 2: Apply De Morgan's law

\\[ (\neg P \lor \neg Q) \lor R \\]

### Step 3: Simplify

\\[ \boxed{\neg P \lor \neg Q \lor R} \\]

---

## 32. CNF Conversion Example 5

Convert:

\\[ P \leftrightarrow Q \\]

### Step 1: Eliminate biconditional

\\[ (P \rightarrow Q)
\land
(Q \rightarrow P) \\]

### Step 2: Eliminate implications

\\[ (\neg P \lor Q)
\land
(\neg Q \lor P) \\]

Therefore:

\\[ \boxed{
(\neg P \lor Q)
\land
(\neg Q \lor P)
} \\]

---

## 33. CNF Conversion Example 6

Convert:

\\[ P \lor (Q \land R) \\]

Apply distribution:

\\[ (P \lor Q)
\land
(P \lor R) \\]

Therefore:

\\[ \boxed{
(P \lor Q)
\land
(P \lor R)
} \\]

---

# Part IV: Proof by Resolution

## 34. Meaning of Resolution

**Resolution** is a rule of inference used to derive a new clause from two clauses containing complementary literals.

Complementary literals are:

\\[ P \quad \text{and} \quad \neg P \\]

The resolution rule removes the complementary pair and combines the remaining literals.

---

## 35. General Resolution Rule

Given:

\\[ P \lor A \\]

and:

\\[ \neg P \lor B \\]

we can infer:

\\[ A \lor B \\]

Formally:

\\[ \frac{P \lor A,\quad \neg P \lor B}{A \lor B} \\]

The new clause (A \lor B) is called the **resolvent**.

---

## 36. Resolution Examples

### Example 1

Given:

\\[ P \lor Q \\]

\\[ \neg P \lor R \\]

Resolving on (P):

\\[ \boxed{Q \lor R} \\]

---

### Example 2

Given:

\\[ P \\]

\\[ \neg P \lor Q \\]

Resolving on (P):

\\[ \boxed{Q} \\]

This resembles Modus Ponens.

---

### Example 3

Given:

\\[ P \lor Q \\]

\\[ \neg P \\]

Resolving on (P):

\\[ \boxed{Q} \\]

---

### Example 4

Given:

\\[ P \lor Q \\]

\\[ \neg P \lor \neg Q \\]

Resolving on (P):

\\[ Q \lor \neg Q \\]

This is a tautological clause.

It does not provide useful new information.

---

## 37. Empty Clause

If resolution produces a clause containing no literals, it is called the **empty clause**.

It is represented as:

\\[ \Box \\]

or sometimes:

\\[ {} \\]

The empty clause represents a contradiction.

### Example

Given:

\\[ P \\]

and:

\\[ \neg P \\]

resolution gives:

\\[ \Box \\]

This means that the clause set is inconsistent or unsatisfiable.

---

## 38. Proof by Refutation

Resolution usually proves a conclusion through **proof by contradiction**, also called **proof by refutation**.

To prove:

\\[ KB \models \alpha \\]

we show that:

\\[ KB \land \neg \alpha \\]

is unsatisfiable.

### General procedure

1. Take all sentences in the knowledge base.
2. Add the negation of the conclusion.
3. Convert all formulas into CNF.
4. Apply resolution repeatedly.
5. If the empty clause is derived, the conclusion is proved.

---

## 39. Resolution Proof Example 1

Given:

\\[ P \rightarrow Q \\]

\\[ P \\]

Prove:

\\[ Q \\]

### Step 1: Negate the conclusion

The conclusion is (Q), so add:

\\[ \neg Q \\]

### Step 2: Convert the knowledge base into CNF

\\[ P \rightarrow Q
\equiv
\neg P \lor Q \\]

The clauses are:

\\[ C_1: \neg P \lor Q \\]

\\[ C_2: P \\]

\\[ C_3: \neg Q \\]

### Step 3: Apply resolution

Resolve (C_1) and (C_2) on (P):

\\[ Q \\]

Call this:

\\[ C_4: Q \\]

Resolve (C_4) and (C_3):

\\[ Q,\quad \neg Q \\]

Therefore:

\\[ \Box \\]

### Conclusion

The empty clause is derived. Therefore:

\\[ \boxed{KB \models Q} \\]

---

## 40. Resolution Proof Example 2

Given:

\\[ P \rightarrow Q \\]

\\[ Q \rightarrow R \\]

\\[ P \\]

Prove:

\\[ R \\]

### Step 1: Negate the conclusion

\\[ \neg R \\]

### Step 2: Convert to CNF

\\[ P \rightarrow Q
\equiv
\neg P \lor Q \\]

\\[ Q \rightarrow R
\equiv
\neg Q \lor R \\]

Clause set:

\\[ C_1: \neg P \lor Q \\]

\\[ C_2: \neg Q \lor R \\]

\\[ C_3: P \\]

\\[ C_4: \neg R \\]

### Step 3: Resolve

Resolve (C_1) and (C_3):

\\[ Q \\]

Resolve (Q) and (C_2):

\\[ R \\]

Resolve (R) and (C_4):

\\[ \Box \\]

### Conclusion

\\[ \boxed{KB \models R} \\]

---

## 41. Resolution Proof Example 3

Given:

\\[ P \lor Q \\]

\\[ P \rightarrow R \\]

\\[ Q \rightarrow R \\]

Prove:

\\[ R \\]

### Step 1: Convert to CNF

\\[ P \lor Q \\]

\\[ P \rightarrow R
\equiv
\neg P \lor R \\]

\\[ Q \rightarrow R
\equiv
\neg Q \lor R \\]

Negate the conclusion:

\\[ \neg R \\]

Clause set:

\\[ C_1: P \lor Q \\]

\\[ C_2: \neg P \lor R \\]

\\[ C_3: \neg Q \lor R \\]

\\[ C_4: \neg R \\]

### Step 2: Resolve with (\neg R)

Resolve (C_2) and (C_4):

\\[ \neg P \\]

Resolve (C_3) and (C_4):

\\[ \neg Q \\]

Resolve (C_1) and (\neg P):

\\[ Q \\]

Resolve (Q) and (\neg Q):

\\[ \Box \\]

Therefore:

\\[ \boxed{KB \models R} \\]

---

# Part V: Resolution Algorithm

## 42. Purpose of the Resolution Algorithm

The resolution algorithm determines whether a knowledge base entails a query.

The basic idea is:

\\[ KB \models \alpha \\]

if and only if:

\\[ KB \land \neg \alpha \\]

is unsatisfiable.

---

## 43. Resolution Algorithm Steps

### Input

* Knowledge base (KB)
* Query (\alpha)

### Output

* True if (KB \models \alpha)
* False if entailment cannot be established

### Procedure

1. Add (\neg \alpha) to the knowledge base.
2. Convert all sentences into CNF.
3. Extract the individual clauses.
4. Select pairs of clauses.
5. Generate all possible resolvents.
6. If the empty clause is generated, return true.
7. Add new resolvents to the clause set.
8. If no new clauses can be generated, return false.
9. Otherwise, repeat.

---

## 44. Resolution Algorithm Pseudocode

```text
PL-RESOLUTION(KB, alpha):

    clauses ← CNF(KB ∧ ¬alpha)

    repeat:
        new ← empty set

        for each pair of clauses Ci and Cj in clauses:
            resolvents ← PL-RESOLVE(Ci, Cj)

            if empty clause is in resolvents:
                return TRUE

            add resolvents to new

        if new is a subset of clauses:
            return FALSE

        clauses ← clauses ∪ new
```

---

## 45. PL-RESOLVE Procedure

```text
PL-RESOLVE(Ci, Cj):

    resolvents ← empty set

    for each literal L in Ci:
        if complement of L occurs in Cj:
            resolvent ←
                (Ci without L) ∪
                (Cj without complement of L)

            add resolvent to resolvents

    return resolvents
```

---

## 46. Soundness of Resolution

An inference method is **sound** if every conclusion it derives is logically correct.

Resolution is sound because every resolvent is logically implied by its parent clauses.

If:

\\[ C_1 \models R \\]

and:

\\[ C_2 \models R \\]

then the resolvent does not introduce a false conclusion from true premises.

Therefore, resolution never proves an invalid conclusion.

---

## 47. Completeness of Resolution

A proof method is **complete** if it can derive every conclusion that is logically entailed.

For propositional logic, resolution is **refutation-complete**.

This means:

> If a clause set is unsatisfiable, repeated application of resolution will eventually derive the empty clause.

However, resolution completeness depends on:

* Correct conversion to CNF
* Systematic generation of relevant resolvents
* Avoiding premature termination

---

## 48. Resolution Strategies

A naive resolution algorithm may generate many unnecessary clauses. Different strategies improve efficiency.

### 48.1 Unit preference

Prefer resolving clauses that contain only one literal.

Example:

\\[ P \\]

is preferred over:

\\[ P \lor Q \lor R \\]

Unit clauses often produce shorter and more useful resolvents.

---

### 48.2 Set of support

Only perform resolutions where at least one parent clause comes from:

* The negated query, or
* A clause derived from the negated query

This reduces irrelevant reasoning.

---

### 48.3 Input resolution

At least one parent clause must be an original clause from the knowledge base or negated query.

---

### 48.4 Subsumption

A clause (C_1) subsumes another clause (C_2) when all literals in (C_1) also appear in (C_2).

Example:

\\[ P \lor Q \\]

subsumes:

\\[ P \lor Q \lor R \\]

The larger clause may be removed because the smaller clause is stronger.

---

### 48.5 Tautology elimination

Discard clauses such as:

\\[ P \lor \neg P \lor Q \\]

because they are always true and do not restrict the model.

---

# Part VI: Limitations of Propositional Logic

## 49. Limited Expressiveness

Propositional logic treats each proposition as an indivisible unit.

For example:

\\[ P = \text{Ram is a student} \\]

The system cannot directly examine the internal structure of the statement.

It cannot naturally represent:

* Objects
* Properties of objects
* Relations between objects
* Variables
* Quantifiers

---

## 50. No Variables

Propositional logic cannot represent a general rule such as:

> All students study.

Instead, separate rules must be written for every individual.

For example:

\\[ StudentRam \rightarrow StudiesRam \\]

\\[ StudentSita \rightarrow StudiesSita \\]

\\[ StudentHari \rightarrow StudiesHari \\]

This creates redundancy.

In first-order logic, the same idea can be represented as:

\\[ \forall x; Student(x) \rightarrow Studies(x) \\]

---

## 51. No Quantifiers

Propositional logic does not support:

* Universal quantifier: (\forall)
* Existential quantifier: (\exists)

Therefore, it cannot directly express statements such as:

> Every human is mortal.

or:

> Some student studies AI.

---

## 52. Difficulty Representing Relationships

A statement such as:

> Ram is the father of Hari.

must be represented as a single proposition:

\\[ FatherRamHari \\]

Propositional logic cannot naturally represent the relationship structure:

\\[ Father(Ram, Hari) \\]

---

## 53. Knowledge Base Becomes Large

Because each fact must be represented independently, a large domain may require thousands or millions of propositional symbols.

### Example

To represent that every student in a university has an ID card, separate propositions may be needed for every student.

This causes:

* Large storage requirements
* Difficult maintenance
* Repetitive rules
* Poor scalability

---

## 54. Cannot Represent General Patterns

Propositional logic cannot easily represent:

> If any person is a parent of another person, then the second person is their child.

This requires variables and relations.

---

## 55. Binary Truth Values

Classical propositional logic assumes that every statement is either true or false.

It cannot directly represent:

* Uncertainty
* Probability
* Vagueness
* Partial truth
* Confidence values
* Incomplete information

### Example

The statement:

> It will probably rain tomorrow.

cannot be naturally represented using only true and false values.

Probabilistic logic, fuzzy logic, or Bayesian networks are more suitable.

---

## 56. Monotonic Reasoning

Classical propositional logic is generally monotonic.

This means:

> Once a conclusion is derived, adding new knowledge does not invalidate it.

However, many real-world situations require non-monotonic reasoning.

### Example

Initial knowledge:

> Birds normally fly.

Conclusion:

> Tweety flies.

New knowledge:

> Tweety is a penguin.

The previous conclusion may need to be withdrawn. Classical propositional logic does not naturally support such default reasoning.

---

## 57. Computational Complexity

Truth-table checking requires:

\\[ 2^n \\]

interpretations for (n) propositional variables.

The Boolean satisfiability problem, or SAT, is computationally difficult in the general case.

Although modern SAT solvers are efficient for many practical problems, worst-case complexity remains high.

---

## 58. Context and Time Are Difficult to Represent

Propositional logic does not naturally express:

* Time
* Change
* Actions
* Events
* Beliefs
* Intentions
* Context-dependent facts

Separate propositions must be introduced, such as:

\\[ RainToday \\]

\\[ RainTomorrow \\]

\\[ RainMonday \\]

This can make the knowledge base cumbersome.

---

## 59. Summary of Limitations

| Limitation                   | Explanation                                     |
| ---------------------------- | ----------------------------------------------- |
| No variables                 | Cannot write general rules over objects         |
| No quantifiers               | Cannot represent “all” or “some”                |
| No relations                 | Cannot naturally represent relationships        |
| Low expressiveness           | Treats propositions as indivisible units        |
| Knowledge explosion          | Requires many separate facts and rules          |
| Binary truth values          | Cannot directly represent uncertainty           |
| Monotonicity                 | Conclusions are not easily withdrawn            |
| High computation             | Truth tables grow exponentially                 |
| Weak temporal representation | Time and change require many extra propositions |

---

# Part VII: Forward Chaining

## 60. Meaning of Forward Chaining

**Forward chaining** is a data-driven inference technique.

It begins with known facts and repeatedly applies rules to derive new facts until:

* The desired conclusion is found, or
* No more facts can be derived.

### Direction

\\[ \text{Facts} \rightarrow \text{Rules} \rightarrow \text{Conclusions} \\]

---

## 61. Rule Form Used in Forward Chaining

Forward chaining is commonly applied to **Horn clauses** or rules of the form:

\\[ P_1 \land P_2 \land \cdots \land P_n \rightarrow Q \\]

where:

* (P_1, P_2, \ldots, P_n) are premises.
* (Q) is the conclusion.

### Example

\\[ Rain \rightarrow WetRoad \\]

\\[ WetRoad \rightarrow SlipperyRoad \\]

Given:

\\[ Rain \\]

we can infer:

\\[ WetRoad \\]

and then:

\\[ SlipperyRoad \\]

---

## 62. Forward Chaining Example

Knowledge base:

\\[ A \\]

\\[ B \\]

\\[ A \land B \rightarrow C \\]

\\[ C \rightarrow D \\]

\\[ D \land B \rightarrow E \\]

Determine whether (E) can be inferred.

### Step 1: Initial facts

\\[ A,\ B \\]

### Step 2: Apply rule

\\[ A \land B \rightarrow C \\]

Since both (A) and (B) are true:

\\[ C \\]

### Step 3: Apply rule

\\[ C \rightarrow D \\]

Therefore:

\\[ D \\]

### Step 4: Apply rule

\\[ D \land B \rightarrow E \\]

Since (D) and (B) are true:

\\[ E \\]

### Conclusion

\\[ \boxed{E} \\]

is derived.

---

## 63. Forward Chaining Algorithm

```text
FORWARD-CHAINING(KB, query):

    known ← initial facts in KB

    repeat:
        new_fact_added ← FALSE

        for each rule Premises → Conclusion:
            if every premise is in known
               and Conclusion is not in known:

                add Conclusion to known
                new_fact_added ← TRUE

                if Conclusion = query:
                    return TRUE

    until new_fact_added = FALSE

    return FALSE
```

---

## 64. Efficient Forward Chaining Using Counters

For each rule, maintain a count of premises not yet known.

Example rule:

\\[ A \land B \land C \rightarrow D \\]

Initially:

\\[ count = 3 \\]

When (A) becomes known:

\\[ count = 2 \\]

When (B) becomes known:

\\[ count = 1 \\]

When (C) becomes known:

\\[ count = 0 \\]

Then infer (D).

This avoids repeatedly checking every premise of every rule.

---

## 65. Characteristics of Forward Chaining

* Data-driven
* Starts from known facts
* Generates all possible conclusions
* Suitable when many facts are available
* Suitable when all possible consequences are required
* May generate irrelevant conclusions
* Commonly used in monitoring and control systems

---

## 66. Applications of Forward Chaining

Forward chaining is suitable for:

* Expert systems
* Medical monitoring
* Industrial process control
* Fraud detection
* Network monitoring
* Rule-based alerts
* Configuration systems
* Real-time event processing

### Example

Facts:

* Temperature is high.
* Smoke is detected.

Rule:

\\[ HighTemperature \land SmokeDetected
\rightarrow FireAlert \\]

A forward-chaining system immediately derives a fire alert.

---

## 67. Advantages of Forward Chaining

* Simple and systematic
* Works well with continuously arriving data
* Can derive multiple conclusions
* Does not require a specific goal initially
* Suitable for real-time systems
* Complete for definite Horn clauses

---

## 68. Limitations of Forward Chaining

* May derive many irrelevant facts
* Can consume substantial memory
* May repeatedly examine rules
* Inefficient when only one specific query matters
* Requires conflict resolution when several rules can fire
* Does not naturally handle uncertainty unless extended

---

# Part VIII: Backward Chaining

## 69. Meaning of Backward Chaining

**Backward chaining** is a goal-driven inference technique.

It begins with a goal and works backward to determine which facts and rules would prove that goal.

### Direction

\\[ \text{Goal} \rightarrow \text{Required subgoals} \rightarrow \text{Known facts} \\]

---

## 70. Basic Process of Backward Chaining

To prove a goal (G):

1. Check whether (G) is already a known fact.
2. Find a rule whose conclusion is (G).
3. Treat the premises of that rule as subgoals.
4. Recursively prove each subgoal.
5. If every required subgoal is proved, (G) is proved.
6. If one rule fails, try another rule whose conclusion is (G).

---

## 71. Backward Chaining Example

Knowledge base:

\\[ A \\]

\\[ B \\]

\\[ A \land B \rightarrow C \\]

\\[ C \rightarrow D \\]

\\[ D \land B \rightarrow E \\]

Goal:

\\[ E \\]

### Step 1: Find a rule that concludes (E)

\\[ D \land B \rightarrow E \\]

To prove (E), prove:

\\[ D \\]

and:

\\[ B \\]

### Step 2: Prove (B)

(B) is already a known fact.

### Step 3: Prove (D)

Rule:

\\[ C \rightarrow D \\]

To prove (D), prove (C).

### Step 4: Prove (C)

Rule:

\\[ A \land B \rightarrow C \\]

To prove (C), prove:

\\[ A \\]

and:

\\[ B \\]

Both (A) and (B) are known facts.

Therefore:

\\[ C \\]

is proved, followed by:

\\[ D \\]

and finally:

\\[ E \\]

### Conclusion

\\[ \boxed{E} \\]

is proved.

---

## 72. Backward Chaining Algorithm

```text
BACKWARD-CHAINING(KB, goal):

    if goal is a known fact:
        return TRUE

    for each rule whose conclusion is goal:

        all_subgoals_proved ← TRUE

        for each premise in the rule:
            if BACKWARD-CHAINING(KB, premise) = FALSE:
                all_subgoals_proved ← FALSE
                break

        if all_subgoals_proved = TRUE:
            return TRUE

    return FALSE
```

---

## 73. Goal Tree

Backward chaining can be represented using a goal tree.

For the goal (E):

```text
E
├── D
│   └── C
│       ├── A
│       └── B
└── B
```

Here:

* (E) is the main goal.
* (D), (C), (A), and (B) are subgoals.
* (A) and (B) are known facts.

---

## 74. Characteristics of Backward Chaining

* Goal-driven
* Starts from a query
* Searches only for facts relevant to the query
* Uses recursion or depth-first search
* May require backtracking
* Suitable for diagnosis and question-answering
* Commonly used in logic programming

---

## 75. Applications of Backward Chaining

Backward chaining is suitable for:

* Medical diagnosis
* Fault diagnosis
* Troubleshooting systems
* Query answering
* Prolog programs
* Legal reasoning
* Technical support systems
* Configuration validation

### Example

Goal:

\\[ HasFlu \\]

Rule:

\\[ Fever \land Cough \land BodyPain \rightarrow HasFlu \\]

The system asks whether the patient has:

* Fever
* Cough
* Body pain

It works backward from the possible diagnosis.

---

## 76. Advantages of Backward Chaining

* Focuses only on relevant rules
* Efficient for specific queries
* Avoids generating unnecessary conclusions
* Suitable for interactive diagnosis
* Naturally supports goal decomposition
* Useful when the number of possible conclusions is large

---

## 77. Limitations of Backward Chaining

* May repeatedly explore the same subgoals
* Can enter infinite loops
* Requires cycle detection
* May be inefficient when there are many alternative rules
* Not ideal when all consequences of new data are required
* Depth-first implementation may follow an unproductive path
* Backtracking can be costly

---

# Part IX: Forward Chaining versus Backward Chaining

## 78. Comparison Table

| Feature               | Forward Chaining                 | Backward Chaining                       |
| --------------------- | -------------------------------- | --------------------------------------- |
| Approach              | Data-driven                      | Goal-driven                             |
| Starting point        | Known facts                      | Query or goal                           |
| Direction             | Facts to conclusion              | Goal to supporting facts                |
| Main question         | What can be concluded?           | Can this goal be proved?                |
| Rule selection        | Rules whose premises are true    | Rules whose conclusion matches the goal |
| Search behavior       | Often breadth-oriented           | Often depth-first                       |
| Relevance             | May derive irrelevant facts      | Focuses on relevant facts               |
| Best use              | Monitoring and prediction        | Diagnosis and query answering           |
| Stops when            | Goal is found or no rule applies | Goal is proved or all alternatives fail |
| Typical systems       | Production systems               | Prolog and diagnostic systems           |
| Memory use            | Can be high                      | Often lower for a single query          |
| Multiple conclusions  | Efficient                        | Less suitable                           |
| Single specific query | May be inefficient               | Usually efficient                       |

---

## 79. Example Comparing Both Techniques

Knowledge base:

\\[ A \\]

\\[ A \rightarrow B \\]

\\[ B \rightarrow C \\]

\\[ A \rightarrow D \\]

\\[ D \rightarrow E \\]

Query:

\\[ C \\]

### Forward chaining

Starts from (A):

\\[ A \Rightarrow B \\]

\\[ B \Rightarrow C \\]

It may also derive:

\\[ A \Rightarrow D \\]

\\[ D \Rightarrow E \\]

Thus, it may generate (D) and (E), even though they are unrelated to the query (C).

### Backward chaining

Starts from (C):

* To prove (C), prove (B).
* To prove (B), prove (A).
* (A) is a fact.

It proves (C) without considering (D) or (E).

---

# Part X: Horn Clauses

## 80. Definition of Horn Clause

A **Horn clause** is a clause containing at most one positive literal.

### Examples

\\[ \neg P \lor \neg Q \lor R \\]

This contains one positive literal, (R).

It corresponds to:

\\[ P \land Q \rightarrow R \\]

Another Horn clause:

\\[ \neg P \lor Q \\]

corresponds to:

\\[ P \rightarrow Q \\]

A unit fact:

\\[ P \\]

is also a Horn clause.

---

## 81. Definite Clause

A **definite clause** is a Horn clause containing exactly one positive literal.

Example:

\\[ \neg P \lor \neg Q \lor R \\]

Equivalent rule:

\\[ P \land Q \rightarrow R \\]

---

## 82. Goal Clause

A Horn clause with no positive literal is called a **goal clause**.

Example:

\\[ \neg P \lor \neg Q \\]

This corresponds to:

\\[ P \land Q \rightarrow False \\]

It represents a constraint or contradiction condition.

---

## 83. Importance of Horn Clauses

Horn clauses are important because:

* Forward chaining is efficient for Horn knowledge bases.
* Backward chaining is efficient for Horn knowledge bases.
* They support rule-based reasoning.
* They are widely used in logic programming.
* Inference can often be performed in linear time relative to the knowledge-base size.

---

# Part XI: Relationship Among the Main Concepts

## 84. Overall Inference Process

A common propositional-logic reasoning workflow is:

```text
Natural-language knowledge
          ↓
Propositional representation
          ↓
Logical formulas
          ↓
CNF conversion
          ↓
Resolution or chaining
          ↓
Derived conclusion
```

### Resolution

* General-purpose propositional inference
* Requires clauses in CNF
* Uses proof by contradiction
* Derives the empty clause to establish entailment

### Forward chaining

* Works mainly with implication rules
* Starts with facts
* Derives consequences

### Backward chaining

* Works mainly with implication rules
* Starts with a goal
* Searches for supporting facts

---

# Part XII: Common Errors in Examinations

## 85. Confusing Implication with Biconditional

\\[ P \rightarrow Q \\]

does not mean:

\\[ Q \rightarrow P \\]

Example:

> If an object is a dog, then it is an animal.

This does not mean:

> If an object is an animal, then it is a dog.

---

## 86. Incorrectly Negating an Implication

The negation of:

\\[ P \rightarrow Q \\]

is not:

\\[ \neg P \rightarrow \neg Q \\]

Correct derivation:

\\[ P \rightarrow Q
\equiv
\neg P \lor Q \\]

Therefore:

\\[ \neg(P \rightarrow Q)
\equiv
\neg(\neg P \lor Q) \\]

Using De Morgan's law:

\\[ \boxed{P \land \neg Q} \\]

---

## 87. Applying De Morgan's Law Incorrectly

Correct:

\\[ \neg(P \land Q)
\equiv
\neg P \lor \neg Q \\]

Correct:

\\[ \neg(P \lor Q)
\equiv
\neg P \land \neg Q \\]

The connective changes when negation moves inward.

---

## 88. Forgetting to Negate the Query in Resolution

To prove:

\\[ KB \models Q \\]

resolution must be applied to:

\\[ KB \land \neg Q \\]

Do not add (Q) directly.

---

## 89. Performing Resolution Before CNF Conversion

Resolution operates on clauses.

Therefore, implications and biconditionals must first be removed, and the formula must be converted into CNF.

---

## 90. Resolving Non-Complementary Literals

Resolution requires a literal and its complement.

Valid pair:

\\[ P
\quad\text{and}\quad
\neg P \\]

Invalid pair:

\\[ P
\quad\text{and}\quad
Q \\]

---

## 91. Treating Forward Chaining as Goal-Driven

Forward chaining begins with facts, not the query.

Backward chaining begins with the query.

---

## 92. Ignoring Cycles in Backward Chaining

Rules such as:

\\[ A \rightarrow B \\]

\\[ B \rightarrow A \\]

may cause an infinite loop if the system does not track visited goals.

---

# Part XIII: Worked Examination Problems

## 93. Problem 1: Construct a Truth Table

Construct a truth table for:

\\[ (P \rightarrow Q) \land P \\]

### Solution

| (P) | (Q) | (P \rightarrow Q) | ((P \rightarrow Q) \land P) |
| --: | --: | ----------------: | --------------------------: |
|   T |   T |                 T |                           T |
|   T |   F |                 F |                           F |
|   F |   T |                 T |                           F |
|   F |   F |                 T |                           F |

The expression is true only when both (P) and (Q) are true.

---

## 94. Problem 2: Determine the Formula Type

Classify:

\\[ (P \rightarrow Q) \lor (Q \rightarrow P) \\]

### Solution

Replace implications:

\\[ (\neg P \lor Q) \lor (\neg Q \lor P) \\]

Rearrange:

\\[ P \lor \neg P \lor Q \lor \neg Q \\]

This is always true.

Therefore, the formula is a:

\\[ \boxed{\text{Tautology}} \\]

---

## 95. Problem 3: Convert to CNF

Convert:

\\[ \neg(P \rightarrow Q) \\]

### Solution

Eliminate implication:

\\[ \neg(\neg P \lor Q) \\]

Apply De Morgan's law:

\\[ P \land \neg Q \\]

Therefore:

\\[ \boxed{P \land \neg Q} \\]

---

## 96. Problem 4: Convert to CNF

Convert:

\\[ (P \lor Q) \rightarrow R \\]

### Solution

Eliminate implication:

\\[ \neg(P \lor Q) \lor R \\]

Apply De Morgan's law:

\\[ (\neg P \land \neg Q) \lor R \\]

Distribute:

\\[ (\neg P \lor R)
\land
(\neg Q \lor R) \\]

Therefore:

\\[ \boxed{
(\neg P \lor R)
\land
(\neg Q \lor R)
} \\]

---

## 97. Problem 5: Resolution Proof

Given:

\\[ A \rightarrow B \\]

\\[ B \rightarrow C \\]

\\[ C \rightarrow D \\]

\\[ A \\]

Prove:

\\[ D \\]

### Solution

Convert to clauses:

\\[ C_1: \neg A \lor B \\]

\\[ C_2: \neg B \lor C \\]

\\[ C_3: \neg C \lor D \\]

\\[ C_4: A \\]

Negated query:

\\[ C_5: \neg D \\]

Resolution:

\\[ C_1 + C_4 \Rightarrow B \\]

\\[ B + C_2 \Rightarrow C \\]

\\[ C + C_3 \Rightarrow D \\]

\\[ D + C_5 \Rightarrow \Box \\]

Therefore:

\\[ \boxed{KB \models D} \\]

---

## 98. Problem 6: Forward Chaining

Facts:

\\[ P,\ Q \\]

Rules:

\\[ P \land Q \rightarrow R \\]

\\[ R \rightarrow S \\]

\\[ S \land Q \rightarrow T \\]

Find all derivable facts.

### Solution

Initial facts:

\\[ P,\ Q \\]

Since (P) and (Q) are true:

\\[ R \\]

Since (R) is true:

\\[ S \\]

Since (S) and (Q) are true:

\\[ T \\]

Final set:

\\[ \boxed{{P,\ Q,\ R,\ S,\ T}} \\]

---

## 99. Problem 7: Backward Chaining

Using the knowledge base from Problem 6, prove (T).

### Solution

Goal:

\\[ T \\]

Rule:

\\[ S \land Q \rightarrow T \\]

Subgoals:

\\[ S,\ Q \\]

(Q) is a known fact.

To prove (S), use:

\\[ R \rightarrow S \\]

Subgoal:

\\[ R \\]

To prove (R), use:

\\[ P \land Q \rightarrow R \\]

Subgoals:

\\[ P,\ Q \\]

Both are facts.

Therefore:

\\[ R \Rightarrow S \Rightarrow T \\]

Thus:

\\[ \boxed{T\text{ is proved}} \\]

---

# Part XIV: Practice Questions

## 100. Very Short-Answer Questions

1. Define propositional logic.
2. What is a proposition?
3. Give two examples of statements that are not propositions.
4. What is a propositional symbol?
5. Define a well-formed formula.
6. What is an interpretation?
7. Define a model.
8. What is a tautology?
9. What is a contradiction?
10. What is a contingent formula?
11. Define logical entailment.
12. What is a literal?
13. What is a clause?
14. What is a unit clause?
15. Define conjunctive normal form.
16. What is a resolvent?
17. What does the empty clause represent?
18. What is proof by refutation?
19. Define forward chaining.
20. Define backward chaining.
21. What is a Horn clause?
22. What is a definite clause?
23. State one limitation of propositional logic.
24. What is the difference between syntax and semantics?
25. State the implication-elimination equivalence.

---

## 101. Short-Answer Questions

1. Explain the syntax of propositional logic.
2. Explain the semantics of propositional logic.
3. Distinguish between satisfiability and validity.
4. Explain the truth conditions of implication.
5. Explain logical equivalence with two examples.
6. Explain logical entailment using an example.
7. What is CNF? Give three examples.
8. List the steps for converting a formula into CNF.
9. Explain the resolution rule with an example.
10. Explain proof by resolution.
11. Why is the negation of the query added during resolution?
12. Explain the importance of the empty clause.
13. Write the steps of the propositional resolution algorithm.
14. Explain the soundness and completeness of resolution.
15. Describe any four resolution strategies.
16. Explain forward chaining with an example.
17. Explain backward chaining with an example.
18. Compare forward and backward chaining.
19. Explain Horn clauses and their importance.
20. Discuss five limitations of propositional logic.

---

## 102. Truth Table Practice

Construct truth tables for the following formulas:

1. (\neg P \lor Q)
2. (P \land (P \rightarrow Q))
3. ((P \lor Q) \rightarrow R)
4. (P \leftrightarrow Q)
5. (\neg(P \land Q))
6. ((P \rightarrow Q) \land (Q \rightarrow P))
7. ((P \land Q) \rightarrow P)
8. (P \lor (Q \land R))
9. ((P \lor Q) \land \neg P)
10. ((P \rightarrow Q) \lor (Q \rightarrow P))

For each formula, determine whether it is:

* Valid
* Unsatisfiable
* Contingent

---

## 103. CNF Conversion Practice

Convert the following formulas into CNF:

1. (P \rightarrow Q)
2. (P \leftrightarrow Q)
3. (\neg(P \lor Q))
4. (P \rightarrow (Q \land R))
5. ((P \land Q) \rightarrow R)
6. (P \lor (Q \land R))
7. (\neg(P \rightarrow Q))
8. ((P \lor Q) \rightarrow R)
9. (P \rightarrow (Q \rightarrow R))
10. ((P \rightarrow Q) \land (Q \rightarrow R))
11. (\neg(P \land (Q \lor R)))
12. ((P \leftrightarrow Q) \rightarrow R)
13. ((P \rightarrow Q) \lor R)
14. (\neg(P \leftrightarrow Q))
15. ((P \land Q) \lor (R \land S))

---

## 104. Resolution Practice

### Question 1

Given:

\\[ P \rightarrow Q \\]

\\[ P \\]

Use resolution to prove:

\\[ Q \\]

---

### Question 2

Given:

\\[ P \rightarrow Q \\]

\\[ Q \rightarrow R \\]

\\[ P \\]

Use resolution to prove:

\\[ R \\]

---

### Question 3

Given:

\\[ A \lor B \\]

\\[ A \rightarrow C \\]

\\[ B \rightarrow C \\]

Prove:

\\[ C \\]

---

### Question 4

Given:

\\[ A \rightarrow B \\]

\\[ B \rightarrow C \\]

\\[ C \rightarrow D \\]

\\[ A \\]

Prove:

\\[ D \\]

---

### Question 5

Given:

\\[ P \lor Q \\]

\\[ \neg P \lor R \\]

\\[ \neg Q \lor R \\]

Prove:

\\[ R \\]

---

### Question 6

Given:

\\[ A \rightarrow B \\]

\\[ A \rightarrow C \\]

\\[ B \land C \rightarrow D \\]

\\[ A \\]

Prove:

\\[ D \\]

---

### Question 7

Given:

\\[ P \rightarrow Q \\]

\\[ R \rightarrow S \\]

\\[ P \lor R \\]

\\[ \neg Q \\]

Prove:

\\[ S \\]

---

### Question 8

Determine whether the following clause set is satisfiable:

\\[ P \lor Q \\]

\\[ \neg P \\]

\\[ \neg Q \\]

---

## 105. Forward Chaining Practice

### Question 1

Facts:

\\[ A,\ B \\]

Rules:

\\[ A \land B \rightarrow C \\]

\\[ C \rightarrow D \\]

\\[ D \rightarrow E \\]

List all facts derived by forward chaining.

---

### Question 2

Facts:

\\[ Rain,\ Cold \\]

Rules:

\\[ Rain \rightarrow WetRoad \\]

\\[ WetRoad \land Cold \rightarrow Ice \\]

\\[ Ice \rightarrow Slippery \\]

Can the system infer (Slippery)?

---

### Question 3

Facts:

\\[ P,\ R \\]

Rules:

\\[ P \rightarrow Q \\]

\\[ Q \land R \rightarrow S \\]

\\[ S \rightarrow T \\]

\\[ T \land P \rightarrow U \\]

Find the complete set of derived facts.

---

### Question 4

Facts:

\\[ HasFever,\ HasCough \\]

Rules:

\\[ HasFever \land HasCough \rightarrow PossibleFlu \\]

\\[ PossibleFlu \rightarrow RecommendTest \\]

\\[ RecommendTest \rightarrow VisitDoctor \\]

Show the order in which the conclusions are derived.

---

## 106. Backward Chaining Practice

### Question 1

Facts:

\\[ A,\ B \\]

Rules:

\\[ A \land B \rightarrow C \\]

\\[ C \rightarrow D \\]

\\[ D \rightarrow E \\]

Use backward chaining to prove (E).

---

### Question 2

Facts:

\\[ HasBattery,\ HasFuel \\]

Rules:

\\[ HasBattery \land HasFuel \rightarrow CanStart \\]

\\[ CanStart \rightarrow EngineRuns \\]

Use backward chaining to determine whether (EngineRuns) is true.

---

### Question 3

Facts:

\\[ P,\ Q \\]

Rules:

\\[ P \rightarrow R \\]

\\[ Q \rightarrow S \\]

\\[ R \land S \rightarrow T \\]

Construct the backward-chaining goal tree for (T).

---

### Question 4

Facts:

\\[ HighTemperature,\ SmokeDetected \\]

Rules:

\\[ HighTemperature \land SmokeDetected \rightarrow PossibleFire \\]

\\[ PossibleFire \rightarrow ActivateAlarm \\]

\\[ ActivateAlarm \rightarrow NotifySecurity \\]

Use backward chaining to prove (NotifySecurity).

---

## 107. Long-Answer Questions

1. Explain propositional logic in detail, including its syntax, semantics, models, satisfiability, validity, and entailment.

2. Describe the complete procedure for converting a propositional formula into CNF. Illustrate each step with a suitable example.

3. Explain proof by resolution. Prove a non-trivial conclusion from a propositional knowledge base using resolution refutation.

4. Write and explain the propositional resolution algorithm. Discuss its soundness, completeness, and computational limitations.

5. Explain forward chaining and backward chaining with algorithms, worked examples, advantages, limitations, and applications.

6. Compare resolution, forward chaining, and backward chaining as inference methods.

7. Discuss the limitations of propositional logic. Explain how first-order logic addresses some of these limitations.

8. Explain Horn clauses, definite clauses, and goal clauses. Discuss their importance in rule-based inference.

---

# Part XV: Selected Answer Key

## 108. CNF Answers

### 1. (P \rightarrow Q)

\\[ \boxed{\neg P \lor Q} \\]

### 2. (P \leftrightarrow Q)

\\[ \boxed{
(\neg P \lor Q)
\land
(\neg Q \lor P)
} \\]

### 3. (\neg(P \lor Q))

\\[ \boxed{\neg P \land \neg Q} \\]

### 4. (P \rightarrow (Q \land R))

\\[ \boxed{
(\neg P \lor Q)
\land
(\neg P \lor R)
} \\]

### 5. ((P \land Q) \rightarrow R)

\\[ \boxed{\neg P \lor \neg Q \lor R} \\]

### 6. (P \lor (Q \land R))

\\[ \boxed{
(P \lor Q)
\land
(P \lor R)
} \\]

### 7. (\neg(P \rightarrow Q))

\\[ \boxed{P \land \neg Q} \\]

### 8. ((P \lor Q) \rightarrow R)

\\[ \boxed{
(\neg P \lor R)
\land
(\neg Q \lor R)
} \\]

### 9. (P \rightarrow (Q \rightarrow R))

First:

\\[ Q \rightarrow R \equiv \neg Q \lor R \\]

Then:

\\[ P \rightarrow (\neg Q \lor R) \\]

Therefore:

\\[ \boxed{\neg P \lor \neg Q \lor R} \\]

### 10. ((P \rightarrow Q) \land (Q \rightarrow R))

\\[ \boxed{
(\neg P \lor Q)
\land
(\neg Q \lor R)
} \\]

### 11. (\neg(P \land (Q \lor R)))

\\[ \neg P \lor \neg(Q \lor R) \\]

\\[ \neg P \lor (\neg Q \land \neg R) \\]

Therefore:

\\[ \boxed{
(\neg P \lor \neg Q)
\land
(\neg P \lor \neg R)
} \\]

---

## 109. Resolution Answer: Clause Satisfiability

Given:

\\[ P \lor Q \\]

\\[ \neg P \\]

\\[ \neg Q \\]

Resolve:

\\[ P \lor Q \\]

with:

\\[ \neg P \\]

to obtain:

\\[ Q \\]

Then resolve:

\\[ Q \\]

with:

\\[ \neg Q \\]

to obtain:

\\[ \Box \\]

Therefore, the clause set is:

\\[ \boxed{\text{Unsatisfiable}} \\]

---

## 110. Forward Chaining Answer

Facts:

\\[ A,\ B \\]

Rules:

\\[ A \land B \rightarrow C \\]

\\[ C \rightarrow D \\]

\\[ D \rightarrow E \\]

Derived sequence:

\\[ A,\ B \\]

\\[ A \land B \Rightarrow C \\]

\\[ C \Rightarrow D \\]

\\[ D \Rightarrow E \\]

Final set:

\\[ \boxed{{A,\ B,\ C,\ D,\ E}} \\]

---

# Part XVI: Quick Revision Sheet

## 111. Key Definitions

| Term              | Definition                                              |
| ----------------- | ------------------------------------------------------- |
| Proposition       | A statement that is either true or false                |
| Syntax            | Rules for constructing valid formulas                   |
| Semantics         | Meaning and truth of formulas                           |
| Model             | Interpretation in which a formula is true               |
| Satisfiable       | True in at least one interpretation                     |
| Valid             | True in every interpretation                            |
| Unsatisfiable     | False in every interpretation                           |
| Entailment        | Conclusion is true in every model of the knowledge base |
| Literal           | A proposition or its negation                           |
| Clause            | Disjunction of literals                                 |
| CNF               | Conjunction of clauses                                  |
| Resolution        | Inference by eliminating complementary literals         |
| Empty clause      | Contradiction                                           |
| Forward chaining  | Data-driven inference                                   |
| Backward chaining | Goal-driven inference                                   |
| Horn clause       | Clause with at most one positive literal                |

---

## 112. Essential Equivalences

\\[ P \rightarrow Q
\equiv
\neg P \lor Q \\]

\\[ P \leftrightarrow Q
\equiv
(P \rightarrow Q) \land (Q \rightarrow P) \\]

\\[ \neg(P \land Q)
\equiv
\neg P \lor \neg Q \\]

\\[ \neg(P \lor Q)
\equiv
\neg P \land \neg Q \\]

\\[ P \lor (Q \land R)
\equiv
(P \lor Q) \land (P \lor R) \\]

\\[ \neg(P \rightarrow Q)
\equiv
P \land \neg Q \\]

---

## 113. Resolution Proof Pattern

To prove:

\\[ KB \models \alpha \\]

use:

\\[ KB \land \neg \alpha \\]

Then:

1. Convert to CNF.
2. Extract clauses.
3. Resolve complementary literals.
4. Derive new clauses.
5. Continue until the empty clause appears.

If:

\\[ \Box \\]

is derived, then:

\\[ \boxed{KB \models \alpha} \\]

---

## 114. Chaining Memory Aid

### Forward chaining

> Start with what you know and determine what follows.

\\[ Facts \rightarrow Conclusions \\]

### Backward chaining

> Start with what you want to prove and determine what is required.

\\[ Goal \rightarrow Supporting\ facts \\]

---

## 115. High-Probability Examination Topics

Students should be prepared to:

1. Define syntax, semantics, satisfiability, validity, and entailment.
2. Construct truth tables.
3. Convert formulas into CNF.
4. Apply the resolution rule.
5. Prove conclusions using resolution refutation.
6. Write the resolution algorithm.
7. Explain the empty clause.
8. Compare forward and backward chaining.
9. Trace a chaining algorithm over a rule base.
10. Discuss limitations of propositional logic.
11. Explain Horn clauses.
12. Differentiate valid, satisfiable, contingent, and unsatisfiable formulas.
