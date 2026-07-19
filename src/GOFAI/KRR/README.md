# Knowledge Representation & Reasoning

## 1. Introduction to Knowledge

Knowledge is one of the most important components of an Artificial Intelligence system. An AI system cannot behave intelligently merely by processing data. It must possess information about the world, understand relationships between objects, apply rules, and draw conclusions.

For example, an intelligent medical system may know that:

* Fever is a symptom.
* High fever may indicate an infection.
* Bacterial infections can sometimes be treated with antibiotics.
* The patient’s age and medical history affect treatment decisions.

These facts, rules, relationships, procedures, and experiences collectively form the system’s knowledge.

---

## 2. Definition of Knowledge

**Knowledge** is organized, meaningful, and usable information about objects, events, concepts, relationships, procedures, and situations within a particular domain.

In Artificial Intelligence, knowledge can be defined as:

> A collection of facts, concepts, rules, relationships, procedures, and experiences that enables an intelligent system to understand a problem, reason about it, and make decisions.

Knowledge is more than raw data. It includes interpretation, context, relationships, and the ability to use information.

### Example

Consider the following statements:

* `37°C` is data.
* “The patient’s temperature is 37°C” is information.
* “37°C is within the normal human body-temperature range” is knowledge.
* “The patient probably does not have a fever” is an inference based on knowledge.

---

## 3. Data, Information and Knowledge

| Concept            | Meaning                                                        | Example                                         |
| ------------------ | -------------------------------------------------------------- | ----------------------------------------------- |
| Data               | Raw facts or symbols                                           | `39.5°C`                                        |
| Information        | Data interpreted in context                                    | “The patient has a temperature of 39.5°C.”      |
| Knowledge          | Information combined with rules, relationships, and experience | “A temperature of 39.5°C indicates high fever.” |
| Wisdom or decision | Appropriate action based on knowledge                          | “The patient should be medically evaluated.”    |

The general relationship is:

```text
Data → Information → Knowledge → Reasoning → Decision
```

---

# 4. Importance of Knowledge in Artificial Intelligence

Knowledge is essential because intelligent behaviour requires more than computation. An AI system must understand the problem domain and use its understanding to reach appropriate conclusions.

## 4.1 Enables Reasoning

Knowledge allows an AI system to derive new facts from existing facts.

Example:

```text
Fact 1: All humans are mortal.
Fact 2: Ram is a human.
Conclusion: Ram is mortal.
```

The conclusion is not explicitly given. It is generated through reasoning.

---

## 4.2 Supports Problem Solving

Knowledge helps an intelligent system identify:

* The current state of a problem
* The desired goal
* Possible actions
* Constraints
* Suitable strategies
* Likely consequences of actions

For example, in route planning, knowledge about roads, traffic, distance, and restrictions helps find an appropriate route.

---

## 4.3 Improves Decision-Making

Knowledge enables AI systems to compare alternatives and select appropriate actions.

A loan approval system may use knowledge about:

* Income
* Credit history
* Existing debt
* Employment stability
* Lending policies

Based on this knowledge, it can recommend whether a loan should be approved.

---

## 4.4 Reduces Search

Without knowledge, an AI system may need to examine every possible solution. Domain knowledge helps eliminate irrelevant or impossible alternatives.

For example, in chess, knowledge about useful moves allows a program to avoid exploring obviously poor moves.

---

## 4.5 Supports Learning

Existing knowledge provides a foundation for learning new concepts.

For example:

* A student who understands arithmetic can learn algebra more easily.
* An AI system that recognizes basic objects can learn complex scenes more efficiently.

---

## 4.6 Supports Communication

Natural language understanding requires knowledge of:

* Vocabulary
* Grammar
* Meaning
* Context
* Common sense
* Social situations

For example, understanding “The glass fell and broke” requires knowledge that glass is fragile and falling may cause breakage.

---

## 4.7 Enables Explanation

Knowledge-based systems can explain how they reached a conclusion.

Example:

```text
The system diagnosed influenza because:
1. The patient has fever.
2. The patient has body pain.
3. The patient has a cough.
4. These symptoms satisfy the influenza rule.
```

This is particularly important in expert systems.

---

## 4.8 Supports Autonomous Behaviour

Robots and intelligent agents use knowledge to interact with their environments.

A robot may need knowledge about:

* Objects
* Locations
* Obstacles
* Goals
* Available actions
* Effects of actions

---

# 5. The Role of Knowledge in AI

Knowledge plays several roles in an intelligent system.

## 5.1 Representation of the Real World

Knowledge represents:

* Objects
* Persons
* Events
* Actions
* States
* Categories
* Relationships
* Time
* Space
* Cause-and-effect relationships

Example:

```text
Kathmandu is the capital of Nepal.
Sita is a student.
A car is a type of vehicle.
```

---

## 5.2 Basis for Reasoning

Knowledge provides the material upon which inference mechanisms operate.

```text
Knowledge Base + Inference Mechanism → New Knowledge or Decision
```

---

## 5.3 Guidance for Search

Knowledge helps identify promising paths during problem solving.

For example, a chess program uses knowledge about:

* Material advantage
* King safety
* Control of the centre
* Pawn structure

This knowledge guides the search process.

---

## 5.4 Interpretation of Sensory Input

AI systems use knowledge to interpret images, speech, text, and sensor signals.

For example, a machine-vision system may identify an object as a vehicle because it knows typical features of vehicles.

---

## 5.5 Planning and Action

Knowledge allows an intelligent agent to predict the results of actions.

Example:

```text
Action: Switch on the heater
Expected result: Room temperature increases
```

---

## 5.6 Learning and Knowledge Improvement

An AI system may update its knowledge based on:

* New observations
* User feedback
* Experience
* Training data
* Environmental changes

---

## 5.7 Explanation and Justification

Knowledge allows a system to justify recommendations, predictions, or diagnoses.

---

# 6. Types of Knowledge

Knowledge can be classified into several categories.

## 6.1 Declarative Knowledge

Declarative knowledge describes **what is true**.

It includes facts, statements, concepts, and relationships.

### Examples

```text
Nepal is a country.
Kathmandu is the capital of Nepal.
Water freezes at 0°C under standard conditions.
```

Declarative knowledge is also called **factual knowledge**.

### Characteristics

* Describes facts
* Can often be expressed in sentences
* Answers “what” questions
* Commonly represented using logic, semantic networks, or frames

---

## 6.2 Procedural Knowledge

Procedural knowledge describes **how to perform a task**.

