# Learning Agents

## Learning Objectives

After studying this chapter, you should be able to:

1. Define machine learning and explain why learning is necessary in intelligent agents.
2. Describe the architecture and components of a learning agent.
3. Explain important machine-learning concepts such as examples, features, labels, models, training, testing, generalization, loss, overfitting, and underfitting.
4. Explain rote learning, learning by analogy, inductive learning, and explanation-based learning with examples.
5. Distinguish supervised learning from unsupervised learning.
6. Describe how a genetic algorithm learns through evolutionary operations.
7. Explain reinforcement learning using states, actions, rewards, policies, and value functions.
8. Compare all the learning approaches included in the syllabus.
9. Write clear, structured answers for short-answer and long-answer examination questions.

---

# 1. Introduction to Learning Agents

## 1.1 What Is Learning?

In artificial intelligence, **learning** is the process through which an agent improves its knowledge, behavior, or performance by using experience.

A system is said to learn when its future performance becomes better as a result of:

- observing data;
- receiving feedback;
- solving earlier problems;
- interacting with an environment; or
- discovering useful patterns.

For example:

- An email filter learns to distinguish spam from legitimate messages.
- A chess program learns which moves lead to victory.
- A recommendation system learns a user's preferences from previous activity.
- A robot learns how to avoid obstacles by receiving rewards and penalties.

Learning is important because it is often impossible for a programmer to specify the correct response for every possible situation an intelligent system may encounter.

## 1.2 What Is a Learning Agent?

A **learning agent** is an intelligent agent that can improve its performance over time by learning from its experience and environment.

A non-learning agent follows only its preprogrammed knowledge. A learning agent can modify its knowledge or behavior when it encounters new information.

### Main characteristics of a learning agent

- It perceives the environment through sensors.
- It performs actions through actuators.
- It evaluates the results of its actions.
- It uses experience to improve future decisions.
- It can adapt when the environment changes.
- It may discover better strategies that were not explicitly programmed.

## 1.3 General Architecture of a Learning Agent

A standard learning agent has four main components:

```mermaid
flowchart LR
    E[Environment] -->|Percepts| P[Performance Element]
    P -->|Actions| E
    C[Critic] -->|Feedback| L[Learning Element]
    P --> C
    L -->|Improvements| P
    G[Problem Generator] -->|Exploratory suggestions| P
```

### 1. Performance element

The **performance element** selects the external actions of the agent. It uses the agent's current knowledge to decide what to do.

Examples:

- selecting a move in chess;
- classifying an email as spam;
- deciding whether a robot should move left or right.

### 2. Learning element

The **learning element** makes changes to the performance element so that the agent performs better in the future.

It may:

- update rules;
- adjust numerical parameters;
- add new knowledge;
- revise an existing strategy; or
- learn a new model of the environment.

### 3. Critic

The **critic** evaluates the agent's behavior according to a performance standard and provides feedback to the learning element.

Examples of feedback include:

- whether a prediction was correct;
- whether a game was won or lost;
- how quickly a task was completed;
- the amount of reward received.

The critic is necessary because the percept received from the environment does not always directly tell the agent whether its action was good or bad.

### 4. Problem generator

The **problem generator** suggests exploratory actions that may lead to new and useful experiences.

It encourages the agent to try actions whose immediate result may be uncertain but which could improve long-term knowledge. This creates a balance between:

- **exploitation** — using the best action currently known; and
- **exploration** — trying other actions to discover potentially better choices.

## 1.4 Why Do Intelligent Agents Need Learning?

Learning enables an agent to:

1. **Handle unknown environments:** The designer may not know all environmental conditions in advance.
2. **Adapt to change:** User preferences, traffic conditions, prices, opponents, and other factors can change.
3. **Improve through experience:** Performance can increase without rewriting the complete program.
4. **Discover patterns:** The agent may identify relationships hidden in large volumes of data.
5. **Reduce programming effort:** A machine can learn behavior from examples instead of requiring a rule for every situation.
6. **Personalize behavior:** A system can adapt its actions to different users.
7. **Operate autonomously:** Robots and software agents can continue learning after deployment.

---

# 2. Concepts of Machine Learning

## 2.1 Definition of Machine Learning

**Machine learning (ML)** is a branch of artificial intelligence concerned with designing systems that improve their performance on a task through experience.

A useful formal view describes learning through three elements: a program performs a **task (T)**, gains **experience (E)**, and learns when that experience causes a measurable improvement according to a **performance measure (P)**.

This definition contains three important elements:

| Element | Meaning | Spam-filter example |
|---|---|---|
| **T: Task** | What the system must do | Classify emails as spam or not spam |
| **E: Experience** | Information from which it learns | Previously labeled emails |
| **P: Performance measure** | How improvement is measured | Accuracy, precision, recall, or F1-score |

### Another example: a chess-playing system

- **Task (T):** Play chess.
- **Experience (E):** Previously played games or simulated games.
- **Performance (P):** Percentage of games won or chess rating.

In an exam, a complete definition should mention all three: **task, experience, and improvement in measurable performance**.

## 2.2 Traditional Programming and Machine Learning

### Traditional programming

In traditional programming, the programmer provides explicit rules.

```text
Data + Programmed Rules → Output
```

Example: A tax-calculation program uses formulas written directly by a programmer.

### Machine learning

During learning, examples and their outcomes are used to discover a model.

```text
Training Data + Learning Algorithm → Learned Model
```

The model is later used as follows:

```text
New Data + Learned Model → Prediction or Decision
```

Machine learning is especially useful when:

- explicit rules are too numerous or complex;
- patterns change over time;
- useful relationships exist in large datasets;
- perception is required, as in vision, speech, and language;
- the system must adapt to individual users or environments.

## 2.3 Fundamental Terms in Machine Learning

### Dataset

A **dataset** is a collection of examples used for learning or evaluation.

Example: A dataset for predicting whether a student will pass may contain attendance, assignment score, study hours, and final result for many students.

### Instance, example, or sample

An **instance** is one individual record in a dataset.

Example:

| Attendance | Study hours | Assignment score | Result |
|---:|---:|---:|---|
| 85% | 3 hours/day | 78 | Pass |

This row is one instance.

### Feature or attribute

A **feature** is an input property used by the model.

In the student example, attendance, study hours, and assignment score are features. An instance may be represented by a feature vector:

\\[ \mathbf{x} = (x_1, x_2, \ldots, x_n) \\]

### Label or target

A **label** is the desired output in supervised learning.

Examples:

- `spam` or `not spam`;
- examination score;
- disease present or absent;
- house price.

The label is commonly represented by \\( y \\).

### Model or hypothesis

A **model** is the learned representation that maps input features to an output:

\\[ \hat{y} = f(\mathbf{x}; \theta) \\]

where:

- \\( \mathbf{x} \\) is the input;
- \\( f \\) is the model;
- \\( \theta \\) represents learned parameters; and
- \\( \hat{y} \\) is the predicted output.

The term **hypothesis** is often used for a candidate rule or function the learner considers.

### Learning algorithm

A **learning algorithm** is the procedure that uses data or experience to select or improve a model.

Examples include:

- decision-tree learning;
- linear regression;
- k-means clustering;
- genetic algorithms;
- Q-learning.

### Parameters and hyperparameters

- **Parameters** are learned from data. Example: the weights in a neural network.
- **Hyperparameters** are choices set before or during training. Example: learning rate, number of clusters, or population size in a genetic algorithm.

## 2.4 Training, Validation, and Testing

A dataset is normally divided into separate parts.

| Dataset | Purpose |
|---|---|
| **Training set** | Used to learn the model's parameters |
| **Validation set** | Used to select models and tune hyperparameters |
| **Test set** | Used only for final, unbiased evaluation |

### Why separation is necessary

If a model is tested using the same examples on which it was trained, it may appear successful simply because it memorized those examples. A separate test set measures how well the model works on unseen data.

A common split is 70% training, 15% validation, and 15% testing, although the correct split depends on the size and nature of the dataset.

### Cross-validation

When data is limited, **\\( k \\)-fold cross-validation** may be used:

1. Divide the data into \\( k \\) approximately equal folds.
2. Train on \\( k-1 \\) folds.
3. Validate on the remaining fold.
4. Repeat until every fold has been used for validation.
5. Average the evaluation results.

## 2.5 Learning as Function Approximation

Many machine-learning problems can be viewed as learning an unknown function:

\\[ f: X \rightarrow Y \\]

The learner receives examples and attempts to find a hypothesis \\( h \\) such that:

\\[ h(\mathbf{x}) \approx f(\mathbf{x}) \\]

