# Expert Systems

## 1. Learning Objectives

After studying this chapter, you should be able to:

- define an expert system and explain its main characteristics;
- identify the domains in which expert systems are useful;
- explain every component of expert-system architecture;
- distinguish a knowledge base from an inference engine;
- explain forward chaining and backward chaining with examples;
- describe how the components cooperate to solve a problem;
- describe the stages involved in developing an expert system;
- discuss knowledge acquisition, verification, validation, testing, deployment, and maintenance;
- state the advantages, limitations, and applications of expert systems; and
- answer short-answer, long-answer, comparison, and objective exam questions.

---

# Part I: Expert Systems

## 2. Meaning of an Expert System

An **expert system** is an artificial-intelligence program designed to solve problems or provide advice in a specific domain at a level comparable to a human expert.

It stores specialized knowledge explicitly and applies reasoning procedures to that knowledge in order to reach conclusions, make recommendations, diagnose problems, or explain decisions.

> **Exam-ready definition:** An expert system is a knowledge-based computer system that uses a knowledge base and an inference engine to imitate the reasoning and decision-making ability of a human expert in a narrow problem domain.

### 2.1 Important terms in the definition

| Term | Meaning |
|---|---|
| **Expert** | A person with specialized knowledge and experience in a particular field |
| **Domain** | The limited subject area in which the system operates, such as medical diagnosis or equipment repair |
| **Knowledge base** | The stored facts, rules, heuristics, and relationships of the domain |
| **Inference engine** | The reasoning mechanism that applies knowledge to a particular problem |
| **Knowledge-based system** | A system in which knowledge is represented separately from the general reasoning mechanism |
| **Heuristic** | A practical rule of thumb based on experience; useful but not guaranteed to produce a perfect answer |

### 2.2 Basic idea

A human expert normally performs three broad activities:

1. obtains facts about a problem;
2. uses knowledge and past experience to reason about those facts; and
3. gives a conclusion, recommendation, or explanation.

An expert system imitates this process:

| Human expert | Expert-system equivalent |
|---|---|
| Long-term professional knowledge | Knowledge base |
| Facts about the present case | Working memory or fact base |
| Reasoning ability | Inference engine |
| Conversation with a client | User interface |
| Explanation of the decision | Explanation facility |
| Learning knowledge from specialists | Knowledge-acquisition facility |

### 2.3 A simple example

Consider a small medical expert system with these rules:

```text
Rule 1: IF fever AND cough THEN respiratory_infection.
Rule 2: IF respiratory_infection AND chest_pain THEN possible_pneumonia.
Rule 3: IF possible_pneumonia THEN recommend_medical_examination.
```

Suppose the user provides the facts:

```text
fever = true
cough = true
chest_pain = true
```

The inference engine applies Rule 1 and concludes `respiratory_infection`. It then applies Rule 2 and concludes `possible_pneumonia`. Finally, Rule 3 produces the recommendation. This illustrates how stored rules and current facts are combined to reach a conclusion.

This simplified example is for understanding only; a real clinical system would require extensive validated knowledge, uncertainty handling, safety rules, and professional supervision.

---

## 3. Why Expert Systems Are Developed

Human expertise is valuable but has several practical limitations:

- experts may be rare or expensive;
- an expert may not be available at every location or at every time;
- expertise may be lost when experienced employees retire or leave;
- humans may become tired, forget details, or make inconsistent decisions;
- organizations may need the same expert advice repeatedly and at scale.

An expert system attempts to preserve and distribute specialized knowledge. It does not necessarily replace the human expert. In many real situations, it supports the expert or helps a non-expert make a better preliminary decision.

---

## 4. Characteristics of an Expert System

### 4.1 Domain-specific knowledge

An expert system normally operates in a **narrow, well-defined domain**. For example, a system may diagnose faults in a specific model of industrial machine, but it cannot answer every engineering question.

### 4.2 High-quality performance

Its recommendations should approach the quality of a competent human specialist within the selected domain.

### 4.3 Symbolic reasoning

Traditional expert systems manipulate symbolic facts and rules, such as:

```text
IF soil_moisture is low AND leaves are wilted
THEN water_stress is likely.
```

### 4.4 Use of heuristics

Experts often use experience-based rules when exact algorithms are unavailable. Expert systems capture many of these rules of thumb.

### 4.5 Separation of knowledge and control

The domain knowledge is normally kept in the knowledge base, while the reasoning procedure is implemented in the inference engine. This separation makes it easier to update knowledge without rewriting the complete system.

### 4.6 Explanation capability

A good expert system can explain:

- **why** it asked a question;
- **how** it reached a conclusion;
- which facts and rules were used; and
- sometimes why an alternative conclusion was rejected.

### 4.7 Consistency

Given the same facts, rules, and reasoning strategy, the system normally produces the same result. It does not become tired or emotionally affected.

### 4.8 Ability to handle incomplete or uncertain information

Some expert systems use certainty factors, probabilities, fuzzy values, or other mechanisms when evidence is incomplete or uncertain.

### 4.9 Interactive consultation

The system usually asks the user questions, accepts problem data, performs reasoning, and presents advice through a user interface.

### 4.10 Acceptable response time

The system should provide useful advice within a reasonable time. A correct conclusion delivered too late may have little practical value.

---

## 5. Types of Tasks Performed by Expert Systems

| Task | Purpose | Example |
|---|---|---|
| **Diagnosis** | Find the cause of symptoms or faults | Diagnose a machine failure |
| **Interpretation** | Give meaning to observed data | Interpret geological measurements |
| **Prediction** | Forecast a future state | Predict equipment failure risk |
| **Planning** | Determine a sequence of actions | Plan production activities |
| **Design** | Develop a configuration satisfying constraints | Configure a computer system |
| **Monitoring** | Observe a process and detect abnormalities | Monitor a power plant |
| **Debugging** | Find and correct errors | Identify software configuration faults |
| **Repair** | Recommend corrective actions | Suggest repairs for a vehicle |
| **Instruction** | Teach and evaluate a learner | Intelligent tutoring system |
| **Control** | Select actions in a changing process | Control an industrial process |
| **Classification** | Assign a case to a category | Classify loan risk |
| **Advisory support** | Recommend a suitable decision | Give tax or legal guidance in a limited domain |

---

## 6. Important Examples of Expert Systems

### 6.1 DENDRAL

- Developed for chemical analysis.
- Helped infer molecular structures from mass-spectrometry data.
- Often considered one of the earliest successful knowledge-based systems.
- Demonstrated that strong domain knowledge can be more important than a completely general problem-solving method.

### 6.2 MYCIN

- Developed to assist with the diagnosis of bacterial infections and selection of antibiotics.
- Used production rules and certainty factors.
- Could explain its line of reasoning.
- Became an important research example, although it was not placed into routine clinical use.

### 6.3 XCON, also called R1

