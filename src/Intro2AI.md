# Intro to AI

## Intelligence, Foundations, Applications, and Intelligent Agents

> **Purpose:** These notes are designed for theory examinations, viva preparation, and last-minute revision. They explain the concepts, distinguish commonly confused terms, provide examples, and show how to structure exam answers.

---

## Syllabus Coverage

This chapter covers:

1. Intelligence, intelligent behavior, and artificial intelligence
2. Understanding AI through thought processes and behavior
3. Hard/Strong AI and Soft/Weak AI
4. Foundations of AI
5. Applications of AI
6. Intelligent agents
7. Structure and properties of intelligent agents
8. Types of agents:
   - Simple reflex agent
   - Model-based reflex agent
   - Goal-based agent
   - Utility-based agent
   - Learning agent
9. Types of environments:
   - Deterministic and stochastic
   - Static and dynamic
   - Observable and partially/semi-observable
   - Single-agent and multi-agent

---

## Learning Objectives

After studying this unit, a student should be able to:

- define intelligence, intelligent behavior, and artificial intelligence;
- explain the four major approaches to defining AI;
- distinguish strong AI from weak AI;
- describe the disciplines that contributed to the development of AI;
- identify important real-world applications of AI;
- define an agent, rational agent, percept, percept sequence, and environment;
- represent an intelligent task using PEAS;
- explain the structure and properties of an intelligent agent;
- compare the five major types of agents;
- classify an environment along several independent dimensions; and
- select a suitable agent type for a given environment.

---

# 1.1 Intelligence, Intelligent Behavior, and Artificial Intelligence

## 1. Intelligence

### Definition

**Intelligence** is the ability of an entity to acquire and apply knowledge so that it can understand situations, learn from experience, reason, solve problems, adapt to change, and act effectively toward goals.

There is no single universally accepted definition of intelligence. Different fields emphasize different abilities. Psychology may emphasize learning, memory, and adaptation; computer science may emphasize problem solving and goal achievement; philosophy may emphasize reasoning, understanding, and consciousness.

### Major Components of Intelligence

Intelligence usually includes the following abilities:

| Component | Meaning | Example |
|---|---|---|
| Perception | Obtaining and interpreting information from the environment | Recognizing a pedestrian in a camera image |
| Learning | Improving through experience or data | A spam filter improving from labeled emails |
| Memory | Storing and retrieving useful information | Remembering a previously visited route |
| Reasoning | Drawing conclusions from facts or rules | Inferring that a wet road may be slippery |
| Problem solving | Finding a sequence of actions that produces a solution | Solving a maze |
| Planning | Organizing future actions before performing them | Choosing a delivery route with several stops |
| Communication | Exchanging meaningful information | Answering a question in natural language |
| Adaptation | Changing behavior when conditions change | Rerouting when a road is blocked |
| Decision-making | Selecting an action among alternatives | Choosing whether a robot should move or stop |
| Goal-directed action | Acting to achieve a desired outcome | A chess program trying to win the game |

### Important Point

Intelligence is more than performing a calculation quickly. A calculator is fast and accurate, but it normally does not perceive, learn, adapt, or select its own goals. Intelligent systems combine several abilities and use them appropriately in context.

---

## 2. Intelligent Behavior

### Definition

**Intelligent behavior** is observable behavior that demonstrates effective perception, reasoning, learning, adaptation, communication, problem solving, or goal achievement.

An entity shows intelligent behavior when it does not merely produce an action, but produces an action appropriate to its situation and objectives.

### Characteristics of Intelligent Behavior

An intelligent entity should be able to demonstrate some or all of the following:

1. **Goal orientation:** It acts to achieve a desired result.
2. **Rational decision-making:** It selects actions expected to produce good outcomes.
3. **Responsiveness:** It reacts to changes in the environment.
4. **Learning:** It improves using experience or feedback.
5. **Adaptability:** It changes its strategy when old behavior is no longer effective.
6. **Reasoning:** It uses available information to reach conclusions.
7. **Handling uncertainty:** It can act even when information is incomplete or noisy.
8. **Communication:** It can understand or produce meaningful messages when required.
9. **Autonomy:** It can operate with limited direct human control.
10. **Persistence:** It continues working toward its goal while responding to obstacles.

### Examples

- A navigation application detects traffic and recommends a new route.
- A robot vacuum detects an obstacle, changes direction, and remembers cleaned areas.
- A medical decision-support system analyzes symptoms and suggests possible diagnoses.
- A game-playing program predicts an opponent's move and changes its strategy.

### Intelligence Versus Intelligent Behavior

| Intelligence | Intelligent behavior |
|---|---|
| Refers to the underlying capacity or ability | Refers to the actions through which the capacity is observed |
| May involve internal thought, understanding, or knowledge | Is judged mainly from external performance |
| Difficult to measure directly | Can be evaluated through tasks and outcomes |
| Example: ability to reason | Example: solving a logic problem correctly |

> **Exam insight:** Behavior alone may not prove genuine understanding. A system might produce human-like answers through computation without possessing human-like consciousness. This issue is central to the debate between weak and strong AI.

---

## 3. Artificial Intelligence

### Definition

**Artificial Intelligence (AI)** is the branch of computer science concerned with creating systems that can perceive, reason, learn, communicate, make decisions, and act to achieve goals—activities normally associated with intelligence.

A useful agent-oriented definition is:

> AI is the study and design of rational agents that perceive their environments and select actions expected to achieve their objectives.

### Main Goals of AI

AI aims to build systems that can:

- represent knowledge;
- reason and draw inferences;
- solve problems;
- plan sequences of actions;
- learn from data and experience;
- understand and generate language;
- perceive images, sound, and other signals;
- interact with humans or other agents;
- operate autonomously; and
- make effective decisions under uncertainty.

### AI Is an Interdisciplinary Field

AI is not only programming. It combines concepts from computer science, mathematics, philosophy, psychology, neuroscience, linguistics, economics, control theory, statistics, and engineering.

### AI, Machine Learning, and Deep Learning

These terms are related but not identical:

| Term | Meaning | Relationship |
|---|---|---|
| Artificial Intelligence | Broad field concerned with creating intelligent systems | Largest set |
| Machine Learning | Methods that enable systems to improve from data or experience | Subfield of AI |
| Deep Learning | Machine learning based on multilayer neural networks | Subfield of machine learning |

Thus:

\\[ \text{Deep Learning} \subset \text{Machine Learning} \subset \text{Artificial Intelligence} \\]

Not every AI system uses machine learning. For example, a rule-based expert system may use logical rules without learning from data.

---

## 4. Four Approaches to Understanding AI

AI can be understood by asking two questions:

1. Is the system concerned with its **internal thought process** or its **external behavior**?
2. Is the standard based on **human performance** or **rational/ideal performance**?

This produces four classical approaches.

| | Human standard | Rational standard |
|---|---|---|
| **Thought process** | Thinking humanly | Thinking rationally |
| **Behavior** | Acting humanly | Acting rationally |

---

### 4.1 Thinking Humanly: The Cognitive Modeling Approach

#### Meaning

The aim is to create machines whose internal thinking processes resemble human thinking.

The central question is:

> How do human beings actually think, learn, remember, and solve problems?

#### Methods

Researchers may study human cognition through:

- introspection—observing one's own thoughts;
- psychological experiments;
- reaction-time studies;
- brain imaging and neuroscience;
- cognitive models and computer simulations.

#### Example

A program designed to solve a puzzle using the same kinds of steps, mistakes, and memory limitations as a human learner.

#### Strength

It helps explain human cognition and supports the development of cognitively realistic systems.