For example, in house-price prediction:

- \\( X \\) contains size, location, age, and number of rooms;
- \\( Y \\) contains house prices;
- the learned function estimates the price of a new house.

## 2.6 Representation, Evaluation, and Optimization

Every machine-learning system involves three central questions:

1. **Representation:** What type of model or knowledge can be learned?
   - rules;
   - decision trees;
   - mathematical functions;
   - neural networks;
   - clusters;
   - policies.
2. **Evaluation:** How is the quality of a model measured?
   - classification error;
   - squared error;
   - reward;
   - likelihood;
   - fitness function.
3. **Optimization:** How is a better model found?
   - gradient-based learning;
   - search;
   - evolutionary operations;
   - trial and error.

## 2.7 Loss Function and Objective Function

A **loss function** measures how wrong a prediction is for an example. The learning algorithm normally tries to minimize average loss.

### Mean squared error for regression

\\[ \text{MSE} = \frac{1}{n}\sum_{i=1}^{n}(y_i-\hat{y}_i)^2 \\]

where \\( y_i \\) is the actual value and \\( \hat{y}_i \\) is the prediction.

### Classification error

\\[ \text{Error rate} = \frac{\text{Number of incorrect predictions}}{\text{Total predictions}} \\]

An **objective function** is the overall quantity optimized during learning. It may contain the loss plus a penalty that discourages excessive model complexity.

## 2.8 Generalization

**Generalization** is the ability of a learned model to perform well on new examples that were not part of the training data.

Generalization is a central goal of machine learning. A model that merely remembers the training set but fails on new cases has not learned the underlying pattern effectively.

### Example

Suppose a learner sees these examples:

- sparrow → can fly;
- eagle → can fly;
- pigeon → can fly.

It may induce the general rule “birds can fly.” The rule is useful for unseen birds but may require exceptions, such as ostriches and penguins. This illustrates both the power and uncertainty of inductive generalization.

## 2.9 Overfitting and Underfitting

### Underfitting

**Underfitting** occurs when a model is too simple to capture important patterns.

Signs:

- high training error;
- high test error;
- poor performance even on familiar examples.

Possible solutions:

- use a more expressive model;
- create better features;
- train for longer;
- reduce excessive constraints.

### Overfitting

**Overfitting** occurs when a model fits the training data too closely, including noise and accidental details, and performs poorly on unseen data.

Signs:

- very low training error;
- much higher validation or test error.

Possible solutions:

- obtain more training data;
- reduce model complexity;
- use regularization;
- use cross-validation;
- stop training before the model begins fitting noise;
- remove irrelevant features.

| Condition | Training performance | Test performance | Main cause |
|---|---|---|---|
| Underfitting | Poor | Poor | Model too simple or insufficient learning |
| Good fit | Good | Good | Useful pattern learned |
| Overfitting | Excellent | Poor | Memorization of noise or excessive complexity |

## 2.10 Bias and Variance

- **Bias** is error caused by assumptions that are too simple or restrictive.
- **Variance** is sensitivity to small changes in the training data.

A high-bias model often underfits. A high-variance model often overfits. Machine learning seeks a suitable balance between the two.

## 2.11 Inductive Bias

The **inductive bias** of a learner is the set of assumptions it uses to generalize beyond the observed examples.

Learning from finite data is impossible without some assumptions. For example:

- a linear-regression learner assumes an approximately linear relationship;
- a decision-tree learner prefers rules that split examples by attributes;
- a nearest-neighbor learner assumes similar inputs tend to have similar outputs.

Inductive bias does not necessarily mean unfair social bias. Here, it means the assumptions that guide generalization.

## 2.12 Data Quality and Preprocessing

The quality of a learned model depends strongly on the quality of its data. Important data issues include:

- missing values;
- incorrect labels;
- duplicate examples;
- irrelevant features;
- different numerical scales;
- noisy measurements;
- imbalanced classes;
- unrepresentative sampling.

Common preprocessing operations include:

- cleaning incorrect records;
- replacing or removing missing values;
- encoding categorical attributes;
- normalization or standardization;
- selecting relevant features;
- balancing classes;
- splitting data carefully to prevent **data leakage**.

**Data leakage** occurs when information unavailable at prediction time accidentally enters training, producing unrealistically high evaluation scores.

## 2.13 Major Machine-Learning Task Types

### Classification

Predicts a discrete category.

Examples: spam/not spam, disease/no disease, or type of flower.

### Regression

Predicts a continuous numerical value.

Examples: price, temperature, or sales amount.

### Clustering

Groups similar examples without predefined labels.

Examples: grouping customers by purchasing behavior.

### Dimensionality reduction

Creates a smaller representation while preserving important information.

Examples: compressing hundreds of attributes into a few components.

### Sequential decision-making

Learns a strategy for selecting actions over time.

Examples: game playing, robot navigation, and traffic-signal control.

## 2.14 Basic Performance Measures

### Classification measures

For a binary classifier:

- **True positive (TP):** positive case correctly predicted as positive.
- **True negative (TN):** negative case correctly predicted as negative.
- **False positive (FP):** negative case incorrectly predicted as positive.
- **False negative (FN):** positive case incorrectly predicted as negative.

\\[ \text{Accuracy} = \frac{TP+TN}{TP+TN+FP+FN} \\]

\\[ \text{Precision} = \frac{TP}{TP+FP} \\]

\\[ \text{Recall} = \frac{TP}{TP+FN} \\]

\\[ F_1 = 2\left(\frac{\text{Precision}\times\text{Recall}}{\text{Precision}+\text{Recall}}\right) \\]

- Use **precision** when false alarms are especially costly.
- Use **recall** when missing a positive case is especially costly.
- Use **F1-score** when a balance between precision and recall is required.

### Regression measures

- Mean absolute error (MAE)
- Mean squared error (MSE)
- Root mean squared error (RMSE)

### Unsupervised evaluation

Clustering may be evaluated by:

- how compact each cluster is;
- how separated different clusters are;
- whether the groups are useful for the intended task.

### Reinforcement-learning evaluation

An RL agent is normally evaluated using the total or average reward accumulated over time.

---

# 3. Rote Learning

## 3.1 Definition

**Rote learning** is the simplest form of machine learning in which a system memorizes facts, solutions, or input-output associations and retrieves them when the same situation occurs again.

It is also called **learning by memorization** or **direct storage**.

Rote learning does not necessarily discover a general rule. It primarily avoids repeating work that has already been performed.

## 3.2 Basic Process

1. A problem or situation is encountered.
2. The system computes or receives the correct answer.
3. The problem-answer pair is stored in memory.
4. When the same problem occurs again, the stored answer is retrieved.

Formally, the learner may store:

\\[ (x_i, y_i) \\]

where \\( x_i \\) is a problem and \\( y_i \\) is its known solution.

## 3.3 Example

A chess program evaluates a particular board position and finds the best move after an expensive search. It stores:

```text
Board position P → Best move M
```

If position \\( P \\) occurs again, the program uses \\( M \\) immediately instead of repeating the search.

Other examples include:

- a multiplication lookup table;
- storing previously solved theorem-proving steps;
- caching search results;
- memorizing vocabulary and translations;
- a chatbot storing exact question-answer pairs.

## 3.4 Chunking and Indexing

Efficient rote learning requires:

- a suitable representation of stored knowledge;
- an index or key for fast retrieval;
- a method for detecting identical situations;
- a memory-management strategy when storage is limited.

## 3.5 Advantages

- Simple to understand and implement.
- Gives fast answers to repeated problems.
- Prevents repeated computation.
- Produces an exact answer when the stored situation matches.
- Useful in stable environments with many recurring cases.

## 3.6 Limitations

- Requires large memory when many cases are stored.
- Normally cannot solve a genuinely new problem.
- Does not identify deeper relationships or explanations.
- Exact matching may fail when the new situation differs slightly.
- Stored knowledge can become outdated.
- Retrieval may become inefficient without good indexing.

## 3.7 Rote Learning and Generalization

Rote learning mainly **memorizes**, whereas other forms of learning **generalize**.

| Rote learning | Generalizing learning |
|---|---|
| Stores individual cases | Learns a rule or pattern |
| Strong on repeated cases | Can handle new related cases |
| Low inference requirement | Requires induction, similarity, or a model |
| May require large storage | May compress many cases into one rule |

### Exam point

Rote learning is still a valid form of learning because performance improves with experience: the system answers repeated problems faster. Its weakness is not the absence of improvement, but the absence of broad generalization.

---

# 4. Learning by Analogy

## 4.1 Definition

**Learning by analogy** is the process of solving or understanding a new problem by transferring knowledge from a previously understood similar problem.

