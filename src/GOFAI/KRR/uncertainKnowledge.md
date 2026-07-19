# Handling Uncertain Knowledge

## 1. Introduction

In real-world environments, an intelligent agent rarely possesses complete and perfectly reliable information. The agent may have to make decisions even when:

* Sensor readings are inaccurate.
* Available data are incomplete.
* The environment is stochastic.
* Different causes can produce the same observation.
* The outcome of an action cannot be predicted with certainty.
* Human knowledge is vague or inconsistent.

Therefore, artificial intelligence systems require methods for **representing and reasoning with uncertainty**.

Probability theory provides a mathematical framework for:

1. Representing uncertain beliefs.
2. Combining prior knowledge with new evidence.
3. Predicting unknown events.
4. Diagnosing hidden causes.
5. Selecting rational actions.

---

# 2. Handling Uncertain Knowledge

## 2.1 Meaning of Uncertain Knowledge

Uncertain knowledge is knowledge whose truth cannot be determined with complete certainty.

For example:

* “The patient may have influenza.”
* “It will probably rain tomorrow.”
* “The machine is likely to fail.”
* “The email may be spam.”
* “A student with high attendance is likely to pass.”

These statements cannot normally be represented adequately using only classical true-or-false logic.

In classical logic: Rain = True  or  Rain = False

In probabilistic reasoning: P(Rain)=0.75. 

This means there is a 75% probability that rain will occur.

---

## 2.2 Sources of Uncertainty

### 1. Partial observability

The agent cannot observe the complete state of the environment.

Example: A medical system cannot directly observe a disease; it observes symptoms and test results.

### 2. Noisy sensors

Sensors may provide inaccurate measurements.

Example: A temperature sensor may show \\(39^\circ C\\) even when the actual temperature is \\(38.5^\circ C\\).

### 3. Incomplete knowledge

The agent may not know all the rules governing the environment.

### 4. Stochastic behavior

Some events are inherently random.

Example: Even when a coin is fair, the result of the next toss is uncertain.

### 5. Ambiguity

The same evidence may have multiple possible interpretations.

Example: Fever may indicate influenza, dengue, infection, or another illness.

### 6. Dynamic environments

The state of the environment may change while the agent is reasoning.

### 7. Uncertain actions

An action may not always produce the expected result.

Example: A medicine may cure one patient but fail for another.

---

## 2.3 Approaches to Handling Uncertainty

Common approaches include:

* Probability theory
* Bayesian reasoning
* Bayesian networks
* Certainty factors
* Fuzzy logic
* Dempster–Shafer theory
* Markov models

This syllabus primarily focuses on **probability theory and Bayesian networks**.

---

# 3. Basic Concepts of Probability

## 3.1 Experiment

An experiment is a process that produces an observable result.

Examples:

* Tossing a coin
* Rolling a die
* Testing a patient
* Classifying an email

---

## 3.2 Sample Space

The sample space is the set of all possible outcomes of an experiment.

It is usually represented by (\Omega).

For a coin toss:

\\[ \Omega={Head,Tail}
\\]

For a die roll:

\\[ \Omega={1,2,3,4,5,6} \\]

---

## 3.3 Event

An event is a set of one or more outcomes from the sample space.

Example:

\\[ A={\text{even number on a die}} \\]

Therefore:

\\[ A={2,4,6} \\]

---

## 3.4 Probability

The probability of an event (A) is represented as:

\\[ P(A) \\]

It satisfies:

\\[ 0\leq P(A)\leq 1 \\]

Interpretation:

* (P(A)=0): (A) is impossible.
* (P(A)=1): (A) is certain.
* (0<P(A)<1): (A) is uncertain.

---

## 3.5 Fundamental Probability Axioms

### Axiom 1: Non-negativity

\\[ P(A)\geq 0 \\]

### Axiom 2: Normalization

\\[ P(\Omega)=1 \\]

### Axiom 3: Additivity

For mutually exclusive events (A) and (B):

\\[ P(A\cup B)=P(A)+P(B) \\]

---

## 3.6 Complement Rule

The complement of (A), written as (\neg A) or (A^c), means that (A) does not occur.

\\[ P(\neg A)=1-P(A) \\]

### Example

If:

\\[ P(Rain)=0.7 \\]

then:

\\[ P(\neg Rain)=1-0.7=0.3 \\]

---

## 3.7 Joint Probability

The joint probability of (A) and (B) is the probability that both events occur.

\\[ P(A\land B) \\]

or:

\\[ P(A,B) \\]

Example:

\\[ P(Rain,Traffic) \\]

means the probability that it rains and there is traffic.

---

## 3.8 Marginal Probability

A marginal probability is the probability of a single event obtained by summing over the other variables.

\\[ P(A)=\sum_b P(A,b) \\]

For a Boolean variable (B):

\\[ P(A)=P(A,B)+P(A,\neg B) \\]

---

## 3.9 Conditional Probability

Conditional probability represents the probability of an event (A) after learning that event (B) has occurred.

\\[ P(A\mid B)=\frac{P(A\land B)}{P(B)} \\]

where:

\\[ P(B)>0 \\]

### Example

Suppose:

\\[ P(Fever\land Flu)=0.24 \\]

and:

\\[ P(Fever)=0.30 \\]

Then:

\\[ P(Flu\mid Fever)
================

\frac{P(Flu\land Fever)}{P(Fever)} \\]

\\[ P(Flu\mid Fever)
================

# \frac{0.24}{0.30}

0.8 \\]

Thus, the probability that a patient has flu given fever is 0.8.

---

## 3.10 Product Rule

The conditional probability formula can be rearranged as:

\\[ P(A\land B)=P(A\mid B)P(B) \\]

Similarly:

\\[ P(A\land B)=P(B\mid A)P(A) \\]

Therefore:

\\[ P(A\mid B)P(B)=P(B\mid A)P(A) \\]

This relationship forms the basis of Bayes’ rule.

---

## 3.11 Independence

Two events (A) and (B) are independent when knowing one does not change the probability of the other.

\\[ P(A\mid B)=P(A) \\]

Equivalently:

\\[ P(B\mid A)=P(B) \\]

and:

\\[ P(A\land B)=P(A)P(B) \\]

### Example

The result of one fair coin toss is independent of the result of another fair coin toss.

---

## 3.12 Conditional Independence

Two variables (A) and (B) are conditionally independent given (C) when:

\\[ P(A\mid B,C)=P(A\mid C) \\]

This is written as:

\\[ A\perp B\mid C \\]

Conditional independence is central to Bayesian networks because it allows a large joint probability distribution to be represented compactly.

---

# 4. Random Variables

## 4.1 Definition

A random variable is a variable whose possible values represent uncertain outcomes.

It maps outcomes from a sample space to values.

Random variables are usually written using capital letters:

\\[ X,Y,Z \\]

Specific values are written in lowercase:

\\[ x,y,z \\]

---

## 4.2 Examples of Random Variables

* (Weather\in{Sunny,Rainy,Cloudy})
* (Disease\in{Present,Absent})
* (ExamScore\in{0,1,\dots,100})
* (Temperature\in\mathbb{R})
* (Traffic\in{Low,Medium,High})

---

## 4.3 Types of Random Variables

### 1. Discrete random variable

A discrete random variable has a finite or countable set of values.

Examples:

* Number of students
* Die result
* Disease status
* Weather category

For a discrete random variable (X):

\\[ P(X=x) \\]

represents the probability that (X) takes value (x).

### 2. Continuous random variable

A continuous random variable can take any value within an interval.

Examples:

* Temperature
* Height
* Weight
* Time
* Speed

For continuous variables, probabilities are represented using probability density functions.

\\[ P(a\leq X\leq b)=\int_a^b f(x),dx \\]

---

## 4.4 Boolean Random Variable

A Boolean random variable has only two values:

\\[ X\in{True,False} \\]

Examples:

* Rain
* Disease
* Alarm
* Burglary
* Spam

For a Boolean variable (Rain):

\\[ P(Rain)+P(\neg Rain)=1 \\]

---

## 4.5 Domain of a Random Variable

The domain of a random variable is the set of values that it can take.

Example:

\\[ Domain(Weather)={Sunny,Rainy,Cloudy} \\]

---

## 4.6 Probability Distribution

A probability distribution specifies the probability of every possible value of a random variable.

Example:

| Weather | Probability |
| ------- | ----------: |
| Sunny   |        0.50 |
| Cloudy  |        0.20 |
| Rainy   |        0.30 |

The probabilities must sum to 1:

\\[ 0.50+0.20+0.30=1 \\]

---

## 4.7 Probability Mass Function

For a discrete random variable (X), the probability mass function is:

\\[ P(X=x) \\]

It must satisfy:

\\[ P(X=x)\geq 0 \\]

and:

\\[ \sum_x P(X=x)=1 \\]

---

## 4.8 Probability Density Function

For a continuous random variable (X), the probability density function is written as:

\\[ f_X(x) \\]

It satisfies:

\\[ f_X(x)\geq 0 \\]

and:

\\[ \int_{-\infty}^{\infty} f_X(x),dx=1 \\]

For a continuous variable:

\\[ P(X=x)=0 \\]

Probabilities are calculated over intervals.

---

# 5. Prior Probability

## 5.1 Definition

A prior probability represents an agent’s belief about an event before receiving new evidence.

It is written as:

\\[ P(H) \\]

where (H) is a hypothesis.

### Example

Suppose 2% of people in a population have a particular disease.

\\[ P(Disease)=0.02 \\]

This is the prior probability of disease before observing any symptoms or test results.

---

## 5.2 Purpose of Prior Probability

Prior probability represents:

* Historical frequency
* Existing knowledge
* Expert belief
* Population-level information
* Knowledge before observing the current evidence

---

## 5.3 Types of Priors

### Informative prior

Based on previous studies, expert knowledge, or historical data.

### Uniform prior

All possible values are initially considered equally likely.

### Subjective prior

Based on personal or expert belief.

### Empirical prior

Estimated from observed data.

---

# 6. Likelihood

## 6.1 Definition

Likelihood is the probability of observing evidence (E) assuming that a hypothesis (H) is true.

\\[ P(E\mid H) \\]

### Example

Suppose 95% of people who have a disease receive a positive test result.

\\[ P(Positive\mid Disease)=0.95 \\]

This is the likelihood of a positive result under the disease hypothesis.

---

## 6.2 Likelihood Versus Posterior Probability

These two expressions are different:

\\[ P(Positive\mid Disease) \\]

and:

\\[ P(Disease\mid Positive) \\]

The first is the probability of a positive test among diseased people.

The second is the probability of disease among people who received a positive result.

Confusing these quantities is known as the **inverse probability fallacy** or **prosecutor’s fallacy**.

---

# 7. Posterior Probability

## 7.1 Definition

Posterior probability is the updated probability of a hypothesis after observing evidence.

\\[ P(H\mid E) \\]

It combines prior knowledge and new evidence.

### Example

\\[ P(Disease\mid Positive) \\]

means the probability that a person has a disease after receiving a positive test result.

---

## 7.2 Prior-to-Posterior Update

Bayesian reasoning can be summarized as:

\\[ \text{Prior belief}+\text{New evidence}\rightarrow\text{Posterior belief} \\]

More precisely:

\\[ Posterior\propto Likelihood\times Prior \\]

---

## 7.3 Prior, Likelihood, and Posterior

| Concept    | Expression   | Meaning                                      |
| ---------- | ------------ | -------------------------------------------- |
| Prior      | (P(H))       | Belief before evidence                       |
| Likelihood | (P(E\mid H)) | Probability of evidence under the hypothesis |
| Evidence   | (P(E))       | Overall probability of evidence              |
| Posterior  | (P(H\mid E)) | Updated belief after evidence                |

---

# 8. Full Joint Probability Distribution

## 8.1 Definition

A full joint probability distribution specifies the probability of every possible combination of values of all random variables in a domain.

For variables:

\\[ X_1,X_2,\dots,X_n \\]

the full joint distribution is:

\\[ P(X_1,X_2,\dots,X_n) \\]

---

## 8.2 Example with Two Boolean Variables

Consider:

* (Rain)
* (Traffic)

The full joint distribution contains four combinations.

| Rain  | Traffic | Probability |
| ----- | ------- | ----------: |
| True  | True    |        0.30 |
| True  | False   |        0.10 |
| False | True    |        0.20 |
| False | False   |        0.40 |

The probabilities must sum to 1:

\\[ 0.30+0.10+0.20+0.40=1 \\]

---

## 8.3 Calculating Marginal Probability

To calculate (P(Rain)), sum all rows where (Rain=True):

\\[ P(Rain)=P(Rain,Traffic)+P(Rain,\neg Traffic) \\]

\\[ P(Rain)=0.30+0.10=0.40 \\]

Similarly:

\\[ P(Traffic)=0.30+0.20=0.50 \\]

---

## 8.4 Calculating Conditional Probability

To calculate:

\\[ P(Rain\mid Traffic) \\]

use:

\\[ P(Rain\mid Traffic)
===================

\frac{P(Rain,Traffic)}{P(Traffic)} \\]

\\[ P(Rain\mid Traffic)
===================

# \frac{0.30}{0.50}

0.60 \\]

---

## 8.5 Inference Using a Full Joint Distribution

Probabilistic inference means calculating the probability distribution of one or more query variables given evidence.

General form:

\\[ P(Query\mid Evidence) \\]

Let:

* (X) be the query variable.
* (e) be observed evidence.
* (Y) be hidden or unobserved variables.

Then:

\\[ P(X\mid e)=\alpha\sum_Y P(X,e,Y) \\]

where (\alpha) is a normalization constant.

---

## 8.6 Normalization Constant

The normalization constant ensures that the final probabilities sum to 1.

\\[ \alpha=\frac{1}{P(e)} \\]

For a Boolean query variable (X):

\\[ P(X\mid e)
==========

\alpha
\left[
P(X,e),P(\neg X,e)
\right \\]
]

The values are divided by their sum.

---

## 8.7 Example: Inference from a Full Joint Distribution

Consider three Boolean variables:

* (C): Cloudy
* (R): Rain
* (W): Wet grass

Suppose the relevant joint probabilities are:

| Cloudy | Rain  | Wet grass | Probability |
| ------ | ----- | --------- | ----------: |
| True   | True  | True      |        0.25 |
| True   | False | True      |        0.15 |
| False  | True  | True      |        0.10 |
| False  | False | True      |        0.05 |
| True   | True  | False     |        0.05 |
| True   | False | False     |        0.10 |
| False  | True  | False     |        0.05 |
| False  | False | False     |        0.25 |

Find:

\\[ P(Rain\mid WetGrass) \\]

### Step 1: Calculate (P(Rain,WetGrass))

Sum the rows where (Rain=True) and (WetGrass=True):

\\[ P(Rain,WetGrass)=0.25+0.10=0.35 \\]

### Step 2: Calculate (P(WetGrass))

\\[ P(WetGrass)=0.25+0.15+0.10+0.05 \\]