### Examples

* How to solve a quadratic equation
* How to start a vehicle
* How to diagnose a disease
* How to sort a list

A procedure for preparing tea may be represented as:

```text
1. Boil water.
2. Add tea leaves.
3. Add milk and sugar.
4. Boil the mixture.
5. Filter and serve.
```

### Characteristics

* Describes methods and processes
* Answers “how” questions
* Often represented using rules, algorithms, or production systems

---

## 6.3 Heuristic Knowledge

Heuristic knowledge consists of practical rules based on experience rather than guaranteed mathematical principles.

A heuristic is often called a **rule of thumb**.

### Examples

```text
If a patient has fever, cough, and body pain,
then influenza may be suspected.

In chess, control the centre during the opening.

When troubleshooting a computer, restart it first.
```

### Characteristics

* Based on expert experience
* Speeds up problem solving
* May not always produce the correct result
* Commonly used in expert systems

---

## 6.4 Meta-Knowledge

Meta-knowledge is **knowledge about knowledge**.

It describes:

* What knowledge is available
* Where the knowledge came from
* How reliable the knowledge is
* When particular knowledge should be used
* Which rule should be applied first

### Example

```text
Rule A is more reliable than Rule B.
Use emergency rules before routine diagnostic rules.
The source of this fact is a medical expert.
```

Meta-knowledge helps control the reasoning process.

---

## 6.5 Structural Knowledge

Structural knowledge describes relationships among concepts and objects.

### Examples

```text
A car is a type of vehicle.
An engine is part of a car.
A student studies in an educational institution.
```

Common structural relationships include:

* `IS-A`
* `PART-OF`
* `HAS-A`
* `CAUSES`
* `LOCATED-IN`
* `CONNECTED-TO`

Structural knowledge is commonly represented using semantic networks and frames.

---

## 6.6 Episodic Knowledge

Episodic knowledge represents specific events or experiences.

### Examples

```text
The user visited Pokhara in January.
The machine failed at 10:30 a.m.
The patient experienced chest pain yesterday.
```

It is associated with a specific time, place, or situation.

---

## 6.7 Semantic Knowledge

Semantic knowledge represents general concepts, meanings, categories, and facts that are not tied to a specific personal experience.

### Examples

```text
Birds have wings.
The Earth revolves around the Sun.
A doctor is a medical professional.
```

---

## 6.8 Common-Sense Knowledge

Common-sense knowledge includes basic assumptions about the everyday world.

### Examples

* Fire is hot.
* A person cannot normally be in two places at the same time.
* Dropping a glass may cause it to break.
* People generally eat when they are hungry.
* Water flows downward because of gravity.

Common-sense knowledge is difficult to represent because it is:

* Very large
* Often implicit
* Context-dependent
* Full of exceptions

---

## 6.9 Domain-Specific Knowledge

Domain-specific knowledge is knowledge related to a particular field.

### Examples

* Medical diagnosis knowledge
* Banking regulations
* Agricultural practices
* Computer-network troubleshooting
* Legal procedures

An expert system usually contains extensive domain-specific knowledge.

---

## 6.10 Strategic Knowledge

Strategic knowledge describes how to choose among different methods or procedures.

### Example

```text
Use breadth-first search when the shallowest solution is required.
Use depth-first search when memory is limited.
Apply emergency diagnosis rules before routine examination rules.
```

---

## 6.11 Tacit and Explicit Knowledge

### Tacit Knowledge

Tacit knowledge is personal, experience-based, and difficult to express formally.

Examples:

* Recognizing an experienced driver
* Judging whether food is properly cooked
* An expert’s intuition during diagnosis

### Explicit Knowledge

Explicit knowledge can be clearly documented or represented.

Examples:

* Manuals
* Rules
* Books
* Databases
* Procedures
* Mathematical formulas

| Tacit knowledge                | Explicit knowledge          |
| ------------------------------ | --------------------------- |
| Difficult to express           | Easy to document            |
| Based on experience            | Formally represented        |
| Personal and subjective        | Shareable and structured    |
| Often learned through practice | Often learned through study |

---

# 7. Knowledge Representation

## 7.1 Definition

**Knowledge Representation**, abbreviated as **KR**, is the process of encoding knowledge in a formal structure that an artificial intelligence system can store, understand, manipulate, and use for reasoning.

A knowledge representation system converts real-world knowledge into a machine-processable form.

```text
Real-world knowledge
        ↓
Knowledge representation
        ↓
Knowledge base
        ↓
Inference mechanism
        ↓
Conclusion or action
```

---

## 7.2 Objectives of Knowledge Representation

A knowledge representation technique should allow an AI system to:

1. Represent important facts.
2. Represent relationships among facts.
3. Represent rules and constraints.
4. Derive new knowledge.
5. Handle incomplete information.
6. Update existing knowledge.
7. answer questions.
8. Explain conclusions.
9. support efficient reasoning.

---

# 8. Knowledge Representation System

## 8.1 Definition

A **Knowledge Representation System** is a formal framework used to organize, store, retrieve, and reason with knowledge.

It generally consists of:

* A representation language
* A knowledge base
* An inference mechanism
* Control strategies
* Knowledge acquisition methods
* Explanation facilities

---

## 8.2 Basic Components

### 8.2.1 Knowledge Base

The knowledge base stores facts, rules, objects, relationships, and domain information.

Example:

```text
Fact: Ram is a student.
Rule: If a person is a student, then the person studies.
```

---

### 8.2.2 Inference Engine

The inference engine applies reasoning procedures to the knowledge base.

From:

```text
Ram is a student.
If a person is a student, then the person studies.
```

It derives:

```text
Ram studies.
```

---

### 8.2.3 Knowledge Acquisition Component

This component collects knowledge from:

* Experts
* Books
* Databases
* Observations
* Sensors
* Documents
* Machine-learning systems

---

### 8.2.4 Working Memory

Working memory stores facts related to the current problem.

For example, in medical diagnosis:

```text
Patient age: 45
Temperature: 39°C
Symptoms: cough, fatigue
```

---

### 8.2.5 Explanation Facility

It explains:

* Why a question was asked
* Which rules were applied
* How a conclusion was reached
* Why an alternative was rejected

---

### 8.2.6 User Interface

The user interface allows users to communicate with the system.

---

## 8.3 General Architecture