#### Limitation

Human thinking is difficult to observe directly, varies across individuals, and is not always rational or efficient.

---

### 4.2 Thinking Rationally: The Laws-of-Thought Approach

#### Meaning

The aim is to make a machine reason correctly using formal rules of logic.

The central question is:

> What conclusions logically follow from the available facts?

#### Example

Given:

1. All humans are mortal.
2. Ram is a human.

The system concludes:

3. Ram is mortal.

#### Strength

Logic provides a precise formal language for representing knowledge and proving correct conclusions.

#### Limitations

- Real-world knowledge is often incomplete, uncertain, or ambiguous.
- Not all intelligent behavior results from explicit logical deduction.
- A logically correct solution may require too much computation.
- Rational action sometimes must occur before complete reasoning is possible.

---

### 4.3 Acting Humanly: The Turing-Test Approach

#### Meaning

The aim is to make a machine behave in a way that is indistinguishable from human behavior.

#### The Turing Test

In the classical Turing Test, a human evaluator communicates through text with a human and a machine without knowing which is which. If the evaluator cannot reliably distinguish the machine from the human, the machine is considered to have demonstrated human-like conversational behavior.

To perform well, a machine requires:

- **natural language processing** to communicate;
- **knowledge representation** to store information;
- **reasoning** to answer questions and draw conclusions; and
- **machine learning** to adapt and improve.

The **Total Turing Test** extends the task to physical interaction and would additionally require:

- computer vision and other perception; and
- robotics and manipulation.

#### Strength

It provides a practical, behavior-based method of discussing machine intelligence.

#### Limitations

- Imitating a human is not the same as reasoning correctly.
- Human behavior includes errors and irrationality.
- Passing a conversational test does not necessarily prove consciousness or genuine understanding.
- Some intelligent systems solve valuable problems without behaving like humans.

---

### 4.4 Acting Rationally: The Rational-Agent Approach

#### Meaning

The aim is to build an agent that chooses actions expected to achieve the best result, given its percepts, knowledge, and available resources.

The central question is:

> What action should the agent perform now to maximize its expected performance?

#### Example

An autonomous vehicle brakes when a pedestrian enters the road because braking is expected to maximize safety, even if a human driver might react differently.

#### Why This Approach Is Widely Used

- It focuses on useful outcomes, not human imitation.
- It can use logic, probability, learning, optimization, and heuristics.
- It supports decision-making under uncertainty.
- It provides a clear evaluation criterion through a performance measure.

#### Limitation

Perfect rationality may be impossible because time, data, memory, and computing power are limited. Practical agents therefore use **bounded rationality**: they attempt to make the best feasible decision with available resources.

---

## 5. Comparison of the Four Approaches

| Approach | Main concern | Standard | Typical question | Major difficulty |
|---|---|---|---|---|
| Thinking humanly | Internal cognitive process | Actual human thought | Does it think as humans think? | Human thought is difficult to observe |
| Thinking rationally | Correct reasoning | Formal logic | Does it derive valid conclusions? | Uncertainty and computational cost |
| Acting humanly | Observable behavior | Human imitation | Does it behave like a human? | Imitation does not prove understanding |
| Acting rationally | Effective action | Goal achievement | Does it choose the best expected action? | Limited information and resources |

### Short Exam Answer

If asked, **“Explain AI based on thought process and behavior,”** use this order:

1. Introduce the two dimensions: thought versus behavior, and human versus rational.
2. Name all four approaches.
3. Define each approach.
4. Give one example and one limitation for each.
5. Conclude that modern AI commonly favors the rational-agent approach because it is general and outcome-oriented.

---

## 6. Hard/Strong AI and Soft/Weak AI

### Terminology Note

**Strong AI** and **weak AI** are established philosophical terms. Some course materials use **hard AI** as a synonym for strong AI and **soft AI** as a synonym for weak AI. However, “hard AI” and “soft AI” are not used consistently in every source. In an examination, follow the terminology used in the course syllabus while explaining the meaning clearly.

---

### 6.1 Strong AI, Also Called Hard AI in Some Texts

**Strong AI** is the view or goal that a properly designed machine could possess genuine intelligence: it could actually understand, think, reason, and possibly have mental states or consciousness rather than merely simulate them.

#### Characteristics

- genuine understanding rather than only output generation;
- general reasoning across different domains;
- transfer of knowledge from one task to another;
- flexible adaptation to unfamiliar situations;
- potentially self-awareness or consciousness, depending on the definition;
- intelligence comparable to or beyond broad human intelligence.

#### Status

Strong AI remains a philosophical and scientific goal. There is no generally accepted evidence that present-day deployed AI systems possess human-like consciousness or genuine understanding in the strong philosophical sense.

#### Example

A hypothetical artificial system that can learn any intellectual task, understand meaning, form its own rich model of the world, and reason flexibly across medicine, law, art, engineering, and daily life.

---

### 6.2 Weak AI, Also Called Soft AI in Some Texts

**Weak AI** refers to systems designed to perform particular intelligent tasks or simulate aspects of intelligence without requiring the claim that the system genuinely understands or is conscious.

Weak AI is often called **narrow AI** when it is specialized for a limited task or domain.

#### Characteristics

- task-specific or domain-specific;
- operates within defined boundaries;
- may perform a task better than humans;
- does not necessarily understand the task as a human does;
- usually cannot transfer its abilities freely to unrelated domains;
- represents the practical form of most deployed AI systems.

#### Examples

- spam filters;
- face-recognition systems;
- recommendation engines;
- speech-recognition software;
- chess-playing programs;
- medical image classifiers;
- customer-service chatbots.

---

### 6.3 Strong/Hard AI Versus Weak/Soft AI

| Basis | Strong/Hard AI | Weak/Soft AI |
|---|---|---|
| Main claim or goal | Machine genuinely thinks or understands | Machine performs or simulates an intelligent task |
| Scope | General and flexible | Usually narrow or specialized |
| Consciousness | May be included in the definition | Not required |
| Transfer across domains | Expected to be broad | Usually limited |
| Current status | Hypothetical or unproven | Widely used in practice |
| Example | Human-level general artificial mind | Voice assistant, recommender, spam filter |

### Do Not Confuse These Terms

- **Strong AI** is not simply “very accurate AI.” A narrow chess system may be extremely powerful but still be weak/narrow AI.
- **Weak AI** does not mean poor quality. It means limited purpose or no claim of genuine mentality.
- **Artificial General Intelligence (AGI)** concerns broad, transferable capability. **Strong AI** is a philosophical claim about genuine mind or understanding. The terms overlap in casual use but are not perfectly identical.

---

# 1.2 Foundations of Artificial Intelligence

AI emerged from many disciplines. Each foundation supplied questions, theories, or tools used in intelligent systems.

## 1. Philosophy

### Contribution

Philosophy asks fundamental questions about knowledge, reasoning, mind, language, and morality.

Important contributions include:

- formal logic and valid reasoning;
- the relationship between mind and matter;
- the possibility of mechanical reasoning;
- theories of knowledge and belief;
- rational action;
- ethics and responsibility.

### Questions Relevant to AI

- Can a machine think?
- What is knowledge?
- What does it mean to understand something?
- Is intelligent behavior sufficient evidence of intelligence?
- Can decisions be morally right or wrong when made by machines?

### AI Connection

Knowledge representation, logical inference, machine ethics, explainability, and debates about consciousness all depend on philosophical ideas.

---

## 2. Mathematics and Statistics

### Contribution

Mathematics gives AI precise tools for reasoning, computation, uncertainty, learning, and optimization.

Important areas include:

| Mathematical area | Contribution to AI |
|---|---|
| Logic | Representation of facts, rules, and valid inference |
| Probability | Reasoning under uncertainty |
| Statistics | Learning patterns from samples and estimating unknown quantities |
| Linear algebra | Vectors, matrices, neural networks, and transformations |
| Calculus | Optimization and training of learning models |
| Discrete mathematics | Graphs, search spaces, relations, and combinatorics |
| Optimization | Selecting the best solution under constraints |
| Theory of computation | What can be computed and with what resources |

### AI Connection

Bayesian networks, neural networks, search algorithms, regression, classification, and reinforcement learning all rely heavily on mathematics.

---

## 3. Economics and Decision Theory

### Contribution

Economics studies how agents make choices when resources are limited and outcomes have different values.

Important ideas include:

- utility;
- preferences;
- cost-benefit analysis;
- decision-making under uncertainty;
- game theory;
- incentives and strategic interaction;
- operations research.

### AI Connection

Utility-based agents, automated negotiation, auctions, recommender systems, resource allocation, and multi-agent systems use economic principles.

---

## 4. Neuroscience

### Contribution

Neuroscience studies how the brain and nervous system process information.

It has inspired:

- artificial neurons;
- neural networks;
- parallel distributed processing;
- learning through changing connection strengths;
- perception and motor-control models.

### Important Caution

An artificial neural network is a mathematical model inspired by some features of biological neurons. It is not a complete simulation of the human brain.

---

## 5. Psychology and Cognitive Science

### Contribution

Psychology studies behavior and mental processes such as perception, memory, learning, decision-making, and problem solving. Cognitive science combines psychology, AI, linguistics, philosophy, neuroscience, and related areas to study the mind.

### AI Connection

- cognitive architectures;
- human-like problem-solving models;
- learning theories;
- attention and memory models;
- human-computer interaction;
- user modeling.

---

## 6. Computer Engineering and Computer Science

### Contribution

Computer engineering provides the hardware and system infrastructure needed to execute AI algorithms efficiently.

Important contributions include:

- processors and memory;
- graphics processing units and AI accelerators;
- sensors and embedded systems;
- programming languages;
- data structures and algorithms;
- databases and distributed systems;
- cloud and edge computing;
- robotics hardware.

### AI Connection

Even a sound AI theory is not useful in practice unless it can run with acceptable speed, memory, energy use, reliability, and cost.

---

## 7. Control Theory and Cybernetics

### Contribution

Control theory studies how a system can maintain desired behavior using feedback. Cybernetics studies communication and control in machines and living systems.

A feedback system generally:

1. observes the current state;
2. compares it with a desired state;
3. calculates an error;
4. performs a corrective action; and
5. observes the result again.

### AI Connection

Autonomous vehicles, industrial robots, drones, thermostats, and learning agents all use feedback concepts.

---

## 8. Linguistics

### Contribution

Linguistics studies the structure, meaning, and use of language.

Important areas include:

- phonetics and phonology—speech sounds;
- morphology—word formation;
- syntax—sentence structure;
- semantics—meaning;
- pragmatics—meaning in context;
- discourse—connections across sentences.

### AI Connection

Natural language processing, speech recognition, translation, question answering, dialogue systems, and information extraction use linguistic knowledge.

---

## 9. How the Foundations Work Together

Consider a self-driving vehicle:

| Foundation | Role in the vehicle |
|---|---|
| Philosophy | Defines rational and ethically acceptable behavior |
| Mathematics | Supports geometry, probability, and optimization |
| Economics | Helps evaluate cost, risk, and utility trade-offs |
| Neuroscience | Inspires perception and learning models |
| Psychology | Helps predict drivers and pedestrians |
| Computer engineering | Supplies sensors, processors, and embedded systems |
| Control theory | Controls steering, speed, and braking through feedback |
| Linguistics | Supports voice commands and language-based interaction |

> **Key exam point:** The foundations are complementary. A real AI system usually depends on several foundations at the same time.

---

# 1.3 Applications of Artificial Intelligence

AI is used where tasks require perception, prediction, classification, language, decision-making, planning, optimization, or autonomous action.

## 1. Expert Systems and Decision Support

An **expert system** attempts to reproduce the decision-making knowledge of a human specialist in a limited domain.

Typical components include:

- a knowledge base containing facts and rules;
- an inference engine that applies rules;
- a user interface; and
- sometimes an explanation facility.

Applications include equipment diagnosis, credit assessment, tax guidance, and technical troubleshooting.

---

## 2. Natural Language Processing

**Natural Language Processing (NLP)** enables computers to process, understand, or generate human language.

Applications include:

- machine translation;
- chatbots and virtual assistants;
- sentiment analysis;
- text summarization;
- spell and grammar checking;
- search engines;
- question answering;
- information extraction.

Challenges include ambiguity, context, sarcasm, multilingual variation, and cultural meaning.

---

## 3. Speech Processing

AI can convert speech to text, text to speech, or identify features of spoken audio.

Applications include:

- voice typing;
- voice assistants;
- call-center transcription;
- speaker identification;
- accessibility tools;
- real-time captioning.

Challenges include background noise, accent variation, code-switching, and limited data for low-resource languages.

---

## 4. Computer Vision

**Computer vision** enables machines to analyze images and video.

Applications include:

- face and object recognition;
- medical image analysis;
- quality inspection in factories;
- traffic monitoring;
- crop-disease detection;
- document scanning and OCR;
- satellite-image analysis.

---

## 5. Robotics and Autonomous Systems

Robotics combines perception, planning, control, and physical action.

Applications include:

- industrial assembly robots;
- warehouse robots;
- agricultural robots;
- surgical robots;
- drones;
- autonomous vehicles;
- search-and-rescue robots.

Robotics is challenging because the physical world is dynamic, uncertain, and only partially observable.

---

## 6. Healthcare

AI applications in healthcare include:

- disease-risk prediction;
- medical image analysis;
- clinical decision support;
- drug discovery;
- patient monitoring;
- appointment and resource scheduling;
- personalized treatment recommendations.

Important concerns include patient privacy, bias, reliability, explainability, regulation, and the need for professional oversight.

---

## 7. Finance and Banking

Applications include:

- fraud detection;
- credit-risk assessment;
- anti-money-laundering monitoring;
- customer-service chatbots;
- document processing;
- market analysis;
- personalized financial recommendations.

Errors can affect people's rights and opportunities, so fairness, security, transparency, and auditability are important.

---

## 8. Education

Applications include:

- adaptive learning systems;
- automated feedback;
- intelligent tutoring;
- question generation;
- learning analytics;
- accessibility and translation;
- administrative automation.

AI should support, not automatically replace, teachers' professional judgment. Student privacy, academic integrity, and unequal access must be considered.

---

## 9. Agriculture

Applications include:

- crop-disease detection;
- yield prediction;
- irrigation optimization;
- soil and weather analysis;
- livestock monitoring;
- precision spraying;
- agricultural robots and drones.

In Nepal and similar contexts, practical challenges include small farms, difficult terrain, weak connectivity, limited local datasets, and affordability.

---

## 10. Transportation and Logistics

Applications include:

- route optimization;
- traffic prediction;
- fleet management;
- delivery scheduling;
- driver-assistance systems;
- autonomous vehicles;
- predictive maintenance.

---

## 11. Manufacturing

Applications include:

- predictive maintenance;
- visual quality control;
- production scheduling;
- demand forecasting;
- process optimization;
- industrial robots;
- supply-chain planning.

---

## 12. E-Commerce and Entertainment

Applications include:

- recommendation systems;
- personalized advertising;
- demand forecasting;
- dynamic content selection;
- game-playing agents;
- automated moderation;
- content generation.

---

## 13. Cybersecurity

Applications include:

- anomaly detection;
- malware classification;
- phishing detection;
- network-intrusion detection;
- security-log analysis;
- automated incident prioritization.

AI can strengthen defense, but attackers can also use AI. Security systems must be continuously monitored and updated.

---

## 14. Public Services, Environment, and Disaster Management

Applications include:

- flood and landslide risk prediction;
- forest-fire detection;
- air-quality monitoring;
- disaster-response planning;
- energy-demand forecasting;
- public-resource allocation;
- satellite-based environmental monitoring.

---

## 15. Benefits and Limitations of AI Applications

### Benefits

- processes large amounts of data;
- operates quickly and consistently;
- automates repetitive or hazardous work;
- finds patterns difficult for humans to detect;
- supports prediction and decision-making;
- provides personalized services;
- can operate continuously.

### Limitations and Risks

- data bias and unfair outcomes;
- privacy violations;
- lack of explainability;
- errors in unfamiliar situations;
- security vulnerabilities;
- overdependence on automation;
- job and skill changes;
- high computing and energy costs;
- unclear accountability;
- misinformation or harmful generated content.

> **Exam conclusion:** AI is valuable when combined with suitable data, clear objectives, human oversight, evaluation, security, and ethical safeguards.

---

# 1.4 Intelligent Agents

## 1. Introduction to Agents

### Definition of an Agent

An **agent** is anything that perceives its environment through **sensors** and acts upon that environment through **actuators**.

```mermaid
flowchart LR
    E1[Environment] -->|Percepts| S[Sensors]
    S --> A[Agent]
    A --> C[Actuators]
    C -->|Actions| E1
```

### Examples

| Agent | Sensors | Actuators |
|---|---|---|
| Human | Eyes, ears, skin, nose, tongue | Hands, legs, mouth, muscles |
| Robot | Camera, lidar, microphone, touch sensor | Wheels, arms, gripper, speaker |
| Self-driving car | Cameras, radar, lidar, GPS, speed sensors | Steering, accelerator, brake, signals |
| Software agent | Keyboard input, files, APIs, network messages | Screen output, files, API calls, messages |
| Thermostat | Temperature sensor | Heater or cooling switch |

---

## 2. Essential Agent Terms

### Percept

A **percept** is the information an agent receives from its environment at a particular moment.

Example: “The square in front of the robot contains an obstacle.”

### Percept Sequence

A **percept sequence** is the complete history of everything the agent has perceived.

An intelligent action may depend on the whole percept sequence, not only the current percept.

### Action

An **action** is an operation performed by the agent through its actuators.

Example: move forward, turn left, display a message, or apply the brake.

### Agent Function

The **agent function** is an abstract mapping from percept sequences to actions:

\\[ f: P^* \rightarrow A \\]

where:

- \\( P^* \\) is the set of all possible percept sequences; and
- \\( A \\) is the set of possible actions.

### Agent Program

The **agent program** is the actual algorithm that implements the agent function.

### Architecture

The **architecture** is the physical or software platform on which the agent program runs.

Examples include a computer, mobile phone, robot body, embedded controller, or cloud server.

### Relationship

\\[ \text{Agent} = \text{Architecture} + \text{Agent Program} \\]

The agent function is the abstract specification; the agent program is its implementation; the architecture provides the computing and physical platform.

---

## 3. Rational Agent

A **rational agent** chooses the action expected to maximize its performance measure, based on:

1. the percept sequence received so far;
2. the agent's built-in and learned knowledge;
3. the actions available to the agent; and
4. the expected consequences of those actions.

### Rationality Is Not Omniscience

A rational agent does not need to know the actual future. It chooses the best expected action using the information available at the time.

For example, a navigation system may recommend the route that currently appears fastest. If an unexpected accident later blocks the route, the earlier decision was not necessarily irrational.

### Rationality Is Not Perfection

Rationality judges the quality of the decision process given available evidence. Perfection judges the outcome after it occurs. A rational action can still produce an unfortunate result because the environment may be uncertain.

### Bounded Rationality

Real agents have limited time, memory, energy, and computational power. **Bounded rationality** means making the best feasible decision within those limits.

---

## 4. Performance Measure

A **performance measure** is the criterion used to evaluate how successfully an agent behaves.

Examples:

- robot vacuum: cleanliness, time, energy use, and collision avoidance;
- self-driving car: safety, legality, comfort, travel time, and fuel efficiency;
- medical assistant: diagnostic accuracy, patient safety, timeliness, and fairness.

### Good Performance Measures

A good measure should evaluate the desired result, not merely a convenient activity.

Bad measure: number of movements made by a cleaning robot.

Better measure: amount of dirt removed while minimizing collisions, time, and energy.

If the measure rewards the wrong thing, an agent may optimize the score without achieving the real objective.

---

## 5. PEAS Description

**PEAS** is a framework for specifying an intelligent agent's task environment:

- **P — Performance measure:** How is success evaluated?
- **E — Environment:** Where does the agent operate?
- **A — Actuators:** How can the agent act?
- **S — Sensors:** How does the agent perceive?

### Example 1: Autonomous Taxi

| PEAS element | Description |
|---|---|
| Performance | Safety, legality, passenger comfort, speed, fuel efficiency, profit |
| Environment | Roads, traffic, pedestrians, passengers, weather, maps, signals |
| Actuators | Steering, accelerator, brake, horn, indicators, display |
| Sensors | Cameras, lidar, radar, GPS, speedometer, microphones, engine sensors |

### Example 2: Medical Diagnosis Assistant

| PEAS element | Description |
|---|---|
| Performance | Diagnostic accuracy, patient safety, appropriate referrals, low delay |
| Environment | Patients, hospitals, medical records, laboratory systems |
| Actuators | Display recommendations, issue alerts, request tests, generate reports |
| Sensors | Symptoms, medical history, test results, images, clinician input |

### Example 3: Crop-Monitoring Drone

| PEAS element | Description |
|---|---|
| Performance | Coverage, disease-detection accuracy, safety, battery use, time |
| Environment | Farms, crops, trees, terrain, wind, rain, people, obstacles |
| Actuators | Rotors, camera controls, sprayer if present, communication system |
| Sensors | RGB/multispectral camera, GPS, altitude sensor, IMU, battery sensor |

> **Exam technique:** When asked to design an agent, write PEAS before discussing its internal algorithm.

---

## 6. Structure of an Intelligent Agent

At the highest level, an intelligent agent contains:

1. **Sensors** to collect percepts;
2. **Internal processing or decision mechanism** to interpret percepts and select actions;
3. **Knowledge or internal state** when past information is required;
4. **Goals, utility, or performance criteria** to guide decisions;
5. **Learning mechanism** when the agent must improve; and
6. **Actuators** to execute actions.

### General Processing Cycle

1. Sense the environment.
2. Interpret the current percept.
3. Update internal state or knowledge.
4. Generate possible actions.
5. Evaluate the actions using rules, goals, or utility.
6. Select an action.
7. Execute the action.
8. Observe the result and repeat.

---

## 7. Properties of Intelligent Agents

### 7.1 Autonomy

An autonomous agent operates using its own percepts, knowledge, and experience rather than depending entirely on direct human instructions.

Greater autonomy generally means the agent can handle more situations without intervention.

### 7.2 Reactivity

A reactive agent notices changes in its environment and responds within a suitable time.

Example: a vehicle immediately brakes when an obstacle appears.

