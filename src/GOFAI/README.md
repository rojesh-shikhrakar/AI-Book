# Good Old-Fashioned AI (GOFAI)

GOFAI, aka symbolic AI, is the classical approach popularize in 1950s - 1980s to solves problems by explicitly manipulating logical symbols and pre-defined rules. It powers expert systems and decision-trees, offering high transparency compared to modern statistical methods like machine learning. There are different approaches for symbolic and rule based approaches that doesn't learn from data:

## Search & Planning

* Uninformed Search: Brute-force pathfinding without domain guidance (e.g., Breadth-First, Depth-First search, Depth-Limited Search, Bi-directional Search).
* Informed (Heuristic) Search: Search using human-coded hints to find goals faster (e.g., Greedy Search, A* Search).
* Adversarial Search: Tree search designed for multi-player games with competing interests (e.g., Minimax).
* Classical Planning & STRIPS: Deconstructing goals into explicit preconditions, actions, and post-effects.
* Constraint Satisfaction Problems (CSPs): Finding states that satisfy strict, predefined constraints (e.g., Sudoku solvers).

## Knowledge-Based & Expert Systems

* Production Systems: Systems using "IF-THEN" rules to deduce conclusions from facts.
* Expert Systems: Programs mimicking human experts by querying a vast, hardcoded domain database.
* Frame-Based Systems: Organizes knowledge into "frames" representing objects, attributes, and relationships.
* Semantic Networks: Graphs representing concepts as nodes and logical relationships as edges.
* Ontologies & Knowledge Graphs: Formal, structured frameworks defining entities and their exact relationships. 

## Logic & Formal Reasoning

* Propositional Logic: Systems evaluating true/false statements using logical operators (AND, OR, NOT).
* First-Order Predicate Logic: Advanced logic incorporating objects, properties, relations, and quantifiers.
* Fuzzy Logic: Logic handling partial truth values between completely false (0) and completely true (1).
* Automated Theorem Proving: Using formal logic to mathematically prove or disprove theorems automatically.
* Description Logics: Decidable fragments of first-order logic used to conceptualize domain knowledge. 

## Language & Grammar Approaches

* Definite Clause Grammars (DCG): Language parsing based strictly on hardcoded, formal grammatical rules.
* Chomsky Hierarchy Parsers: Processing text using rigid, structural syntax trees without statistical context. 