```text
                    ┌─────────────────────┐
                    │        User         │
                    └──────────┬──────────┘
                               │
                    ┌──────────▼──────────┐
                    │   User Interface    │
                    └──────────┬──────────┘
                               │
        ┌──────────────────────▼─────────────────────┐
        │             Inference Engine               │
        └─────────────┬───────────────────┬──────────┘
                      │                   │
          ┌───────────▼──────────┐  ┌────▼──────────────┐
          │    Knowledge Base    │  │  Working Memory   │
          └───────────┬──────────┘  └───────────────────┘
                      │
          ┌───────────▼──────────────┐
          │ Knowledge Acquisition   │
          └───────────┬──────────────┘
                      │
                 Domain Experts
```

---

# 9. Properties of Knowledge Representation Systems

A good knowledge representation system should possess four major properties:

1. Representational adequacy
2. Inferential adequacy
3. Inferential efficiency
4. Acquisitional efficiency

---

## 9.1 Representational Adequacy

Representational adequacy is the ability of a knowledge representation system to represent all necessary types of knowledge in a particular domain.

It should represent:

* Objects
* Properties
* Events
* Actions
* Relationships
* Rules
* Time
* Space
* Cause and effect
* Uncertainty

### Example

A medical representation system should represent:

* Patients
* Diseases
* Symptoms
* Treatments
* Test results
* Relationships between symptoms and diseases

If a system cannot represent uncertainty or temporal information when required, it lacks representational adequacy.

---

## 9.2 Inferential Adequacy

Inferential adequacy is the ability of a representation system to derive new knowledge from existing knowledge.

Example:

```text
All birds have wings.
A pigeon is a bird.
Therefore, a pigeon has wings.
```

A representation method is inferentially adequate if it supports such deductions.

---

## 9.3 Inferential Efficiency

Inferential efficiency is the ability of a system to perform reasoning efficiently by focusing on relevant knowledge.

An AI system may contain thousands of facts and rules. It should not examine all of them for every problem.

Inferential efficiency may be improved using:

* Rule indexing
* Heuristics
* Priorities
* Hierarchical organization
* Inheritance
* Search-control knowledge
* Relevant-rule selection

### Example

When diagnosing a heart condition, the system should prioritize cardiac rules instead of examining rules related to skin disease.

---

## 9.4 Acquisitional Efficiency

Acquisitional efficiency is the ease with which new knowledge can be added, modified, or removed.

A good representation system should support:

* Easy knowledge entry
* Easy knowledge modification
* Automatic knowledge acquisition
* Learning from experience
* Consistency checking

### Example

If a new disease is discovered, a medical expert system should allow new symptoms and diagnostic rules to be added without redesigning the entire system.

---

## 9.5 Additional Desirable Properties

### Clarity

The represented knowledge should be understandable.

### Consistency

The knowledge base should avoid contradictory facts or rules.

Example of inconsistency:

```text
Birds can fly.
Penguins cannot fly.
Tweety is both a normal flying bird and a penguin.
```

The system must handle such conflicts properly.

### Modularity

Knowledge should be divided into manageable units.

### Flexibility

The representation should support changes in the domain.

### Naturalness

The representation should resemble how humans conceptualize knowledge.

### Expressiveness

The representation should express complex concepts and relationships.

### Completeness

All relevant domain knowledge should be representable.

### Soundness

The system should not derive invalid conclusions from valid facts.

### Explainability

The system should explain its reasoning process.

---

# 10. Issues in Knowledge Representation

Representing real-world knowledge is difficult because the world is complex, uncertain, dynamic, and context-dependent.

---

## 10.1 What Should Be Represented?

An AI system must determine which aspects of the world are relevant.

Possible elements include:

* Objects
* Properties
* Categories
* Actions
* Events
* States
* Time
* Space
* Relationships
* Intentions
* Beliefs
* Causes
* Consequences

Representing too little knowledge makes the system ineffective. Representing too much increases complexity.

---

## 10.2 Granularity

Granularity refers to the level of detail used in representing knowledge.

Example:

```text
General level: A vehicle moves.
Detailed level: A petrol engine burns fuel to rotate the crankshaft,
which transfers power to the wheels.
```

A representation that is too general may be inaccurate. A representation that is too detailed may be inefficient.

---

## 10.3 Incomplete Knowledge

An AI system may not possess all facts about a situation.

Example:

```text
The patient has fever and cough,
but the test results are unavailable.
```

The system must reason despite missing information.

---

## 10.4 Uncertain Knowledge

Real-world knowledge is often uncertain rather than absolutely true or false.

Example:

```text
If a patient has fever and cough,
the patient may have influenza.
```

The word “may” indicates uncertainty.

Methods for handling uncertainty include:

* Probability
* Bayesian reasoning
* Fuzzy logic
* Certainty factors
* Dempster–Shafer theory

---

## 10.5 Inconsistent Knowledge

Different sources may provide conflicting information.

Example:

```text
Source A: The road is open.
Source B: The road is closed.
```

A knowledge representation system must detect or resolve inconsistency.

---

## 10.6 Common-Sense Knowledge

Humans use a large amount of common-sense knowledge unconsciously.

For example:

```text
If someone leaves a room, the furniture normally remains there.
A cup cannot pass through a solid table.
A person usually cannot breathe underwater without equipment.
```

Encoding all common-sense knowledge is extremely difficult.

---

## 10.7 Default Reasoning and Exceptions

General rules often contain exceptions.

Example:

```text
General rule: Birds fly.
Exception: Penguins do not fly.
Exception: Ostriches do not fly.
```

A representation system must handle default assumptions without producing incorrect conclusions.

---

## 10.8 Qualification Problem

The qualification problem concerns identifying all conditions required for an action to succeed.

Example:

For a car to start:

* The battery must be charged.
* Fuel must be available.
* The engine must function.
* The key or start system must work.
* The transmission may need to be in the correct position.

It is difficult to list every possible condition.

---

## 10.9 Frame Problem

The frame problem concerns determining what remains unchanged after an action occurs.

Example:

If a robot moves a cup from a table to a shelf:

* The cup’s location changes.
* The table remains in the same place.
* The shelf remains in the same place.
* The colour of the cup remains unchanged.
* Other objects normally remain unchanged.

Representing every unchanged fact is inefficient.

---

## 10.10 Ramification Problem

The ramification problem concerns representing all indirect consequences of an action.

Example:

```text
Action: Switch off the main electricity supply.
Direct effect: Electrical power stops.
Indirect effects:
- Lights turn off.
- Computers shut down.
- Fans stop.
- Refrigerators stop cooling.
```

---