### 7.3 Proactiveness or Goal-Directedness

A proactive agent does not only react. It takes initiative, plans ahead, and performs actions that move it toward future goals.

Example: a delivery agent plans the next several destinations before starting.

### 7.4 Rationality

A rational agent selects the action expected to maximize its performance measure using available evidence.

### 7.5 Learning Ability

A learning agent improves its knowledge or behavior through experience, feedback, or data.

### 7.6 Adaptability

An adaptable agent changes its strategy when the environment, task, or user changes.

### 7.7 Social Ability

A socially capable agent communicates or coordinates with humans and other agents using a suitable language or protocol.

### 7.8 Persistence or Continuity

An agent may operate continuously and maintain relevant internal state across multiple interactions.

### 7.9 Robustness

A robust agent continues to behave acceptably despite noisy data, small errors, unexpected inputs, or component failures.

### 7.10 Situatedness

An agent is situated in an environment: its decisions are connected to what it senses and what it can actually do.

### Comparison: Reactive and Proactive Behavior

| Reactive behavior | Proactive behavior |
|---|---|
| Responds to a current event | Acts for a future objective |
| Often immediate | May require planning |
| Example: avoiding an obstacle | Example: selecting a route before travel |
| Essential for changing environments | Essential for long-term goals |

A capable intelligent agent often requires both.

---

# Types of Intelligent Agents

The five common agent types form a general progression from fixed reaction to adaptive learning.

| Agent type | Main basis for action | Internal state? | Goal? | Utility? | Learns? |
|---|---|---:|---:|---:|---:|
| Simple reflex | Current percept and rules | No | No | No | No |
| Model-based reflex | Current percept, state, and rules | Yes | No | No | No |
| Goal-based | State, future consequences, and goal | Yes | Yes | Not necessarily | No, unless extended |
| Utility-based | Expected utility of outcomes | Yes | Often | Yes | No, unless extended |
| Learning | Experience and feedback | Usually | May have | May have | Yes |

---

## 1. Simple Reflex Agent

### Definition

A **simple reflex agent** selects an action using only the current percept. It applies condition-action rules of the form:

> **IF** condition, **THEN** action.

### Working

1. Receive current percept.
2. Match it with a rule.
3. Perform the rule's action.

### Example

- IF the current square is dirty, THEN suck.
- IF the current square is clean, THEN move.

### Characteristics

- no memory of previous percepts;
- no internal model of the world;
- fast and simple;
- effective only when the correct action can be selected from the current percept.

### Advantages

- easy to design and implement;
- requires little memory and computation;
- responds quickly.

### Limitations

- fails when the current percept does not reveal all relevant information;
- cannot reason about unobserved parts of the world;
- may repeat actions or enter loops;
- cannot plan for future outcomes;
- normally does not learn.

### Suitable Environment

Simple reflex agents work best in fully observable, simple, mostly deterministic environments.

---

## 2. Model-Based Reflex Agent

### Definition

A **model-based reflex agent** maintains an internal state representing aspects of the environment that are not directly visible in the current percept.

It uses:

- the current percept;
- the previous internal state;
- knowledge of how the world changes; and
- knowledge of how its actions affect the world.

### Meaning of “Model”

The model is the agent's representation of how the environment works. It may include:

- **transition information:** how the world changes over time; and
- **action information:** how the agent's actions change the world.

### Example

A robot vacuum remembers which rooms it has already cleaned even when they are outside its current camera view.

### Advantages

- can function in partially observable environments;
- uses history to interpret the current situation;
- avoids some repeated or inconsistent behavior.

### Limitations

- the internal model may be incomplete or incorrect;
- state maintenance increases complexity;
- it still reacts through rules and does not necessarily plan toward a goal.

### Difference from Simple Reflex Agent

| Simple reflex | Model-based reflex |
|---|---|
| Uses only current percept | Uses current percept plus internal state |
| Has no memory | Maintains relevant history |
| Suitable for fully observable tasks | Can handle partial observability |
| Cannot represent unseen conditions | Estimates unseen parts of the environment |

---

## 3. Goal-Based Agent

### Definition

A **goal-based agent** selects actions by considering a desired goal and the future consequences of possible actions.

### Working

1. Determine the current state.
2. Identify the goal state.
3. Predict the outcomes of available actions.
4. Search or plan for a sequence that reaches the goal.
5. Perform the selected action.

### Example

A route-planning agent evaluates different roads to reach Pokhara from Kathmandu.

### Advantages

- flexible: the same knowledge can support different goals;
- supports planning and search;
- considers future states, not only immediate reactions;
- behavior can be explained in relation to a goal.

### Limitations

- search and planning can be computationally expensive;
- a goal only distinguishes success from failure;
- it may not distinguish between two successful solutions of different quality.

### Goal-Based Versus Reflex Agent

A reflex agent asks, “What rule matches now?” A goal-based agent asks, “Which action or action sequence will bring me closer to the goal?”

---

## 4. Utility-Based Agent

### Definition

A **utility-based agent** selects the action that maximizes expected utility. A **utility function** assigns a numerical value to a state or outcome according to how desirable it is.

If action outcomes are uncertain, the agent may choose action \\( a \\) using:

\\[ a^* = \arg\max_a \mathbb{E}[U \mid a, e] \\]

where:

- \\( U \\) is the utility of an outcome;
- \\( e \\) is the available evidence; and
- \\( \mathbb{E} \\) denotes expected value.

### Why Utility Is Needed

Several actions may achieve the same goal, but they may differ in:

- cost;
- time;
- safety;
- comfort;
- energy use;
- risk; or
- quality.

A utility function represents these preferences and trade-offs.

### Example

Two routes both reach the airport. Route A is shorter but risky in heavy rain. Route B is slightly longer but safer. A utility-based agent compares travel time, safety, cost, and risk rather than considering arrival alone.

### Advantages

- compares different successful outcomes;
- handles trade-offs;
- supports rational decisions under uncertainty;
- can balance multiple objectives.

### Limitations

- designing the correct utility function is difficult;
- objectives may conflict;
- expected-utility calculations can be expensive;
- a poorly designed utility may cause harmful optimization.

### Goal-Based Versus Utility-Based Agent

| Goal-based agent | Utility-based agent |
|---|---|
| Asks whether a goal is achieved | Measures how desirable each outcome is |
| Often treats goal states as success/failure | Ranks alternatives numerically |
| May accept any successful solution | Selects the most preferred expected solution |
| Less suited to complex trade-offs | Handles cost, risk, speed, comfort, and quality |

---

## 5. Learning Agent

### Definition

A **learning agent** improves its performance through experience, feedback, or observation.

It can start with incomplete knowledge and become more effective over time.

### Four Components of a Learning Agent

1. **Performance element:** Selects external actions.
2. **Learning element:** Improves the performance element.
3. **Critic:** Evaluates behavior against the performance standard and provides feedback.
4. **Problem generator:** Suggests exploratory actions that may produce useful new experience.

```mermaid
flowchart TD
    Env[Environment] -->|Percepts| PE[Performance Element]
    PE -->|Actions| Env
    Critic[Critic] -->|Feedback| LE[Learning Element]
    Env -->|Results| Critic
    LE -->|Improvements| PE
    PG[Problem Generator] -->|Exploratory suggestions| PE
```

### Component Explanation

#### Performance Element

This is the part currently responsible for deciding what the agent does.

#### Learning Element

This part uses experience to modify knowledge, rules, models, or decision policies.

#### Critic

The critic compares the result with the performance measure. It tells the learning element how well the agent is doing.

#### Problem Generator