- Developed to configure computer systems.
- Used rules to determine compatible components and arrangements.
- Showed the commercial value of expert systems in industrial configuration tasks.

### 6.4 PROSPECTOR

- Supported mineral exploration.
- Used geological knowledge and uncertain reasoning to assess the likelihood of mineral deposits.

### 6.5 Modern use

Rule-based expert-system ideas continue to appear in:

- business rule engines;
- technical help desks;
- medical decision support;
- product configurators;
- fraud and compliance screening;
- equipment troubleshooting;
- agricultural advisory applications; and
- hybrid AI systems combining rules, databases, and machine learning.

---

## 7. Expert System, Human Expert, Conventional Program, and Machine Learning

### 7.1 Expert system versus human expert

| Basis | Human expert | Expert system |
|---|---|---|
| Availability | Limited by time and location | Can be available continuously |
| Consistency | May vary due to fatigue or emotion | Usually consistent for identical input |
| Breadth | May use common sense and broad experience | Normally restricted to encoded domain knowledge |
| Learning | Can learn naturally from experience | Usually requires knowledge-base updates unless learning is added |
| Creativity | Can be creative and adapt to novel situations | Limited by its representation and reasoning methods |
| Explanation | Can explain, but may omit unconscious reasoning | Can trace explicit rules, if explanation support exists |
| Cost | Expensive per consultation in some domains | High development cost but low replication cost |
| Responsibility | Can exercise judgment and accountability | Must be governed and supervised by responsible people |

### 7.2 Expert system versus conventional program

| Basis | Conventional program | Expert system |
|---|---|---|
| Main content | Algorithms and data | Knowledge, facts, rules, and heuristics |
| Problem type | Well-structured and algorithmic | Often ill-structured or judgment-intensive |
| Knowledge location | Often embedded in program code | Normally separated into a knowledge base |
| Processing | Follows predetermined procedures | Searches and reasons with rules or other knowledge structures |
| Explanation | Usually not a central feature | Often explains conclusions and questions |
| Updating | May require program modification | Many changes can be made by updating knowledge |
| Typical output | Exact computation or transaction | Advice, diagnosis, classification, or recommendation |

### 7.3 Expert system versus machine-learning system

| Basis | Traditional expert system | Machine-learning system |
|---|---|---|
| Source of capability | Knowledge stated by experts | Patterns learned from data |
| Representation | Rules, frames, facts, ontologies | Model parameters learned during training |
| Explainability | Rule path can often be traced directly | Explanation may be difficult, especially in deep learning |
| Data requirement | May work with little historical data | Often requires representative training data |
| Knowledge acquisition | Interviews, documents, observation | Data collection, labeling, feature/model training |
| Updating | Add or revise knowledge | Retrain, fine-tune, or update the model |
| Handling exceptions | Requires explicit rules or uncertainty methods | May generalize from examples but can fail unpredictably |

Modern systems can be **hybrid**: machine learning may identify patterns, while rules impose policies, check safety constraints, or explain final decisions.

---

# Part II: Architecture of an Expert System

## 8. Overview of Expert-System Architecture

The **architecture of an expert system** is the organization of its components and the way they interact to accept a problem, reason with stored knowledge, and provide a conclusion.

The main components are:

1. knowledge base;
2. inference engine;
3. working memory or fact base;
4. user interface;
5. explanation facility;
6. knowledge-acquisition facility; and
7. external interfaces, databases, or sensors when required.

### 8.1 Conceptual architecture

```mermaid
flowchart TD
    U["User or Domain Expert"] <--> UI["User Interface"]
    UI <--> IE["Inference Engine"]
    IE <--> WM["Working Memory"]
    IE <--> KB["Knowledge Base"]
    IE --> EF["Explanation Facility"]
    EF --> UI
    DE["Domain Expert and Knowledge Engineer"] --> KA["Knowledge-Acquisition Facility"]
    KA --> KB
    EXT["Databases, Files, or Sensors"] <--> WM
```

> **Core exam point:** The knowledge base stores what the system knows. The inference engine determines how that knowledge is applied. Working memory stores what is known about the current problem.

---

## 9. Knowledge Base

The **knowledge base** is the central repository of domain knowledge. It represents the expertise required to solve problems in the selected field.

### 9.1 Contents of a knowledge base

It may contain:

- facts about the domain;
- IF–THEN rules;
- heuristics or rules of thumb;
- definitions and relationships;
- objects and their attributes;
- procedures and constraints;
- exceptional cases;
- uncertainty values; and
- meta-knowledge, which is knowledge about how other knowledge should be used.

### 9.2 Facts and rules

**Facts** are statements believed to be true:

```text
The battery voltage is below 10 volts.
The engine does not start.
```

**Rules** express relationships between conditions and conclusions or actions:

```text
IF engine_does_not_start
AND battery_voltage_is_low
THEN battery_is_discharged.
```

The condition part is called the **antecedent**, **premise**, or **left-hand side**. The conclusion/action part is called the **consequent** or **right-hand side**.

### 9.3 Common knowledge-representation methods

#### A. Production rules

Knowledge is stored in IF–THEN form.

```text
IF temperature > 38°C AND sore_throat
THEN infection_is_possible.
```

Advantages:

- easy to understand;
- modular;
- suitable for explanation; and
- individual rules can be added or changed.

Limitations:

- a large rule base can become difficult to maintain;
- rules may conflict or repeat one another; and
- complex relationships may require many rules.

#### B. Frames

A **frame** represents an object, concept, or typical situation using slots and values.

```text
Frame: Vehicle
  fuel_type: petrol
  battery_status: weak
  engine_status: does_not_start
```

Frames can support default values and inheritance.

#### C. Semantic networks

A semantic network represents concepts as nodes and relationships as links.

```text
Sparrow --is-a--> Bird
Bird --has--> Wings
```

#### D. Logic

Knowledge can be represented through propositional logic or first-order predicate logic.

```text
Bird(x) → HasWings(x)
Bird(Sparrow)
Therefore, HasWings(Sparrow)
```

#### E. Ontologies

An ontology defines the concepts, categories, properties, and relationships of a domain in a formal and shared manner.

#### F. Cases

Case-based systems store previously solved problems and their solutions. A new case is solved by retrieving and adapting similar old cases.

### 9.4 Knowledge-base quality

A good knowledge base should be:

- correct;
- relevant to the domain;
- sufficiently complete;
- consistent;
- understandable;
- modular;
- traceable to reliable sources; and
- easy to update.

---

## 10. Inference Engine

The **inference engine** is the reasoning component of the expert system. It examines facts, searches the knowledge base, applies appropriate rules, derives new facts, and reaches conclusions.

> **Exam-ready definition:** The inference engine is the control and reasoning mechanism that applies the knowledge stored in the knowledge base to facts in working memory in order to derive conclusions.

### 10.1 Main functions

The inference engine:

1. matches current facts with rule conditions;
2. identifies rules that can be applied;
3. selects one rule if several rules are applicable;
4. executes or fires the selected rule;
5. adds a new fact or action to working memory;
6. repeats this process until a goal is reached or no rule applies; and
7. records the reasoning path for explanation when supported.

### 10.2 Recognize–act cycle

Many rule-based inference engines use the following cycle:

1. **Match:** Find rules whose conditions match facts in working memory.
2. **Conflict set creation:** Collect all applicable rules.
3. **Conflict resolution:** Choose one rule to fire.
4. **Act:** Execute the rule and update working memory.
5. **Repeat:** Continue until a stopping condition is reached.

### 10.3 Conflict resolution

When several rules match at the same time, the system requires a strategy. Common strategies include:

- give priority to the most specific rule;
- use an explicit rule priority;
- prefer the rule that uses the newest facts;
- prefer a rule that has not already fired;
- use the rule with the highest certainty; or
- apply rules in a predefined order.

---

## 11. Forward Chaining

**Forward chaining** is a data-driven reasoning method. It starts with available facts and repeatedly applies matching rules to derive new facts until it reaches a conclusion or no more rules can be fired.

### 11.1 Procedure

1. Place the initial facts in working memory.
2. Compare them with the condition parts of rules.
3. Fire an applicable rule.
4. Add its conclusion to working memory.
5. Repeat until a goal is found or reasoning stops.

### 11.2 Example

```text
Facts:
  A
  B

Rules:
  R1: IF A AND B THEN C
  R2: IF C THEN D
  R3: IF D AND E THEN F
```

Reasoning:

1. `A` and `B` are available.
2. R1 fires and produces `C`.
3. R2 fires and produces `D`.
4. R3 cannot fire because `E` is absent.

The system concludes `C` and `D`.

### 11.3 When forward chaining is suitable

- many facts are available at the beginning;
- the system must discover all possible conclusions;
- the exact goal is not known in advance;
- monitoring, prediction, interpretation, and control tasks are involved.

### 11.4 Strength and limitation

Forward chaining can discover several consequences of the data, but it may examine rules and generate conclusions that are irrelevant to the user’s immediate goal.

---

## 12. Backward Chaining

**Backward chaining** is a goal-driven reasoning method. It begins with a proposed conclusion and works backward to determine whether the facts required to support it are true.

### 12.1 Procedure

1. Select a goal or hypothesis.
2. Find a rule whose conclusion matches that goal.
3. Treat the rule’s conditions as subgoals.
4. check whether each subgoal is already a fact;
5. if not, search for other rules that can prove it or ask the user for information; and
6. succeed if all required subgoals are established.

### 12.2 Example

Suppose the goal is to prove `D`:

```text
R1: IF A AND B THEN C
R2: IF C THEN D
```

Backward reasoning:

1. To prove `D`, R2 requires `C`.
2. To prove `C`, R1 requires `A` and `B`.
3. The system checks or asks whether `A` and `B` are true.
4. If both are true, `C` is proved and then `D` is proved.

### 12.3 When backward chaining is suitable

- there is a specific hypothesis or goal;
- only facts relevant to that goal should be requested;
- diagnosis, consultation, classification, and troubleshooting are involved;
- there are many possible facts but relatively few target conclusions.

### 12.4 Strength and limitation

Backward chaining focuses the search on the selected goal, but it may miss other useful conclusions if they are unrelated to that goal.

### 12.5 Forward chaining versus backward chaining

| Basis | Forward chaining | Backward chaining |
|---|---|---|
| Direction | Facts → conclusions | Goal → supporting facts |
| Driven by | Available data | Hypothesis or goal |
| Starts with | Known facts | Desired conclusion |
| Main question | “What follows from these facts?” | “Can this goal be proved?” |
| Best suited for | Monitoring, prediction, control | Diagnosis, consultation, troubleshooting |
| Possible issue | May derive irrelevant facts | Focuses only on selected goals |

---

## 13. Working Memory or Fact Base

**Working memory** is a temporary storage area containing information about the current problem or consultation.

It may contain:

- facts entered by the user;
- information obtained from databases or sensors;
- intermediate conclusions produced by rules;
- current goals and subgoals; and
- temporary certainty values.

### 13.1 Knowledge base versus working memory

| Knowledge base | Working memory |
|---|---|
| Stores general domain knowledge | Stores facts about the current case |
| Usually persistent | Usually temporary |
| Example: “IF fever and cough, infection is possible” | Example: “Ram has fever and cough” |
| Shared across many consultations | Changes from one consultation to another |

An easy memory aid is:

> **Knowledge base = general expertise; working memory = present case.**

---

## 14. User Interface

The **user interface** enables communication between the user and the expert system.

It may:

- ask questions;
- accept facts or symptoms;
- display recommendations;
- request clarification;
- present warnings;
- show explanations; and
- translate between technical system terms and user-friendly language.

A good interface should be clear, consistent, easy to use, and appropriate to the user’s level of expertise. In high-stakes domains, it should also communicate uncertainty and the limits of the recommendation.

---

## 15. Explanation Facility

The **explanation facility** explains the reasoning and behavior of the expert system.

### 15.1 Types of explanations

#### Why explanation

Explains why the system needs a particular fact.

```text
User: Why are you asking whether the battery voltage is low?
System: Because this information is needed to test the hypothesis that the battery is discharged.
```

#### How explanation

Explains how the system reached a conclusion.

```text
System: I concluded that the battery may be discharged because:
1. the engine does not start;
2. the lights are dim; and
3. Rule 12 links these observations to a discharged battery.
```

#### What-if explanation

Shows how the result might change if certain facts were different.

#### Why-not explanation

Explains why the system did not reach another conclusion, often by showing missing or contradictory evidence.

### 15.2 Importance

Explanation improves:

- user trust;
- transparency;
- learning;
- debugging;
- verification of rules; and
- accountability.

However, an explanation is useful only if it accurately reflects the actual reasoning of the system.

---

## 16. Knowledge-Acquisition Facility

The **knowledge-acquisition facility** helps collect, organize, encode, revise, and enter domain knowledge into the knowledge base.

Knowledge may be collected from:

- domain experts;
- textbooks and manuals;
- policies and regulations;
- case records;
- observations of experts at work;
- databases; and
- historical problem–solution records.

### 16.1 Knowledge-acquisition bottleneck

The difficulty of extracting accurate and complete knowledge from experts and representing it correctly is called the **knowledge-acquisition bottleneck**.

It occurs because:

- experts may find it difficult to describe intuitive knowledge;
- some expertise is tacit and gained through experience;
- different experts may disagree;
- terminology may be ambiguous;
- rare exceptions may be forgotten;
- expert time may be limited; and
- the domain may change over time.

### 16.2 Role of the knowledge engineer

A **knowledge engineer** works between domain experts and the software system. The knowledge engineer:

- interviews and observes experts;
- identifies important concepts and reasoning patterns;
- selects a knowledge representation;
- converts expertise into formal rules or structures;
- checks for inconsistency and missing knowledge;
- builds prototypes;
- coordinates testing and validation; and
- manages revisions to the knowledge base.

---

## 17. External Interfaces

An expert system may communicate with:

- relational or document databases;
- sensors;
- laboratory systems;
- enterprise applications;
- web services;
- spreadsheets and files; or
- machine-learning models.

External sources can automatically supply facts to working memory. Their quality and reliability directly affect the expert system’s output.

---

## 18. Expert-System Shell

An **expert-system shell** is a software environment that contains the general components of an expert system, such as an inference engine, user-interface support, and explanation tools, but does not contain domain-specific knowledge.

To build a new expert system using a shell, developers mainly add the knowledge base for the selected domain.

### 18.1 Expert system versus expert-system shell

| Expert system | Expert-system shell |
|---|---|
| Contains domain knowledge | Does not initially contain domain-specific knowledge |
| Solves problems in a selected domain | Provides tools for constructing an expert system |
| Example output: a diagnosis | Example function: rule processing and explanation support |

---

## 19. Complete Inference Cycle

The operation of a typical expert system can be summarized as follows:

1. The user describes a problem through the user interface.
2. The facts are stored in working memory.
3. The inference engine compares the facts with knowledge-base rules.
4. Applicable rules are identified.
5. A conflict-resolution strategy selects a rule when necessary.
6. The selected rule fires and may create a new fact, question, conclusion, or action.
7. Working memory is updated.
8. Steps 3–7 continue until a conclusion is reached or no further rule applies.
9. The user interface presents the result.
10. The explanation facility shows the reasoning path if requested.

### 19.1 Worked example: vehicle troubleshooting

#### Knowledge base

```text
R1: IF engine_does_not_start AND headlights_are_dim
    THEN suspect_weak_battery.

R2: IF suspect_weak_battery AND battery_voltage_below_10V
    THEN battery_is_discharged.

R3: IF battery_is_discharged
    THEN recommend_charge_or_replace_battery.

R4: IF engine_does_not_start AND headlights_are_bright
    THEN inspect_starter_motor.
```

#### User facts

```text
engine_does_not_start
headlights_are_dim
battery_voltage_below_10V
```

#### Reasoning trace

1. R1 matches the first two facts and fires.
2. `suspect_weak_battery` is added to working memory.
3. R2 now matches and fires.
4. `battery_is_discharged` is added.
5. R3 fires and produces the recommendation.

#### Explanation

```text
Recommendation: Charge or replace the battery.

Reason:
- The engine does not start.
- The headlights are dim.
- Battery voltage is below 10V.
- Rules R1, R2, and R3 connect this evidence to a discharged battery.
```

---

## 20. Handling Uncertainty

Real-world evidence is not always complete or certain. A symptom may support several conclusions, and a rule may be generally reliable without being universally true.

Expert systems may handle uncertainty using:

- certainty factors;
- probability and Bayesian reasoning;
- fuzzy logic;
- evidence theory; or
- qualitative labels such as possible, probable, and almost certain.

### 20.1 Certainty factor idea

A certainty factor expresses the strength of belief in a conclusion, often within a predefined scale such as `−1` to `+1` or `0` to `1`.

Example:

```text
IF high_fever AND productive_cough
THEN respiratory_infection
WITH certainty 0.8.
```

A value of `0.8` indicates strong, but not absolute, support under the system’s chosen certainty model.

> **Exam caution:** A certainty factor is not automatically identical to mathematical probability. Its interpretation depends on the expert system’s uncertainty method.

---

# Part III: Stages of Expert-System Development

## 21. Expert-System Development Life Cycle

Developing an expert system is an iterative knowledge-engineering process. The precise names and number of stages vary among textbooks, but a complete life cycle normally includes:

1. problem identification and feasibility study;
2. project planning and team formation;
3. knowledge acquisition;
4. conceptualization;
5. formalization and system design;
6. prototype implementation;
7. verification, validation, and testing;
8. refinement and user evaluation;
9. deployment and integration; and
10. maintenance and evolution.

The stages often overlap. Knowledge acquisition, testing, and refinement continue throughout the project.

```mermaid
flowchart TD
    A["Identify and Assess Problem"] --> B["Acquire and Model Knowledge"]
    B --> C["Design and Build Prototype"]
    C --> D["Verify, Validate, and Evaluate"]
    D --> E["Deploy and Integrate"]
    E --> F["Maintain and Evolve"]
    D -->|"Defects or knowledge gaps"| B
    F -->|"Domain changes"| B
```

---

## 22. Stage 1: Problem Identification and Feasibility Study

The first stage determines what problem the system should solve and whether an expert-system approach is appropriate.

### 22.1 Activities

- define the problem clearly;
- identify intended users and stakeholders;
- determine the domain boundaries;
- identify available experts and knowledge sources;
- study current decision processes;
- estimate costs, benefits, risks, and schedule;
- determine technical, economic, operational, and organizational feasibility; and
- establish success criteria.

### 22.2 Questions to ask

- Is the problem limited to a clear domain?
- Does solving it require substantial expert knowledge or heuristic judgment?
- Are competent experts available and willing to cooperate?
- Are decisions frequent or valuable enough to justify development?
- Can the expertise be represented in rules, cases, frames, or another formalism?
- Are the results testable against expert decisions or known outcomes?
- Is there a real user need?
- What happens if the system gives incorrect advice?

### 22.3 Suitable problems

A problem is a good candidate when:

- it is knowledge-intensive;
- it is narrow enough to manage;
- human expertise exists;
- solutions can be evaluated;
- experts generally agree on core reasoning;
- the task occurs repeatedly; and
- the expected benefit exceeds development and maintenance costs.

### 22.4 Unsuitable problems

An expert-system approach may be unsuitable when:

- the problem has a straightforward conventional algorithm;
- the domain is too broad or poorly understood;
- the task depends heavily on unrestricted common sense, creativity, or physical perception;
- experts cannot provide reliable knowledge;
- the domain changes faster than the system can be maintained;
- errors would be unacceptable and cannot be safely controlled; or
- users will not trust or adopt the system.

### 22.5 Outputs

- problem statement;
- defined scope;
- feasibility report;
- risk assessment;
- expected benefits;
- initial requirements; and
- go/no-go decision.

---

## 23. Stage 2: Project Planning and Team Formation

After feasibility is established, the project is organized.

### 23.1 Typical participants

| Participant | Responsibility |
|---|---|
| **Domain expert** | Provides specialized knowledge and reviews system decisions |
| **Knowledge engineer** | Acquires, structures, and represents expert knowledge |
| **Software developer** | Implements interfaces, integrations, storage, and supporting code |
| **Project manager** | Controls scope, schedule, resources, risks, and communication |
| **End user** | Provides workflow needs and evaluates usability and usefulness |
| **Sponsor or decision owner** | Provides authority, budget, and organizational support |
| **Tester or evaluator** | Designs tests and independently checks quality |