## 10.11 Temporal Knowledge

AI systems often need to represent time.

Example:

```text
The meeting starts at 10:00 a.m.
The medicine must be taken after food.
The patient had a fever yesterday.
```

Challenges include:

* Time intervals
* Event sequences
* Duration
* Simultaneous events
* Past, present, and future
* Changing facts

---

## 10.12 Spatial Knowledge

Spatial representation includes:

* Position
* Direction
* Distance
* Shape
* Containment
* Connection

Example:

```text
The book is on the table.
The table is inside the room.
The room is north of the kitchen.
```

---

## 10.13 Context-Dependent Knowledge

A statement may have different meanings in different contexts.

Example:

```text
“The bank is closed.”
```

“Bank” may refer to:

* A financial institution
* The side of a river

The meaning depends on context.

---

## 10.14 Knowledge Acquisition Bottleneck

Extracting knowledge from human experts is difficult because:

* Experts may not be able to explain intuitive knowledge.
* Experts may disagree.
* Knowledge may be incomplete.
* The domain may change.
* Interviews require considerable time.
* Converting informal knowledge into formal rules is difficult.

This problem is known as the **knowledge acquisition bottleneck**.

---

## 10.15 Maintaining Consistency

When new knowledge is added, it may contradict existing knowledge.

A knowledge base must support:

* Conflict detection
* Rule validation
* Version control
* Truth maintenance
* Knowledge revision

---

## 10.16 Symbol Grounding Problem

Symbols in an AI system must be connected to real-world meaning.

For example, the symbol `APPLE` should refer to the actual concept of an apple, not merely be treated as an arbitrary sequence of characters.

The symbol grounding problem asks:

> How can symbols used by an AI system acquire genuine meaning from perception or interaction?

---

## 10.17 Open-World and Closed-World Assumptions

### Closed-World Assumption

If a fact is not known to be true, it is assumed to be false.

Example:

```text
Known students: Ram, Sita
Question: Is Hari a student?
Answer under closed-world assumption: No
```

This is common in databases.

### Open-World Assumption

If a fact is not known to be true, it is treated as unknown rather than false.

Example:

```text
No information is available about whether Hari is a student.
Conclusion: Unknown
```

This is common in semantic-web systems.

---

# 11. Knowledge Representation Techniques

The major knowledge representation techniques in the syllabus are:

1. Rule-based representation
2. Semantic networks
3. Frames
4. Logic-based representation

---

# 12. Rule-Based Knowledge Representation

## 12.1 Definition

Rule-based representation stores knowledge in the form of **IF–THEN rules**.

General format:

```text
IF condition
THEN conclusion or action
```

Rules are also called:

* Production rules
* Condition–action rules
* Situation–action rules

---

## 12.2 Structure of a Rule

A rule consists of two main parts:

```text
IF <antecedent>
THEN <consequent>
```

* **Antecedent:** Condition or premise
* **Consequent:** Conclusion or action

### Example

```text
IF temperature is greater than 38°C
THEN patient has fever.
```

A rule can contain multiple conditions:

```text
IF patient has fever
AND patient has cough
AND patient has body pain
THEN patient may have influenza.
```

---

## 12.3 Components of a Rule-Based System

```text
┌────────────────────┐
│     Rule Base      │
│  IF–THEN rules     │
└─────────┬──────────┘
          │
┌─────────▼──────────┐
│ Inference Engine   │
└─────────┬──────────┘
          │
┌─────────▼──────────┐
│  Working Memory    │
│ Current facts      │
└────────────────────┘
```

### Rule Base

Stores rules.

### Working Memory

Stores facts about the current problem.

### Inference Engine

Matches facts with rules and executes applicable rules.

---

## 12.4 Forward Chaining

Forward chaining is a **data-driven** reasoning method.

It starts with known facts and applies rules to derive new facts until a goal is reached or no rule can be applied.

### Example

Rules:

```text
R1: IF a person studies regularly
    THEN the person understands the subject.

R2: IF a person understands the subject
    THEN the person passes the examination.
```

Fact:

```text
Ram studies regularly.
```

Reasoning:

```text
Ram studies regularly
        ↓ R1
Ram understands the subject
        ↓ R2
Ram passes the examination
```

### Algorithm

```text
1. Place initial facts in working memory.
2. Find rules whose conditions match the facts.
3. Select one applicable rule.
4. Execute the rule.
5. Add the result to working memory.
6. Repeat until the goal is reached or no rule applies.
```

### Uses

* Monitoring
* Prediction
* Control systems
* Situation assessment
* Data interpretation

---

## 12.5 Backward Chaining

Backward chaining is a **goal-driven** reasoning method.

It starts with a goal and searches for rules that can prove the goal.

### Example

Goal:

```text
Does Ram pass the examination?
```

Rules:

```text
R1: IF a person understands the subject
    THEN the person passes the examination.

R2: IF a person studies regularly
    THEN the person understands the subject.
```

Fact:

```text
Ram studies regularly.
```

Reasoning:

```text
Goal: Ram passes the examination
Need to prove: Ram understands the subject
Need to prove: Ram studies regularly
Known fact: Ram studies regularly
Therefore, the goal is proved.
```

### Uses

* Diagnosis
* Query answering
* Theorem proving
* Expert consultation systems

---

## 12.6 Forward Chaining vs Backward Chaining

| Forward chaining                           | Backward chaining                       |
| ------------------------------------------ | --------------------------------------- |
| Data-driven                                | Goal-driven                             |
| Starts from facts                          | Starts from a goal                      |
| Produces possible conclusions              | Attempts to prove one conclusion        |
| Suitable when all conclusions are required | Suitable for answering specific queries |
| May generate irrelevant facts              | Focuses on relevant rules               |
| Used in monitoring and control             | Used in diagnosis and theorem proving   |

---

## 12.7 Conflict Resolution

Several rules may be applicable at the same time. The inference engine must decide which rule to execute.

Common conflict-resolution strategies include:

### Priority

Rules with higher priority are executed first.

### Specificity

The rule with more specific conditions is selected.

### Recency

Rules based on recently added facts are preferred.

### Rule Order

The rule appearing first in the rule base is selected.

### Refractoriness

A rule that has already fired on the same facts is not immediately repeated.

---

## 12.8 Advantages of Rule-Based Representation

* Easy to understand
* Similar to human reasoning
* Modular
* Easy to add or remove individual rules
* Supports explanations
* Suitable for expert systems
* Separates knowledge from the reasoning mechanism
* Effective for diagnostic and advisory problems