The previous problem is called the **source**, and the new problem is called the **target**.

The learner identifies a useful structural correspondence:

\\[ \text{Source relation} \longrightarrow \text{Target relation} \\]

The goal is not merely to find objects that look similar. The most useful analogy often depends on similarity between **relationships and structure**.

## 4.2 Stages of Analogical Learning

1. **Represent the target problem:** Identify important objects, properties, goals, and relations.
2. **Retrieve a source case:** Find a previously solved problem that appears relevant.
3. **Map source to target:** Establish correspondences between their elements and relations.
4. **Transfer knowledge:** Adapt the old solution, rule, or explanation to the new problem.
5. **Evaluate:** Check whether the transferred solution works.
6. **Store the new experience:** Retain the successful target case for future use.

## 4.3 Example: Solving a New Programming Problem

Suppose a learner previously solved the problem of finding the shortest road route between cities using graph search.

It now faces a network-routing problem. It maps:

| Source: road map | Target: computer network |
|---|---|
| City | Router |
| Road | Network link |
| Distance | Transmission cost or delay |
| Route | Packet path |

The learner transfers a shortest-path algorithm from the road problem to the network problem.

## 4.4 Case-Based Reasoning

**Case-based reasoning (CBR)** is a practical approach closely related to learning by analogy. It solves new problems using stored cases.

The CBR cycle is often remembered as the **four Rs**:

1. **Retrieve** the most similar case.
2. **Reuse** its solution.
3. **Revise** the proposed solution if necessary.
4. **Retain** the new successful case.

### Example: medical decision support

A system retrieves earlier patients with similar symptoms, test results, and medical histories. It adapts earlier diagnoses or treatments to help analyze a new patient. Human medical supervision remains essential because superficial similarity can be unsafe.

## 4.5 Surface Similarity and Structural Similarity

- **Surface similarity** concerns visible features, such as color, name, or shape.
- **Structural similarity** concerns relationships, roles, and causal organization.

Example: The solar system and an atom were historically compared because smaller objects move around a central object. Their surface features are different, but a structural relation seems similar. However, the analogy is limited because atomic behavior is not governed exactly like planetary motion.

## 4.6 Advantages

- Reuses existing knowledge.
- Can solve a new problem with few target examples.
- Often resembles human reasoning.
- Reduces search and problem-solving time.
- Can produce understandable solutions based on previous cases.
- Useful when complete general rules are unavailable.

## 4.7 Limitations

- Retrieving a truly relevant analogy can be difficult.
- Superficial similarities can produce incorrect transfer.
- A source solution may require substantial adaptation.
- Storing and searching many cases can be expensive.
- Knowledge transferred outside its valid conditions can fail.
- It requires an appropriate representation of relations.

## 4.8 Difference Between Rote and Analogical Learning

| Basis | Rote learning | Learning by analogy |
|---|---|---|
| Match required | Usually exact or nearly exact | Similar structure is sufficient |
| Treatment of a new case | Often cannot solve it | Adapts an earlier solution |
| Main operation | Store and retrieve | Retrieve, map, transfer, and adapt |
| Generalization | Very limited | Moderate, similarity-based |
| Risk | Memory growth | Negative or incorrect transfer |

---

# 5. Inductive Learning

## 5.1 Definition

**Inductive learning** is the process of deriving a general rule, concept, or model from specific examples or observations.

It moves from the particular to the general:

\\[ \text{Specific examples} \longrightarrow \text{General hypothesis} \\]

Example:

- Copper conducts electricity.
- Iron conducts electricity.
- Aluminum conducts electricity.
- Therefore, the learner may hypothesize that metals conduct electricity.

The conclusion is plausible, but induction does not guarantee logical certainty for every unseen case.

## 5.2 Induction and Deduction

| Induction | Deduction |
|---|---|
| Moves from examples to a general rule | Moves from a general rule to a specific conclusion |
| Conclusion is probable | Conclusion is logically certain if premises are true |
| Creates or learns knowledge | Applies existing knowledge |
| Example: observed birds have wings → birds have wings | All birds have wings; a sparrow is a bird → a sparrow has wings |

Machine learning is largely inductive because a finite training sample is used to make predictions about unseen cases.

## 5.3 Concept Learning

A **concept** is a category that can be represented as a Boolean-valued function:

\\[ c: X \rightarrow \{0,1\} \\]

where \\( c(x)=1 \\) means that instance \\( x \\) belongs to the concept.

### Example: learning the concept “EnjoySport”

| Sky | Temperature | Humidity | Wind | Enjoy sport? |
|---|---|---|---|---|
| Sunny | Warm | Normal | Strong | Yes |
| Sunny | Warm | High | Strong | Yes |
| Rainy | Cold | High | Strong | No |

The learner may construct a hypothesis such as:

```text
Enjoy sport if Sky = Sunny AND Temperature = Warm.
```

This rule summarizes multiple examples and can classify new days.

## 5.4 Components of Inductive Learning

1. **Training examples:** Observed cases used to learn.
2. **Target concept or function:** What must be predicted.
3. **Hypothesis space:** Set of candidate rules or models.
4. **Learning algorithm:** Method for searching the hypothesis space.
5. **Inductive bias:** Assumptions used to prefer some hypotheses.
6. **Evaluation criterion:** Measure used to choose a good hypothesis.

## 5.5 General Inductive-Learning Process

1. Collect representative examples.
2. Represent each example using suitable features.
3. Select a hypothesis representation.
4. Search for a hypothesis that fits the examples.
5. Evaluate the hypothesis on unseen data.
6. Revise the model when new evidence becomes available.

## 5.6 Decision-Tree Learning as an Example of Induction

A **decision tree** represents decisions using internal test nodes, branches, and leaf outputs.

Example:

```text
Attendance ≥ 75%?
├── No  → Fail risk
└── Yes → Assignment score ≥ 50?
          ├── No  → Fail risk
          └── Yes → Pass likely
```

The tree is induced from examples. At each stage, the algorithm chooses an attribute that best separates the classes.

### Entropy

For a dataset \\( S \\) containing classes with proportions \\( p_1,p_2,\ldots,p_k \\):

\\[ H(S)=-\sum_{i=1}^{k}p_i\log_2p_i \\]

- Entropy is 0 when all examples belong to one class.
- Entropy is high when the classes are highly mixed.

### Information gain

\\[ \text{Gain}(S,A)=H(S)-\sum_{v\in Values(A)}\frac{|S_v|}{|S|}H(S_v) \\]

A decision-tree algorithm commonly selects the attribute with the highest information gain.

### Simplified decision-tree algorithm

```text
DecisionTree(examples, attributes):
    if all examples have the same class:
        return that class
    if attributes are empty:
        return the majority class
    choose the best attribute A
    create a decision node that tests A
    for each possible value v of A:
        collect examples for which A = v
        if no examples exist:
            attach a majority-class leaf
        else:
            attach DecisionTree(subset, remaining attributes)
    return the tree
```

## 5.7 Noise and Exceptions

Real data may contain errors, uncertainty, or exceptions. An inductive learner should not necessarily create a rule for every irregular training case because doing so can cause overfitting.

Techniques such as pruning, regularization, and validation help select a simpler hypothesis that generalizes better.

## 5.8 Advantages

- Learns general rules from examples.
- Can predict unseen cases.
- Reduces the need to manually program every rule.
- Works in many domains, including diagnosis, prediction, and classification.
- Can update its knowledge when more observations become available.

## 5.9 Limitations

- Conclusions are not logically guaranteed.
- Biased or unrepresentative data produces poor rules.
- Noise can mislead the learner.
- The hypothesis space may be extremely large.
- A model may overfit or underfit.
- Learned correlations do not automatically establish causation.

---

# 6. Explanation-Based Learning

## 6.1 Definition

**Explanation-based learning (EBL)** is a learning method in which a system uses existing domain knowledge to explain why a training example satisfies a target concept and then generalizes the explanation into an operational rule.

Instead of learning mainly from many examples, EBL can learn from a single carefully explained example when it has a sufficiently strong and correct domain theory.

It is often described as **analytical learning** because it depends on reasoning with prior knowledge.

## 6.2 Main Idea

Suppose a system observes that a particular object can be safely moved. It does not simply memorize the object. It proves that the object is movable using facts such as:

- it is light enough;
- it is not fixed to another object;
- it can be grasped.

The proof is then generalized into a rule:

```text
An object can be moved if it can be grasped, is sufficiently light,
and is not fixed to another object.
```

Irrelevant details, such as the object's color, are removed because they were not used in the explanation.