### 23.2 Planning tasks

- define roles and responsibilities;
- create milestones;
- select tools and development environment;
- plan expert interview sessions;
- define documentation and change-control procedures;
- identify required databases and integrations;
- plan security, privacy, and governance; and
- agree on acceptance criteria.

### 23.3 Outputs

- project plan;
- team structure;
- schedule and budget;
- risk register;
- knowledge-acquisition plan; and
- evaluation plan.

---

## 24. Stage 3: Knowledge Acquisition

Knowledge acquisition is the process of collecting domain knowledge from experts and other reliable sources.

It is often the most difficult and time-consuming stage.

### 24.1 Types of knowledge to acquire

- terminology and concepts;
- facts and relationships;
- decision rules;
- normal and abnormal cases;
- diagnostic strategies;
- exceptions;
- priorities and preferences;
- uncertainty judgments;
- explanations and justifications; and
- stopping conditions.

### 24.2 Knowledge-acquisition methods

#### A. Structured interview

The knowledge engineer asks predetermined questions. This is useful for systematically covering known topics.

#### B. Unstructured interview

The expert explains the domain more freely. This is useful for discovering unexpected concepts and tacit practices.

#### C. Observation

The knowledge engineer observes the expert solving real problems and records actions, questions, and decisions.

#### D. Think-aloud protocol

The expert solves a case while verbally describing the reasoning process.

#### E. Case analysis

The expert and knowledge engineer examine past cases, including normal, difficult, and exceptional cases.

#### F. Document analysis

Textbooks, manuals, procedures, reports, policies, and records are reviewed.

#### G. Questionnaires

Several experts can provide structured responses efficiently, although deep reasoning may be missed.

#### H. Repertory grid and concept-sorting methods

These methods help reveal how experts classify objects and distinguish one concept from another.

### 24.3 Problems during knowledge acquisition

- tacit knowledge is difficult to express;
- experts may use different words for the same concept;
- experts may disagree;
- experts may describe ideal procedures rather than actual practice;
- important edge cases may be rare;
- too much irrelevant detail may be collected; and
- knowledge can become outdated.

### 24.4 Good practice

- use multiple acquisition methods;
- consult more than one expert where possible;
- record the source and justification of every important rule;
- use real cases to test understanding;
- ask for counterexamples and exceptions;
- confirm interpretations with the expert; and
- maintain a knowledge dictionary or glossary.

### 24.5 Outputs

- interview records;
- domain glossary;
- case collection;
- draft rules and decision tables;
- source references;
- uncertainty estimates; and
- identified knowledge gaps.

---

## 25. Stage 4: Conceptualization

In conceptualization, the acquired knowledge is organized into a clear, implementation-independent model of the domain.

### 25.1 Activities

- identify key concepts and objects;
- define attributes and possible values;
- identify relationships among concepts;
- separate input facts, intermediate findings, and final conclusions;
- organize reasoning into tasks and subtasks;
- identify typical decision paths;
- map exceptions; and
- define a common vocabulary.

### 25.2 Modeling tools

- concept maps;
- decision trees;
- decision tables;
- flowcharts;
- entity–relationship models;
- rule diagrams;
- taxonomies; and
- sample reasoning traces.

### 25.3 Example conceptual model

For a crop-disease advisory system:

```text
Crop
 ├── species
 ├── age
 └── growth_stage

Symptom
 ├── leaf_color
 ├── spot_shape
 ├── wilting
 └── affected_area

Environment
 ├── humidity
 ├── rainfall
 └── temperature

Conclusion
 ├── disease
 ├── confidence
 └── recommended_action
```

### 25.4 Outputs

- conceptual domain model;
- problem-solving model;
- organized concepts and relations;
- decision structure; and
- reviewed domain vocabulary.

---

## 26. Stage 5: Formalization and System Design

Formalization converts the conceptual model into precise structures that a computer can process. System design decides how the complete expert system will be organized.

### 26.1 Knowledge-representation decisions

The team selects one or more of the following:

- production rules;
- frames;
- semantic networks;
- logic;
- cases;
- ontologies;
- decision tables; or
- hybrid representation.

### 26.2 Reasoning decisions

- forward chaining, backward chaining, or a hybrid;
- conflict-resolution method;
- uncertainty mechanism;
- exception handling;
- explanation strategy;
- stopping criteria; and
- response when evidence is insufficient.

### 26.3 Technical design decisions

- user-interface design;
- database and sensor connections;
- access control and security;
- logging and audit trail;
- performance requirements;
- system architecture;
- backup and recovery; and
- deployment environment.

### 26.4 Rule-design guidelines

Rules should be:

- atomic where possible;
- understandable;
- consistently named;
- traceable to a source;
- free of unnecessary duplication;
- explicit about exceptions; and
- assigned priorities only when justified.

### 26.5 Outputs

- formal knowledge model;
- architecture specification;
- rule format and naming standard;
- database and interface designs;
- uncertainty and explanation designs; and
- testable system requirements.

---

## 27. Stage 6: Prototype Implementation

A prototype is an early working version containing a limited but representative portion of the knowledge.

### 27.1 Why prototype early?

Experts may understand a functioning model more easily than a long written specification. A prototype reveals:

- misunderstood knowledge;
- missing concepts;
- unsuitable representations;
- poor questions or explanations;
- interface problems; and
- unrealistic performance expectations.

### 27.2 Prototype activities

- choose an expert-system shell, programming language, or rule engine;
- implement a small set of important rules;
- create working-memory structures;
- build a basic interface;
- add a reasoning trace;
- run sample cases; and
- demonstrate the prototype to experts and users.

### 27.3 Prototype principle

The first prototype should cover a small but meaningful part of the problem. It should test the most uncertain assumptions rather than attempt the entire final system.

### 27.4 Outputs

- executable prototype;
- initial knowledge base;
- sample consultation sessions;
- expert and user feedback; and
- revised requirements.

---

## 28. Stage 7: Verification, Validation, and Testing

Testing an expert system requires checking both the software and the encoded knowledge.

### 28.1 Verification

**Verification** asks:

> “Was the system built correctly according to its specification?”

It checks internal correctness, such as:

- syntax errors;
- duplicate rules;
- conflicting rules;
- unreachable rules;
- circular reasoning;
- missing rule conditions;
- invalid certainty values;
- incorrect data types; and
- failures in interface or integration code.

### 28.2 Validation

**Validation** asks:

> “Was the correct system built for the real problem?”

It checks whether the system’s conclusions are accurate, useful, safe, and comparable to accepted expert judgment.

Validation may involve:

- real historical cases;
- specially designed test cases;
- rare and boundary cases;
- comparison with independent experts;
- comparison with known outcomes;
- blind evaluation; and
- user-acceptance testing.

### 28.3 Verification versus validation

| Verification | Validation |
|---|---|
| Checks conformance to specification | Checks suitability for the real task |
| “Are we building the system right?” | “Are we building the right system?” |
| Focuses on internal correctness | Focuses on external accuracy and usefulness |
| Finds rule and software defects | Finds incorrect or inadequate domain behavior |

### 28.4 Test categories

#### Unit testing

Test individual rules or modules.

#### Integration testing

Test interaction among the knowledge base, inference engine, database, interface, and other components.

#### System testing

Test the complete expert system against requirements.

#### Performance testing

Check response time, memory use, and behavior with a large rule base or many users.

#### Usability testing

Determine whether users understand the questions, recommendations, warnings, and explanations.

#### Robustness testing

Test missing, contradictory, unusual, extreme, or invalid input.

#### Regression testing

After changing rules, repeat earlier tests to ensure that previously correct behavior has not been damaged.

### 28.5 Useful evaluation measures

Depending on the domain:

- accuracy;
- agreement with experts;
- sensitivity and specificity;
- error rate;
- coverage of expected cases;
- false-positive and false-negative rates;
- time saved;
- consistency;
- user satisfaction; and
- quality of explanations.

### 28.6 Outputs

- test cases and expected results;
- defect and knowledge-gap reports;
- evaluation metrics;
- validation approval; and
- revised knowledge base and software.

---

## 29. Stage 8: Refinement and User Evaluation

Testing and expert review normally reveal incomplete, inaccurate, or inefficient knowledge. Refinement improves the prototype iteratively.

### 29.1 Refinement activities

- add missing rules;
- remove or combine redundant rules;
- correct conflicts;
- improve uncertainty values;
- make questions clearer;
- improve explanations;
- simplify the reasoning path;
- add exceptions and safety constraints; and
- repeat tests after every important change.

### 29.2 User evaluation

Representative users evaluate:

- usefulness;
- ease of use;
- clarity of advice;
- trust in explanations;
- fit with their workflow;
- response time; and
- willingness to use the system.

The stage continues until the system meets agreed acceptance criteria.

---

## 30. Stage 9: Deployment and Integration

Deployment places the expert system into its real working environment.

### 30.1 Activities

- install the system;
- connect required databases, sensors, or applications;
- migrate and clean relevant data;
- train users and support staff;
- prepare user and technical documentation;
- establish security and access controls;
- define human-review and escalation procedures;
- run a pilot or phased rollout;
- monitor initial performance; and
- obtain final acceptance.

### 30.2 Organizational issues

Deployment may fail even if the technical system works. Common reasons include:

- users do not trust it;
- the system disrupts established workflow;
- staff fear job loss;
- management provides insufficient support;
- explanations are unclear;
- responsibility for errors is undefined; or
- users were not involved during development.

### 30.3 Outputs

- operational system;
- trained users;
- manuals and support process;
- audit and monitoring arrangements; and
- deployment acceptance report.

---

## 31. Stage 10: Maintenance and Evolution

An expert system is not finished after deployment. Domain knowledge, regulations, products, equipment, and organizational policies can change.

### 31.1 Types of maintenance

| Type | Purpose |
|---|---|
| **Corrective** | Fix incorrect rules, software defects, or faulty conclusions |
| **Adaptive** | Adjust to changes in domain, technology, policy, or environment |
| **Perfective** | Improve performance, usability, explanations, or coverage |
| **Preventive** | Restructure or document the system to reduce future problems |

### 31.2 Maintenance activities

- monitor conclusions and user feedback;
- log difficult and failed cases;
- update rules and facts;
- retire outdated knowledge;
- add new cases and exceptions;
- repeat verification and validation;
- manage versions and approvals;
- retrain users when behavior changes; and
- review security, privacy, and audit requirements.

### 31.3 Why maintenance is difficult

A change to one rule can affect several conclusions. Therefore, every significant change should be documented, reviewed by a domain expert, and regression-tested.

### 31.4 Outputs

- updated and versioned knowledge base;
- change records;
- new test results;
- performance reports; and
- continued approval for operational use.

---

## 32. Development Stages Through One Example

Suppose a college wants an expert system that diagnoses common computer-lab network faults.

| Stage | Example activity |
|---|---|
| Problem identification | Define scope as common LAN and internet-access faults, not every computer problem |
| Feasibility | Confirm technicians are available and the same faults occur repeatedly |
| Planning | Form a team of technician, knowledge engineer, developer, users, and tester |
| Knowledge acquisition | Interview technicians and study repair logs and network manuals |
| Conceptualization | Organize faults into cable, IP configuration, router, DNS, authentication, and ISP categories |
| Formalization/design | Represent diagnostic knowledge as backward-chaining rules with confidence values |
| Prototype | Implement rules for “no internet on one computer” |
| Verification | Find duplicate rules and contradictory conclusions |
| Validation | Compare recommendations with technicians on historical and live cases |
| Refinement | Add exceptions for disabled adapters and captive portals |
| Deployment | Connect the system to help-desk workflow and train lab assistants |
| Maintenance | Update rules when network equipment or authentication procedures change |

---

# Part IV: Benefits, Limitations, and Success Factors

## 33. Advantages of Expert Systems

### 33.1 Availability

Expert knowledge can be made available at different places and times.

### 33.2 Consistency

The same facts and rules normally result in the same conclusion.

### 33.3 Preservation of expertise

Knowledge can remain available after a particular expert retires or leaves.

### 33.4 Faster decisions

The system can rapidly search many stored rules and facts.

### 33.5 Reduced cost per repeated consultation

Although initial development may be expensive, the system can repeatedly provide support to many users.

### 33.6 Explanation and training

Reasoning traces can support learners and less experienced workers.

### 33.7 Operation in risky environments

Expert knowledge can support remote monitoring or decision-making in dangerous locations.

### 33.8 Integration of multiple sources

Knowledge from several experts, manuals, databases, and policies can be combined into one system.

---

## 34. Limitations of Expert Systems

### 34.1 Narrow scope

The system performs well only within the domain and assumptions for which it was designed.

### 34.2 Lack of general common sense

It may fail on situations that are obvious to humans but were not represented in the knowledge base.

### 34.3 Knowledge-acquisition difficulty

Extracting tacit expertise and translating it into formal knowledge is challenging.

### 34.4 High development and maintenance cost

Large knowledge bases require expert time, careful testing, and continuous updates.

### 34.5 Brittleness

The system may produce a poor conclusion when a case lies outside its encoded knowledge or when inputs are incomplete or incorrect.

### 34.6 Limited learning

Traditional expert systems do not automatically learn from every new case unless a learning mechanism is deliberately added.

### 34.7 Conflicting expert opinions