---

## 12.9 Limitations of Rule-Based Representation

* Large rule bases become difficult to maintain.
* Rules may conflict with one another.
* It is difficult to represent structural relationships.
* It may not handle uncertainty naturally.
* Rule interaction may produce unexpected conclusions.
* It may be inefficient when thousands of rules are present.
* Exceptions require additional rules.
* Temporal and spatial knowledge are difficult to represent.

---

## 12.10 Example: Student Performance System

```text
R1: IF attendance is below 60%
    THEN exam eligibility is denied.

R2: IF attendance is at least 60%
    AND internal marks are at least 40%
    THEN exam eligibility is granted.

R3: IF exam marks are at least 80%
    THEN grade is A.

R4: IF exam marks are between 60% and 79%
    THEN grade is B.
```

---

# 13. Semantic Networks

## 13.1 Definition

A **semantic network** is a graphical knowledge representation technique in which:

* Nodes represent objects, concepts, or events.
* Links represent relationships between nodes.

A semantic network is also called a **semantic net**.

---

## 13.2 Basic Structure

```text
[Concept or Object] ──relationship──> [Concept or Object]
```

Example:

```text
[Canary] ──IS-A──> [Bird]
[Bird] ──IS-A──> [Animal]
[Bird] ──HAS──> [Wings]
[Canary] ──COLOR──> [Yellow]
```

---

## 13.3 Common Relationships

### IS-A

Represents class membership or subclass relationships.

```text
Dog IS-A Animal
Student IS-A Person
Car IS-A Vehicle
```

### INSTANCE-OF

Represents an individual belonging to a class.

```text
Tommy INSTANCE-OF Dog
Ram INSTANCE-OF Student
```

### HAS-A

Represents possession.

```text
Bird HAS-A Wing
Car HAS-A Engine
```

### PART-OF

Represents component relationships.

```text
Engine PART-OF Car
Keyboard PART-OF Computer
```

### CAN

Represents ability.

```text
Bird CAN Fly
Fish CAN Swim
```

### LOCATED-IN

```text
Kathmandu LOCATED-IN Nepal
```

### CAUSES

```text
Heavy rain CAUSES Flood
```

---

## 13.4 Example Semantic Network

```text
                      ┌──────────┐
                      │  Animal  │
                      └────┬─────┘
                           │ IS-A
                      ┌────▼─────┐
                      │   Bird   │
                      └─┬─────┬──┘
             HAS-A      │     │ CAN
                 ┌──────┘     └────────┐
                 ▼                     ▼
             ┌───────┐             ┌───────┐
             │ Wings │             │  Fly  │
             └───────┘             └───────┘
                    ▲
                    │ IS-A
              ┌─────┴────┐
              │  Canary  │
              └─────┬────┘
                    │ COLOR
                    ▼
                ┌────────┐
                │ Yellow │
                └────────┘
```

---

## 13.5 Inheritance in Semantic Networks

Inheritance allows lower-level concepts to obtain properties from higher-level concepts.

Given:

```text
Bird HAS-A Wings
Canary IS-A Bird
```

We can infer:

```text
Canary HAS-A Wings
```

Similarly:

```text
Animal needs food.
Bird IS-A Animal.
Canary IS-A Bird.
```

Therefore:

```text
Canary needs food.
```

---

## 13.6 Multiple Inheritance

A concept may inherit properties from more than one parent.

Example:

```text
Teaching Assistant IS-A Student
Teaching Assistant IS-A Employee
```

Therefore, a teaching assistant may inherit properties of both students and employees.

---

## 13.7 Handling Exceptions

Consider:

```text
Bird CAN Fly
Penguin IS-A Bird
Penguin CANNOT Fly
```

The specific property of the penguin should override the general inherited property of birds.

This is known as **exception handling** or **property overriding**.

---

## 13.8 Advantages of Semantic Networks

* Easy to understand visually
* Clearly represents relationships
* Supports inheritance
* Suitable for hierarchical knowledge
* Flexible
* Similar to human associative memory
* Useful for natural language processing
* Effective for representing taxonomies and ontologies

---

## 13.9 Limitations of Semantic Networks

* No universally accepted formal semantics
* Complex networks become difficult to manage
* Difficult to represent procedures
* Uncertainty is not represented naturally
* Exceptions can make inheritance complicated
* Logical inference may be ambiguous
* Temporal knowledge is difficult to represent
* Relationship meanings may vary between systems

---

## 13.10 Applications

* Natural language processing
* Information retrieval
* Ontologies
* Knowledge graphs
* Concept mapping
* Expert systems
* Educational systems
* Semantic web

---

# 14. Frames

## 14.1 Definition

A **frame** is a structured knowledge representation technique used to describe an object, concept, event, or situation through a collection of attributes and values.

A frame is similar to:

* A record in a database
* An object in object-oriented programming
* A form containing fields
* A structured template

A frame consists of:

* Frame name
* Slots
* Slot values
* Default values
* Constraints
* Procedures or demons

---

## 14.2 Basic Structure

```text
FRAME: Student

Slots:
    Name:
    Age:
    Faculty:
    Semester:
    College:
    Courses:
```

An individual student frame may be:

```text
FRAME: Ram

INSTANCE-OF: Student
Name: Ram Sharma
Age: 20
Faculty: BCA
Semester: Fourth
College: ABC College
```

---

## 14.3 Slots and Fillers

A **slot** represents an attribute.

A **filler** represents the value of that attribute.

Example:

```text
FRAME: Car

Slot                 Filler
--------------------------------
Brand                Toyota
Model                Corolla
Colour               White
Fuel-Type            Petrol
Number-of-Wheels     4
```

---

## 14.4 Facets

Facets provide additional information about slots.

Common facets include:

* Value
* Default value
* Range
* Type
* Constraint
* If-needed procedure
* If-added procedure
* If-removed procedure

Example:

```text
Slot: Age
Value: 20
Type: Integer
Range: 0–120
```

---

## 14.5 Default Values

Frames can contain default values.

Example:

```text
FRAME: Bird

Number-of-Legs: 2
Body-Covering: Feathers
Can-Fly: Yes
```

A sparrow frame may inherit these defaults.

For a penguin:

```text
FRAME: Penguin

AKO: Bird
Can-Fly: No
```

The specific value `No` overrides the inherited default `Yes`.

---

## 14.6 Frame Hierarchy

Frames can be arranged into hierarchies.