\\[ P(WetGrass)=0.55 \\]

### Step 3: Apply conditional probability

\\[ P(Rain\mid WetGrass)
====================

\frac{0.35}{0.55} \\]

\\[ P(Rain\mid WetGrass)\approx 0.636 \\]

Therefore, the probability of rain given that the grass is wet is approximately 63.6%.

---

## 8.8 Enumeration Method

The general enumeration procedure is:

1. Identify the query variable.
2. Identify observed evidence.
3. Identify hidden variables.
4. Select rows consistent with the query and evidence.
5. Sum over the hidden variables.
6. Normalize the results.

---

## 8.9 Limitations of Full Joint Distribution

Suppose there are (n) Boolean random variables.

The full joint distribution requires:

\\[ 2^n \\]

entries.

Examples:

| Number of Boolean variables | Joint assignments |
| --------------------------: | ----------------: |
|                           2 |                 4 |
|                           5 |                32 |
|                          10 |             1,024 |
|                          20 |         1,048,576 |
|                          30 |     1,073,741,824 |

Therefore, full joint distributions become impractical as the number of variables increases.

Bayesian networks address this problem by exploiting conditional independence.

---

# 9. Bayes’ Rule

The syllabus phrase “Bayes r Rule” refers to **Bayes’ rule** or **Bayes’ theorem**.

## 9.1 Derivation

From the product rule:

\\[ P(A\land B)=P(A\mid B)P(B) \\]

Also:

\\[ P(A\land B)=P(B\mid A)P(A) \\]

Equating the two expressions:

\\[ P(A\mid B)P(B)=P(B\mid A)P(A) \\]

Therefore:

\\[ \boxed{
P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B)}
} \\]

---

## 9.2 Bayes’ Rule for Hypothesis and Evidence

Let:

* (H) = hypothesis
* (E) = evidence

Then:

\\[ P(H\mid E)
==========

\frac{P(E\mid H)P(H)}{P(E)} \\]

Where:

* (P(H)) is the prior.
* (P(E\mid H)) is the likelihood.
* (P(E)) is the evidence or normalizing constant.
* (P(H\mid E)) is the posterior.

---

## 9.3 Expanded Denominator

For a Boolean hypothesis (H):

\\[ P(E)
====

P(E\mid H)P(H)
+
P(E\mid \neg H)P(\neg H) \\]

Therefore:

\\[ P(H\mid E)
==========

\frac{P(E\mid H)P(H)}
{P(E\mid H)P(H)+P(E\mid\neg H)P(\neg H)} \\]

---

# 10. Solved Example: Medical Diagnosis

Suppose:

\\[ P(Disease)=0.01 \\]

Therefore:

\\[ P(\neg Disease)=0.99 \\]

The test sensitivity is:

\\[ P(Positive\mid Disease)=0.95 \\]

The false-positive rate is:

\\[ P(Positive\mid\neg Disease)=0.05 \\]

Find:

\\[ P(Disease\mid Positive) \\]

Using Bayes’ rule:

\\[ P(Disease\mid Positive)
=======================

\frac{P(Positive\mid Disease)P(Disease)}
{P(Positive)} \\]

First calculate (P(Positive)):

\\[ P(Positive)
===========

P(Positive\mid Disease)P(Disease)
+
P(Positive\mid\neg Disease)P(\neg Disease) \\]

\\[ P(Positive)
===========

(0.95)(0.01)+(0.05)(0.99) \\]

\\[ P(Positive)=0.0095+0.0495=0.059 \\]

Therefore:

\\[ P(Disease\mid Positive)
=======================

\frac{0.95\times0.01}{0.059} \\]

\\[ P(Disease\mid Positive)
=======================

\frac{0.0095}{0.059}
\approx0.161 \\]

Thus:

\\[ \boxed{P(Disease\mid Positive)\approx16.1%} \\]

Even though the test has 95% sensitivity, the probability of disease after a positive result is only about 16.1% because the disease is rare and false positives occur.

---

# 11. Natural-Frequency Interpretation

Consider 10,000 people.

The expected number with the disease is:

\\[ 10,000\times0.01=100 \\]

True positives:

\\[ 100\times0.95=95 \\]

People without the disease:

\\[ 10,000-100=9,900 \\]

False positives:

\\[ 9,900\times0.05=495 \\]

Total positive tests:

\\[ 95+495=590 \\]

Therefore:

\\[ P(Disease\mid Positive)
=======================

\frac{95}{590}
\approx0.161 \\]

This confirms the Bayes’ rule calculation.

---

# 12. Bayes’ Rule with Multiple Hypotheses

Suppose there are mutually exclusive and exhaustive hypotheses:

\\[ H_1,H_2,\dots,H_n \\]

Then:

\\[ P(H_i\mid E)
============

\frac{P(E\mid H_i)P(H_i)}
{\sum_{j=1}^{n}P(E\mid H_j)P(H_j)} \\]

---

## Example: Machine Fault Diagnosis

A factory has three machines:

| Machine | Share of production | Defect rate |
| ------- | ------------------: | ----------: |
| (M_1)   |                0.50 |        0.01 |
| (M_2)   |                0.30 |        0.02 |
| (M_3)   |                0.20 |        0.05 |

A defective product is selected. Find the probability that it came from (M_3).

\\[ P(M_3\mid D)
============

\frac{P(D\mid M_3)P(M_3)}
{P(D)} \\]

Calculate the total probability of a defect:

\\[ P(D)
====

(0.01)(0.50)
+
(0.02)(0.30)
+
(0.05)(0.20) \\]

\\[ P(D)=0.005+0.006+0.010=0.021 \\]

Therefore:

\\[ P(M_3\mid D)
============

\frac{0.05\times0.20}{0.021} \\]

\\[ P(M_3\mid D)
============

\frac{0.010}{0.021}
\approx0.4762 \\]

Thus, the defective product has approximately a 47.62% probability of coming from (M_3).

---

# 13. Uses of Bayes’ Rule

Bayes’ rule is used in:

* Medical diagnosis
* Spam filtering
* Fraud detection
* Machine fault diagnosis
* Speech recognition
* Computer vision
* Weather prediction
* Cybersecurity
* Student-performance prediction
* Robot localization
* Legal evidence analysis
* Recommendation systems
* Document classification
* Risk assessment

---

# 14. Bayesian Networks

## 14.1 Definition

A Bayesian network is a graphical model that represents probabilistic relationships among a set of random variables.

A Bayesian network consists of:

1. A directed acyclic graph.
2. Random variables represented by nodes.
3. Directed edges representing direct probabilistic influence.
4. A conditional probability distribution for every node.

A Bayesian network is also called a:

* Belief network
* Bayesian belief network
* Probabilistic network
* Causal network, when edges have a causal interpretation

---

## 14.2 Directed Acyclic Graph

A Bayesian network must be a **directed acyclic graph**, abbreviated as DAG.

### Directed

Each edge has a direction:

\\[ A\rightarrow B \\]

### Acyclic

There must be no directed path that starts and ends at the same node.

The following structure is not allowed:

\\[ A\rightarrow B\rightarrow C\rightarrow A \\]

---

## 14.3 Components of a Bayesian Network

### Nodes

Nodes represent random variables.

Examples:

* Burglary
* Earthquake
* Alarm
* Fever
* Disease
* Rain

### Directed edges

An edge:

\\[ X\rightarrow Y \\]

indicates that (X) directly influences the probability distribution of (Y).

(X) is called the **parent** of (Y).

(Y) is called the **child** of (X).

### Conditional probability table