## 6.3 Inputs Required by EBL

An EBL system normally requires:

1. **Training example:** A positive instance of the target concept.
2. **Target concept:** The concept to be learned.
3. **Domain theory:** Existing rules and facts used to explain the example.
4. **Operationality criterion:** Description of which terms may appear in the final usable rule.

### Operationality

A learned rule must be **operational**, meaning it can be tested or applied efficiently using information available to the system.

For example, “choose an object that is safe” is not useful if safety is exactly what must be determined. A rule based on measurable weight, support, and graspability is more operational.

## 6.4 Steps in Explanation-Based Learning

1. Select a positive training example.
2. Use the domain theory to construct an explanation or proof showing why it is an instance of the target concept.
3. Identify which conditions in the proof are essential.
4. Replace constants with variables where appropriate.
5. Remove irrelevant details not used in the proof.
6. Form a generalized, operational rule.
7. Store the rule for future problem-solving.

## 6.5 Worked Conceptual Example: Safe-to-Stack

### Training example

A small wooden box is safely placed on a strong table.

### Domain knowledge

- A light object does not overload a strong supporting object.
- A flat-bottomed object can rest stably on a flat surface.
- If an object is stable and does not overload its support, it is safe to stack.

### Explanation

The wooden box is safe to stack because:

1. it is light;
2. the table is strong;
3. the box has a flat bottom;
4. the table has a flat upper surface.

### Generalized rule

```text
SafeToStack(X, Y) if
    Light(X) AND Strong(Y) AND
    FlatBottom(X) AND FlatTop(Y).
```

The facts that the box is wooden or a particular color are not included because they were not part of the explanation.

## 6.6 EBL as Knowledge Reformulation

EBL frequently does not create completely new logical knowledge. The learned rule may already be implied by the domain theory. Its main contribution is to reformulate that knowledge into a form that is faster and easier to apply.

Therefore, EBL can be viewed as a method of improving **efficiency**:

- before learning: perform a long proof each time;
- after learning: apply a compiled rule directly.

This is similar to converting repeated reasoning into a reusable shortcut.

## 6.7 Advantages

- Can learn from very few examples, sometimes one.
- Uses causal or logical knowledge rather than only correlation.
- Identifies relevant features through explanation.
- Produces understandable rules.
- Speeds up future problem-solving by compiling complex reasoning.
- Reduces the need for very large datasets when domain knowledge is strong.

## 6.8 Limitations

- Requires a correct and sufficiently complete domain theory.
- Wrong prior knowledge leads to wrong explanations and rules.
- Constructing explanations may be computationally expensive.
- It generally learns only what the domain theory can already support.
- Too many learned rules can create the **utility problem**: searching and managing the rules may cost more than solving the original problem.
- Defining a useful operationality criterion may be difficult.

## 6.9 Inductive Learning and Explanation-Based Learning

| Basis | Inductive learning | Explanation-based learning |
|---|---|---|
| Primary input | Many observations or examples | Example plus domain theory |
| Reasoning direction | Examples → general pattern | Explanation/proof → generalized rule |
| Prior knowledge | Helpful but not always extensive | Essential |
| Typical number of examples | Often many | Can be one |
| Nature | Empirical | Analytical |
| Main risk | Overfitting or misleading data | Incorrect/incomplete domain theory |
| Main result | Predictive pattern or concept | Operational rule justified by an explanation |

---

# 7. Supervised Learning

## 7.1 Definition

**Supervised learning** is a machine-learning approach in which a model learns a mapping from inputs to outputs using labeled training examples.

The training set is:

\\[ D=\{(\mathbf{x}_1,y_1),(\mathbf{x}_2,y_2),\ldots,(\mathbf{x}_n,y_n)\} \\]

The goal is to learn a function \\( h \\) such that:

\\[ h(\mathbf{x})\approx y \\]

for both training examples and unseen examples.

It is called “supervised” because the correct target value acts like feedback from a teacher.

## 7.2 Main Types

### Classification

The output is a discrete class.

Examples:

- fraud or genuine transaction;
- benign or malignant tumor;
- positive, neutral, or negative sentiment;
- handwritten digit from 0 to 9.

### Regression

The output is a continuous numerical value.

Examples:

- predicting house price;
- forecasting temperature;
- estimating product demand;
- predicting examination marks.

## 7.3 Supervised-Learning Process

1. Define the prediction task and performance measure.
2. Collect labeled examples.
3. Clean and preprocess the data.
4. Select suitable features.
5. Split data into training, validation, and test sets.
6. Choose a model and loss function.
7. Train the model by reducing prediction error.
8. Tune hyperparameters using validation data.
9. Evaluate once on the test set.
10. Deploy and monitor the model.

## 7.4 Example: Email Spam Classification

### Inputs or features

- number of links;
- sender reputation;
- presence of suspicious words;
- use of capital letters;
- message length.

### Label

- spam;
- not spam.

The learner observes many labeled emails and learns a decision boundary or rule that can classify a new email.

## 7.5 Common Supervised-Learning Algorithms

- Linear regression
- Logistic regression
- k-nearest neighbors
- Decision trees
- Random forests
- Support vector machines
- Naive Bayes classifiers
- Artificial neural networks

## 7.6 Advantages

- Objective evaluation is possible because correct labels are available.
- Can make accurate predictions with sufficient representative data.
- Supports both categorical and numerical outputs.
- Many established algorithms and performance measures are available.
- Useful for practical tasks such as diagnosis, forecasting, and recognition.

## 7.7 Limitations

- Producing high-quality labels may be expensive and slow.
- Incorrect labels can mislead the learner.
- The model may inherit sampling or social biases in the data.
- Performance may fall when deployment data differs from training data.
- Overfitting is possible.
- The system generally predicts only the targets represented by its labels.

---

# 8. Unsupervised Learning

## 8.1 Definition

**Unsupervised learning** is a machine-learning approach in which the algorithm receives unlabeled data and tries to discover patterns, groups, structures, or useful representations.

The dataset contains inputs only:

\\[ D=\{\mathbf{x}_1,\mathbf{x}_2,\ldots,\mathbf{x}_n\} \\]

There is no predefined correct label \\( y \\) for each example.

## 8.2 Main Unsupervised Tasks

### Clustering

Groups similar examples together.

Examples:

- customer segmentation;
- grouping news articles by topic;
- grouping organisms by observed characteristics.

### Dimensionality reduction

Reduces the number of variables while preserving important structure.

Uses include visualization, compression, noise reduction, and preprocessing.

### Association-rule learning

Discovers items or events that frequently occur together.

Example:

```text
Customers who buy bread and butter frequently also buy milk.
```

### Anomaly detection

Identifies rare cases that differ significantly from normal patterns.

Examples: unusual financial transactions, machine faults, or network intrusions.

## 8.3 K-Means Clustering

K-means partitions data into \\( k \\) clusters and represents each cluster by its centroid.

### Algorithm

1. Choose the number of clusters \\( k \\).
2. Initialize \\( k \\) centroids.
3. Assign each point to its nearest centroid.
4. Recalculate each centroid as the mean of its assigned points.
5. Repeat assignment and update until assignments stop changing or improvement becomes very small.

### Objective

K-means attempts to minimize the within-cluster sum of squares:

\\[ J=\sum_{j=1}^{k}\sum_{\mathbf{x}_i\in C_j}\|\mathbf{x}_i-\boldsymbol{\mu}_j\|^2 \\]

where \\( \boldsymbol{\mu}_j \\) is the centroid of cluster \\( C_j \\).

### Small example

Suppose customer spending data naturally forms three groups:

- low-frequency, low-spending customers;
- frequent, moderate-spending customers;
- high-value customers.

K-means can discover these segments even when no customer was initially labeled with a segment.

### Limitations of k-means

- \\( k \\) must be chosen in advance.
- Results depend on initial centroids.
- It is sensitive to feature scale and outliers.
- It works best for roughly compact, spherical clusters.
- A discovered cluster does not automatically have a meaningful real-world interpretation.

## 8.4 Advantages of Unsupervised Learning

- Does not require costly labeled data.
- Can reveal previously unknown structure.
- Useful for exploratory data analysis.
- Can create features for later supervised learning.
- Helps organize large collections of data.

## 8.5 Limitations

- There may be no single correct answer.
- Evaluation is more difficult than in supervised learning.
- Discovered patterns may not be useful or meaningful.
- Results can depend strongly on representation, scaling, and hyperparameters.
- Human interpretation is often required.

## 8.6 Supervised and Unsupervised Learning Compared