```text
                   Living-Thing
                        │
                      Animal
                        │
                       Bird
                     /      \
                Sparrow    Penguin
```

The lower-level frames inherit properties from higher-level frames.

---

## 14.7 Example of Frame Representation

```text
FRAME: Vehicle

Slots:
    Number-of-Wheels: 4
    Fuel-Type: Unknown
    Colour: Unknown
    Maximum-Speed: Unknown

FRAME: Car

AKO: Vehicle
Slots:
    Number-of-Wheels: 4
    Number-of-Doors: 4
    Used-For: Personal Transport

FRAME: Ram-Car

INSTANCE-OF: Car
Slots:
    Brand: Hyundai
    Colour: Red
    Fuel-Type: Petrol
```

Here, `AKO` means **A Kind Of**.

---

## 14.8 Procedural Attachments

Frames may contain procedures that execute when a slot is accessed or modified.

### If-Needed Procedure

Executed when a slot value is requested.

Example:

```text
If the age is requested,
calculate it from the date of birth.
```

### If-Added Procedure

Executed when a new value is added.

Example:

```text
If the temperature is added,
check whether it represents fever.
```

### If-Removed Procedure

Executed when a value is removed.

---

## 14.9 Advantages of Frames

* Organizes knowledge into structured units
* Easy to understand
* Supports default values
* Supports inheritance
* Handles exceptions through overriding
* Groups related knowledge together
* Suitable for stereotypical situations
* Similar to object-oriented programming
* Can include both declarative and procedural knowledge

---

## 14.10 Limitations of Frames

* Formal semantics may be weak.
* Complex frame hierarchies are difficult to manage.
* Multiple inheritance may cause conflicts.
* It is difficult to represent uncertainty.
* It is not ideal for complex logical deductions.
* Changes in inherited properties may create inconsistencies.
* Temporal and dynamic events may require additional mechanisms.

---

## 14.11 Applications

* Object recognition
* Natural language understanding
* Expert systems
* Computer vision
* Scene representation
* Database modelling
* Stereotypical event representation
* Object-oriented knowledge systems

---

# 15. Logic-Based Knowledge Representation

## 15.1 Definition

Logic-based knowledge representation uses formal logic to represent facts, relationships, rules, and conclusions.

Logic provides:

* A formal syntax
* Precise semantics
* Rules of inference
* Methods for proving conclusions

The two common forms are:

1. Propositional logic
2. First-Order Predicate Logic

---

# 16. Propositional Logic

## 16.1 Definition

Propositional logic represents knowledge using propositions that are either true or false.

Examples of propositions:

```text
P: It is raining.
Q: The road is wet.
R: The school is closed.
```

A proposition must have a definite truth value.

---

## 16.2 Logical Connectives

| Symbol  | Name          | Meaning            |
| ------- | ------------- | ------------------ |
| `¬P`    | Negation      | Not P              |
| `P ∧ Q` | Conjunction   | P and Q            |
| `P ∨ Q` | Disjunction   | P or Q             |
| `P → Q` | Implication   | If P, then Q       |
| `P ↔ Q` | Biconditional | P if and only if Q |

---

## 16.3 Examples

```text
P: It is raining.
Q: The road is wet.
```

Then:

```text
P → Q
```

means:

> If it is raining, then the road is wet.

Another example:

```text
P ∧ Q
```

means:

> It is raining and the road is wet.

---

## 16.4 Inference in Propositional Logic

### Modus Ponens

```text
P → Q
P
∴ Q
```

Example:

```text
If it rains, the road becomes wet.
It is raining.
Therefore, the road is wet.
```

### Modus Tollens

```text
P → Q
¬Q
∴ ¬P
```

### Hypothetical Syllogism

```text
P → Q
Q → R
∴ P → R
```

### Disjunctive Syllogism

```text
P ∨ Q
¬P
∴ Q
```

---

## 16.5 Advantages of Propositional Logic

* Simple
* Precise
* Has formal semantics
* Supports sound reasoning
* Suitable for true/false facts
* Useful in digital circuits and theorem proving

---

## 16.6 Limitations of Propositional Logic

* Cannot directly represent objects and their properties.
* Cannot represent variables.
* Cannot express quantifiers such as “all” or “some.”
* Cannot efficiently represent relationships.
* Requires a separate proposition for every fact.

Example:

```text
Ram is a student.
Sita is a student.
Hari is a student.
```

Each statement must be separately represented.

---

# 17. First-Order Predicate Logic

## 17.1 Definition

First-Order Predicate Logic, abbreviated as **FOPL** or **FOL**, extends propositional logic by introducing:

* Objects
* Predicates
* Variables
* Constants
* Functions
* Quantifiers

It is more expressive than propositional logic.

---

## 17.2 Components of Predicate Logic

### Constants

Constants represent specific objects.

Examples:

```text
Ram
Nepal
Kathmandu
5
```

---

### Variables

Variables represent unspecified objects.

Examples:

```text
x, y, z
```

---

### Predicates

Predicates represent properties or relationships.

Examples:

```text
Student(Ram)
Capital(Kathmandu, Nepal)
Likes(Ram, Football)
GreaterThan(10, 5)
```

---

### Functions

Functions map objects to other objects.

Examples:

```text
FatherOf(Ram)
CapitalOf(Nepal)
AgeOf(Sita)
```

---

### Quantifiers

#### Universal Quantifier

Symbol:

```text
∀
```

Meaning: “For all”

Example:

```text
∀x [Human(x) → Mortal(x)]
```

Meaning:

> For every x, if x is a human, then x is mortal.

#### Existential Quantifier

Symbol:

```text
∃
```

Meaning: “There exists”

Example:

```text
∃x [Student(x) ∧ Intelligent(x)]
```

Meaning:

> There exists at least one student who is intelligent.

---

## 17.3 Examples of Knowledge Representation in FOL

### Statement 1

“All humans are mortal.”

```text
∀x [Human(x) → Mortal(x)]
```

### Statement 2

“Ram is a human.”

```text
Human(Ram)
```

### Conclusion

```text
Mortal(Ram)
```

---

### Statement 3

“Every student studies.”

```text
∀x [Student(x) → Studies(x)]
```

### Statement 4

“Some students play football.”

```text
∃x [Student(x) ∧ Plays(x, Football)]
```

### Statement 5

“No cat is a bird.”

```text
∀x [Cat(x) → ¬Bird(x)]
```

---

## 17.4 Knowledge Base Example