Every node has a probability distribution conditioned on its parents.

For a root node:

\\[ P(X) \\]

For a non-root node:

\\[ P(X\mid Parents(X)) \\]

---

# 15. Example Bayesian Network: Burglary–Alarm Network

Consider the following variables:

* (B): Burglary
* (E): Earthquake
* (A): Alarm
* (J): John calls
* (M): Mary calls

Network structure:

```text
Burglary ───┐
            ├──> Alarm ───> JohnCalls
Earthquake ─┘       └──────> MaryCalls
```

The network represents:

* Burglary can cause the alarm.
* Earthquake can cause the alarm.
* The alarm may cause John to call.
* The alarm may cause Mary to call.

---

## 15.1 Probability Tables

### Prior probability of burglary

| (B)   | (P(B)) |
| ----- | -----: |
| True  |  0.001 |
| False |  0.999 |

### Prior probability of earthquake

| (E)   | (P(E)) |
| ----- | -----: |
| True  |  0.002 |
| False |  0.998 |

### Conditional probability of alarm

| (B)   | (E)   | (P(A=True\mid B,E)) |
| ----- | ----- | ------------------: |
| True  | True  |                0.95 |
| True  | False |                0.94 |
| False | True  |                0.29 |
| False | False |               0.001 |

### Conditional probability of John calling

| (A)   | (P(J=True\mid A)) |
| ----- | ----------------: |
| True  |              0.90 |
| False |              0.05 |

### Conditional probability of Mary calling

| (A)   | (P(M=True\mid A)) |
| ----- | ----------------: |
| True  |              0.70 |
| False |              0.01 |

---

# 16. Bayesian Network Factorization

A Bayesian network represents the full joint distribution using local conditional probabilities.

For variables:

\\[ X_1,X_2,\dots,X_n \\]

the joint distribution is:

\\[ \boxed{
P(X_1,X_2,\dots,X_n)
====================

\prod_{i=1}^{n}
P(X_i\mid Parents(X_i))
} \\]

For the burglary network:

\\[ P(B,E,A,J,M)
============

P(B)P(E)P(A\mid B,E)P(J\mid A)P(M\mid A) \\]

---

## 16.1 Example Joint Probability Calculation

Find:

\\[ P(B,\neg E,A,J,M) \\]

Using factorization:

\\[ P(B,\neg E,A,J,M)
=================

P(B)
P(\neg E)
P(A\mid B,\neg E)
P(J\mid A)
P(M\mid A) \\]

Substituting values:

# \\[ (0.001)(0.998)(0.94)(0.90)(0.70) \\]

\\[ \approx0.000591 \\]

---

# 17. Compactness of Bayesian Networks

For (n) Boolean variables, a full joint distribution requires:

\\[ 2^n-1 \\]

independent probability values.

A Bayesian network may require much fewer parameters if each node has only a small number of parents.

For a Boolean node with (k) Boolean parents, its conditional probability table requires:

\\[ 2^k \\]

probability values.

Therefore, Bayesian networks reduce storage and computation by representing conditional independence.

---

# 18. Conditional Independence in Bayesian Networks

Each node is conditionally independent of its non-descendants given its parents.

This is called the **local Markov property**.

For example, in:

\\[ Burglary\rightarrow Alarm\rightarrow JohnCalls \\]

John’s call is conditionally independent of burglary given the alarm:

\\[ P(J\mid A,B)=P(J\mid A) \\]

Once the state of the alarm is known, additional knowledge about burglary does not directly affect the probability that John calls.

---

# 19. Common Bayesian Network Structures

## 19.1 Chain Structure

\\[ A\rightarrow B\rightarrow C \\]

Examples:

\\[ Rain\rightarrow WetRoad\rightarrow Accident \\]

Without observing (B), information about (A) can affect belief about (C).

When (B) is observed:

\\[ A\perp C\mid B \\]

Thus, observing the middle node blocks the path.

---

## 19.2 Fork or Common-Cause Structure

\\[ A\leftarrow B\rightarrow C \\]

Example:

\\[ Fever\leftarrow Infection\rightarrow Weakness \\]

The common cause (B) can make (A) and (C) dependent.

When the common cause is observed:

\\[ A\perp C\mid B \\]

---

## 19.3 Collider or Common-Effect Structure

\\[ A\rightarrow B\leftarrow C \\]

Example:

\\[ Burglary\rightarrow Alarm\leftarrow Earthquake \\]

Normally, (A) and (C) are independent.

However, observing the common effect (B), or one of its descendants, can make (A) and (C) dependent.

This is called:

* Explaining away
* Collider activation
* Intercausal reasoning

---

# 20. D-Separation

## 20.1 Definition

D-separation is a graphical method for determining whether two sets of variables are conditionally independent in a Bayesian network.

A path is blocked when one of the following applies:

1. The path contains a chain (A\rightarrow B\rightarrow C) and (B) is observed.
2. The path contains a fork (A\leftarrow B\rightarrow C) and (B) is observed.
3. The path contains a collider (A\rightarrow B\leftarrow C), and neither (B) nor any descendant of (B) is observed.

If every path between two variables is blocked, the variables are d-separated.

---

## 20.2 Active and Inactive Paths

### Chain

\\[ A\rightarrow B\rightarrow C \\]

* (B) unobserved: path active.
* (B) observed: path blocked.

### Fork

\\[ A\leftarrow B\rightarrow C \\]

* (B) unobserved: path active.
* (B) observed: path blocked.

### Collider

\\[ A\rightarrow B\leftarrow C \\]

* (B) unobserved: path blocked.
* (B) observed: path active.
* A descendant of (B) observed: path may become active.

---

# 21. Reasoning in Bayesian Networks

Reasoning in a Bayesian network involves updating beliefs about variables after observing evidence.

The general inference problem is:

\\[ P(Query\mid Evidence) \\]

There are four major types of reasoning.

---

## 21.1 Predictive Reasoning

Predictive reasoning moves from cause to effect.

\\[ Cause\rightarrow Effect \\]

Example:

\\[ P(Alarm\mid Burglary) \\]

A burglary increases the probability that the alarm will sound.

Other examples:

* Disease to symptom
* Rain to wet road
* Fire to smoke
* Study effort to exam performance

Predictive reasoning is also called:

* Causal reasoning
* Forward reasoning
* Top-down reasoning

---

## 21.2 Diagnostic Reasoning

Diagnostic reasoning moves from effect to cause.

\\[ Effect\rightarrow Cause \\]

Example:

\\[ P(Burglary\mid Alarm) \\]

Although the graph edge points from burglary to alarm, Bayesian inference allows reasoning in the reverse direction.

Other examples:

* Symptom to disease
* Smoke to fire
* Failed test to machine fault
* Wet road to rain

Diagnostic reasoning is also called:

* Evidential reasoning
* Backward reasoning
* Abductive reasoning

---

## 21.3 Intercausal Reasoning

Intercausal reasoning occurs between two causes of a common effect.

Structure:

\\[ Cause_1\rightarrow Effect\leftarrow Cause_2 \\]

Example:

\\[ Burglary\rightarrow Alarm\leftarrow Earthquake \\]

Initially, burglary and earthquake may be independent.

If the alarm sounds, both become possible explanations.

If an earthquake is then confirmed, the probability of burglary decreases.

This phenomenon is known as **explaining away**.

---

## 21.4 Mixed Reasoning

Mixed reasoning combines predictive, diagnostic, and intercausal reasoning.

Example network:

\\[ Rain\rightarrow WetRoad\rightarrow Accident\leftarrow DriverError \\]