| Basis | Supervised learning | Unsupervised learning |
|---|---|---|
| Training data | Labeled | Unlabeled |
| Goal | Predict a known target | Discover hidden structure |
| Main tasks | Classification and regression | Clustering, association, dimensionality reduction |
| Feedback | Correct output is provided | No direct correct output |
| Evaluation | Usually direct | Often indirect or task-dependent |
| Example | Predict whether a loan will default | Group customers by behavior |
| Algorithms | Decision tree, regression, SVM, neural network | K-means, hierarchical clustering, PCA |

## 8.7 Related Categories

Although they are not the main focus of this syllabus, the following categories help place supervised and unsupervised learning in context:

- **Semi-supervised learning:** Uses a small labeled dataset and a larger unlabeled dataset.
- **Self-supervised learning:** Creates learning targets from the structure of unlabeled data itself.
- **Reinforcement learning:** Learns actions through rewards from interaction rather than labeled input-output pairs.

---

# 9. Learning by Evolution: Genetic Algorithm

## 9.1 Definition

A **genetic algorithm (GA)** is a population-based search and optimization method inspired by natural selection and biological evolution.

Instead of improving one candidate solution directly, a GA maintains a **population** of candidate solutions. Better candidates are more likely to reproduce, and new candidates are created through crossover and mutation.

The main evolutionary idea is:

> Selection favors fitter solutions, while crossover and mutation create variation from which improved solutions may emerge.

## 9.2 Basic Terminology

| Term | Meaning |
|---|---|
| **Chromosome/individual** | One candidate solution |
| **Gene** | One component of a candidate solution |
| **Population** | Set of candidate solutions |
| **Genotype** | Encoded representation of a candidate |
| **Phenotype** | Actual interpreted solution |
| **Fitness function** | Measures the quality of a candidate |
| **Selection** | Chooses individuals for reproduction |
| **Crossover** | Combines parts of parent chromosomes |
| **Mutation** | Randomly changes one or more genes |
| **Generation** | One iteration of evolution |
| **Elitism** | Copies one or more best individuals unchanged to the next generation |

## 9.3 Representation or Encoding

A solution must be encoded as a chromosome.

Common encodings include:

- **binary string:** `101101`;
- **integer or real-valued vector:** `[2.4, 8.1, 0.6]`;
- **permutation:** `[3, 1, 4, 2, 5]` for ordering problems;
- **tree representation:** used in genetic programming.

The encoding must make it possible to perform crossover and mutation while still producing valid or repairable solutions.

## 9.4 Fitness Function

The **fitness function** evaluates how well a chromosome solves the problem.

Examples:

- number of non-attacking queens in N-Queens;
- negative route length for route optimization;
- classification accuracy for a learned rule set;
- profit produced by a schedule;
- energy efficiency of a design.

A good fitness function should:

- align with the true objective;
- distinguish better and worse candidates;
- be computationally practical;
- assign penalties to constraint violations when necessary.

## 9.5 Genetic Algorithm Steps

1. **Initialize:** Generate an initial population, usually randomly.
2. **Evaluate:** Calculate the fitness of each individual.
3. **Select:** Choose parents, giving fitter individuals a higher probability.
4. **Crossover:** Combine parent chromosomes to create offspring.
5. **Mutate:** Randomly alter some genes.
6. **Replace:** Form a new population from offspring and possibly elite parents.
7. **Terminate:** Stop when a good solution is found or a resource limit is reached.

```mermaid
flowchart TD
    A[Initialize population] --> B[Evaluate fitness]
    B --> C{Stop condition met?}
    C -->|Yes| D[Return best solution]
    C -->|No| E[Select parents]
    E --> F[Crossover and mutation]
    F --> G[Create next generation]
    G --> B
```

## 9.6 General Pseudocode

```text
GeneticAlgorithm():
    population ← GenerateRandomPopulation()
    EvaluateFitness(population)

    while termination condition is false:
        new_population ← optional elite individuals

        while new_population is not full:
            parent1 ← Select(population)
            parent2 ← Select(population)
            child1, child2 ← Crossover(parent1, parent2)
            child1 ← Mutate(child1)
            child2 ← Mutate(child2)
            add child1 and child2 to new_population

        population ← new_population
        EvaluateFitness(population)

    return best individual in population
```

## 9.7 Selection Methods

### Roulette-wheel selection

The probability of choosing individual \\( i \\) is proportional to its fitness:

\\[ P(i)=\frac{f_i}{\sum_{j=1}^{N}f_j} \\]

Fitter individuals receive larger portions of the selection wheel.

### Tournament selection

1. Randomly choose a small group of individuals.
2. Select the fittest individual in that group.
3. Repeat whenever another parent is required.

Tournament selection is simple and allows selection pressure to be controlled through tournament size.

### Rank selection

Individuals are sorted by fitness, and selection probability is based on rank rather than raw fitness. This can prevent a single extremely fit individual from dominating too early.

## 9.8 Crossover

Crossover combines genetic material from two parents.

### One-point crossover

```text
Parent 1: 101|110
Parent 2: 011|001

Child 1: 101|001
Child 2: 011|110
```

### Two-point crossover

Two positions are selected, and the segment between them is exchanged.

### Uniform crossover

Each gene is selected from either parent according to a random mask.

## 9.9 Mutation

Mutation introduces random variation.

For binary encoding, a bit may flip:

```text
Before mutation: 101101
After mutation:  100101
```

Mutation:

- helps maintain diversity;
- allows the search to explore new regions;
- reduces the risk of becoming trapped in a local optimum.

The mutation rate is normally small. If it is too high, the search behaves almost randomly; if it is too low, the population may lose diversity.

## 9.10 Worked Mini-Example

Assume the objective is to maximize:

\\[ f(x)=x^2, \qquad 0\leq x\leq 7 \\]

Represent \\( x \\) using three bits.

| Chromosome | \\( x \\) | Fitness \\( x^2 \\) |
|---|---:|---:|
| 001 | 1 | 1 |
| 011 | 3 | 9 |
| 101 | 5 | 25 |
| 110 | 6 | 36 |

The individuals `101` and `110` are more likely to be selected. Suppose one-point crossover occurs after the first bit:

```text
Parent 1: 1|01
Parent 2: 1|10

Child 1: 1|10 = 6
Child 2: 1|01 = 5
```

A mutation could later change `110` to `111`, producing \\( x=7 \\) with fitness \\( 49 \\), which is the optimum in this range.

This example shows how selection emphasizes good solutions while crossover and mutation explore alternatives.

## 9.11 Genetic Algorithm for N-Queens

One chromosome representation for the 8-Queens problem is a permutation:

```text
[1, 5, 8, 6, 3, 7, 2, 4]
```

The position in the list represents a column, and the number represents the queen's row. This automatically places exactly one queen in every row and column if the values form a permutation.

A possible fitness is:

\\[ f = 28 - \text{number of attacking queen pairs} \\]

because 8 queens have \\( \binom{8}{2}=28 \\) pairs. A solution has fitness 28.

Mutation may swap two row positions. Crossover must be designed carefully so the offspring remains a valid permutation or is repaired afterward.

## 9.12 Important Parameters

- Population size
- Number of generations
- Crossover probability
- Mutation probability
- Selection pressure
- Number of elite individuals
- Termination criterion

Parameter settings affect the balance between:

- **exploration:** searching diverse new regions; and
- **exploitation:** improving the best solutions already found.

## 9.13 Termination Conditions

A GA may stop when:

- a satisfactory fitness is achieved;
- a maximum number of generations is reached;
- the fitness has not improved for several generations;
- the population has converged;
- the time or computation budget is exhausted.

## 9.14 Advantages

- Does not require gradients or a differentiable objective.
- Searches multiple areas simultaneously using a population.
- Can solve complex, discontinuous, or combinatorial problems.
- Can escape some local optima through mutation and population diversity.
- Flexible representation and fitness design.
- Suitable for optimization when conventional methods are difficult to apply.

## 9.15 Limitations

- Can require many fitness evaluations.
- Does not guarantee the global optimum.
- Poor encoding or fitness design produces poor results.
- Parameter tuning can be difficult.
- Premature convergence may reduce diversity too early.
- Crossover and mutation may produce invalid solutions.
- It can be slower than problem-specific methods.

## 9.16 Premature Convergence

**Premature convergence** occurs when the population becomes too similar before a sufficiently good solution is found.

Possible remedies include:

- increasing mutation slightly;
- maintaining a larger population;
- reducing selection pressure;
- using diversity-preserving techniques;
- using multiple populations or restarts.

---

# 10. Reinforcement Learning

## 10.1 Definition