```text
1. Human(Ram)
2. ∀x [Human(x) → Mortal(x)]
3. Student(Sita)
4. ∀x [Student(x) → Learner(x)]
```

Inferences:

```text
Mortal(Ram)
Learner(Sita)
```

---

## 17.5 Advantages of Logic-Based Representation

* Precise and unambiguous
* Has formal syntax and semantics
* Supports mathematical proof
* Supports sound inference
* Can represent facts and relationships
* Predicate logic supports variables and quantifiers
* Useful for theorem proving
* Suitable for formal verification

---

## 17.6 Limitations of Logic-Based Representation

* Difficult for non-technical users
* Real-world knowledge may not fit true/false values
* Uncertainty is difficult to represent
* Common-sense reasoning is difficult
* Reasoning may be computationally expensive
* Exceptions require additional mechanisms
* Time, belief, and context require extensions to standard logic

---

# 18. Comparison of Knowledge Representation Techniques

| Feature               | Rule-Based                  | Semantic Networks             | Frames                            | Logic-Based                |
| --------------------- | --------------------------- | ----------------------------- | --------------------------------- | -------------------------- |
| Basic structure       | IF–THEN rules               | Nodes and links               | Slots and values                  | Logical formulas           |
| Best for              | Procedures and expert rules | Relationships and hierarchies | Structured objects and situations | Formal facts and deduction |
| Human readability     | High                        | Very high                     | High                              | Moderate                   |
| Formal semantics      | Moderate                    | Often weak                    | Often weak                        | Strong                     |
| Inheritance           | Limited                     | Strong                        | Strong                            | Can be represented         |
| Default values        | Through rules               | Possible                      | Strong support                    | Difficult                  |
| Exception handling    | Additional rules            | Property overriding           | Slot overriding                   | Complex                    |
| Procedural knowledge  | Strong                      | Weak                          | Moderate                          | Limited                    |
| Structural knowledge  | Moderate                    | Strong                        | Strong                            | Strong                     |
| Logical inference     | Moderate                    | Limited                       | Limited                           | Strong                     |
| Uncertainty           | Requires extensions         | Weak                          | Weak                              | Requires extensions        |
| Visual representation | No                          | Yes                           | Partially                         | No                         |
| Modularity            | High                        | Moderate                      | High                              | Moderate                   |
| Typical application   | Expert systems              | Knowledge graphs              | Object modelling                  | Theorem proving            |

---

# 19. Rule-Based Representation vs Logic-Based Representation

| Rule-based representation     | Logic-based representation        |
| ----------------------------- | --------------------------------- |
| Uses IF–THEN rules            | Uses formal logical statements    |
| Easy for domain experts       | More mathematically rigorous      |
| Common in expert systems      | Common in theorem provers         |
| May use heuristic rules       | Focuses on valid inference        |
| Rule conflicts may occur      | Formal consistency can be checked |
| Good for procedural reasoning | Good for declarative reasoning    |
| Often operational             | Often descriptive and formal      |

---

# 20. Semantic Networks vs Frames

| Semantic networks                   | Frames                                         |
| ----------------------------------- | ---------------------------------------------- |
| Knowledge is represented as a graph | Knowledge is represented as structured records |
| Nodes represent concepts            | Frames represent objects or situations         |
| Links represent relationships       | Slots represent attributes                     |
| Good for associative relationships  | Good for detailed object descriptions          |
| Strong visual representation        | Strong structured representation               |
| Supports inheritance through links  | Supports inheritance through frame hierarchies |
| May become visually complex         | May become structurally complex                |

---

# 21. Example Represented Using All Four Techniques

Consider the knowledge:

> A canary is a bird. Birds usually have wings and can fly. A canary is yellow.

## Rule-Based Representation

```text
IF x is a canary
THEN x is a bird.

IF x is a bird
THEN x has wings.

IF x is a bird
THEN x can fly.

IF x is a canary
THEN x is yellow.
```

---

## Semantic Network

```text
[Canary] ──IS-A──> [Bird]
[Bird] ──HAS──> [Wings]
[Bird] ──CAN──> [Fly]
[Canary] ──COLOR──> [Yellow]
```

---

## Frame Representation

```text
FRAME: Bird
Slots:
    Wings: Yes
    Can-Fly: Yes

FRAME: Canary
AKO: Bird
Slots:
    Colour: Yellow
```

---

## Logic-Based Representation

```text
∀x [Canary(x) → Bird(x)]
∀x [Bird(x) → HasWings(x)]
∀x [Bird(x) → CanFly(x)]
∀x [Canary(x) → Yellow(x)]
```

---

# 22. Characteristics of a Good Knowledge Representation Technique

A good knowledge representation technique should be:

## Expressive

It should represent all important domain concepts.

## Unambiguous

Each statement should have a clear meaning.

## Efficient

Reasoning should not require unnecessary computation.

## Modular

Knowledge should be divided into independent units.

## Maintainable

Facts and rules should be easy to modify.

## Consistent

Contradictory knowledge should be detected or controlled.

## Explainable

The system should provide reasons for conclusions.

## Scalable

The representation should remain usable as the knowledge base grows.

## Flexible

It should represent changes and exceptions.

## Human-Understandable

Domain experts should be able to inspect the represented knowledge.

---

# 23. Knowledge Representation Cycle

```text
Domain Expert
      ↓
Knowledge Acquisition
      ↓
Knowledge Formalization
      ↓
Knowledge Representation
      ↓
Knowledge Base
      ↓
Inference and Reasoning
      ↓
Conclusion or Recommendation
      ↓
Validation and Knowledge Revision
```

---

# 24. Important Terminologies

## Knowledge Base

A collection of formally represented facts, rules, objects, and relationships.

## Inference

The process of deriving new knowledge from existing knowledge.

## Ontology

A formal specification of concepts and relationships in a domain.

## Taxonomy

A hierarchical classification of concepts.

## Inheritance

The transfer of properties from a general concept to a specific concept.

## Default Value

A value assumed when no specific value is provided.

## Exception

A case that does not follow a general rule.

## Predicate

A symbol representing a property or relationship.

## Production Rule

An IF–THEN statement used in a rule-based system.

## Slot

An attribute in a frame.

## Filler

The value stored in a frame slot.

## Node

An object or concept in a semantic network.

## Link

A relationship between nodes in a semantic network.

---

# 25. Frequently Asked Examination Questions

## Very Short-Answer Questions