Suppose an accident is observed. The system may:

1. Reason diagnostically from accident to wet road.
2. Reason diagnostically from wet road to rain.
3. Reason intercausally between wet road and driver error.
4. Predict future road hazards.

---

# 22. Exact Inference in Bayesian Networks

Exact inference calculates the mathematically correct posterior probability.

Common methods include:

* Enumeration
* Variable elimination
* Belief propagation
* Junction-tree algorithm

---

## 22.1 Inference by Enumeration

Enumeration uses the full joint distribution implied by the Bayesian network.

For a query variable (X), evidence (e), and hidden variables (Y):

\\[ P(X\mid e)
==========

\alpha
\sum_Y P(X,e,Y) \\]

Using network factorization:

\\[ P(X,e,Y)
========

\prod_iP(X_i\mid Parents(X_i)) \\]

### General steps

1. Write the query distribution.
2. Identify hidden variables.
3. Sum over all possible values of hidden variables.
4. Multiply relevant conditional probabilities.
5. Normalize the result.

---

## 22.2 Enumeration Example

Suppose:

\\[ Rain\rightarrow WetGrass \\]

Given:

\\[ P(Rain)=0.2 \\]

\\[ P(WetGrass\mid Rain)=0.9 \\]

\\[ P(WetGrass\mid\neg Rain)=0.1 \\]

Find:

\\[ P(Rain\mid WetGrass) \\]

First:

\\[ P(WetGrass)
===========

P(WetGrass\mid Rain)P(Rain)
+
P(WetGrass\mid\neg Rain)P(\neg Rain) \\]

\\[ P(WetGrass)
===========

(0.9)(0.2)+(0.1)(0.8) \\]

\\[ P(WetGrass)=0.18+0.08=0.26 \\]

Therefore:

\\[ P(Rain\mid WetGrass)
====================

\frac{P(WetGrass\mid Rain)P(Rain)}
{P(WetGrass)} \\]

\\[ P(Rain\mid WetGrass)
====================

\frac{0.9\times0.2}{0.26} \\]

\\[ P(Rain\mid WetGrass)
====================

\frac{0.18}{0.26}
\approx0.6923 \\]

Thus:

\\[ \boxed{P(Rain\mid WetGrass)\approx69.23%} \\]

---

## 22.3 Variable Elimination

Variable elimination improves enumeration by avoiding repeated calculations.

It works by:

1. Representing conditional probability tables as factors.
2. Multiplying relevant factors.
3. Summing out hidden variables.
4. Reusing intermediate results.
5. Normalizing the final distribution.

### Advantage

It is generally more efficient than direct enumeration.

### Limitation

Its complexity depends heavily on:

* Network structure
* Elimination order
* Number of dependencies
* Size of intermediate factors

---

## 22.4 Belief Propagation

Belief propagation passes probability messages between nodes.

It is exact for:

* Trees
* Polytrees, or singly connected Bayesian networks

In networks with loops, loopy belief propagation may be used as an approximate technique.

---

# 23. Approximate Inference

Exact inference can be computationally expensive in large, densely connected networks.

Approximate methods include:

* Direct sampling
* Rejection sampling
* Likelihood weighting
* Markov chain Monte Carlo
* Gibbs sampling
* Particle filtering

These methods estimate posterior probabilities using generated samples.

---

## 23.1 Rejection Sampling

Steps:

1. Generate samples from the Bayesian network.
2. Reject samples inconsistent with the observed evidence.
3. Estimate the posterior using the remaining samples.

### Limitation

It performs poorly when the evidence is rare because most samples are rejected.

---

## 23.2 Likelihood Weighting

Evidence variables are fixed to their observed values.

Each sample receives a weight based on the likelihood of the observed evidence.

This avoids rejecting samples, but performance can degrade when there are many evidence variables.

---

## 23.3 Gibbs Sampling

Gibbs sampling begins with an assignment to non-evidence variables.

It repeatedly resamples each non-evidence variable using its conditional distribution given its Markov blanket.

After many iterations, the generated samples approximate the desired posterior distribution.

---

# 24. Markov Blanket

## 24.1 Definition

The Markov blanket of a node consists of:

* Its parents
* Its children
* The other parents of its children

Once the Markov blanket of a node is known, the node is conditionally independent of all other nodes in the network.

For node (X):

\\[ P(X\mid AllOtherVariables)
==========================

P(X\mid MarkovBlanket(X)) \\]

The Markov blanket is important in:

* Gibbs sampling
* Feature selection
* Local reasoning
* Causal analysis

---

# 25. Constructing a Bayesian Network

## 25.1 Steps

### Step 1: Identify relevant variables

Example:

* Disease
* Fever
* Cough
* Test result

### Step 2: Determine dependencies

Ask which variables directly influence which other variables.

### Step 3: Choose an ordering

A causal ordering is usually preferred.

Example:

\\[ Disease\rightarrow Symptoms\rightarrow Diagnosis \\]

### Step 4: Draw directed edges

Connect direct dependencies only.

### Step 5: Ensure the graph is acyclic

There must be no directed cycles.

### Step 6: Assign prior probabilities

Root nodes receive prior probability distributions.

### Step 7: Construct conditional probability tables

Every non-root node receives a probability distribution conditioned on its parents.

### Step 8: Validate the model

Check:

* Whether each CPT row sums to 1.
* Whether the graph represents intended dependencies.
* Whether important variables are missing.
* Whether unnecessary edges exist.

---

# 26. Example: Student Performance Bayesian Network

Variables:

* (S): Studies regularly
* (A): Good attendance
* (K): Strong knowledge
* (P): Passes exam

Possible network:

```text
Studies ─────> Knowledge ─────> Pass
                   ^
                   |
Attendance ────────┘
```

Factorization:

\\[ P(S,A,K,P)
==========

P(S)P(A)P(K\mid S,A)P(P\mid K) \\]

Possible reasoning:

### Predictive

\\[ P(Pass\mid Studies) \\]

### Diagnostic

\\[ P(Knowledge\mid Pass) \\]

### Intercausal

If knowledge is high, studying and attendance become alternative explanations.

---

# 27. Bayesian Networks Versus Full Joint Distributions

| Basis                 | Full joint distribution      | Bayesian network                             |
| --------------------- | ---------------------------- | -------------------------------------------- |
| Representation        | Table                        | Directed acyclic graph and CPTs              |
| Independence          | Not explicitly represented   | Explicitly represented                       |
| Storage               | Exponential in general       | Often much smaller                           |
| Interpretation        | Difficult for many variables | Graphically understandable                   |
| Inference             | Direct but expensive         | Structured algorithms                        |
| Causal interpretation | Usually absent               | Possible when properly constructed           |
| Scalability           | Poor                         | Better, but inference can still be difficult |

---

# 28. Bayesian Networks Versus Rule-Based Systems

| Feature                | Rule-based system           | Bayesian network                         |
| ---------------------- | --------------------------- | ---------------------------------------- |
| Knowledge form         | IF–THEN rules               | Probabilistic graph                      |
| Uncertainty            | Limited unless extended     | Directly represented                     |
| Contradictory evidence | Difficult to combine        | Combined probabilistically               |
| Direction of reasoning | Usually forward or backward | Multiple directions                      |
| Learning from data     | Not inherent                | Parameters and structures can be learned |
| Explainability         | Rule trace                  | Graph and probability update             |
| Output                 | Conclusion                  | Probability distribution                 |

---

# 29. Advantages of Bayesian Networks