Experts may disagree on rules, evidence, or priorities.

### 34.8 Responsibility and trust

It can be difficult to determine who is accountable for incorrect advice. Users may accept advice too readily or reject it without understanding it.

### 34.9 Security and privacy

Systems using personal, financial, industrial, or health data require appropriate access control and governance.

### 34.10 Outdated knowledge

Even a correct knowledge base becomes unreliable if the domain changes and updates are not made.

---

## 35. Critical Success Factors

An expert-system project is more likely to succeed when:

- the problem is narrow, valuable, and knowledge-intensive;
- reliable experts are available;
- users are involved early;
- the knowledge is traceable and maintainable;
- a prototype is tested early;
- validation uses representative and difficult cases;
- explanations are understandable;
- limitations and uncertainty are visible;
- human escalation procedures exist;
- the system fits the real workflow; and
- responsibility for maintenance is clearly assigned.

---

# Part V: Exam Preparation

## 36. Key Terms for Rapid Revision

| Term | One-line meaning |
|---|---|
| Expert system | AI system that imitates domain-specific expert decision-making |
| Knowledge base | Persistent store of domain facts, rules, and heuristics |
| Inference engine | Mechanism that applies knowledge to current facts |
| Working memory | Temporary facts and conclusions for the current case |
| Production rule | Knowledge represented as IF condition THEN conclusion/action |
| Forward chaining | Data-driven reasoning from facts to conclusions |
| Backward chaining | Goal-driven reasoning from hypothesis to supporting facts |
| Explanation facility | Component that explains why questions were asked and how conclusions were reached |
| Knowledge acquisition | Collection of knowledge from experts and other sources |
| Knowledge engineer | Person who extracts, structures, and encodes expert knowledge |
| Domain expert | Specialist who supplies and validates subject knowledge |
| Expert-system shell | General expert-system software without domain-specific knowledge |
| Verification | Checking whether the system was built according to specification |
| Validation | Checking whether the system solves the real problem correctly |
| Heuristic | Experience-based rule of thumb |
| Conflict set | Collection of all rules currently eligible to fire |
| Conflict resolution | Method for selecting one applicable rule |
| Certainty factor | Value expressing the strength of belief under a chosen uncertainty scheme |
| Knowledge-acquisition bottleneck | Difficulty of extracting and formalizing expert knowledge |

---

## 37. Common Exam Confusions

### Confusion 1: Knowledge base and database are the same

They are not necessarily the same. A database mainly stores organized data and supports retrieval. A knowledge base stores domain knowledge and relationships intended for reasoning. An expert system may use both.

### Confusion 2: Knowledge base and working memory are the same

The knowledge base stores general domain expertise. Working memory stores the facts and intermediate results of the current case.

### Confusion 3: Inference engine stores expertise

The inference engine usually provides the reasoning procedure. Domain expertise is primarily stored in the knowledge base.

### Confusion 4: Forward chaining starts from the goal

Forward chaining starts from facts. Backward chaining starts from a goal.

### Confusion 5: Verification and validation mean the same thing

Verification checks internal conformance to the specification. Validation checks whether the system is suitable and correct for the real domain problem.

### Confusion 6: An expert system is an unrestricted human-like intelligence

An expert system is generally narrow and domain-specific. Strong performance in one domain does not imply general intelligence.

### Confusion 7: Expert systems and machine learning are identical

Traditional expert systems use explicitly encoded knowledge. Machine learning generally learns patterns from data. They can be combined, but the approaches are different.

---

## 38. Short-Answer Questions with Model Answers

### Q1. What is an expert system?

An expert system is a knowledge-based AI program that uses a knowledge base and inference engine to imitate the reasoning of a human specialist in a limited domain.

### Q2. What is a knowledge base?

A knowledge base is the component that stores domain facts, rules, heuristics, relationships, and other knowledge required for problem-solving.

### Q3. What is an inference engine?

An inference engine is the reasoning mechanism that matches facts with knowledge-base rules, selects and fires applicable rules, and derives conclusions.

### Q4. Define working memory.

Working memory is temporary storage for the facts, goals, and intermediate conclusions associated with the current problem.

### Q5. What is an expert-system shell?

An expert-system shell is a development environment containing a general inference engine and support tools but no domain-specific knowledge base.

### Q6. What is knowledge acquisition?

Knowledge acquisition is the process of collecting, organizing, and encoding knowledge from experts, documents, cases, and other sources.

### Q7. What is the knowledge-acquisition bottleneck?

It is the difficulty and delay involved in extracting accurate, complete, and formalizable knowledge from experts and other sources.

### Q8. State two functions of the explanation facility.

It explains why the system asked a question and how the system reached a conclusion.

### Q9. What is forward chaining?

Forward chaining is a data-driven inference method that begins with known facts and applies rules to derive new facts and conclusions.

### Q10. What is backward chaining?

Backward chaining is a goal-driven inference method that begins with a hypothesis and searches for facts or rules that can prove it.

### Q11. State one difference between verification and validation.

Verification checks whether the system conforms to its design, while validation checks whether it correctly and usefully solves the real domain problem.

### Q12. Give two limitations of expert systems.

They have narrow domain coverage and require difficult, costly knowledge acquisition and maintenance.

---

## 39. Long-Answer Question Outlines

### Q1. Define an expert system and explain its architecture.

A strong answer should include:

1. a precise definition;
2. a labeled architecture diagram;
3. knowledge base;
4. inference engine;
5. working memory;
6. user interface;
7. explanation facility;
8. knowledge-acquisition facility;
9. external interfaces if relevant;
10. a brief description of the inference cycle; and
11. a simple example.

### Q2. Explain the stages of expert-system development.

A strong answer should discuss:

1. identification and feasibility;
2. planning and team formation;
3. knowledge acquisition;
4. conceptualization;
5. formalization and design;
6. prototyping and implementation;
7. verification and validation;
8. refinement and user evaluation;
9. deployment; and
10. maintenance.

End by noting that development is iterative rather than strictly linear.

### Q3. Compare forward chaining and backward chaining.

Include:

- definitions;
- starting point;
- reasoning direction;
- suitable task types;
- an example of each;
- strengths and limitations; and
- a comparison table.

### Q4. Discuss the advantages and limitations of expert systems.

Organize the answer into two balanced sections. Include availability, consistency, preservation of knowledge, speed, and explanation as benefits; include narrow scope, lack of common sense, knowledge-acquisition bottleneck, brittleness, maintenance cost, and accountability as limitations.

### Q5. Explain the role of the knowledge engineer.

Discuss acquisition, interpretation, modeling, representation, prototype construction, rule verification, conflict resolution, validation coordination, documentation, and maintenance.

---

## 40. Sample Five-Mark Answer

### Explain the main components of an expert system.