1. Define knowledge.
2. What is knowledge representation?
3. What is declarative knowledge?
4. What is procedural knowledge?
5. Define heuristic knowledge.
6. What is meta-knowledge?
7. What is a knowledge base?
8. Define representational adequacy.
9. Define inferential adequacy.
10. What is inferential efficiency?
11. What is acquisitional efficiency?
12. What is a production rule?
13. Define semantic network.
14. What is a frame?
15. What is inheritance?
16. What is a slot?
17. What is a filler?
18. What is propositional logic?
19. What is predicate logic?
20. What is the frame problem?
21. What is the knowledge acquisition bottleneck?

---

## Short-Answer Questions

1. Differentiate between data, information, and knowledge.
2. Explain the importance of knowledge in AI.
3. Describe declarative and procedural knowledge with examples.
4. Explain heuristic and meta-knowledge.
5. List the properties of a knowledge representation system.
6. Explain representational and inferential adequacy.
7. Explain the frame problem.
8. Explain the qualification problem.
9. Describe the structure of a rule-based system.
10. Differentiate between forward and backward chaining.
11. Explain inheritance in semantic networks.
12. Describe slots, fillers, and facets in frames.
13. State the advantages and limitations of semantic networks.
14. State the advantages and limitations of frames.
15. Differentiate between propositional and predicate logic.

---

## Long-Answer Questions

1. Define knowledge and explain its importance and role in Artificial Intelligence.
2. Explain the different types of knowledge with suitable examples.
3. Define knowledge representation and discuss the major issues in knowledge representation.
4. Explain the properties of a good knowledge representation system.
5. Describe rule-based knowledge representation with examples, advantages, and limitations.
6. Explain forward chaining and backward chaining with suitable examples.
7. Explain semantic networks and inheritance with a diagram.
8. Explain frames, slots, fillers, facets, default values, and inheritance.
9. Explain logic-based knowledge representation.
10. Compare rule-based systems, semantic networks, frames, and logic-based representation.
11. Discuss the frame, qualification, and ramification problems.
12. Explain propositional logic and First-Order Predicate Logic with examples.

---

# 26. Model Answers for Important Questions

## Question: What are the properties of a knowledge representation system?

A good knowledge representation system possesses four major properties:

1. **Representational adequacy:** It must be capable of representing all required types of knowledge.
2. **Inferential adequacy:** It must support the derivation of new knowledge from existing knowledge.
3. **Inferential efficiency:** It must guide the reasoning process toward relevant knowledge and avoid unnecessary computation.
4. **Acquisitional efficiency:** It must make it easy to add, modify, and acquire knowledge.

Other desirable properties include consistency, modularity, clarity, flexibility, scalability, and explainability.

---

## Question: Differentiate between declarative and procedural knowledge.

Declarative knowledge describes facts and states what is true. It answers “what” questions. For example, “Kathmandu is the capital of Nepal” is declarative knowledge.

Procedural knowledge describes how to perform a task. It answers “how” questions. For example, the steps used to solve a quadratic equation represent procedural knowledge.

Declarative knowledge is commonly represented using logic, semantic networks, and frames, whereas procedural knowledge is commonly represented using rules, algorithms, and programs.

---

## Question: Explain the frame problem.

The frame problem is the difficulty of representing which facts remain unchanged after an action occurs.

For example, when a robot moves a cup from a table to a shelf, the location of the cup changes. However, the colour, shape, and weight of the cup normally remain unchanged. The positions of unrelated objects also remain unchanged.

It is inefficient to explicitly state every property that does not change after every action. The frame problem therefore concerns finding an efficient way to represent changes while assuming that unrelated facts remain unchanged.

---

# 27. Quick Revision Table

| Topic                     | Key point                                              |
| ------------------------- | ------------------------------------------------------ |
| Knowledge                 | Meaningful facts, rules, procedures, and relationships |
| Declarative knowledge     | Knowledge of what is true                              |
| Procedural knowledge      | Knowledge of how to perform a task                     |
| Heuristic knowledge       | Experience-based rule of thumb                         |
| Meta-knowledge            | Knowledge about knowledge                              |
| Structural knowledge      | Knowledge of relationships                             |
| Knowledge representation  | Machine-processable encoding of knowledge              |
| Representational adequacy | Ability to represent required knowledge                |
| Inferential adequacy      | Ability to derive new knowledge                        |
| Inferential efficiency    | Ability to reason efficiently                          |
| Acquisitional efficiency  | Ease of adding and modifying knowledge                 |
| Rule-based system         | Represents knowledge using IF–THEN rules               |
| Forward chaining          | Facts to conclusion                                    |
| Backward chaining         | Goal to supporting facts                               |
| Semantic network          | Nodes and relational links                             |
| Frame                     | Slots, fillers, defaults, and procedures               |
| Propositional logic       | Uses true/false propositions                           |
| Predicate logic           | Uses predicates, variables, and quantifiers            |
| Frame problem             | Representing what remains unchanged                    |
| Qualification problem     | Identifying all conditions for an action               |
| Ramification problem      | Representing indirect action effects                   |

---

# 28. Memory Aids

## Properties of Knowledge Representation

Remember:

```text
RIIA
```

* **R**epresentational adequacy
* **I**nferential adequacy
* **I**nferential efficiency
* **A**cquisitional efficiency

---

## Main Representation Techniques

Remember:

```text
RSFL
```

* **R**ules
* **S**emantic networks
* **F**rames
* **L**ogic

---

## Main Problems in Action Representation

Remember:

```text
FQR
```

* **F**rame problem
* **Q**ualification problem
* **R**amification problem

---

## Types of Knowledge

Remember:

```text
DPHMSE
```

* **D**eclarative
* **P**rocedural
* **H**euristic
* **M**eta-knowledge
* **S**tructural
* **E**pisodic

---

# 29. Final Summary

Knowledge is the foundation of intelligent behaviour. It provides an AI system with facts, rules, relationships, procedures, and experiences required for reasoning and decision-making.

Knowledge representation converts this knowledge into a form that computers can process. A good representation system must provide representational adequacy, inferential adequacy, inferential efficiency, and acquisitional efficiency.

The principal knowledge representation techniques are:

* **Rule-based representation**, which uses IF–THEN rules
* **Semantic networks**, which use nodes and relational links
* **Frames**, which represent objects using slots and values
* **Logic-based representation**, which uses formal logical expressions

Each technique has different strengths. Rule-based systems are effective for expert reasoning, semantic networks for relationships, frames for structured objects, and logic for formal deduction. In practical AI systems, these techniques may be combined to represent complex real-world knowledge.