* Represent uncertainty mathematically.
* Combine prior knowledge and observed data.
* Support predictive and diagnostic reasoning.
* Represent conditional independence.
* Reduce the size of probability models.
* Handle missing information.
* Update beliefs as evidence arrives.
* Provide interpretable graphical structures.
* Allow integration of expert knowledge and data.
* Support causal reasoning when causality is modeled correctly.

---

# 30. Limitations of Bayesian Networks

* Exact inference can be computationally expensive.
* Constructing the correct network structure can be difficult.
* Conditional probability tables may require large amounts of data.
* Poor priors can produce misleading results.
* Incorrect independence assumptions reduce accuracy.
* Continuous variables may require special distributions.
* Dynamic processes require extensions such as dynamic Bayesian networks.
* Correlation represented by an edge does not automatically prove causation.
* Large networks can be difficult to validate.
* Approximate inference introduces estimation error.

---

# 31. Common Mistakes in Probability and Bayesian Reasoning

## Mistake 1: Confusing inverse probabilities

\\[ P(E\mid H)\neq P(H\mid E) \\]

Example:

\\[ P(Positive\mid Disease)\neq P(Disease\mid Positive) \\]

## Mistake 2: Ignoring the prior

A positive test does not automatically imply a high probability of disease.

## Mistake 3: Assuming independence without justification

\\[ P(A,B)=P(A)P(B) \\]

is valid only when (A) and (B) are independent.

## Mistake 4: Failing to normalize

Posterior probabilities must sum to 1.

## Mistake 5: Treating an edge as definite causation

An edge represents direct probabilistic dependency. It represents causality only when the network was constructed causally.

## Mistake 6: Adding unnecessary edges

Additional edges increase the number of CPT parameters and may remove useful independence assumptions.

## Mistake 7: Creating cycles

A standard Bayesian network must be acyclic.

---

# 32. Important Formula Sheet

## Complement

\\[ P(\neg A)=1-P(A) \\]

## Conditional probability

\\[ P(A\mid B)=\frac{P(A,B)}{P(B)} \\]

## Product rule

\\[ P(A,B)=P(A\mid B)P(B) \\]

## Sum rule

\\[ P(A)=\sum_bP(A,b) \\]

## Independence

\\[ P(A,B)=P(A)P(B) \\]

## Bayes’ rule

\\[ P(A\mid B)
==========

\frac{P(B\mid A)P(A)}
{P(B)} \\]

## Total probability

\\[ P(B)=\sum_iP(B\mid A_i)P(A_i) \\]

## Bayes’ rule with multiple hypotheses

\\[ P(H_i\mid E)
============

\frac{P(E\mid H_i)P(H_i)}
{\sum_jP(E\mid H_j)P(H_j)} \\]

## Bayesian network factorization

\\[ P(X_1,\dots,X_n)
================

\prod_{i=1}^{n}
P(X_i\mid Parents(X_i)) \\]

## General inference

\\[ P(X\mid e)
==========

\alpha\sum_Y P(X,e,Y) \\]

---

# 33. Key Terms for Examination

| Term                     | Meaning                                                               |
| ------------------------ | --------------------------------------------------------------------- |
| Uncertainty              | Lack of complete certainty about the world                            |
| Random variable          | Variable whose value is uncertain                                     |
| Prior                    | Probability before observing evidence                                 |
| Likelihood               | Probability of evidence under a hypothesis                            |
| Posterior                | Updated probability after observing evidence                          |
| Joint probability        | Probability that multiple events occur together                       |
| Marginalization          | Summing out unwanted variables                                        |
| Normalization            | Scaling values so that probabilities sum to 1                         |
| Conditional independence | Independence after a variable is known                                |
| Bayesian network         | DAG representing probabilistic dependencies                           |
| CPT                      | Conditional probability table                                         |
| Evidence variable        | Variable whose value is observed                                      |
| Query variable           | Variable whose posterior is required                                  |
| Hidden variable          | Unobserved variable summed out during inference                       |
| D-separation             | Graphical test for conditional independence                           |
| Explaining away          | One cause reduces belief in another after a shared effect is observed |
| Markov blanket           | Parents, children, and co-parents of a node                           |

---

# 34. Likely Examination Questions

## Very Short Questions

1. What is uncertain knowledge?
2. Define a random variable.
3. What is prior probability?
4. What is posterior probability?
5. Define conditional probability.
6. What is likelihood?
7. Define a Bayesian network.
8. What is a conditional probability table?
9. What is a directed acyclic graph?
10. What is normalization?
11. Define conditional independence.
12. What is explaining away?
13. Define a Markov blanket.
14. What is d-separation?
15. What is diagnostic reasoning?

---

## Short-Answer Questions

1. Differentiate prior and posterior probability.
2. Explain discrete and continuous random variables.
3. Explain inference using a full joint distribution.
4. State and derive Bayes’ rule.
5. Explain the components of a Bayesian network.
6. Explain predictive and diagnostic reasoning.
7. Explain conditional independence with an example.
8. Describe chain, fork, and collider structures.
9. List the advantages of Bayesian networks.
10. Explain why full joint distributions are difficult to use for large domains.

---

## Long-Answer Questions

1. Explain how uncertain knowledge is represented and handled using probability theory.
2. Derive Bayes’ rule and demonstrate its application in medical diagnosis.
3. Explain full joint probability distribution and inference through enumeration.
4. Define a Bayesian network and explain its construction, semantics, and factorization.
5. Explain different forms of reasoning in Bayesian networks with examples.
6. Explain d-separation and conditional independence in Bayesian networks.
7. Compare full joint distributions and Bayesian networks.
8. Explain exact and approximate inference methods in Bayesian networks.
9. Construct a Bayesian network for a real-world problem and explain its CPTs.
10. Explain the burglary–alarm Bayesian network in detail.

---

# 35. Practice Questions

## Part A: Multiple-Choice Questions

### 1. A probability calculated before observing new evidence is called:

A. Likelihood
B. Posterior probability
C. Prior probability
D. Joint probability

### 2. Which expression represents likelihood?

A. (P(H))
B. (P(H\mid E))
C. (P(E\mid H))
D. (P(E))

### 3. A Bayesian network must be:

A. An undirected cyclic graph
B. A directed acyclic graph
C. A directed cyclic graph
D. A decision tree

### 4. In the structure (A\rightarrow B\rightarrow C), observing (B):

A. Activates the path between (A) and (C)
B. Blocks the path between (A) and (C)
C. Creates a cycle
D. Makes (A) and (B) independent

### 5. In the structure (A\rightarrow B\leftarrow C), observing (B):

A. Blocks the path between (A) and (C)
B. Activates dependence between (A) and (C)
C. Removes the edge from (A) to (B)
D. Makes all variables independent

### 6. The process of summing over unwanted variables is called:

A. Normalization
B. Marginalization
C. Conditioning
D. Factorization

### 7. Which statement represents independence?

A. (P(A\mid B)=P(B))
B. (P(A,B)=P(A)+P(B))
C. (P(A,B)=P(A)P(B))
D. (P(A\mid B)=P(B\mid A))

### 8. The parents, children, and children’s other parents of a node form its:

A. Sample space
B. Markov blanket
C. Joint table
D. Evidence set

### 9. Which form of reasoning moves from symptom to disease?

A. Predictive reasoning
B. Diagnostic reasoning
C. Deductive reasoning only
D. Forward chaining only

### 10. The values in every row of a CPT for a multivalued child node must:

A. Multiply to 1
B. Sum to 1
C. Be greater than 1
D. Be equal

---

## Part B: True-or-False Questions