An expert system contains several interacting components. The **knowledge base** stores facts, rules, and heuristics of the domain. The **inference engine** applies these rules to facts in order to derive conclusions. **Working memory** stores information about the current problem and intermediate results. The **user interface** supports communication between the user and system. The **explanation facility** explains why questions were asked and how conclusions were reached. Finally, the **knowledge-acquisition facility** helps the knowledge engineer collect and update knowledge from domain experts and other sources. Together, these components allow the system to provide expert-level advice in a narrow field.

---

## 41. Sample Ten-Mark Answer

### Describe the stages involved in developing an expert system.

Expert-system development begins with **problem identification and feasibility analysis**. The team defines the problem, users, scope, benefits, risks, available experts, and criteria for success. If the project is feasible, it proceeds to **planning and team formation**, where domain experts, knowledge engineers, developers, users, and testers are assigned responsibilities.

The next stage is **knowledge acquisition**. Knowledge engineers collect facts, rules, heuristics, exceptions, and reasoning strategies through interviews, observation, case analysis, documents, and other methods. During **conceptualization**, this knowledge is organized into concepts, relationships, tasks, and decision structures. **Formalization and design** then convert the conceptual model into a computer-processable representation such as production rules, frames, or cases. The reasoning method, uncertainty handling, interface, explanations, and integrations are also designed.

An early **prototype** is implemented with a representative part of the knowledge base. Experts and users evaluate it, revealing missing or incorrect knowledge. During **verification**, developers check rule consistency and conformance to the specification. During **validation**, system decisions are compared with real cases, known outcomes, and independent expert judgment. The system is repeatedly **refined** until it meets acceptance criteria.

The final system is then **deployed and integrated** into the working environment. Users are trained, documentation is provided, and operational controls are established. After deployment, continuous **maintenance** is required to correct errors, update outdated knowledge, add new cases, and retest the system. Thus, expert-system development is an iterative knowledge-engineering life cycle rather than a one-time linear process.

---

## 42. Multiple-Choice Questions

### 1. Which component stores domain rules and facts?

A. User interface  
B. Knowledge base  
C. Working memory only  
D. Explanation facility

**Answer: B**

### 2. Which component applies rules to current facts?

A. Inference engine  
B. Knowledge engineer  
C. Database  
D. User interface

**Answer: A**

### 3. Forward chaining is primarily:

A. goal-driven  
B. random  
C. data-driven  
D. user-driven only

**Answer: C**

### 4. Backward chaining begins with:

A. every possible fact  
B. a goal or hypothesis  
C. the user interface  
D. an empty knowledge base

**Answer: B**

### 5. Which component stores facts about the current consultation?

A. Knowledge base  
B. Working memory  
C. Explanation facility  
D. Knowledge-acquisition facility

**Answer: B**

### 6. The difficulty of extracting expertise from specialists is known as:

A. conflict resolution  
B. inference control  
C. knowledge-acquisition bottleneck  
D. backward propagation

**Answer: C**

### 7. “Are we building the system right?” refers to:

A. validation  
B. verification  
C. deployment  
D. knowledge acquisition

**Answer: B**

### 8. “Are we building the right system?” refers to:

A. validation  
B. verification  
C. conflict resolution  
D. formalization

**Answer: A**

### 9. An expert-system shell normally lacks:

A. an inference engine  
B. development support  
C. domain-specific knowledge  
D. rule-processing ability

**Answer: C**

### 10. Which of the following is most suited to backward chaining?

A. Proving a specific diagnosis  
B. Discovering every possible consequence of sensor data  
C. Sorting a list numerically  
D. Copying a file

**Answer: A**

### 11. Which is an example of a production rule?

A. `x = x + 1`  
B. `IF fever AND cough THEN infection_possible`  
C. `SELECT * FROM Patient`  
D. `PRINT report`

**Answer: B**

### 12. Which expert system is associated with bacterial-infection diagnosis research?

A. DENDRAL  
B. MYCIN  
C. XCON  
D. PROSPECTOR

**Answer: B**

### 13. DENDRAL was developed mainly for:

A. chemical structure analysis  
B. airline scheduling  
C. language translation  
D. network routing

**Answer: A**

### 14. The set of all rules that currently match is called:

A. a frame  
B. a conflict set  
C. an ontology  
D. a prototype

**Answer: B**

### 15. Which maintenance type adapts the system to a new regulation?

A. Corrective  
B. Adaptive  
C. Perfective only  
D. No maintenance is needed

**Answer: B**

---

## 43. Practice Questions

### Very short questions

1. Define expert system.
2. What is a domain expert?
3. Define heuristic knowledge.
4. What is a knowledge base?
5. What is working memory?
6. What is an inference engine?
7. Define conflict resolution.
8. What is a knowledge engineer?
9. What is an expert-system shell?
10. State one function of the explanation facility.

### Short questions

1. List four characteristics of an expert system.
2. Differentiate facts from rules.
3. Differentiate a knowledge base from working memory.
4. Explain the recognize–act cycle.
5. Explain two knowledge-acquisition methods.
6. Why is an explanation facility important?
7. What makes a problem suitable for an expert system?
8. Explain the knowledge-acquisition bottleneck.
9. Differentiate verification from validation.
10. State four limitations of expert systems.

### Long questions

1. Define an expert system and describe its major characteristics and applications.
2. Draw and explain the complete architecture of an expert system.
3. Explain forward and backward chaining with suitable examples.
4. Describe every major stage of expert-system development.
5. Discuss methods and challenges of knowledge acquisition.
6. Compare expert systems with conventional programs and machine-learning systems.
7. Explain the advantages, limitations, and critical success factors of expert systems.
8. Design a small rule-based expert system for diagnosing a common household, computer, agricultural, or vehicle problem.

---

## 44. Last-Minute Revision Sheet

### Must-remember definition

> An expert system is a knowledge-based AI program that uses a knowledge base and inference engine to imitate a human expert’s reasoning in a narrow domain.

### Must-remember architecture

```text
User ↔ User Interface ↔ Inference Engine ↔ Knowledge Base
                              ↕
                       Working Memory

Supporting components: Explanation Facility and Knowledge-Acquisition Facility
```

### Must-remember distinctions

- **Knowledge base:** general domain knowledge.
- **Working memory:** current case facts.
- **Inference engine:** applies knowledge to facts.
- **Forward chaining:** facts to conclusions.
- **Backward chaining:** goal to supporting facts.
- **Verification:** built correctly.
- **Validation:** correct system for the real problem.

### Must-remember development sequence

```text
Identify → Assess feasibility → Plan → Acquire knowledge → Conceptualize
→ Formalize/design → Prototype → Verify and validate → Refine
→ Deploy → Maintain
```

### Must-remember limitations

- narrow domain;
- limited common sense;
- knowledge-acquisition bottleneck;
- brittleness outside encoded cases;
- expensive maintenance;
- knowledge can become outdated; and
- responsibility and trust require human governance.

---
