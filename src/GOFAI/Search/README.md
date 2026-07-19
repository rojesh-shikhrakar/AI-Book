# Search Agents

## Table of Contents

1. [Learning objectives](#1-learning-objectives)
2. [The basic idea: AI as problem solving](#2-the-basic-idea-ai-as-problem-solving)
3. [Definition of a problem](#3-definition-of-a-problem)
4. [Problem as a state-space representation](#4-problem-as-a-state-space-representation)
5. [Problem formulation](#5-problem-formulation)
6. [Well-defined problems](#6-well-defined-problems)
7. [Constraint satisfaction problems](#7-constraint-satisfaction-problems)
8. [Water-jug problem](#8-water-jug-problem)
9. [N-queens problem](#9-n-queens-problem)
10. [Cryptarithmetic problem](#10-cryptarithmetic-problem)
11. [Graph-coloring problem](#11-graph-coloring-problem)
12. [Problem solving by searching](#12-problem-solving-by-searching)
13. [Types of searching](#13-types-of-searching)
14. [Measuring problem-solving performance](#14-measuring-problem-solving-performance)
15. [General state-space search](#15-general-state-space-search)
16. [Worked search example](#16-worked-search-example)
17. [Comparisons frequently asked in exams](#17-comparisons-frequently-asked-in-exams)
18. [Common mistakes and misconceptions](#18-common-mistakes-and-misconceptions)
19. [Exam-oriented questions and answers](#19-exam-oriented-questions-and-answers)
20. [Quick revision sheet](#20-quick-revision-sheet)

---

## 1. Learning Objectives

After studying this unit, a student should be able to:

- define an AI problem formally;
- represent a problem as a collection of states and operators;
- identify the components of a well-defined problem;
- distinguish a general search problem from a constraint satisfaction problem;
- formulate water-jug, n-queens, cryptarithmetic, and graph-coloring problems;
- explain how a problem-solving agent searches for a solution;
- classify search methods as uninformed, informed, local, or constraint-based;
- compare search algorithms using completeness, optimality, time, and space;
- write and explain the general state-space search algorithm; and
- solve small search problems by tracing the frontier and explored set.

---

## 2. The Basic Idea: AI as Problem Solving

Many AI tasks can be viewed as the following process:

1. An agent observes its current situation.
2. It identifies a goal it wants to achieve.
3. It represents possible situations as **states**.
4. It identifies actions that move from one state to another.
5. It searches through the possible states.
6. It chooses a sequence of actions that reaches a goal.
7. It executes the selected sequence.

For example, a route-finding system may represent each city as a state, each road as an action, and the destination city as the goal. A solution is a route from the current city to the destination.

### Core vocabulary

| Term | Meaning |
|---|---|
| **Problem** | A formal description of what the agent must solve |
| **State** | A representation of a possible situation of the problem |
| **Initial state** | The state in which problem solving begins |
| **Action/operator** | A permitted operation that may change the state |
| **Successor** | A state produced by applying an action |
| **State space** | The set of all states reachable or relevant to the problem |
| **Goal state** | A state that satisfies the required objective |
| **Path** | A sequence of states connected by actions |
| **Solution** | A sequence of actions from the initial state to a goal state |
| **Optimal solution** | A valid solution with the lowest path cost |
| **Search** | Systematic exploration of alternatives to find a solution |

---

## 3. Definition of a Problem

In artificial intelligence, a **problem** is a formal description of an initial situation, the actions available to an agent, the results of those actions, the desired goal, and—when relevant—the cost of reaching that goal.

A search problem is commonly represented as:

\\[ P = \langle S, A, T, s_0, G, c \rangle \\]

where:

- \\( S \\) is the set of possible states;
- \\( A \\) is the set of actions or operators;
- \\( T(s,a) \\) is the transition model that returns the state produced by applying action \\( a \\) in state \\( s \\);
- \\( s_0 \\) is the initial state;
- \\( G \\) is the set of goal states, or a goal-test function;
- \\( c(s,a,s') \\) is the step cost of moving from state \\( s \\) to state \\( s' \\) using action \\( a \\).

### Example: route finding

Suppose an agent must travel from Kathmandu to Pokhara.

- **States:** cities or road junctions
- **Initial state:** Kathmandu
- **Actions:** drive along a road to a connected city
- **Transition model:** applying `Drive(Kathmandu, Mugling)` produces the state `Mugling`
- **Goal test:** current city is Pokhara
- **Step cost:** road distance, travel time, fuel cost, or a weighted combination
- **Solution:** a route from Kathmandu to Pokhara
- **Optimal solution:** the valid route with minimum chosen cost

### A problem is not the same as a problem instance

- A **problem class** describes a general family, such as the n-queens problem.
- A **problem instance** supplies particular values, such as the 8-queens problem.

---

## 4. Problem as a State-Space Representation

### 4.1 Meaning of state space

A **state space** is the collection of all states that can be generated from the initial state by applying legal actions. It also includes the connections between states.

The state-space representation normally contains:

1. a description of each state;
2. the initial state;
3. the legal operators;
4. the transition rules;
5. one or more goal states; and
6. optionally, step costs.

A state space can be treated as a directed graph:

\\[ \text{State-space graph} = (V,E) \\]

where:

- every vertex \\( v \in V \\) represents a state; and
- every directed edge \\( (u,v) \in E \\) represents an action that changes state \\( u \\) into state \\( v \\).

If actions are reversible, the graph may contain edges in both directions.

### 4.2 State-space graph and search tree

These concepts are related but not identical.

| State-space graph | Search tree |
|---|---|
| Represents the actual structure of the problem | Represents paths generated by a search algorithm |
| Contains one vertex for each distinct state | May contain many nodes representing the same state |
| Usually conceptual and may be extremely large | Constructed during search |
| A state can have several incoming paths | Every tree node has one parent |

**Important exam point:** A **state** describes a world configuration. A **node** is a search data structure that stores a state plus search information.

A search node commonly stores:

\\[ \text{Node} = \langle \text{state, parent, action, path-cost, depth} \rangle \\]

### 4.3 Explicit and implicit state spaces

- In an **explicit state space**, all states and connections are stored directly, such as a small map.
- In an **implicit state space**, states are generated only when required by applying a successor function. Chess and n-queens are normally represented implicitly because explicitly storing all possibilities is impractical.

### 4.4 Characteristics of a good state representation

A useful representation should be:

- **complete:** it contains enough information to decide which actions are legal and whether the goal is reached;
- **relevant:** it excludes details that do not affect the solution;
- **compact:** it avoids unnecessary variables;
- **unambiguous:** every represented state has a clear meaning;
- **easy to expand:** successor states can be generated efficiently.

### 4.5 Example: vacuum-cleaner state space

Consider two rooms, A and B. Each room may be clean or dirty, and the vacuum may be in either room.

A state can be represented as:

\\[ (L, A, B) \\]

where \\( L \in \{A,B\} \\) is the vacuum location and each room status is either `Clean` or `Dirty`.

The total number of states is:

\\[ 2 \times 2 \times 2 = 8 \\]

Possible actions are `Left`, `Right`, and `Suck`. A goal may be any state in which both rooms are clean.

---

## 5. Problem Formulation

### 5.1 Definition

**Problem formulation** is the process of converting a real-world task into a precise search problem by selecting a state representation, initial state, actions, transition model, goal test, and cost function.

In short:

\\[ \text{Real-world task} \longrightarrow \text{Abstract search problem} \\]

### 5.2 Steps of problem formulation

1. **Understand the task.** Identify what must be achieved.
2. **Formulate the goal.** Decide which final conditions count as success.
3. **Choose the state variables.** Retain information that affects decisions.
4. **Specify the initial state.** Describe the starting configuration.
5. **Define legal actions.** State when each action may be applied.
6. **Define the transition model.** Describe the result of every legal action.
7. **Define the goal test.** Provide a clear condition for recognizing success.
8. **Define the path-cost function.** Decide how solutions are compared.
9. **Choose an appropriate search method.** Consider the structure and size of the state space.

### 5.3 Goal formulation versus problem formulation

| Goal formulation | Problem formulation |
|---|---|
| Decides what the agent wants | Decides how to represent and reach it |
| Defines the desired condition | Defines states, actions, transitions, goal test, and costs |
| Example: reach Pokhara | Example: use cities as states and road distances as costs |

### 5.4 Abstraction

**Abstraction** removes irrelevant real-world details. A road-navigation system may ignore the color of a vehicle because it does not affect route choice. However, it should retain distance, road condition, or travel time if these affect the cost.

A formulation that is too detailed creates a very large state space. A formulation that is too simple may omit information required to produce a valid solution.

### 5.5 Why formulation matters

The same real-world task can be formulated in different ways. For route finding, the cost may represent:

- shortest distance;
- least travel time;
- lowest fuel use;
- lowest toll expense;
- safest route; or
- a weighted combination.

Changing the representation or cost function can change which solution is considered optimal.

---

## 6. Well-Defined Problems

### 6.1 Definition

A **well-defined problem** has a precise initial state, clearly specified actions, a deterministic or explicitly modeled transition function, an unambiguous goal test, and a path-cost function that allows solutions to be evaluated.

### 6.2 Components of a well-defined problem

#### 1. Initial state

The exact state from which the agent begins.

#### 2. Actions or successor function

The actions that are legal in a particular state. The successor function may return pairs of the form:

\\[ \text{Successor}(s) = \{(a,s')\} \\]

#### 3. Transition model

The result of applying an action:

\\[ \text{Result}(s,a)=s' \\]

#### 4. State space

All states reachable from the initial state through any sequence of legal actions.

#### 5. Goal test

A Boolean function that determines whether a state satisfies the objective:

\\[ \text{GoalTest}(s) \in \{\text{true},\text{false}\} \\]

#### 6. Step cost

The numeric cost of one transition:

\\[ c(s,a,s') \geq 0 \\]

#### 7. Path cost

The total cost of a path, usually the sum of its step costs:

\\[ g(n)=\sum_{i=1}^{k}c(s_{i-1},a_i,s_i) \\]

### 6.3 Solution and optimal solution

- A **solution** is any action sequence that takes the agent from the initial state to a goal state.
- An **optimal solution** has the minimum path cost among all solutions.

If all step costs are equal, an optimal solution is often the solution with the fewest actions. If costs differ, the fewest-action solution may not be the cheapest.

### 6.4 Examples of well-defined problems

- route finding;
- 8-puzzle or 15-puzzle;
- water-jug problem;
- n-queens problem;
- graph coloring;
- cryptarithmetic;
- robot path planning in a known grid.

### 6.5 Ill-defined problems

An **ill-defined problem** has vague goals, unclear constraints, missing information, or no objective way of comparing solutions. For example, “design a beautiful logo” is not fully defined until the audience, brand requirements, constraints, and evaluation criteria are specified.

AI may still work on ill-defined problems, but it normally requires additional knowledge, interaction, approximation, or subjective evaluation.

---

## 7. Constraint Satisfaction Problems

### 7.1 Definition

A **constraint satisfaction problem (CSP)** consists of:

\\[ CSP = \langle X,D,C \rangle \\]

where:

- \\( X=\{X_1,X_2,\ldots,X_n\} \\) is a set of variables;
- \\( D=\{D_1,D_2,\ldots,D_n\} \\) is a set of domains, where \\( D_i \\) contains the possible values of \\( X_i \\);
- \\( C=\{C_1,C_2,\ldots,C_m\} \\) is a set of constraints restricting permitted combinations of values.

A **solution** is a complete assignment of values to all variables that satisfies every constraint.

### 7.2 Important CSP terms

| Term | Meaning |
|---|---|
| **Assignment** | A set of variable-value pairs, such as \\( X_1=2 \\) |
| **Partial assignment** | Values have been assigned to only some variables |
| **Complete assignment** | Every variable has a value |
| **Consistent assignment** | No constraint is violated |
| **Solution** | A complete and consistent assignment |
| **Domain** | The permitted values of a variable |
| **Constraint** | A rule that assignments must satisfy |

### 7.3 Types of constraints

- **Unary constraint:** involves one variable, such as \\( X \neq 3 \\).
- **Binary constraint:** involves two variables, such as \\( X \neq Y \\).
- **Higher-order constraint:** involves three or more variables.
- **Global constraint:** applies to many variables, such as `AllDifferent(X1,…,Xn)`.
- **Hard constraint:** must be satisfied.
- **Soft constraint:** expresses a preference and may be violated at some penalty.

### 7.4 Constraint graph

For a binary CSP, a **constraint graph** represents:

- variables as vertices; and
- constraints between pairs of variables as edges.

The graph structure can help determine an efficient order for assigning variables.

### 7.5 CSP as a search problem

A CSP can be formulated as follows:

- **Initial state:** empty assignment `{}`
- **Action:** assign a value to an unassigned variable
- **Transition:** add that variable-value pair to the assignment
- **Goal test:** the assignment is complete and satisfies all constraints
- **Path cost:** normally irrelevant; every complete valid assignment may be acceptable

If a CSP has \\( n \\) variables and every variable has a domain of size \\( d \\), naive enumeration considers up to:

\\[ d^n \\]

complete assignments.

### 7.6 Backtracking search

Backtracking builds an assignment one variable at a time. When no legal value remains for a variable, it returns to an earlier decision and tries another value.

```text
BACKTRACK(assignment, CSP)
    if assignment is complete
        return assignment

    variable <- select an unassigned variable

    for each value in the variable's domain
        if value is consistent with assignment
            add variable = value to assignment
            result <- BACKTRACK(assignment, CSP)
            if result is not failure
                return result
            remove variable = value from assignment

    return failure
```

### 7.7 Techniques that improve CSP search

#### Minimum Remaining Values (MRV)

Choose the variable with the fewest legal values remaining. This is called the **most constrained variable** heuristic.

#### Degree heuristic

If MRV gives a tie, choose the variable involved in the largest number of constraints on other unassigned variables.

#### Least Constraining Value (LCV)

Try the value that eliminates the fewest choices for neighboring variables.

#### Forward checking

After assigning a variable, remove inconsistent values from the domains of its unassigned neighbors. If any domain becomes empty, backtrack immediately.

#### Constraint propagation

Repeatedly use constraints to reduce domains. **Arc consistency** is a common method. A directed arc \\( X \rightarrow Y \\) is consistent if every value in \\( D_X \\) has at least one compatible value in \\( D_Y \\).

### 7.8 General search versus CSP

| General search problem | Constraint satisfaction problem |
|---|---|
| State may contain any problem information | State is usually a variable assignment |
| Actions may have different meanings | Action usually assigns a value |
| Order of actions may matter | Assignment order normally does not change the final solution |
| Path cost may be central | Constraints are usually more important than path cost |
| Goal may be reached through a particular path | Goal is a complete consistent assignment |
| Uses domain-independent search | Can exploit variable, domain, and constraint structure |

---

## 8. Water-Jug Problem

### 8.1 Problem statement

There are two unmarked jugs with capacities of 4 litres and 3 litres. There is an unlimited water supply. Measure exactly 2 litres using the jugs.

### 8.2 State representation

Represent a state as:

\\[ (x,y) \\]

where:

- \\( x \\) is the amount of water in the 4-litre jug, \\( 0 \leq x \leq 4 \\);
- \\( y \\) is the amount of water in the 3-litre jug, \\( 0 \leq y \leq 3 \\).

### 8.3 Formal problem formulation

- **Initial state:** \\( (0,0) \\)
- **Goal test:** \\( x=2 \\) or \\( y=2 \\)
- **State space:** all legal pairs \\( (x,y) \\)
- **Path cost:** one unit per operation, if the objective is to minimize operations

### 8.4 Operators

For jug capacities \\( M=4 \\) and \\( N=3 \\):

1. **Fill the 4-litre jug:**
   \\[ (x,y) \rightarrow (4,y), \quad x<4 \\]

2. **Fill the 3-litre jug:**
   \\[ (x,y) \rightarrow (x,3), \quad y<3 \\]

3. **Empty the 4-litre jug:**
   \\[ (x,y) \rightarrow (0,y), \quad x>0 \\]

4. **Empty the 3-litre jug:**
   \\[ (x,y) \rightarrow (x,0), \quad y>0 \\]

5. **Pour from 4-litre jug into 3-litre jug:**

   Let \\( t=\min(x,3-y) \\). Then:

   \\[ (x,y) \rightarrow (x-t,y+t) \\]

6. **Pour from 3-litre jug into 4-litre jug:**

   Let \\( t=\min(y,4-x) \\). Then:

   \\[ (x,y) \rightarrow (x+t,y-t) \\]

### 8.5 One solution

| Step | Operation | State |
|---:|---|---|
| 0 | Start | \\( (0,0) \\) |
| 1 | Fill the 3-litre jug | \\( (0,3) \\) |
| 2 | Pour 3-litre jug into 4-litre jug | \\( (3,0) \\) |
| 3 | Fill the 3-litre jug again | \\( (3,3) \\) |
| 4 | Pour into the 4-litre jug until it is full | \\( (4,2) \\) |

The second jug now contains exactly 2 litres.

### 8.6 Mathematical feasibility condition

For jugs of capacities \\( M \\) and \\( N \\), an amount \\( d \\) can be measured using the standard fill, empty, and pour operations if:

\\[ d \leq \max(M,N) \\]

and

\\[ \gcd(M,N) \mid d \\]

For capacities 4 and 3, \\( \gcd(4,3)=1 \\), so every whole-litre amount from 1 to 4 is theoretically measurable.

### 8.7 Exam-writing format

For a water-jug question, write in this order:

1. define the state \\( (x,y) \\);
2. state the capacity restrictions;
3. give the initial and goal states;
4. list all six operators;
5. show a valid state sequence; and
6. mention BFS if the minimum-operation solution is required.

---

## 9. N-Queens Problem

### 9.1 Problem statement

Place \\( n \\) queens on an \\( n \times n \\) chessboard so that no two queens attack each other.

A queen attacks along:

- its row;
- its column; and
- both diagonals.

Therefore, a valid arrangement must have no pair of queens in the same row, column, or diagonal.

### 9.2 CSP formulation

Use one variable for each column:

\\[ X_i = \text{row occupied by the queen in column } i \\]

- **Variables:** \\( X_1,X_2,\ldots,X_n \\)
- **Domain:** \\( D_i=\{1,2,\ldots,n\} \\)
- **Constraint for different rows:**
  \\[ X_i \neq X_j \\]
- **Constraint for different diagonals:**
  \\[ |X_i-X_j| \neq |i-j| \\]

for every pair of columns \\( i \neq j \\).

Since every variable represents a different column, column conflicts are automatically avoided.

### 9.3 State-space formulation

- **Initial state:** empty board or empty assignment
- **State:** positions of queens already placed in the first \\( k \\) columns
- **Action:** place a queen in a non-attacking row of the next column
- **Transition:** add the new queen to the board
- **Goal test:** \\( n \\) queens are placed with no attacks

### 9.4 Four-queens solution

One solution is:

\\[ [2,4,1,3] \\]

This means:

- column 1 → row 2;
- column 2 → row 4;
- column 3 → row 1;
- column 4 → row 3.

| Row/Column | C1 | C2 | C3 | C4 |
|---|:---:|:---:|:---:|:---:|
| R1 |  |  | Q |  |
| R2 | Q |  |  |  |
| R3 |  |  |  | Q |
| R4 |  | Q |  |  |

The other 4-queens solution is \\( [3,1,4,2] \\).

### 9.5 Search-space size

If each of \\( n \\) columns can independently choose one of \\( n \\) rows, there are:

\\[ n^n \\]

assignments before constraints are considered. If the algorithm prevents row repetition from the beginning, only \\( n! \\) row permutations remain. Diagonal constraints reduce the valid set further.

### 9.6 Approaches

- **Backtracking:** place queens one at a time and undo a placement when no legal continuation exists.
- **CSP heuristics:** use MRV, forward checking, and constraint propagation.
- **Local search:** begin with one queen per column and reduce the number of attacking pairs using min-conflicts.

### 9.7 Special cases

- \\( n=1 \\) has a solution.
- \\( n=2 \\) and \\( n=3 \\) have no solution.
- Every \\( n \geq 4 \\) has at least one solution.

---

## 10. Cryptarithmetic Problem

### 10.1 Definition

A **cryptarithmetic problem** replaces digits in an arithmetic expression with letters. Each different letter represents a different digit, the same letter always represents the same digit, and a leading letter cannot be zero.

Example:

```text
  SEND
+ MORE
------
 MONEY
```

### 10.2 CSP formulation

- **Variables:** \\( S,E,N,D,M,O,R,Y \\)
- **Domains:** digits \\( \{0,1,2,\ldots,9\} \\)
- **All-different constraint:**
  \\[ \text{AllDifferent}(S,E,N,D,M,O,R,Y) \\]
- **Leading-digit constraints:**
  \\[ S \neq 0, \qquad M \neq 0 \\]
- **Arithmetic constraint:**
  \\[ 1000S+100E+10N+D+1000M+100O+10R+E
  =10000M+1000O+100N+10E+Y \\]

### 10.3 Column-wise formulation using carries

Introduce carry variables \\( C_1,C_2,C_3,C_4 \in \{0,1\} \\).

From right to left:

1. Units column:
   \\[ D+E=Y+10C_1 \\]

2. Tens column:
   \\[ N+R+C_1=E+10C_2 \\]

3. Hundreds column:
   \\[ E+O+C_2=N+10C_3 \\]

4. Thousands column:
   \\[ S+M+C_3=O+10C_4 \\]

5. Ten-thousands column:
   \\[ C_4=M \\]

### 10.4 Solution

The unique solution is:

| Letter | S | E | N | D | M | O | R | Y |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Digit | 9 | 5 | 6 | 7 | 1 | 0 | 8 | 2 |

Therefore:

\\[ 9567+1085=10652 \\]

### 10.5 How backtracking solves cryptarithmetic

1. Select an unassigned letter.
2. Assign an unused digit.
3. Check all constraints that can already be evaluated.
4. If a constraint fails, undo the assignment.
5. Continue until all letters have consistent digits.

Column constraints should be checked as early as possible. This prunes far more assignments than waiting to evaluate the complete equation.

### 10.6 Key observations for `SEND + MORE = MONEY`

- The result has five digits while each addend has four, so the final carry must be 1.
- Therefore \\( M=1 \\).
- The arithmetic and all-different constraints then force the remaining digits.

### 10.7 Common exam mistake

Do not merely write the final numbers. A proper AI answer must identify variables, domains, constraints, carry equations, and the solution.

---

## 11. Graph-Coloring Problem

### 11.1 Problem statement

Given a graph \\( G=(V,E) \\) and a set of colors, assign a color to every vertex such that adjacent vertices have different colors.

### 11.2 CSP formulation

For every vertex \\( v_i \in V \\):

- create a variable \\( X_i \\);
- set its domain to the available colors;
- for every edge \\( (v_i,v_j) \in E \\), add the constraint:

\\[ X_i \neq X_j \\]

### 11.3 Example

Let:

\\[ V=\{A,B,C,D\} \\]

and:

\\[ E=\{(A,B),(A,C),(B,C),(B,D),(C,D)\} \\]

Available colors are \\( \{R,G,B\} \\).

One valid assignment is:

| Vertex | Color |
|---|---|
| A | Red |
| B | Green |
| C | Blue |
| D | Red |

Every connected pair has different colors.

### 11.4 Chromatic number

The **chromatic number** \\( \chi(G) \\) is the minimum number of colors needed to color graph \\( G \\) legally.

- A graph with no edges needs one color.
- A non-empty bipartite graph needs two colors.
- A triangle requires three colors.
- A complete graph \\( K_n \\) requires \\( n \\) colors.

### 11.5 State-space formulation

- **Initial state:** no vertices colored
- **State:** a partial coloring
- **Action:** assign a legal color to an uncolored vertex
- **Transition:** add the selected color assignment
- **Goal test:** every vertex is colored and no adjacent vertices share a color

### 11.6 Useful heuristics

- Choose the most constrained vertex first.
- Choose the vertex with the highest number of uncolored neighbors.
- Try the color that rules out the fewest choices for neighboring vertices.
- Use forward checking to remove a chosen color from neighbor domains.

### 11.7 Applications

Graph coloring is used in:

- examination scheduling;
- class timetabling;
- radio-frequency allocation;
- register allocation in compilers;
- map coloring;
- task scheduling; and
- assigning resources to mutually conflicting activities.

---

## 12. Problem Solving by Searching

### 12.1 Definition

**Problem solving by searching** is the process of exploring a problem's state space to find an action sequence from the initial state to a goal state.

A problem-solving agent typically follows this cycle:

1. **Goal formulation:** select a goal based on the current situation.
2. **Problem formulation:** define states, actions, goal test, and costs.
3. **Search:** compute a sequence of actions.
4. **Execution:** perform the actions.

### 12.2 Assumptions of a classical search problem

Classical search normally assumes an environment that is:

- **fully observable:** the agent knows the current state;
- **deterministic:** each action has a known result;
- **known:** actions and their results are known;
- **discrete:** states and actions can be distinguished;
- **static during planning:** the world does not change while the agent searches;
- **single-agent:** no opponent deliberately changes the result.

If these assumptions do not hold, the agent may need contingency planning, probabilistic reasoning, online search, adversarial search, or reinforcement learning.

### 12.3 Search tree terminology

| Term | Meaning |
|---|---|
| **Root node** | Node containing the initial state |
| **Parent** | Node from which another node was generated |
| **Child** | Node produced by expanding its parent |
| **Leaf** | Generated node not yet expanded |
| **Expansion** | Generating successor nodes from a node |
| **Frontier/open list** | Generated nodes waiting to be expanded |
| **Explored/closed set** | States already expanded |
| **Depth** | Number of actions from the root |
| **Branching factor \\( b \\)** | Average or maximum number of successors per state |

### 12.4 Tree search and graph search

**Tree search** does not remember all visited states. It can generate the same state repeatedly and may loop when cycles exist.

**Graph search** maintains an explored set and normally checks the frontier for duplicates. It avoids unnecessary repeated expansion, but consumes additional memory.

### 12.5 Repeated states and cycles

Suppose action `Go(A,B)` can be followed by `Go(B,A)`. Without repeated-state detection, a search could generate:

\\[ A \rightarrow B \rightarrow A \rightarrow B \rightarrow \cdots \\]

Graph search prevents repeated expansion of the same state.

---

## 13. Types of Searching

Search strategies can be classified by the information used to choose the next node.

### 13.1 Uninformed search

**Uninformed**, or **blind**, search uses only the problem definition. It has no estimate of how close a state is to the goal.

#### Breadth-First Search (BFS)

BFS expands the shallowest unexpanded node first.

- **Frontier structure:** FIFO queue
- **Complete:** yes, if the branching factor is finite
- **Optimal:** yes when every step has the same cost
- **Strength:** finds the fewest-action solution under equal step costs
- **Weakness:** requires large memory

#### Uniform-Cost Search (UCS)

UCS expands the node with the smallest path cost \\( g(n) \\).

- **Frontier structure:** priority queue ordered by \\( g(n) \\)
- **Complete:** yes if every step cost is at least some \\( \epsilon>0 \\)
- **Optimal:** yes under non-negative costs with the usual goal test on removal
- **Use:** when actions have different costs
- **Relationship:** BFS is a special case of UCS when all step costs are equal

#### Depth-First Search (DFS)

DFS expands the deepest unexpanded node first.

- **Frontier structure:** LIFO stack or recursion
- **Complete:** not in infinite-depth spaces; graph-search DFS is complete only in finite spaces
- **Optimal:** no
- **Strength:** very low memory use
- **Weakness:** may follow a very deep or unproductive path

#### Depth-Limited Search (DLS)

DLS is DFS with a maximum depth \\( \ell \\).

- prevents search below the chosen limit;
- returns **cutoff** when the limit, rather than absence of a solution, stops search;
- is not complete if the goal is deeper than \\( \ell \\);
- is not optimal in general.

#### Iterative Deepening Search (IDS)

IDS repeatedly runs DLS with limits:

\\[ 0,1,2,3,\ldots \\]

It combines BFS's ability to find a shallow solution with DFS's low memory use.

- **Complete:** yes for finite branching factor
- **Optimal:** yes when step costs are equal
- **Strength:** good default when solution depth is unknown
- **Repeated work:** small in typical exponential trees because most nodes are at the deepest level

#### Bidirectional search

Bidirectional search searches forward from the initial state and backward from a goal until the searches meet.

- can reduce the effective depth from \\( d \\) to roughly \\( d/2 \\);
- requires a known goal state or small goal set;
- requires generation of predecessor states;
- must detect when the two frontiers intersect.

### 13.2 Informed search

**Informed**, or **heuristic**, search uses additional knowledge to estimate which states are more promising.

A **heuristic function** is:

\\[ h(n)=\text{estimated cost from node }n\text{ to a goal} \\]

#### Greedy Best-First Search

Greedy search expands the node with the smallest heuristic value:

\\[ f(n)=h(n) \\]

- often reaches a goal quickly;
- ignores the cost already paid;
- is not generally optimal;
- may be incomplete in infinite graph spaces without appropriate repeated-state handling.

#### A* Search

A* combines path cost and estimated remaining cost:

\\[ f(n)=g(n)+h(n) \\]

where:

- \\( g(n) \\) is the actual cost from the initial state to \\( n \\);
- \\( h(n) \\) is the estimated cost from \\( n \\) to a goal;
- \\( f(n) \\) estimates the total solution cost through \\( n \\).

An **admissible heuristic** never overestimates the true remaining cost:

\\[ 0 \leq h(n) \leq h^*(n) \\]

A **consistent heuristic** satisfies:

\\[ h(n) \leq c(n,a,n')+h(n') \\]

for every successor \\( n' \\). Consistency is a triangle-inequality condition and implies admissibility when \\( h(Goal)=0 \\).

With appropriate conditions, A* is complete and optimal. Its major disadvantage is memory consumption because it usually stores many generated nodes.

### 13.3 Local search

Local search usually keeps one current state rather than complete paths. It is useful when only the final configuration matters.

#### Hill climbing

Move to the neighboring state with the best evaluation. Problems include local maxima, plateaus, and ridges.

#### Simulated annealing

Usually moves toward better states but sometimes accepts worse moves. The probability of accepting a worse move decreases as temperature falls, helping escape local optima.

#### Min-conflicts

For a CSP, choose a conflicting variable and assign the value that minimizes conflicts. It performs very well on many large n-queens instances.

### 13.4 Search classification summary

| Category | Knowledge used | Examples |
|---|---|---|
| Uninformed search | Problem definition only | BFS, UCS, DFS, DLS, IDS, bidirectional |
| Informed search | Problem definition plus heuristic | Greedy best-first, A* |
| Local search | Evaluation of neighboring complete or near-complete states | Hill climbing, simulated annealing, min-conflicts |
| CSP search | Variables, domains, and constraints | Backtracking, forward checking, arc consistency |

### 13.5 Evaluation functions define the strategy

The general best-first framework can implement different strategies by changing the evaluation function:

| Strategy | Evaluation or priority |
|---|---|
| BFS | smallest depth |
| UCS | smallest \\( g(n) \\) |
| Greedy best-first | smallest \\( h(n) \\) |
| A* | smallest \\( g(n)+h(n) \\) |

---

## 14. Measuring Problem-Solving Performance

Search methods are commonly evaluated using four main criteria.

### 14.1 Completeness

An algorithm is **complete** if it is guaranteed to find a solution whenever at least one solution exists.

Completeness depends on conditions such as:

- finite branching factor;
- finite solution depth;
- positive step costs;
- correct repeated-state handling.

### 14.2 Optimality

An algorithm is **optimal** if it is guaranteed to find the lowest-cost solution.

Important distinctions:

- BFS is optimal only when all step costs are equal.
- UCS is optimal for appropriate non-negative costs.
- A* is optimal under suitable heuristic and graph-search conditions.
- DFS is not optimal.

### 14.3 Time complexity

Time complexity is commonly measured by the number of nodes generated or expanded.

Let:

- \\( b \\) = branching factor;
- \\( d \\) = depth of the shallowest solution;
- \\( m \\) = maximum depth of the state space;
- \\( \ell \\) = depth limit;
- \\( C^* \\) = cost of the optimal solution;
- \\( \epsilon \\) = minimum positive step cost.

### 14.4 Space complexity

Space complexity is the maximum number of nodes stored in memory. This includes the frontier, explored set, and active path information.

### 14.5 Solution cost and solution quality

The returned solution can also be measured by:

- total path cost;
- number of actions;
- distance from the true optimum;
- constraint violations, for approximate CSP solutions;
- execution risk or robustness, if modeled.

### 14.6 Standard comparison table

| Algorithm | Complete? | Optimal? | Time | Space |
|---|---|---|---|---|
| BFS | Yes, if \\( b \\) is finite | Yes, for equal step costs | \\( O(b^{d+1}) \\) | \\( O(b^{d+1}) \\) |
| UCS | Yes, if costs \\( \geq \epsilon>0 \\) | Yes | Exponential; often written \\( O(b^{1+\lfloor C^*/\epsilon \rfloor}) \\) | Same order as time |
| DFS | No in infinite-depth spaces | No | \\( O(b^m) \\) | \\( O(bm) \\) |
| DLS | Only if \\( \ell \geq d \\) | No | \\( O(b^\ell) \\) | \\( O(b\ell) \\) |
| IDS | Yes, if \\( b \\) is finite | Yes, for equal step costs | \\( O(b^d) \\) | \\( O(bd) \\) |
| Bidirectional BFS | Yes under required conditions | Yes, for equal step costs | \\( O(b^{d/2}) \\) | \\( O(b^{d/2}) \\) |
| Greedy best-first | Not in general | No | Worst case exponential | Worst case exponential |
| A* | Yes under standard positive-cost conditions | Yes with suitable heuristic conditions | Worst case exponential | Worst case exponential |

> Some textbooks write BFS time and space as \\( O(b^d) \\), while others use \\( O(b^{d+1}) \\), depending on whether the last generated layer is counted. In an exam, use the convention taught by your instructor and state your variables clearly.

### 14.7 Effective branching factor

The **effective branching factor** \\( b^* \\) estimates how effectively a heuristic reduces search. If a search expands \\( N \\) nodes to find a solution at depth \\( d \\), then \\( b^* \\) is defined by:

\\[ N+1=1+b^*+(b^*)^2+\cdots+(b^*)^d \\]

A smaller \\( b^* \\) indicates a more effective heuristic.

### 14.8 Practical performance measurements

In an implementation, also record:

- number of generated nodes;
- number of expanded nodes;
- maximum frontier size;
- number of repeated states avoided;
- runtime;
- memory used;
- returned path cost;
- number of backtracks or constraint checks for CSPs.

Theoretical complexity explains growth; empirical measurement shows behavior on a particular instance and implementation.

---

## 15. General State-Space Search

### 15.1 Main idea

General state-space search maintains a collection of generated but unexpanded nodes. It repeatedly chooses one node, checks for a goal, expands the node, and adds appropriate successors. The rule used to choose the next node determines the search strategy.

### 15.2 Components

- **OPEN/frontier:** nodes waiting to be expanded;
- **CLOSED/explored set:** states already expanded;
- **successor function:** generates legal child states;
- **goal test:** recognizes a solution;
- **selection rule:** chooses the next node from OPEN;
- **parent pointers:** reconstruct the solution path.

### 15.3 General graph-search algorithm

```text
GENERAL-STATE-SPACE-SEARCH(problem, strategy)
    root <- a node containing problem.initial_state
    frontier <- insert(root) using strategy
    explored <- empty set

    while frontier is not empty
        node <- remove the selected node from frontier

        if problem.goal_test(node.state)
            return SOLUTION(node)

        add node.state to explored

        for each action applicable to node.state
            child_state <- RESULT(node.state, action)
            child_cost <- node.path_cost
                          + STEP_COST(node.state, action, child_state)
            child <- NODE(child_state, node, action, child_cost)

            if child_state is not in explored
               and child_state is not in frontier
                insert child into frontier using strategy

            else if child_state is in frontier
                    and child has a better path cost
                replace or update the frontier entry

    return failure
```

The “better path” update is especially important for UCS and A*.

### 15.4 General tree-search algorithm

```text
TREE-SEARCH(problem, strategy)
    frontier <- a node containing problem.initial_state

    while frontier is not empty
        node <- remove one node according to strategy

        if problem.goal_test(node.state)
            return SOLUTION(node)

        expand node and add all children to frontier

    return failure
```

Tree search is simpler but may repeatedly explore the same state or enter cycles.

### 15.5 How the frontier changes the algorithm

| Frontier behavior | Search produced |
|---|---|
| Remove earliest inserted node | BFS |
| Remove most recently inserted node | DFS |
| Remove node with minimum path cost | UCS |
| Remove node with minimum heuristic value | Greedy best-first |
| Remove node with minimum total estimate | A* |

### 15.6 Goal testing: generation versus removal

For BFS with equal step costs, a goal may often be recognized when generated. For UCS and A*, optimality normally requires accepting the goal when it is removed from the priority queue as the best available node, not merely when it is first generated. A cheaper path may still be waiting in the frontier.

### 15.7 Failure, cutoff, and solution

A search procedure may return:

- **solution:** a goal path was found;
- **failure:** no solution exists in the searched space;
- **cutoff:** a limit prevented the algorithm from determining whether a solution exists beyond that limit.

Do not confuse cutoff with failure.

### 15.8 Reconstructing the solution

When a goal node is found:

1. follow its parent pointer to the previous node;
2. continue until the root is reached;
3. collect the recorded actions;
4. reverse the action list.

The resulting list is the solution path from the initial state to the goal.

---

## 16. Worked Search Example

Consider the weighted graph below.

| Edge | Cost | Edge | Cost |
|---|---:|---|---:|
| S → A | 1 | S → B | 4 |
| A → C | 2 | A → D | 5 |
| B → D | 1 | C → G | 2 |
| D → G | 3 |  |  |

Assume successors are considered alphabetically. The start is `S` and the goal is `G`.

Possible solution paths include:

- \\( S \rightarrow A \rightarrow C \rightarrow G \\), cost \\( 1+2+2=5 \\);
- \\( S \rightarrow A \rightarrow D \rightarrow G \\), cost \\( 1+5+3=9 \\);
- \\( S \rightarrow B \rightarrow D \rightarrow G \\), cost \\( 4+1+3=8 \\).

Therefore, the optimal path is:

\\[ S \rightarrow A \rightarrow C \rightarrow G \\]

with total cost 5.

### 16.1 Breadth-first trace

Using goal testing when a node is removed:

| Iteration | Node expanded/removed | Frontier after expansion |
|---:|---|---|
| 0 | — | `[S]` |
| 1 | S | `[A, B]` |
| 2 | A | `[B, C, D]` |
| 3 | B | `[C, D]` because D is a duplicate |
| 4 | C | `[D, G]` |
| 5 | D | `[G]` |
| 6 | G | Goal found |

BFS finds a path with the fewest edges. It does not use edge costs when ordering the frontier.

### 16.2 Uniform-cost trace

The frontier is ordered by \\( g(n) \\):

| Removed | Important frontier entries after expansion |
|---|---|
| S(0) | A(1), B(4) |
| A(1) | C(3), B(4), D(6) |
| C(3) | B(4), G(5), D(6) |
| B(4) | G(5), D(5); update D from 6 to 5 |
| G(5) | Goal found with optimal cost 5 |

If equal-cost entries occur, a tie-breaking rule determines their order but does not change the optimal cost guarantee.

### 16.3 Greedy and A* traces

Suppose:

| State | S | A | B | C | D | G |
|---|---:|---:|---:|---:|---:|---:|
| \\( h(n) \\) | 5 | 4 | 4 | 2 | 3 | 0 |

Greedy best-first uses only \\( h \\), so after `S` it prefers `A`, then `C`, then `G`.

A* uses \\( f=g+h \\):

- `S`: \\( 0+5=5 \\)
- `A`: \\( 1+4=5 \\)
- `C`: \\( 3+2=5 \\)
- `G`: \\( 5+0=5 \\)

It finds the optimal path of cost 5. In this example, the heuristic values equal or stay below true remaining costs, so they are admissible.

---

## 17. Comparisons Frequently Asked in Exams

### 17.1 BFS versus DFS

| Basis | BFS | DFS |
|---|---|---|
| Selection | Shallowest node | Deepest node |
| Data structure | Queue | Stack/recursion |
| Completeness | Yes for finite branching factor | Not in infinite-depth spaces |
| Optimality | Yes for equal step costs | No |
| Memory | High | Low |
| Suitable when | Goal is shallow | Memory is limited or solutions may be deep |

### 17.2 Uninformed versus informed search

| Uninformed search | Informed search |
|---|---|
| Uses no domain-specific estimate | Uses heuristic knowledge |
| Explores based on depth or known path cost | Estimates goal direction |
| May expand many irrelevant nodes | Can reduce the number of expansions |
| Examples: BFS, UCS, DFS | Examples: greedy best-first, A* |

### 17.3 Greedy best-first versus A*

| Greedy best-first | A* |
|---|---|
| Uses \\( f(n)=h(n) \\) | Uses \\( f(n)=g(n)+h(n) \\) |
| Ignores cost already paid | Balances past cost and future estimate |
| Often fast but easily misled | More reliable when heuristic is suitable |
| Not generally optimal | Optimal under standard heuristic conditions |

### 17.4 BFS versus UCS

| BFS | UCS |
|---|---|
| Expands lowest-depth node | Expands lowest-path-cost node |
| Queue | Priority queue |
| Optimal only for equal step costs | Optimal for appropriate non-negative costs |
| Treats all actions equally | Handles different action costs |

### 17.5 Tree search versus graph search

| Tree search | Graph search |
|---|---|
| Does not maintain a full explored set | Maintains an explored set |
| Can repeat states | Avoids repeated expansions |
| Can loop in cyclic spaces | Handles cycles more safely |
| Usually uses less bookkeeping memory | Requires memory for visited states |

### 17.6 General search versus local search

| General/path search | Local search |
|---|---|
| Maintains paths and usually a frontier | Usually maintains one or a few current states |
| Returns an action sequence | Primarily returns a final configuration |
| Useful for route planning | Useful for optimization and large CSPs |
| Examples: BFS, UCS, A* | Examples: hill climbing, min-conflicts |

---

## 18. Common Mistakes and Misconceptions

1. **Confusing state with node.** A node contains a state plus parent, action, cost, and depth.
2. **Calling BFS always optimal.** BFS is optimal only when step costs are equal.
3. **Testing a UCS goal too early.** The first generated goal need not be cheapest; accept it when selected for expansion/removal.
4. **Ignoring repeated states.** Cycles can make tree search repeat indefinitely.
5. **Writing only the solution to a CSP.** Examiners usually expect variables, domains, and constraints.
6. **Allowing leading zero in cryptarithmetic.** Leading letters cannot represent zero.
7. **Checking only rows and columns in n-queens.** Diagonal constraints are essential.
8. **Using `cutoff` as a synonym for `failure`.** A cutoff means a search limit stopped exploration.
9. **Assuming a heuristic is exact.** A heuristic is an estimate; admissibility means it does not overestimate.
10. **Defining a goal but not a goal test.** The formulation needs an executable condition for recognizing goal states.
11. **Including irrelevant state details.** Poor abstraction makes search unnecessarily large.
12. **Forgetting frontier updates in UCS/A*.** A newly discovered cheaper path may require updating an existing frontier entry.

---

## 19. Exam-Oriented Questions and Answers

### 19.1 Very short questions

#### Q1. What is a state?

A state is a representation of a possible configuration or situation of a problem at a particular point in problem solving.

#### Q2. What is a state space?

A state space is the set of all relevant or reachable states together with transitions created by legal actions.

#### Q3. Define a solution.

A solution is a sequence of legal actions that takes the agent from the initial state to a goal state.

#### Q4. Define an optimal solution.

An optimal solution is a valid solution with minimum total path cost.

#### Q5. What is a heuristic function?

A heuristic function \\( h(n) \\) estimates the cost of the cheapest path from node \\( n \\) to a goal.

#### Q6. What is the frontier?

The frontier is the collection of generated search nodes that are waiting to be expanded.

#### Q7. What is a CSP?

A CSP is a problem defined by variables, their domains, and constraints; its solution is a complete assignment satisfying all constraints.

#### Q8. What is the branching factor?

The branching factor is the average or maximum number of successor nodes generated from a state.

### 19.2 Short-answer questions

#### Q1. List the components of a well-defined problem.

A well-defined problem includes the initial state, legal actions, transition model, state space, goal test, step-cost function, and path-cost function.

#### Q2. Why is problem formulation important?

Problem formulation converts a real-world task into a precise representation that a search algorithm can process. Good formulation retains necessary information while removing irrelevant details, reducing search effort and defining what counts as an optimal solution.

#### Q3. Differentiate a state-space graph and a search tree.

A state-space graph represents each distinct problem state once and connects states through legal transitions. A search tree represents the paths generated by an algorithm, so the same state may appear in several nodes reached through different paths.

#### Q4. Why is IDS often preferred to BFS when the solution depth is unknown?

IDS is complete and optimal for equal step costs like BFS, but its space requirement is linear in the solution depth rather than exponential. Repeated expansion of shallow levels is usually a small overhead.

#### Q5. Why is graph coloring a CSP?

Each graph vertex is a variable, available colors form its domain, and every edge creates a not-equal constraint between its endpoints. A valid coloring is a complete assignment satisfying all these constraints.

### 19.3 Long-answer templates

#### Q1. Explain problem formulation with an example.

A strong answer should include:

1. definition of problem formulation;
2. goal formulation and abstraction;
3. initial state;
4. states and state space;
5. actions and transition model;
6. goal test;
7. step/path cost;
8. a formal example such as route finding or water jug;
9. importance of selecting an appropriate representation.

#### Q2. Explain the n-queens problem as a CSP.

A strong answer should include:

1. problem statement;
2. variables \\( X_1,\ldots,X_n \\);
3. domain \\( \{1,\ldots,n\} \\);
4. row constraint \\( X_i \neq X_j \\);
5. diagonal constraint \\( |X_i-X_j| \neq |i-j| \\);
6. initial and goal states;
7. backtracking process;
8. a 4-queens example.

#### Q3. Explain general state-space search.

A strong answer should include:

1. definition of state-space search;
2. OPEN/frontier and CLOSED/explored set;
3. node selection;
4. goal testing;
5. expansion and successor generation;
6. duplicate-state checking;
7. frontier update for a cheaper path;
8. termination through solution or failure;
9. pseudocode;
10. explanation that the selection rule produces BFS, DFS, UCS, greedy, or A*.

#### Q4. Compare major uninformed search methods.

Define BFS, UCS, DFS, DLS, IDS, and bidirectional search. For each, state its frontier rule, completeness, optimality, time complexity, space complexity, major benefit, and limitation. End with the standard comparison table.

### 19.4 Practice problems

#### Problem 1: formulate a puzzle

A robot is placed at the top-left cell of a \\( 3\times3 \\) grid and must reach the bottom-right cell. It may move up, down, left, or right but cannot enter blocked cells. Formulate the problem.

**Answer outline:**

- State: robot coordinate \\( (r,c) \\)
- Initial state: \\( (1,1) \\)
- Actions: legal moves U, D, L, R
- Transition: update coordinate by one cell
- Goal test: \\( (r,c)=(3,3) \\)
- Step cost: 1 per move, or terrain-dependent cost
- State space: all reachable unblocked cells

#### Problem 2: CSP conversion

Three exams A, B, and C must be placed into two time slots. A conflicts with B, and B conflicts with C. Formulate as a CSP.

**Answer:**

- Variables: \\( A,B,C \\)
- Domains: \\( \{T_1,T_2\} \\)
- Constraints: \\( A\neq B \\), \\( B\neq C \\)
- A solution: \\( A=T_1, B=T_2, C=T_1 \\)

#### Problem 3: choose an algorithm

Which algorithm is suitable in each situation?

1. Equal action costs and shallow goal → **BFS**
2. Different positive action costs → **UCS**
3. Very limited memory and possibly deep goal → **DFS**, if incompleteness is acceptable
4. Unknown depth, equal costs, and limited memory → **IDS**
5. Good admissible heuristic and optimal path required → **A***
6. Only a valid large n-queens arrangement is needed → **min-conflicts** or CSP backtracking

---

## 20. Quick Revision Sheet

### 20.1 Must-memorize definitions

- **Problem:** formal description of initial state, actions, transitions, goal, and cost.
- **State:** representation of a possible problem configuration.
- **State space:** all relevant/reachable states and their transitions.
- **Solution:** action sequence from initial state to a goal.
- **Optimal solution:** solution with minimum path cost.
- **CSP:** variables + domains + constraints.
- **Completeness:** guaranteed to find a solution if one exists.
- **Optimality:** guaranteed to return a least-cost solution.
- **Heuristic:** estimated remaining cost to a goal.

### 20.2 Must-memorize formulas

General problem:

\\[ P = \langle S,A,T,s_0,G,c \rangle \\]

Path cost:

\\[ g(n)=\sum c(s_{i-1},a_i,s_i) \\]

CSP:

\\[ CSP=\langle X,D,C\rangle \\]

A*:

\\[ f(n)=g(n)+h(n) \\]

Admissibility:

\\[ h(n)\leq h^*(n) \\]

N-queens diagonal constraint:

\\[ |X_i-X_j|\neq|i-j| \\]

Water-jug feasibility:

\\[ \gcd(M,N)\mid d \\]

Effective branching factor:

\\[ N+1=1+b^*+(b^*)^2+\cdots+(b^*)^d \\]

### 20.3 One-line algorithm recall

- **BFS:** shallowest first; queue.
- **UCS:** cheapest path first; priority by \\( g \\).
- **DFS:** deepest first; stack.
- **DLS:** DFS with a depth limit.
- **IDS:** DLS with increasing limits.
- **Greedy:** apparently closest to goal; priority by \\( h \\).
- **A*:** cheapest estimated complete path; priority by \\( g+h \\).
- **Backtracking:** assign, check, recurse, undo on failure.