1. A posterior probability is calculated before evidence is observed.
2. (P(A\mid B)) is always equal to (P(B\mid A)).
3. Bayesian networks can represent conditional independence.
4. A standard Bayesian network can contain directed cycles.
5. A full joint distribution represents every possible assignment of variables.
6. Diagnostic reasoning moves from effect to cause.
7. Observing a collider always blocks a path.
8. Root nodes contain unconditional prior probabilities.
9. The probabilities in a valid distribution must sum to 1.
10. Bayesian network inference can proceed opposite to the direction of an edge.

---

## Part C: Short Numerical Problems

### 1. Complement

If:

\\[ P(Rain)=0.65 \\]

find:

\\[ P(\neg Rain) \\]

### 2. Conditional probability

If:

\\[ P(A,B)=0.24 \\]

and:

\\[ P(B)=0.40 \\]

find:

\\[ P(A\mid B) \\]

### 3. Product rule

If:

\\[ P(Disease)=0.10 \\]

and:

\\[ P(Fever\mid Disease)=0.80 \\]

find:

\\[ P(Disease,Fever) \\]

### 4. Marginal probability

Given:

\\[ P(A,B)=0.20 \\]

and:

\\[ P(A,\neg B)=0.35 \\]

find (P(A)).

### 5. Bayes’ rule

Suppose:

\\[ P(Spam)=0.30 \\]

\\[ P(Word\mid Spam)=0.70 \\]

\\[ P(Word\mid\neg Spam)=0.10 \\]

Find:

\\[ P(Spam\mid Word) \\]

### 6. Medical test

A disease affects 4% of a population. A test has:

\\[ P(Positive\mid Disease)=0.90 \\]

\\[ P(Positive\mid\neg Disease)=0.08 \\]

Find:

\\[ P(Disease\mid Positive) \\]

### 7. Joint distribution

Consider:

| (A)   | (B)   | Probability |
| ----- | ----- | ----------: |
| True  | True  |        0.20 |
| True  | False |        0.30 |
| False | True  |        0.10 |
| False | False |        0.40 |

Calculate:

1. (P(A))
2. (P(B))
3. (P(A\mid B))
4. Whether (A) and (B) are independent

### 8. Bayesian network factorization

For the network:

\\[ A\rightarrow B\rightarrow C \\]

write the factorized form of:

\\[ P(A,B,C) \\]

### 9. Multiple hypotheses

Three bags are selected with probabilities:

\\[ P(B_1)=0.5,\quad P(B_2)=0.3,\quad P(B_3)=0.2 \\]

The probability of drawing a red ball is:

\\[ P(R\mid B_1)=0.2 \\]

\\[ P(R\mid B_2)=0.5 \\]

\\[ P(R\mid B_3)=0.8 \\]

Find:

\\[ P(B_3\mid R) \\]

### 10. Wet-grass problem

Given:

\\[ P(Rain)=0.25 \\]

\\[ P(Wet\mid Rain)=0.85 \\]

\\[ P(Wet\mid\neg Rain)=0.15 \\]

Find:

\\[ P(Rain\mid Wet) \\]

---

# 36. Conceptual Practice Questions

## Question 1

Explain why probability theory is more appropriate than classical propositional logic for medical diagnosis.

## Question 2

Differentiate among:

* Prior probability
* Likelihood
* Evidence
* Posterior probability

Use one example.

## Question 3

Why does a Bayesian network require fewer probability values than a full joint distribution?

## Question 4

Explain the meaning of:

\\[ X\perp Y\mid Z \\]

## Question 5

For the structure:

\\[ Rain\rightarrow WetRoad\rightarrow Accident \\]

answer:

1. What type of reasoning is used to calculate (P(Accident\mid Rain))?
2. What type of reasoning is used to calculate (P(Rain\mid Accident))?
3. Are rain and accident conditionally independent given wet road?

## Question 6

For the structure:

\\[ Burglary\rightarrow Alarm\leftarrow Earthquake \\]

explain why burglary and earthquake may become dependent when the alarm is observed.

## Question 7

What is the Markov blanket of (Alarm) in the following network?

```text
Burglary ───┐
            ├──> Alarm ───> JohnCalls
Earthquake ─┘       └──────> MaryCalls
```

## Question 8

Differentiate exact inference and approximate inference.

## Question 9

Explain how Bayesian networks support reasoning in both the direction of an edge and against the direction of an edge.

## Question 10

Discuss three limitations of Bayesian networks.

---

# 37. Bayesian Network Construction Exercises

## Exercise 1: Medical Diagnosis

Construct a Bayesian network using:

* Disease
* Fever
* Cough
* Test result
* Treatment

Identify:

1. Root nodes
2. Parent-child relationships
3. Prior probabilities
4. Required CPTs
5. Two diagnostic queries
6. Two predictive queries

---

## Exercise 2: Student Performance

Construct a Bayesian network using:

* Attendance
* Study effort
* Assignment completion
* Knowledge
* Exam result

Write the factorized joint probability distribution.

---

## Exercise 3: Road Accident

Construct a network using:

* Rain
* Road condition
* Vehicle speed
* Driver attention
* Accident

Identify one example each of:

* Predictive reasoning
* Diagnostic reasoning
* Intercausal reasoning
* Mixed reasoning

---

## Exercise 4: Cybersecurity

Construct a Bayesian network using:

* Phishing email
* User clicks link
* Malware installation
* Unusual network activity
* Security alert

Explain how the model could calculate:

\\[ P(Malware\mid SecurityAlert) \\]

---

# 38. Answers to Multiple-Choice Questions

| Question | Answer |
| -------: | :----: |
|        1 |    C   |
|        2 |    C   |
|        3 |    B   |
|        4 |    B   |
|        5 |    B   |
|        6 |    B   |
|        7 |    C   |
|        8 |    B   |
|        9 |    B   |
|       10 |    B   |

---

# 39. Answers to True-or-False Questions

| Question | Answer |
| -------: | :----: |
|        1 |  False |
|        2 |  False |
|        3 |  True  |
|        4 |  False |
|        5 |  True  |
|        6 |  True  |
|        7 |  False |
|        8 |  True  |
|        9 |  True  |
|       10 |  True  |

---

# 40. Solutions to Numerical Problems

## Problem 1

\\[ P(\neg Rain)=1-P(Rain) \\]

\\[ P(\neg Rain)=1-0.65=0.35 \\]

---

## Problem 2

\\[ P(A\mid B)=\frac{P(A,B)}{P(B)} \\]

\\[ P(A\mid B)=\frac{0.24}{0.40}=0.60 \\]

---

## Problem 3

\\[ P(Disease,Fever)
================

P(Fever\mid Disease)P(Disease) \\]

\\[ =(0.80)(0.10)=0.08 \\]

---

## Problem 4

\\[ P(A)=P(A,B)+P(A,\neg B) \\]

\\[ P(A)=0.20+0.35=0.55 \\]

---

## Problem 5

Given:

\\[ P(Spam)=0.30 \\]

\\[ P(\neg Spam)=0.70 \\]

Calculate:

\\[ P(Word)
=======

P(Word\mid Spam)P(Spam)
+
P(Word\mid\neg Spam)P(\neg Spam) \\]

\\[ P(Word)
=======

(0.70)(0.30)+(0.10)(0.70) \\]

\\[ P(Word)=0.21+0.07=0.28 \\]

Therefore:

\\[ P(Spam\mid Word)
================

\frac{0.70\times0.30}{0.28} \\]

\\[ P(Spam\mid Word)=0.75 \\]

---

## Problem 6

Given:

\\[ P(D)=0.04,\qquad P(\neg D)=0.96 \\]