The problem generator encourages exploration. It may suggest an action whose immediate result is uncertain but which can teach the agent something useful.

### Example

A game-playing agent:

- uses its performance element to select a move;
- receives a win/loss signal from the critic;
- changes its strategy through the learning element; and
- occasionally tries a new move suggested by the problem generator.

### Advantages

- improves with experience;
- adapts to new users or conditions;
- can discover patterns not fully specified by programmers;
- reduces the need to manually encode every rule.

### Limitations

- requires appropriate data or feedback;
- may learn bias or incorrect patterns;
- exploration may be costly or unsafe;
- learned behavior can be difficult to explain;
- performance can change as data changes.

### Important Point

“Learning agent” describes the ability to improve, while reflex, goal-based, and utility-based describe ways of selecting actions. A practical learning agent may therefore learn a model, goal policy, reflex rule, or utility estimate.

---

# Environment Types

## 1. Task Environment

A **task environment** is the external problem setting in which an agent perceives and acts. It includes everything relevant to the agent's decisions.

Environment properties strongly influence agent design. An agent that works well in a fully observable, static world may fail in a partially observable, dynamic one.

### Critical Exam Rule

Environment categories are **independent dimensions**, not one long list of mutually exclusive types. For example, chess is deterministic, static during a player's turn, fully observable, and multi-agent at the same time.

---

## 2. Deterministic Environment

### Definition

An environment is **deterministic** if the next state is completely determined by the current state and the agent's action.

Symbolically, if state \\( s \\) and action \\( a \\) always lead to one known next state:

\\[ s' = T(s,a) \\]

### Examples

- solving a standard puzzle with fixed rules;
- moving a chess piece according to game rules, ignoring the opponent's future choice;
- a simple calculator operation.

### Agent Design Implication

Planning is easier because an action has a predictable result.

---

## 3. Stochastic Environment

### Definition

An environment is **stochastic** if an action can lead to different outcomes with certain probabilities.

\\[ P(s' \mid s,a) \\]

describes the probability of reaching next state \\( s' \\) after action \\( a \\) in state \\( s \\).

### Examples

- driving in traffic;
- medical diagnosis and treatment;
- stock-market decision-making;
- a robot moving on a slippery surface;
- weather-dependent agriculture.

### Sources of Uncertainty

- sensor noise;
- unpredictable physical events;
- incomplete knowledge;
- hidden variables;
- actions of other agents.

### Agent Design Implication

The agent should use probability, expected utility, risk assessment, or learning rather than assuming one guaranteed outcome.

### Deterministic Versus Stochastic

| Deterministic | Stochastic |
|---|---|
| One predictable next state | Several possible next states |
| Exact transition model may be used | Probabilistic transition model may be used |
| Planning is comparatively simpler | Planning must consider uncertainty and risk |
| Example: fixed-rule puzzle | Example: autonomous driving |

---

## 4. Static Environment

### Definition

A **static environment** does not change while the agent is deciding what to do.

### Examples

- a crossword puzzle;
- analysis of a fixed stored image;
- an offline mathematical problem.

### Agent Design Implication

The agent may take more time to reason because the world waits during computation.

---

## 5. Dynamic Environment

### Definition

A **dynamic environment** can change while the agent is sensing, reasoning, or acting.

### Examples

- road traffic;
- robot football;
- financial markets;
- emergency response;
- a conversation with several participants.

### Agent Design Implication

The agent must continually update its state and respond in time. A perfect decision that arrives too late may be useless.

### Static Versus Dynamic

| Static | Dynamic |
|---|---|
| Does not change during deliberation | May change during deliberation |
| Time is usually less critical | Timely response is essential |
| One observation may remain valid | Observations may quickly become outdated |
| Example: crossword | Example: road traffic |

### Semi-Dynamic Environment

Some textbooks also describe a **semi-dynamic** environment: the world itself does not change while the agent deliberates, but the agent's performance score changes with time. Timed chess is a common example because the board remains unchanged during a player's turn while the clock continues to run.

Do not confuse **semi-dynamic** with **semi-observable**; they refer to different dimensions.

---

## 6. Fully Observable Environment

### Definition

An environment is **fully observable** when the agent's sensors provide all information relevant to choosing an action at each point.

### Examples

- chess, where the complete board is visible;
- tic-tac-toe;
- a digital puzzle whose full state is displayed.

### Agent Design Implication

The agent may not need to maintain estimates of hidden state, though memory may still help with strategy.

---

## 7. Partially Observable or Semi-Observable Environment

### Definition

An environment is **partially observable** when the agent cannot obtain all relevant state information. Some syllabi use **semi-observable** for the same idea.

Partial observability may occur because:

- sensors have limited range;
- measurements are noisy;
- parts of the environment are hidden;
- information is missing;
- the agent cannot observe another agent's internal state.

### Examples

- driving in fog;
- card games where opponents' cards are hidden;
- medical diagnosis where the true disease state is not directly visible;
- a robot working with limited camera coverage.

### Agent Design Implication

The agent should maintain an internal state or **belief state**, which represents what it thinks the world may currently be like.

### Fully Observable Versus Partially Observable

| Fully observable | Partially/semi-observable |
|---|---|
| All relevant state is available | Some relevant state is hidden or noisy |
| Current percept may be enough | History and estimation are important |
| Less need for an internal world model | Internal state or belief state is needed |
| Example: chess board | Example: driving in fog |

---

## 8. Single-Agent Environment

### Definition

A **single-agent environment** contains one agent whose performance does not depend on strategic interaction with another agent.

### Examples

- solving a crossword alone;
- classifying stored images;
- a robot exploring an empty maze;
- optimizing a fixed mathematical function.

Other objects may exist in the environment, but they are not agents pursuing their own goals in ways relevant to the task.

---

## 9. Multi-Agent Environment

### Definition

A **multi-agent environment** contains two or more agents whose actions affect one another's outcomes.

Agents may be:

- **cooperative**, working toward a shared goal;
- **competitive**, pursuing conflicting goals; or
- **mixed**, cooperating in some situations and competing in others.

### Examples

- chess: competitive;
- robot football: cooperative within teams and competitive between teams;
- road traffic: mixed coordination and competition;
- online auctions: strategic competition;
- warehouse robots: mostly cooperative coordination.

### Agent Design Implication

An agent may need communication, negotiation, coordination, opponent modeling, or game-theoretic reasoning.

### Single-Agent Versus Multi-Agent

| Single-agent | Multi-agent |
|---|---|
| One relevant decision-making agent | Several interacting decision-making agents |
| No strategic opponent or partner | Other agents' actions affect outcomes |
| Individual planning may be sufficient | Coordination or competition must be modeled |
| Example: crossword | Example: chess |

---

## 10. Environment Classification Examples

The exact classification can depend on how the task is defined. State assumptions when necessary.

| Task environment | Deterministic/Stochastic | Static/Dynamic | Observability | Agents |
|---|---|---|---|---|
| Crossword puzzle | Deterministic | Static | Fully observable | Single-agent |
| Chess without a clock | Deterministic rules | Static during a turn | Fully observable | Multi-agent |
| Timed chess | Deterministic rules | Semi-dynamic | Fully observable | Multi-agent |
| Poker | Stochastic/strategic uncertainty | Dynamic by turns | Partially observable | Multi-agent |
| Self-driving taxi | Stochastic | Dynamic | Partially observable | Multi-agent |
| Medical diagnosis | Stochastic | Can be dynamic | Partially observable | Often single-agent abstraction, but real care is multi-agent |
| Image classification on a fixed file | Deterministic task setting | Static | Fully observable relative to the file | Single-agent |
| Crop-monitoring drone | Stochastic | Dynamic | Partially observable | Often multi-agent when people, animals, or other drones matter |

### Why Classification May Vary

“Medical diagnosis” could be modeled as single-agent if only the diagnosis program is considered. It could be multi-agent if patients, clinicians, laboratories, and other systems make independent decisions. A strong exam answer briefly states the assumed task boundary.

---

# Matching Agent Types to Environments

| Environment condition | Suitable design response |
|---|---|
| Current percept contains everything needed | Simple reflex may be sufficient |
| Relevant information is hidden | Model-based state estimation is needed |
| A future target must be reached | Goal-based search or planning is useful |
| Several outcomes satisfy the goal with different quality | Utility-based comparison is useful |
| Rules or environment change over time | Learning is useful |
| Outcomes are uncertain | Probability and expected utility are useful |
| Environment changes rapidly | Reactive and real-time behavior is needed |
| Other agents influence results | Coordination, communication, or strategic reasoning is needed |

### Integrated Example: Delivery Robot

A delivery robot operates on a crowded campus.

- **Why not simple reflex only?** A current camera image does not reveal all obstacles or destinations.
- **Why model-based?** It must remember the map, its position, and temporarily hidden objects.
- **Why goal-based?** It must plan a path to the delivery location.
- **Why utility-based?** It must balance safety, time, battery use, and route difficulty.
- **Why learning?** It can improve travel-time estimates and obstacle prediction from experience.

Its environment is stochastic, dynamic, partially observable, and multi-agent.

This example shows that practical systems often combine several agent architectures.

---

# Common Misconceptions and Corrections

| Misconception | Correction |
|---|---|
| AI and machine learning are identical | Machine learning is one subfield of AI |
| Intelligence means speed | Intelligence includes reasoning, adaptation, learning, and effective action |
| Rational means always successful | Rational means choosing the best expected action from available information |
| A rational agent knows the future | Rationality does not require omniscience |
| Simple reflex agents have memory | They act only on the current percept |
| Model-based agents must learn | They maintain state, but learning is a separate capability |
| Goal-based and utility-based agents are the same | A goal marks desired states; utility ranks how desirable outcomes are |
| Weak AI is low-quality AI | Weak AI can be highly capable but limited in scope or does not claim genuine mentality |
| One environment can have only one type | Environment properties are independent dimensions |
| Fully observable means sensors are perfect in every possible sense | It means all information relevant to action selection is available |
| Stochastic means completely random | Outcomes have uncertainty; they may still follow probabilistic patterns |
| Learning always improves performance | Poor data, feedback, or objectives can make learning harmful |

---

# Exam-Oriented Answer Frameworks

## 1. How to Answer a 2-Mark Definition Question

Use:

1. one precise definition; and
2. one short example or distinguishing feature.

### Example: Define an Intelligent Agent

An intelligent agent is an entity that perceives its environment through sensors and acts upon the environment through actuators to achieve a performance objective. For example, a robot uses cameras as sensors and wheels as actuators to navigate.

---

## 2. How to Answer a 5-Mark Comparison Question

Use:

1. definitions of both terms;
2. a table with at least four bases of comparison;
3. one example of each; and
4. a concluding sentence.

Likely questions:

- Strong AI versus weak AI
- Thinking humanly versus acting humanly
- Simple reflex versus model-based reflex agent
- Goal-based versus utility-based agent
- Deterministic versus stochastic environment
- Fully observable versus partially observable environment

---

## 3. How to Answer a 10-Mark Long Question on Agent Types

Suggested structure:

1. Define an agent.
2. State the sensor–agent–actuator relationship.
3. Explain each of the five agent types.
4. For each type, include working principle, example, strength, and limitation.
5. Add a comparison table.
6. Conclude that real systems often combine several types.

---

## 4. How to Answer an Environment Classification Question

For each dimension:

1. name the property;
2. justify it using one sentence; and
3. state assumptions if the boundary is unclear.

### Example Question

Classify the environment of an autonomous taxi.

### Model Answer

An autonomous taxi works in a **stochastic** environment because the consequences of actions are not perfectly predictable. It is **dynamic** because traffic and pedestrians change while the system is deciding. It is **partially observable** because sensors have limited range and may be affected by weather or obstruction. It is **multi-agent** because other drivers, pedestrians, cyclists, and traffic controllers influence its outcomes.

---

# Practice Questions

## A. Very Short Answer Questions

1. Define intelligence.
2. What is intelligent behavior?
3. Define artificial intelligence.
4. What is a percept?
5. What is a percept sequence?
6. Define an agent function.
7. What is an agent program?
8. What is an actuator?
9. Define a rational agent.
10. What is bounded rationality?
11. Expand PEAS.
12. What is a condition-action rule?
13. What is an internal state?
14. Define a utility function.
15. What is a critic in a learning agent?
16. Define a stochastic environment.
17. What is partial observability?
18. Give one example of a multi-agent environment.

---

## B. Short Answer Questions

1. List and explain five components of intelligence.
2. Differentiate intelligence from intelligent behavior.
3. Explain the four approaches to AI.
4. What abilities are required to pass the classical Turing Test?
5. Differentiate strong AI and weak AI.
6. Explain the contribution of philosophy to AI.
7. Explain the contribution of mathematics and statistics to AI.
8. Describe any five applications of AI.
9. Differentiate an agent function, agent program, and architecture.
10. Explain the factors on which a rational action depends.
11. Describe PEAS for a robot vacuum.
12. Explain any five properties of intelligent agents.
13. Differentiate simple reflex and model-based reflex agents.
14. Why is utility needed when an agent already has a goal?
15. Explain the four components of a learning agent.
16. Why is a model-based agent useful in a partially observable environment?
17. Differentiate deterministic and stochastic environments.
18. Differentiate static and dynamic environments.
19. Explain cooperative and competitive multi-agent environments.

---

## C. Long Answer Questions

1. Define AI and explain the four approaches to understanding AI with examples, merits, and limitations.
2. Explain the major foundations of AI and show how they contribute to a practical intelligent system.
3. Discuss the applications, benefits, limitations, and ethical risks of AI.
4. Define an intelligent agent and explain its structure using sensors, percepts, agent program, architecture, and actuators.
5. Explain the five major types of intelligent agents with suitable examples and a comparison table.
6. Explain the structure of a learning agent and the role of each component.
7. Explain the major properties of task environments with suitable examples.
8. Prepare a PEAS description and environment classification for an autonomous taxi, medical assistant, or agricultural robot.
9. “A practical intelligent system may combine reflex, model-based, goal-based, utility-based, and learning behavior.” Justify the statement.

---

# Multiple-Choice Questions

## Questions

1. Which approach aims to model the actual cognitive processes of humans?
   - A. Acting rationally
   - B. Thinking humanly
   - C. Thinking rationally
   - D. Acting randomly

2. The laws-of-thought approach mainly depends on:
   - A. Formal logic
   - B. Mechanical movement
   - C. Human appearance
   - D. Network speed

3. In the classical Turing Test, the evaluator mainly examines:
   - A. The machine's source code
   - B. Human-like conversational behavior
   - C. The machine's physical strength
   - D. Processor temperature

4. The rational-agent approach selects an action mainly according to:
   - A. Human imitation only
   - B. Expected performance
   - C. Random choice
   - D. Physical appearance

5. Weak AI generally refers to:
   - A. A system that cannot perform any useful task
   - B. A task-focused system without a required claim of genuine mentality
   - C. A conscious artificial person
   - D. A damaged computer

6. Which foundation contributes utility and game theory?
   - A. Linguistics
   - B. Economics
   - C. Neuroscience
   - D. Computer graphics

7. Which discipline contributes syntax, semantics, and pragmatics?
   - A. Linguistics
   - B. Control theory
   - C. Economics
   - D. Electronics

8. An agent receives information through:
   - A. Actuators
   - B. Sensors
   - C. Goals
   - D. Utilities

9. The abstract mapping from percept sequences to actions is called:
   - A. Agent function
   - B. Utility table
   - C. Architecture
   - D. Environment model

10. Which expression is correct?
    - A. Agent = sensor + environment
    - B. Agent = architecture + agent program
    - C. Agent = goal + utility only
    - D. Agent = percept − action

11. A simple reflex agent acts on the basis of:
    - A. Current percept only
    - B. Complete percept history and planning
    - C. Utility only
    - D. Future learning only

12. Which agent maintains an internal state to represent unobserved aspects of the world?
    - A. Simple reflex agent
    - B. Model-based reflex agent
    - C. Random agent
    - D. Table-free agent

13. Which agent considers whether an action reaches a desired state?
    - A. Goal-based agent
    - B. Simple reflex agent
    - C. Sensor agent
    - D. Static agent

14. Which agent can rank several successful outcomes?
    - A. Utility-based agent
    - B. Simple reflex agent
    - C. Pure actuator
    - D. Static environment

15. In a learning agent, feedback is provided by the:
    - A. Critic
    - B. Actuator
    - C. Goal state
    - D. Sensor manufacturer

16. The problem generator mainly encourages:
    - A. Repetition only
    - B. Exploration
    - C. Hardware failure
    - D. Removal of all sensors

17. If the same state and action always produce one known next state, the environment is:
    - A. Stochastic
    - B. Deterministic
    - C. Dynamic
    - D. Multi-agent

18. An environment that changes while the agent is deciding is:
    - A. Static
    - B. Dynamic
    - C. Fully observable
    - D. Deterministic by definition

19. Driving in fog is best described as:
    - A. Fully observable
    - B. Partially observable
    - C. Necessarily static
    - D. Single-state

20. Chess is multi-agent because:
    - A. The board has many squares
    - B. Another decision-making player affects the outcome
    - C. It always contains randomness
    - D. It has only one goal

## Answer Key

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|
| B | A | B | B | B | B | A | B | A | B |

| 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
|---|---|---|---|---|---|---|---|---|---|
| A | B | A | A | A | B | B | B | B | B |

---

# Model Answer Outlines

## Model Outline 1: Explain the Four Approaches to AI

### Introduction

AI definitions can be organized along two dimensions: internal thought versus external behavior, and human performance versus rational performance.

### Main Body

1. **Thinking humanly:** models actual human cognition; studied through cognitive science; difficult because mental processes are not directly observable.
2. **Thinking rationally:** uses formal logic to derive correct conclusions; precise but difficult under uncertainty and limited computation.
3. **Acting humanly:** produces human-like behavior, commonly associated with the Turing Test; imitation does not necessarily prove understanding.
4. **Acting rationally:** selects actions expected to maximize performance; broad and useful for modern agent design.

### Conclusion

Each approach contributes to AI, but the rational-agent approach is especially general because it evaluates whether actions achieve objectives effectively.

---

## Model Outline 2: Explain Types of Intelligent Agents

### Introduction

An agent perceives through sensors and acts through actuators. Agent architectures differ according to the information and decision criteria used.

### Main Body

1. **Simple reflex:** current percept plus condition-action rule.
2. **Model-based reflex:** current percept plus internal state and world model.
3. **Goal-based:** predicts future states and selects actions that reach a goal.
4. **Utility-based:** compares desirability and expected utility of outcomes.
5. **Learning:** improves the performance element using feedback and experience.

For each, include one example, one advantage, and one limitation.

### Conclusion

Agent types are not always isolated. An autonomous system may maintain a model, pursue goals, maximize utility, react to emergencies, and learn from experience simultaneously.

---

## Model Outline 3: Explain Environment Types

### Introduction

An agent's task environment is classified along independent dimensions. These properties determine what information and decision mechanism the agent needs.

### Main Body

- deterministic versus stochastic;
- static versus dynamic;
- fully observable versus partially/semi-observable;
- single-agent versus multi-agent.

Define both sides of every dimension, provide an example, and describe the design implication.

### Conclusion

Complex real-world environments are commonly stochastic, dynamic, partially observable, and multi-agent, which creates a need for state estimation, probability, real-time response, planning, and learning.

---

# Rapid Revision Sheet

## Core Definitions

- **Intelligence:** ability to learn, reason, adapt, solve problems, and act effectively.
- **Intelligent behavior:** observable goal-directed, adaptive, and rational action.
- **AI:** field that creates systems capable of tasks associated with intelligence.
- **Agent:** entity that perceives through sensors and acts through actuators.
- **Rational agent:** selects the action expected to maximize performance.
- **Percept:** one observation received at a particular time.
- **Percept sequence:** complete history of observations.
- **Agent function:** mapping from percept sequences to actions.
- **Agent program:** algorithm implementing the agent function.
- **Architecture:** platform that runs the program.
- **PEAS:** Performance measure, Environment, Actuators, Sensors.

## Four AI Approaches

1. Thinking humanly — model human cognition.
2. Thinking rationally — use correct logical reasoning.
3. Acting humanly — imitate human behavior.
4. Acting rationally — choose actions that maximize expected performance.

## Five Agent Types

1. Simple reflex — current percept.
2. Model-based reflex — percept plus internal state.
3. Goal-based — future action toward a goal.
4. Utility-based — best expected outcome.
5. Learning — improvement through experience.

## Learning Agent Components

1. Performance element — acts.
2. Learning element — improves.
3. Critic — evaluates.
4. Problem generator — explores.

## Environment Dimensions

- Deterministic: one predictable result.
- Stochastic: uncertain possible results.
- Static: unchanged during deliberation.
- Dynamic: changes during deliberation.
- Fully observable: all relevant information available.
- Partially/semi-observable: some relevant information hidden or noisy.
- Single-agent: no strategically relevant second agent.
- Multi-agent: multiple interacting decision-makers.

## Memory Formula

For agent progression, remember:

> **Current percept → State → Goal → Preference → Improvement**

This corresponds to:

> **Simple reflex → Model-based → Goal-based → Utility-based → Learning**

---

# Glossary

| Term | Concise meaning |
|---|---|
| Actuator | Mechanism through which an agent acts |
| Agent | Entity that senses and acts in an environment |
| Agent function | Abstract mapping from percept histories to actions |
| Agent program | Algorithm implementing an agent function |
| Architecture | Platform on which an agent program runs |
| Autonomy | Ability to operate with limited direct control |
| Belief state | Representation of possible current states under uncertainty |
| Bounded rationality | Best feasible reasoning under resource limits |
| Critic | Learning-agent component that evaluates behavior |
| Dynamic environment | Environment that changes during deliberation |
| Goal | Desired state or outcome |
| Internal state | Stored representation of relevant past or hidden information |
| Learning element | Component that improves the agent |
| Model | Representation of how the environment changes |
| Partially observable | Some relevant state information is unavailable |
| Percept | Information received at one moment |
| Percept sequence | Complete history of percepts |
| Performance element | Component that chooses external actions |
| Performance measure | Criterion used to evaluate success |
| Problem generator | Component that proposes exploratory behavior |
| Rational agent | Agent that maximizes expected performance |
| Sensor | Mechanism that collects information |
| Static environment | Environment unchanged during deliberation |
| Utility | Numerical measure of desirability |

---