**Reinforcement learning (RL)** is a learning approach in which an agent learns what actions to take by interacting with an environment and receiving numerical rewards or penalties.

The goal is to learn behavior that maximizes long-term cumulative reward.

Unlike supervised learning, the agent is not normally told the correct action for every state. It must learn from the consequences of its choices.

## 10.2 Agent–Environment Interaction

At time step \\( t \\):

1. The agent observes state \\( S_t \\).
2. It selects action \\( A_t \\) according to its policy.
3. The environment returns reward \\( R_{t+1} \\).
4. The environment moves to state \\( S_{t+1} \\).
5. The agent updates its knowledge.

```mermaid
sequenceDiagram
    participant A as Agent
    participant E as Environment
    E->>A: State S_t
    A->>E: Action A_t
    E->>A: Reward R_(t+1) and next state S_(t+1)
    A->>A: Update policy or value estimate
```

## 10.3 Main Elements of Reinforcement Learning

### Agent

The decision-maker or learner.

### Environment

Everything external with which the agent interacts.

### State \\( s \\)

A representation of the current situation.

Example: a robot's location and nearby obstacles.

### Action \\( a \\)

A choice available to the agent.

Example: move forward, turn left, or turn right.

### Reward \\( r \\)

A numerical feedback signal received after an action.

Examples:

- +100 for reaching a goal;
- −100 for falling into a trap;
- −1 per step to encourage a shorter path.

### Policy \\( \pi \\)

A policy specifies the agent's behavior. It maps a state to an action or action probability:

\\[ \pi(a\mid s)=P(A_t=a\mid S_t=s) \\]

### Value function

A value function estimates the long-term usefulness of a state under a policy:

\\[ V^\pi(s)=\mathbb{E}_\pi[G_t\mid S_t=s] \\]

### Action-value function

The action-value function estimates the expected return after taking action \\( a \\) in state \\( s \\) and then following policy \\( \pi \\):

\\[ Q^\pi(s,a)=\mathbb{E}_\pi[G_t\mid S_t=s,A_t=a] \\]

### Model of the environment

A model predicts what the environment will do:

- transition model: next state after an action;
- reward model: reward likely to be received.

Some RL methods use a model; others learn without one.

## 10.4 Return and Discount Factor

The **return** is the total discounted future reward:

\\[ G_t=R_{t+1}+\gamma R_{t+2}+\gamma^2R_{t+3}+\cdots \\]

where \\( 0\leq\gamma\leq1 \\) is the **discount factor**.

- \\( \gamma=0 \\): the agent considers only immediate reward.
- \\( \gamma \\) close to 1: the agent values long-term consequences strongly.

Discounting can express preference for earlier rewards and keep an infinite reward sum finite.

## 10.5 Markov Decision Process

Many RL problems are represented as a **Markov decision process (MDP)**:

\\[ \langle S,A,P,R,\gamma\rangle \\]

where:

- \\( S \\) is the set of states;
- \\( A \\) is the set of actions;
- \\( P(s'\mid s,a) \\) is the state-transition probability;
- \\( R(s,a,s') \\) is the reward;
- \\( \gamma \\) is the discount factor.

### Markov property

A state has the Markov property if the current state contains all information needed to predict the next state distribution given an action:

\\[ P(S_{t+1}\mid S_t,A_t,S_{t-1},\ldots)=P(S_{t+1}\mid S_t,A_t) \\]

In simple words, the future depends on the present state and action, not on the entire history, provided the state is represented adequately.

## 10.6 Bellman Optimality Equation

The optimal state-action value satisfies:

\\[ Q^*(s,a)=\mathbb{E}\left[R_{t+1}+\gamma\max_{a'}Q^*(S_{t+1},a')\mid S_t=s,A_t=a\right] \\]

This equation says that the value of an action equals:

1. the immediate reward; plus
2. the discounted value of the best future action.

## 10.7 Q-Learning

**Q-learning** is a model-free, off-policy reinforcement-learning algorithm. It learns an estimate of the optimal action-value function without needing a known transition model.

### Update rule

\\[ Q(s,a)\leftarrow Q(s,a)+\alpha\left[r+\gamma\max_{a'}Q(s',a')-Q(s,a)\right] \\]

where:

- \\( Q(s,a) \\) is the current estimate;
- \\( \alpha \\) is the learning rate;
- \\( r \\) is the received reward;
- \\( \gamma \\) is the discount factor;
- \\( s' \\) is the next state;
- \\( \max_{a'}Q(s',a') \\) estimates the best future value.

The term in brackets is the **temporal-difference error**:

\\[ \delta=r+\gamma\max_{a'}Q(s',a')-Q(s,a) \\]

### Q-learning algorithm

```text
Initialize Q(s, a), usually to zero

for each episode:
    initialize state s
    while s is not terminal:
        choose action a using an exploration strategy
        take action a
        observe reward r and next state s'
        Q(s,a) ← Q(s,a) + α[r + γ max_a' Q(s',a') − Q(s,a)]
        s ← s'

Return the policy that chooses argmax_a Q(s,a)
```

## 10.8 Numerical Q-Learning Update

Assume:

- current \\( Q(s,a)=4 \\);
- reward \\( r=5 \\);
- best next-state value \\( \max_{a'}Q(s',a')=6 \\);
- learning rate \\( \alpha=0.5 \\);
- discount factor \\( \gamma=0.9 \\).

Then:

\\[ \begin{aligned}
Q_{new}(s,a)
&=4+0.5[5+(0.9)(6)-4]\\
&=4+0.5[5+5.4-4]\\
&=4+0.5(6.4)\\
&=7.2
\end{aligned} \\]

The value increases from 4 to 7.2 because the action produced a good immediate reward and led to a valuable next state.

## 10.9 Exploration and Exploitation

A reinforcement learner faces a basic dilemma:

- **Exploitation:** Choose the action currently believed to be best.
- **Exploration:** Try a less-known action to gather information.

Too much exploitation may cause the agent to miss a better strategy. Too much exploration may waste rewards by repeatedly trying poor actions.

### Epsilon-greedy strategy

With probability \\( 1-\varepsilon \\), choose the action with the highest estimated value. With probability \\( \varepsilon \\), choose a random action.

\\[ a=\begin{cases}
\text{random action}, & \text{with probability }\varepsilon\\
\arg\max_aQ(s,a), & \text{with probability }1-\varepsilon
\end{cases} \\]

\\( \varepsilon \\) may gradually decrease so the agent explores more initially and exploits more after learning.

## 10.10 Episodes and Continuing Tasks

- **Episodic task:** Interaction has a natural ending. Example: one game of chess or one maze attempt.
- **Continuing task:** Interaction continues indefinitely. Example: controlling a data center or traffic system.

## 10.11 Model-Based and Model-Free RL

| Model-based RL | Model-free RL |
|---|---|
| Learns or uses a model of transitions and rewards | Learns values or policies directly |
| Can plan using predicted outcomes | Learns mainly from experience samples |
| Often more data-efficient if the model is accurate | Avoids errors caused by an inaccurate model |
| Example: learn a map, then plan | Example: Q-learning |

## 10.12 Positive and Negative Reinforcement

- **Positive reinforcement:** A desirable reward increases the likelihood of behavior.
- **Negative reinforcement:** An unpleasant condition is removed after desired behavior, increasing that behavior.

Negative reinforcement is not exactly the same as punishment:

- reinforcement aims to increase behavior;
- punishment aims to decrease behavior.

In computational RL, rewards are usually represented numerically, and the agent learns to maximize cumulative reward.

## 10.13 Reward Design

The reward function should represent the true objective. A poorly designed reward can produce unintended behavior.

Example: If a cleaning robot receives reward only for detecting dirt, it might avoid cleaning so that it can continue detecting dirt. This is called **reward misspecification** or **reward hacking**.

Good reward design should:

- align with the desired outcome;
- avoid exploitable shortcuts;
- consider long-term consequences;
- avoid unnecessary reward sparsity when possible;
- be tested for unexpected strategies.

## 10.14 Applications

- Game playing
- Robot navigation and control
- Autonomous systems
- Resource allocation
- Recommendation and advertising
- Traffic-signal control
- Industrial process control
- Scheduling

## 10.15 Advantages

- Learns through direct interaction.
- Does not require a correct action label for every state.
- Optimizes sequential and long-term decisions.
- Can discover strategies not anticipated by programmers.
- Adapts through continued experience.

## 10.16 Limitations

- May require a very large number of interactions.
- Exploration can be costly or unsafe in real environments.
- Delayed rewards create the credit-assignment problem.
- Reward design can be difficult.
- Learning may be unstable.
- The environment may change while learning.
- Large state-action spaces require function approximation.

## 10.17 Credit Assignment Problem

The **credit assignment problem** is the difficulty of determining which earlier actions were responsible for a reward received much later.

For example, a chess game may be lost at move 50 because of a weak decision at move 12. The learner must assign appropriate credit or blame across a long sequence of actions.

---

# 11. Comparison of Learning Approaches

## 11.1 Comprehensive Comparison

| Learning approach | Main information used | What is learned | Handles new cases? | Typical example | Major limitation |
|---|---|---|---|---|---|
| **Rote learning** | Exact earlier facts or solutions | Stored associations | Only identical or near-identical cases | Caching a solved chess position | Little generalization |
| **Learning by analogy** | Similar previous cases | Adapted solution or mapping | Yes, if a useful analogy exists | Reusing road-routing ideas for networks | Incorrect analogy or adaptation |
| **Inductive learning** | Specific examples | General rule or predictive model | Yes | Learning a decision tree | Uncertain generalization and data dependence |
| **Explanation-based learning** | Example plus domain theory | Generalized operational explanation | Yes, within domain theory | Learning a safe-stacking rule | Requires correct prior knowledge |
| **Supervised learning** | Labeled examples | Input-output mapping | Yes | Spam classification | Labels may be expensive |
| **Unsupervised learning** | Unlabeled examples | Groups or hidden structure | Discovers rather than predicts a given label | Customer clustering | Evaluation and interpretation are difficult |
| **Genetic algorithm** | Fitness evaluations of a population | High-fitness solution | Searches for new candidate solutions | N-Queens or scheduling | Computational cost and no optimality guarantee |
| **Reinforcement learning** | Rewards from interaction | Policy or value function | Yes, through learned behavior | Robot navigation | Sample cost, delayed reward, and safety |

## 11.2 Type of Feedback

| Method | Nature of feedback |
|---|---|
| Rote | Correct fact or completed solution is stored |
| Analogy | Success or failure of adapted prior solution |
| Induction | Evidence from examples |
| EBL | Logical explanation using domain theory |
| Supervised | Correct label for each training example |
| Unsupervised | No explicit target labels |
| Genetic algorithm | Fitness score for each candidate |
| Reinforcement learning | Reward, often delayed and evaluative |

## 11.3 Supervised Learning and Reinforcement Learning

| Basis | Supervised learning | Reinforcement learning |
|---|---|---|
| Training signal | Correct target label | Scalar reward or penalty |
| Data source | Usually a fixed labeled dataset | Interaction with an environment |
| Decision structure | Often independent predictions | Sequences of dependent actions |
| Feedback timing | Usually immediate for each example | Can be delayed |
| Goal | Minimize prediction error | Maximize cumulative reward |
| Exploration | Usually not central | Essential |
| Example | Classify an image | Learn to play a game |

## 11.4 Genetic Algorithm and Reinforcement Learning

| Genetic algorithm | Reinforcement learning |
|---|---|
| Evolves a population of candidate solutions | Improves behavior from state-action-reward experience |
| Fitness often evaluates a complete candidate | Rewards can arrive throughout interaction |
| Uses selection, crossover, and mutation | Uses value/policy updates and exploration |
| Does not necessarily require states | Normally formulated using states and actions |
| Often used for optimization | Used for sequential decision-making |

## 11.5 Analogy, Induction, and EBL

- **Analogy:** “This new problem resembles an old problem, so I will adapt the old solution.”
- **Induction:** “These examples share a pattern, so I will form a general rule.”
- **EBL:** “I can prove why this example works, so I will generalize the essential proof conditions.”

---

# 12. Important Conceptual Relationships

## 12.1 Memorization Versus Generalization

- Rote learning emphasizes memorization.
- Analogical learning provides similarity-based transfer.
- Inductive learning constructs general empirical patterns.
- EBL constructs general rules from explanations.
- Supervised learning generally depends on induction from labeled examples.

## 12.2 Knowledge-Driven Versus Data-Driven Learning

- **Knowledge-driven:** EBL strongly depends on domain knowledge.
- **Data-driven:** Supervised, unsupervised, and inductive methods rely heavily on examples.
- **Experience-driven:** Reinforcement learning relies on interaction.
- **Population-search-driven:** Genetic algorithms rely on fitness-guided evolution.

## 12.3 Immediate Versus Delayed Feedback

- Supervised learning usually gives the desired answer for each example.
- Genetic algorithms may give fitness after evaluating a complete candidate.
- Reinforcement learning may receive rewards after several actions, making it difficult to identify which action caused the outcome.

## 12.4 Exploration and Exploitation Across Methods

- In RL, exploration means trying uncertain actions, while exploitation uses the current best policy.
- In a GA, mutation and population diversity promote exploration, while selection promotes exploitation of fit solutions.
- In general model search, exploring more hypotheses may reveal a better model, while exploiting a promising class can reduce computation.

---

# 13. Common Examination Questions and Answer Guides

## 13.1 Very Short Questions

### 1. Define a learning agent.

A learning agent is an intelligent agent that improves its knowledge or performance over time by using experience and feedback from its environment.

### 2. Name the four components of a learning agent.

Performance element, learning element, critic, and problem generator.

### 3. What is rote learning?

Rote learning is learning by storing and retrieving exact facts, input-output pairs, or previously solved cases without necessarily constructing a general rule.

### 4. What is inductive learning?

Inductive learning derives a general hypothesis or concept from specific examples.

### 5. What is an operational rule in EBL?

An operational rule is a learned rule expressed using conditions that the system can directly and efficiently test.

### 6. What is labeled data?

Labeled data consists of input examples paired with their correct target outputs.

### 7. What is a chromosome in a genetic algorithm?

A chromosome is an encoded candidate solution.

### 8. What is a policy in reinforcement learning?

A policy is a rule or probability distribution that determines which action an agent selects in a state.

### 9. What is the exploration–exploitation dilemma?

It is the need to balance trying uncertain actions to gain knowledge with choosing the best-known action to gain reward.

### 10. What is generalization?

Generalization is the ability of a learned model to perform well on unseen examples.

## 13.2 Short-Answer Questions

### Question: Explain the role of the critic and problem generator.

**Answer outline:**

- The critic evaluates the agent's behavior using a performance standard.
- It sends feedback to the learning element.
- The learning element uses that feedback to improve the performance element.
- The problem generator proposes exploratory actions.
- It helps the agent obtain informative experience and discover better behavior.

### Question: Why is rote learning considered learning despite its limited generalization?

**Answer outline:**

- Experience is stored as solved cases or facts.
- Repeated problems are answered faster or with less computation.
- Performance therefore improves with experience.
- Its limitation is that improvement applies mostly to previously encountered cases.

### Question: Explain the four Rs of case-based reasoning.

**Answer outline:**

- Retrieve a similar case.
- Reuse its solution.
- Revise the solution for the current problem.
- Retain the newly solved case.

### Question: Differentiate overfitting from underfitting.

**Answer outline:**

- Underfitting: model too simple; poor training and test performance.
- Overfitting: model fits training details/noise; excellent training but poor test performance.
- Mention possible remedies for each.

### Question: Explain crossover and mutation.

**Answer outline:**

- Crossover recombines portions of two parent chromosomes.
- Mutation randomly changes genes.
- Crossover exploits useful building blocks.
- Mutation introduces diversity and helps explore new regions.

### Question: Why is reinforcement learning different from supervised learning?

**Answer outline:**

- Supervised learning receives correct labels.
- RL receives rewards, not the correct action for every state.
- RL decisions affect future data and rewards.
- RL must balance exploration and exploitation.
- The goal is cumulative reward rather than only prediction accuracy.

## 13.3 Long-Answer Questions

### Question: Explain the architecture of a learning agent.

A strong answer should:

1. Define a learning agent.
2. Draw the agent architecture.
3. Explain the performance element.
4. Explain the learning element.
5. Explain the critic and performance standard.
6. Explain the problem generator and exploration.
7. Give one complete example, such as a chess agent or robot.
8. State the benefits of adaptation.

### Question: Explain inductive learning with an example.

A strong answer should:

1. Define induction as specific-to-general reasoning.
2. Explain examples, target concept, hypothesis space, and inductive bias.
3. Present a small table of positive and negative examples.
4. Derive a possible general rule.
5. Explain testing on unseen data.
6. Discuss noise, overfitting, and uncertainty.
7. State advantages and limitations.

### Question: Explain explanation-based learning and compare it with induction.

A strong answer should:

1. Define EBL.
2. List its required inputs.
3. Explain construction of a proof.
4. Explain removal of irrelevant details.
5. Explain generalization and operationality.
6. Present a worked conceptual example.
7. Compare data requirements, prior knowledge, reasoning style, benefits, and limitations with induction.

### Question: Describe a genetic algorithm with a suitable example.

A strong answer should:

1. Define a GA and relate it to evolution.
2. Define chromosome, gene, population, and fitness.
3. Explain encoding and initialization.
4. Explain evaluation, selection, crossover, mutation, replacement, and termination.
5. Give pseudocode or a flowchart.
6. Show one crossover/mutation example.
7. Explain exploration versus exploitation.
8. Give advantages, limitations, and applications.

### Question: Explain Q-learning.

A strong answer should:

1. Define reinforcement learning.
2. Explain state, action, reward, policy, and Q-value.
3. Write the Q-learning update equation.
4. Define \\( \alpha \\), \\( \gamma \\), \\( r \\), \\( s' \\), and the maximum future Q-value.
5. Explain the temporal-difference error.
6. Provide the algorithm steps.
7. Work through a numerical update.
8. Explain epsilon-greedy exploration.
9. Mention advantages and limitations.

---

# 14. Practice Questions

## 14.1 Objective Questions

1. Which component evaluates a learning agent's behavior?
   - a. Problem generator
   - b. Critic
   - c. Actuator
   - d. Feature selector

2. Which method primarily stores exact solutions?
   - a. EBL
   - b. Rote learning
   - c. Reinforcement learning
   - d. Clustering

3. The four Rs are associated with:
   - a. genetic algorithms
   - b. case-based reasoning
   - c. Q-learning
   - d. decision trees

4. Inductive reasoning moves from:
   - a. general rules to specific conclusions
   - b. rewards to penalties
   - c. specific examples to a general hypothesis
   - d. labels to clusters

5. Which learning method requires a domain theory?
   - a. Explanation-based learning
   - b. Rote learning
   - c. K-means
   - d. Roulette-wheel selection

6. Predicting a house price is normally:
   - a. classification
   - b. regression
   - c. clustering
   - d. association

7. K-means is mainly used for:
   - a. clustering
   - b. classification with labels
   - c. crossover
   - d. policy learning

8. Which genetic operator introduces random gene changes?
   - a. Selection
   - b. Evaluation
   - c. Mutation
   - d. Elitism

9. In RL, \\( \gamma \\) represents:
   - a. learning rate
   - b. discount factor
   - c. mutation probability
   - d. classification threshold

10. Q-learning is:
    - a. model-free and off-policy
    - b. supervised regression only
    - c. a clustering algorithm
    - d. rote memorization

11. A model that performs very well on training data but poorly on new data is:
    - a. underfitting
    - b. overfitting
    - c. clustering
    - d. converging optimally

12. Which part suggests actions that produce informative experience?
    - a. Critic
    - b. Problem generator
    - c. Fitness function
    - d. Label

### Answers

1. b  
2. b  
3. b  
4. c  
5. a  
6. b  
7. a  
8. c  
9. b  
10. a  
11. b  
12. b

## 14.2 Short Practice Questions

1. Define machine learning using task, experience, and performance.
2. Explain the four components of a learning agent.
3. State four differences between rote learning and learning by analogy.
4. Explain structural similarity with an example.
5. Distinguish inductive and deductive reasoning.
6. What is inductive bias, and why is it necessary?
7. Explain the inputs and steps of EBL.
8. Differentiate classification, regression, and clustering.
9. Describe the k-means algorithm.
10. Explain roulette-wheel and tournament selection.
11. Why are crossover and mutation both required?
12. Define state, action, reward, policy, and value function.
13. Explain the return and discount factor.
14. What is the credit-assignment problem?
15. Explain epsilon-greedy action selection.

## 14.3 Long Practice Questions

1. “A learning agent improves both its knowledge and its future behavior.” Explain this statement with a labeled architecture.
2. Discuss the central concepts of machine learning, including data, features, models, training, evaluation, generalization, overfitting, and inductive bias.
3. Explain rote learning and learning by analogy. Compare their processes, uses, advantages, and limitations.
4. Explain inductive learning using concept learning or decision-tree induction as an example.
5. Describe explanation-based learning with an appropriate example. Why can it learn from a single example?
6. Compare supervised and unsupervised learning with suitable algorithms and applications.
7. Explain the complete genetic-algorithm cycle with pseudocode, genetic operators, and a numerical or binary example.
8. Show how a genetic algorithm can solve the N-Queens problem.
9. Explain the reinforcement-learning framework and the exploration–exploitation dilemma.
10. Derive and explain the Q-learning update rule and solve one numerical update.
11. Compare supervised learning, genetic algorithms, and reinforcement learning.
12. Discuss the strengths and weaknesses of every learning approach in the syllabus.

---

# 15. Common Mistakes to Avoid in Examinations

1. **Do not define machine learning as only “learning from data.”** Mention improvement in performance through experience.
2. **Do not confuse the learning element with the performance element.** The performance element acts; the learning element improves how it acts.
3. **Do not say rote learning is not learning.** It improves efficiency for repeated cases but generalizes poorly.
4. **Do not treat analogy as exact matching.** It involves mapping and adapting structurally similar knowledge.
5. **Do not describe induction as logically certain.** Inductive conclusions may be revised by new evidence.
6. **Do not omit domain theory from EBL.** It is the foundation of the explanation.
7. **Do not say unsupervised learning has no data.** It has input data but no predefined target labels.
8. **Do not confuse fitness with probability.** Fitness evaluates quality; a selection scheme may convert fitness into a probability.
9. **Do not say mutation should be very high.** Excessive mutation destroys useful structure and makes the search random.
10. **Do not describe RL reward as the correct action.** Reward evaluates consequences and can be delayed.
11. **Do not confuse \\( \alpha \\) and \\( \gamma \\).** \\( \alpha \\) controls update size; \\( \gamma \\) controls the importance of future rewards.
12. **Do not evaluate on training data alone.** Generalization requires validation or test data.

---

# 16. Final Revision Sheet

## 16.1 One-Line Definitions

- **Machine learning:** Improving measurable task performance through experience.
- **Learning agent:** An agent that modifies its knowledge or behavior using experience.
- **Rote learning:** Storing and retrieving exact learned cases.
- **Analogical learning:** Adapting a solution from a structurally similar source problem.
- **Inductive learning:** Inferring a general hypothesis from specific examples.
- **EBL:** Explaining an example with domain knowledge and generalizing the essential proof.
- **Supervised learning:** Learning an input-output mapping from labeled data.
- **Unsupervised learning:** Finding structure in unlabeled data.
- **Genetic algorithm:** Evolving a population through fitness-based selection, crossover, and mutation.
- **Reinforcement learning:** Learning a policy through interaction and reward.

## 16.2 Must-Remember Lists

### Four components of a learning agent

1. Performance element
2. Learning element
3. Critic
4. Problem generator

### Four Rs of case-based reasoning

1. Retrieve
2. Reuse
3. Revise
4. Retain

### EBL sequence

```text
Example → Explain → Identify essentials → Generalize → Operationalize → Store
```

### Genetic algorithm sequence

```text
Initialize → Evaluate → Select → Crossover → Mutate → Replace → Repeat
```

### Reinforcement-learning interaction

```text
State → Action → Reward + Next state → Update → Repeat
```

## 16.3 Must-Remember Equations

### Machine-learning prediction

\\[ \hat{y}=f(\mathbf{x};\theta) \\]

### Mean squared error

\\[ \text{MSE}=\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat{y}_i)^2 \\]

### Entropy

\\[ H(S)=-\sum_i p_i\log_2p_i \\]

### Roulette-wheel probability

\\[ P(i)=\frac{f_i}{\sum_j f_j} \\]

### Discounted return

\\[ G_t=R_{t+1}+\gamma R_{t+2}+\gamma^2R_{t+3}+\cdots \\]

### Q-learning

\\[ Q(s,a)\leftarrow Q(s,a)+\alpha\left[r+\gamma\max_{a'}Q(s',a')-Q(s,a)\right] \\]

## 16.4 High-Value Comparison Sentences

- Rote learning retrieves an exact earlier answer, whereas analogical learning adapts a similar earlier solution.
- Induction learns from empirical examples, whereas EBL generalizes a logical explanation constructed from prior domain knowledge.
- Supervised learning receives target labels, whereas unsupervised learning discovers structure without those labels.
- A genetic algorithm optimizes a population using fitness, whereas reinforcement learning improves sequential behavior using rewards.
- Supervised feedback usually tells the desired output, whereas reinforcement feedback tells only how desirable an outcome was.