\\[ P(+\mid D)=0.90 \\]

\\[ P(+\mid\neg D)=0.08 \\]

Calculate:

\\[ P(+)
====

(0.90)(0.04)+(0.08)(0.96) \\]

\\[ P(+)=0.036+0.0768=0.1128 \\]

Therefore:

\\[ P(D\mid+)
=========

\frac{0.90\times0.04}{0.1128} \\]

\\[ P(D\mid+)
=========

\frac{0.036}{0.1128}
\approx0.3191 \\]

Thus, the posterior probability is approximately 31.91%.

---

## Problem 7

### 1. Find (P(A))

\\[ P(A)=0.20+0.30=0.50 \\]

### 2. Find (P(B))

\\[ P(B)=0.20+0.10=0.30 \\]

### 3. Find (P(A\mid B))

\\[ P(A\mid B)
==========

\frac{P(A,B)}{P(B)} \\]

\\[ P(A\mid B)
==========

# \frac{0.20}{0.30}

0.6667 \\]

### 4. Test independence

If independent:

\\[ P(A,B)=P(A)P(B) \\]

But:

\\[ P(A)P(B)
========

(0.50)(0.30)=0.15 \\]

Since:

\\[ 0.20\neq0.15 \\]

(A) and (B) are not independent.

---

## Problem 8

For:

\\[ A\rightarrow B\rightarrow C \\]

the factorization is:

\\[ P(A,B,C)
========

P(A)P(B\mid A)P(C\mid B) \\]

---

## Problem 9

First calculate:

\\[ P(R)
====

P(R\mid B_1)P(B_1)
+
P(R\mid B_2)P(B_2)
+
P(R\mid B_3)P(B_3) \\]

\\[ P(R)
====

(0.2)(0.5)+(0.5)(0.3)+(0.8)(0.2) \\]

\\[ P(R)=0.10+0.15+0.16=0.41 \\]

Therefore:

\\[ P(B_3\mid R)
============

\frac{P(R\mid B_3)P(B_3)}
{P(R)} \\]

\\[ P(B_3\mid R)
============

\frac{0.8\times0.2}{0.41} \\]

\\[ P(B_3\mid R)
============

\frac{0.16}{0.41}
\approx0.3902 \\]

---

## Problem 10

Given:

\\[ P(R)=0.25,\qquad P(\neg R)=0.75 \\]

Calculate:

\\[ P(W)
====

P(W\mid R)P(R)
+
P(W\mid\neg R)P(\neg R) \\]

\\[ P(W)
====

(0.85)(0.25)+(0.15)(0.75) \\]

\\[ P(W)=0.2125+0.1125=0.325 \\]

Therefore:

\\[ P(R\mid W)
==========

\frac{0.85\times0.25}{0.325} \\]

\\[ P(R\mid W)
==========

\frac{0.2125}{0.325}
\approx0.6538 \\]

Thus:

\\[ \boxed{P(Rain\mid Wet)\approx65.38%} \\]

---

# 41. Model Answer: Bayes’ Rule

## Question

State and explain Bayes’ rule with a suitable example.

## Answer

Bayes’ rule is a probabilistic formula used to revise the probability of a hypothesis after observing new evidence.

It is given by:

\\[ P(H\mid E)
==========

\frac{P(E\mid H)P(H)}
{P(E)} \\]

Here:

* (P(H)) is the prior probability of hypothesis (H).
* (P(E\mid H)) is the likelihood of observing evidence (E) when (H) is true.
* (P(E)) is the total probability of the evidence.
* (P(H\mid E)) is the posterior probability of (H) after observing (E).

For a Boolean hypothesis:

\\[ P(E)
====

P(E\mid H)P(H)
+
P(E\mid\neg H)P(\neg H) \\]

For example, suppose 1% of people have a disease, the test correctly detects 95% of diseased people, and it gives a false positive to 5% of healthy people.

Then:

\\[ P(Disease\mid Positive)
=======================

\frac{0.95\times0.01}
{(0.95\times0.01)+(0.05\times0.99)} \\]

\\[ P(Disease\mid Positive)\approx0.161 \\]

Therefore, a person with a positive test result has approximately a 16.1% probability of having the disease. The example demonstrates that the prior probability must be considered when interpreting evidence.

---

# 42. Model Answer: Bayesian Network

## Question

Define a Bayesian network and explain its major components.

## Answer

A Bayesian network is a graphical probabilistic model that represents random variables and their conditional dependencies using a directed acyclic graph.

Its major components are:

1. **Nodes:** Each node represents a random variable.
2. **Directed edges:** An edge from (X) to (Y) indicates that (X) directly influences the probability of (Y).
3. **Directed acyclic graph:** The network cannot contain directed cycles.
4. **Prior probability distributions:** Root nodes are assigned prior probabilities.
5. **Conditional probability tables:** Non-root nodes are assigned probability distributions conditioned on their parent nodes.

A Bayesian network represents the joint probability distribution as:

\\\\[ P(X_1,\dots,X_n)
================

\prod_{i=1}^{n}
P(X_i\mid Parents(X_i))
\\ \\]

For example, in the network:

\\\\[ Rain\rightarrow WetRoad\rightarrow Accident
\\ \\]

the full joint distribution is:

\\\\[ P(Rain,WetRoad,Accident)
========================

P(Rain)
P(WetRoad\mid Rain)
P(Accident\mid WetRoad)
\\ \\]

The main advantages of Bayesian networks are their ability to represent uncertainty, encode conditional independence, reduce the number of required probability values, and support predictive and diagnostic reasoning.

---

# 43. Rapid Revision Summary

* Uncertainty occurs because information may be incomplete, noisy, ambiguous, or stochastic.
* A random variable represents an uncertain quantity.
* A prior is a belief before evidence.
* A likelihood is the probability of evidence given a hypothesis.
* A posterior is an updated belief after evidence.
* A full joint distribution contains probabilities for all possible variable assignments.
* Marginalization means summing over unwanted variables.
* Bayes’ rule updates a hypothesis using evidence.
* A Bayesian network is a directed acyclic graph with conditional probability tables.
* The joint distribution of a Bayesian network is the product of local conditional distributions.
* Conditional independence makes Bayesian networks compact.
* Predictive reasoning moves from cause to effect.
* Diagnostic reasoning moves from effect to cause.
* Intercausal reasoning occurs between alternative causes of a common effect.
* Explaining away occurs when evidence supporting one cause reduces belief in another.
* D-separation determines conditional independence graphically.
* Exact inference methods include enumeration and variable elimination.
* Approximate inference methods include rejection sampling, likelihood weighting, and Gibbs sampling.
* A Markov blanket contains a node’s parents, children, and children’s other parents.

---

# 44. Last-Minute Exam Checklist

Before the examination, make sure you can:

* Define uncertain knowledge.
* Explain the sources of uncertainty.
* Distinguish discrete and continuous random variables.
* Calculate joint, marginal, and conditional probabilities.
* Differentiate prior, likelihood, evidence, and posterior.
* Derive Bayes’ rule from the product rule.
* Solve medical-test and classification problems using Bayes’ rule.
* Perform inference using a full joint distribution.
* Define Bayesian networks and CPTs.
* Factorize a joint distribution from a Bayesian network.
* Identify parent, child, ancestor, and descendant nodes.
* Explain chain, fork, and collider structures.
* Apply the basic rules of d-separation.
* Explain predictive, diagnostic, intercausal, and mixed reasoning.
* Describe explaining away.
* Compare full joint distributions with Bayesian networks.
* State the advantages and limitations of Bayesian networks.
