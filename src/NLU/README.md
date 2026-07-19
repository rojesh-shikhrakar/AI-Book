# Natural Language Understanding

## 1. Introduction to Natural Language Processing

### 1.1 What is natural language?

A **natural language** is a language that developed naturally for communication among people, such as English, Nepali, Hindi, Newari, or Chinese. It differs from formal languages such as programming languages and mathematical notation, whose syntax and meanings are defined precisely.

Natural languages are difficult for computers because they are:

- **Ambiguous:** One expression may have several interpretations.
- **Context-dependent:** Meaning may depend on the speaker, place, time, and previous conversation.
- **Flexible:** The same meaning can be expressed in many ways.
- **Implicit:** Speakers often leave out information that listeners can infer.
- **Dynamic:** New words, meanings, abbreviations, and styles appear over time.
- **Structurally complex:** Words combine into phrases, clauses, sentences, and discourse.

### 1.2 Definition of Natural Language Processing

**Natural Language Processing (NLP)** is a branch of Artificial Intelligence that enables computers to process, analyze, understand, and generate human language in spoken or written form.

In simple terms, NLP tries to reduce the communication gap between human language and machine representation.

> **Exam definition:** Natural Language Processing is the field of AI concerned with computational methods for analyzing, understanding, interpreting, and generating human language.

### 1.3 Main goals of NLP

The main goals of NLP are to enable a computer to:

1. Accept language as text or speech.
2. Identify its words and grammatical structure.
3. Determine the intended meaning.
4. Interpret the meaning using context and world knowledge.
5. Produce an appropriate action, answer, translation, summary, or other language output.

### 1.4 Major areas of NLP

NLP can be broadly divided into two closely related areas:

| Area | Purpose | Direction | Example |
|---|---|---|---|
| Natural Language Understanding (NLU) | Extract meaning and intention from language | Human language → machine representation | Understanding a customer's request |
| Natural Language Generation (NLG) | Produce understandable language from data or an internal representation | Machine representation → human language | Generating a weather report |

Together, NLU and NLG allow a conversational agent to understand a user's input and generate a suitable response.

```mermaid
flowchart LR
    A[Human language input] --> B[NLU]
    B --> C[Internal meaning representation]
    C --> D[Reasoning or task execution]
    D --> E[NLG]
    E --> F[Human language output]
```

### 1.5 Common applications of NLP

- Machine translation
- Search engines
- Chatbots and virtual assistants
- Question-answering systems
- Speech recognition
- Text summarization
- Sentiment analysis
- Spam detection
- Grammar and spelling correction
- Information extraction
- Email classification
- Automatic report generation
- Text-to-speech systems

---

## 2. Natural Language Understanding (NLU)

### 2.1 Definition

**Natural Language Understanding** is the process of converting human language into a structured representation that a computer can interpret and use for reasoning or action.

NLU goes beyond identifying individual words. It attempts to determine:

- What the sentence means
- What the speaker intends
- Which real-world objects or events are being discussed
- How the current statement relates to earlier statements
- What information is explicit and what must be inferred

For example, consider:

> “Can you open the window?”

The literal form is a question about ability. In normal conversation, however, its intended meaning is a polite request to open the window. Recognizing this intended meaning is part of NLU, especially pragmatic analysis.

### 2.2 Tasks involved in NLU

An NLU system may perform the following tasks:

- **Tokenization:** Divide text into words or other units.
- **Part-of-speech tagging:** Identify nouns, verbs, adjectives, and other grammatical categories.
- **Parsing:** Determine the grammatical structure of a sentence.
- **Word-sense disambiguation:** Select the correct meaning of an ambiguous word.
- **Named-entity recognition:** Identify people, places, organizations, dates, amounts, and similar entities.
- **Semantic role labeling:** Identify who did what to whom, where, when, and how.
- **Coreference resolution:** Determine which expressions refer to the same entity.
- **Intent recognition:** Determine the user's goal.
- **Entity or slot extraction:** Extract values needed to perform a task.
- **Sentiment analysis:** Identify attitudes or emotional polarity.
- **Discourse analysis:** Connect meanings across several sentences.
- **Pragmatic interpretation:** Infer meaning from situation, intention, and world knowledge.

### 2.3 Example of NLU

Input:

> “Book me a flight from Kathmandu to Pokhara tomorrow morning.”

Possible structured interpretation:

```text
Intent: BookFlight
Origin: Kathmandu
Destination: Pokhara
Date: Tomorrow
Time: Morning
Passenger: Speaker
```

The system must recognize the user's intention and extract the relevant entities before it can search for flights.

### 2.4 Why NLU is difficult

#### A. Lexical ambiguity

A word can have several meanings.

> “He went to the bank.”

The word **bank** may mean a financial institution or the side of a river.

#### B. Syntactic ambiguity

A sentence can have more than one grammatical structure.

> “I saw the man with a telescope.”

Possible meanings:

1. I used a telescope to see the man.
2. I saw a man who had a telescope.

#### C. Semantic ambiguity

The grammatical structure may be clear, but the intended meaning may still be unclear.

> “Every student read a book.”

This can mean every student read the same book or each student read a possibly different book.

#### D. Referential ambiguity

It may be unclear what a pronoun or referring expression denotes.

> “Rita told Sita that she had won.”

The word **she** may refer to Rita or Sita.

#### E. Pragmatic ambiguity

The intended message depends on context.

> “It is cold here.”

Depending on the situation, this may be a statement, a request to close a window, or a suggestion to turn on a heater.

#### F. Ellipsis

Some words are omitted because their meaning is understood from context.

> “Mina ordered tea, and Hari coffee.”

The omitted word **ordered** must be inferred in the second clause.

#### G. Idioms and figurative language

The overall meaning cannot always be calculated from the literal meanings of individual words.

> “He kicked the bucket.”

The idiomatic meaning is “He died,” not that he physically kicked a bucket.

### 2.5 Approaches to NLU

#### Rule-based approach

Uses dictionaries, grammar rules, semantic rules, and manually encoded knowledge.

**Advantages:**

- Interpretable
- Predictable for known structures
- Can enforce domain-specific constraints

**Limitations:**

- Expensive to build and maintain
- Brittle when language varies
- Difficult to cover every exception

#### Statistical machine-learning approach

Learns patterns from labeled or unlabeled language data using probabilities and features.

**Advantages:**

- Handles variation better than fixed rules
- Improves with representative data

**Limitations:**

- Requires suitable data
- May fail on rare or unfamiliar cases
- Often provides limited explanations

#### Neural or deep-learning approach

Uses neural networks, word embeddings, recurrent networks, transformers, and large language models to learn representations and language patterns.

**Advantages:**

- Captures complex patterns and long-range dependencies
- Supports transfer learning across many NLP tasks
- Often gives high performance with sufficient data and computation

**Limitations:**

- Computationally expensive
- May produce confident but incorrect interpretations
- Can inherit bias from training data
- Does not guarantee genuine human-like understanding

#### Hybrid approach

Combines rules, learned models, knowledge bases, and reasoning. A banking chatbot, for example, may use a learned language model to recognize an intent but use strict rules to validate account numbers and transaction limits.

---

## 3. Natural Language Generation (NLG)

### 3.1 Definition

**Natural Language Generation** is the process of automatically converting data, knowledge, or an internal meaning representation into meaningful and grammatically correct human language.

> **Exam definition:** NLG is the branch of NLP that produces natural-language text or speech from structured data or a machine's internal representation.

Examples include:

- Generating a weather report from temperature and rainfall data
- Producing an answer in a chatbot
- Converting database records into a written summary
- Writing captions for images
- Producing a summary of a long document

### 3.2 Goals of NLG

An effective NLG system should generate output that is:

- **Correct:** It must express facts accurately.
- **Relevant:** It should include information appropriate to the user's need.
- **Coherent:** Sentences should form a logical whole.
- **Cohesive:** Pronouns and linking expressions should connect sentences properly.
- **Grammatical:** The output should follow language rules.
- **Fluent:** It should sound natural.
- **Non-redundant:** It should avoid needless repetition.
- **Context-appropriate:** Tone, detail, politeness, and terminology should suit the audience and situation.

### 3.3 Traditional stages of NLG

NLG is commonly described using the following stages.

#### 1. Content determination

Decide **what information** should be communicated.

For a weather report, the system may select temperature, rainfall, wind, and warnings while omitting irrelevant sensor details.

#### 2. Document or discourse planning

Organize the selected information into a logical order.

Example order:

1. Overall condition
2. Temperature
3. Rain probability
4. Safety recommendation

#### 3. Sentence planning or microplanning

Decide how information will be expressed. It includes:

- **Lexicalization:** Select appropriate words.
- **Aggregation:** Combine related facts into sentences.
- **Referring-expression generation:** Decide whether to use a name, noun phrase, or pronoun.

Example facts:

```text
Temperature = 30°C
Humidity = high
```

Possible aggregation:

> “The temperature will reach 30°C, with high humidity.”

#### 4. Surface realization

Convert the planned representation into a grammatically correct sentence. The system chooses word order, agreement, tense, articles, punctuation, and inflected word forms.

Representation:

```text
WEATHER(condition=rain, location=Pokhara, time=evening)
```

Realization:

> “Rain is expected in Pokhara this evening.”

#### 5. Output presentation

Format the text or convert it into speech. This may include paragraphs, bullet points, tables, pronunciation, prosody, or screen-specific formatting.

```mermaid
flowchart TD
    A[Data or knowledge] --> B[Content determination]
    B --> C[Document planning]
    C --> D[Sentence planning]
    D --> E[Surface realization]
    E --> F[Text or speech output]
```

### 3.4 Example of NLG

Input data:

```text
City: Kathmandu
Maximum temperature: 29°C
Rain probability: 80%
Condition: Thunderstorms
```

Possible output:

> “Kathmandu will reach a maximum of 29°C today. There is an 80% chance of thunderstorms, so outdoor activities may be disrupted.”

The system has selected important data, organized it, chosen suitable words, and produced grammatical sentences.

### 3.5 Approaches to NLG

| Approach | Main idea | Strength | Limitation |
|---|---|---|---|
| Template-based | Fill predefined sentence patterns | Reliable and controllable | Repetitive and inflexible |
| Rule-based | Apply linguistic and domain rules | Explainable and grammatically controlled | Requires much manual work |
| Statistical | Learn likely outputs from data | Handles variation | Quality depends on data and features |
| Neural | Generate sequences using neural models | Fluent and flexible | May invent facts or lose control |
| Hybrid | Combine templates, rules, retrieval, and learned models | Balances reliability and naturalness | More complex to design |

### 3.6 NLU and NLG comparison

| Basis | NLU | NLG |
|---|---|---|
| Full form | Natural Language Understanding | Natural Language Generation |
| Main purpose | Understand input language | Produce output language |
| Direction | Language → meaning | Meaning/data → language |
| Core question | “What does the user mean?” | “How should the system express this?” |
| Major tasks | Parsing, intent detection, entity extraction, semantic and pragmatic interpretation | Content selection, text planning, lexicalization, sentence realization |
| Example | Extracting destination from a travel request | Generating a booking confirmation |
| Typical output | Structured representation | Text or speech |

### 3.7 Relationship between NLU and NLG in an intelligent agent

Suppose a user says:

> “Will it rain in Kathmandu tomorrow?”

1. **NLU** recognizes a weather-information request and extracts location = Kathmandu and date = tomorrow.
2. The agent obtains forecast data.
3. **NLG** converts the data into a natural response such as: “Yes. Rain is likely in Kathmandu tomorrow afternoon.”

Thus, NLU supports perception of language, while NLG supports communication of the agent's result.

---

## 4. Levels and Steps in Natural Language Processing

### 4.1 Important note about “steps”

Textbooks sometimes present NLP as a fixed sequence of levels. Actual systems may combine several levels or perform them jointly. For examination purposes, the commonly accepted pipeline is:

1. Input acquisition and preprocessing
2. Lexical or morphological analysis
3. Syntax analysis
4. Semantic analysis
5. Discourse integration
6. Pragmatic analysis
7. Response generation or action

```mermaid
flowchart TD
    A[Text or speech input] --> B[Preprocessing]
    B --> C[Lexical and morphological analysis]
    C --> D[Syntax analysis]
    D --> E[Semantic analysis]
    E --> F[Discourse integration]
    F --> G[Pragmatic analysis]
    G --> H[Action or NLG response]
```

### 4.2 Step 1: Input acquisition and preprocessing

The system first obtains language input.

- For written language, the input is text.
- For spoken language, speech recognition converts audio into text or linguistic units.

Preprocessing may include:

- Sentence segmentation
- Tokenization
- Converting case when appropriate
- Handling punctuation
- Correcting or detecting spelling
- Normalizing numbers, dates, abbreviations, and Unicode characters
- Removing irrelevant markup

Example:

```text
Input:       "Mr. Ram isn't coming at 3:30 p.m."
Sentences:   one sentence, despite periods in abbreviations
Tokens:      Mr. | Ram | is | n't | coming | at | 3:30 | p.m. | .
```

Tokenization is not always as simple as splitting at spaces. A system must handle contractions, punctuation, compound words, URLs, and languages in which words are not consistently separated by spaces.

### 4.3 Step 2: Lexical and morphological analysis

#### Lexical analysis

Lexical analysis studies words as vocabulary units. It identifies tokens and may look up possible meanings and grammatical categories in a lexicon.

For example, **book** may be:

- A noun: “This book is useful.”
- A verb: “Book a room.”

#### Morphological analysis

Morphological analysis studies how a word is constructed from smaller meaningful units called **morphemes**.

Example:

```text
unhappiness = un + happy + ness
```

- **un-**: negative prefix
- **happy**: root
- **-ness**: suffix that forms a noun

Important operations include:

- **Stemming:** Removes affixes using simple rules, sometimes producing a non-dictionary form.
  - studies → studi
- **Lemmatization:** Converts an inflected word into its dictionary base form using vocabulary and grammatical information.
  - studies → study
  - was → be

#### Part-of-speech tagging

Part-of-speech tagging assigns grammatical categories to words.

Sentence:

> “The intelligent agent solved the problem.”

Possible tags:

```text
The/DET intelligent/ADJ agent/NOUN solved/VERB the/DET problem/NOUN
```

The result helps the parser determine sentence structure.

### 4.4 Step 3: Syntax analysis

Syntax analysis determines how words combine to form grammatically structured phrases and sentences. It is discussed in detail in Section 5.

Output may be:

- A constituency or phrase-structure tree
- A dependency tree
- One or more possible parses for an ambiguous sentence

### 4.5 Step 4: Semantic analysis

Semantic analysis determines the literal or conventional meaning of the sentence. It combines word meanings according to syntactic structure and checks whether the resulting interpretation is meaningful. It is discussed in detail in Section 6.

### 4.6 Step 5: Discourse integration

**Discourse** means connected language extending beyond a single sentence. Discourse integration interprets a sentence using the sentences that come before and after it.

Example:

> “Sita bought a laptop. She uses it for study.”

The system should resolve:

- **She** → Sita
- **it** → laptop

Important discourse tasks include:

- Coreference and anaphora resolution
- Identifying relationships between sentences
- Maintaining topic and focus
- Establishing temporal and causal order
- Detecting discourse relations such as contrast, explanation, and consequence

Example:

> “It was raining. Therefore, the match was cancelled.”

The word **therefore** signals a cause–effect relationship.

### 4.7 Step 6: Pragmatic analysis

Pragmatic analysis determines the intended meaning by considering context, speaker intention, situation, and world knowledge. It is discussed in detail in Section 7.

### 4.8 Step 7: Response generation or action

After understanding the input, an intelligent system may:

- Retrieve information
- Execute a command
- Update a database
- Translate or summarize text
- Generate a natural-language response through NLG

### 4.9 Summary table of NLP levels

| Level | Main question | Typical operation | Example problem |
|---|---|---|---|
| Phonological | What speech sounds were produced? | Speech-sound recognition | Distinguishing similar sounds |
| Morphological | How are words formed? | Root and affix analysis | unhappiness → un + happy + ness |
| Lexical | What are the possible word categories and meanings? | Dictionary lookup, POS tagging | book as noun or verb |
| Syntactic | How are words grammatically related? | Parsing | PP attachment ambiguity |
| Semantic | What is the literal meaning? | Meaning representation, role labeling | agent, action, object |
| Discourse | How does this relate to nearby sentences? | Coreference, coherence | resolving she and it |
| Pragmatic | What does the speaker intend in this context? | Contextual inference | question used as a request |

### 4.10 End-to-end worked example

Sentence:

> “The student submitted her assignment late because the internet failed.”

#### Preprocessing

Tokens are identified and punctuation is separated.

#### Lexical and morphological analysis

- student: noun
- submitted: verb; lemma = submit; past tense
- her: possessive determiner/pronoun
- assignment: noun
- late: adverb or complement in this use
- because: subordinating conjunction
- failed: verb; lemma = fail; past tense

#### Syntax analysis

- Main subject: the student
- Main predicate: submitted her assignment late
- Subordinate clause: because the internet failed

#### Semantic analysis

- Agent: student
- Action: submit
- Object/theme: assignment
- Time/manner: late
- Cause: internet failure

#### Discourse analysis

The system may use earlier text to determine which student and which assignment are being discussed.

#### Pragmatic analysis

Depending on context, the statement may be an explanation, excuse, complaint, or request not to impose a penalty.

---

## 5. Syntax Analysis

### 5.1 Meaning of syntax

**Syntax** is the set of rules governing how words combine to form phrases, clauses, and sentences.

**Syntax analysis**, also called **parsing**, is the process of determining the grammatical structure of an input sentence according to a grammar.

It answers questions such as:

- Which word is the subject?
- Which word is the main verb?
- Which words form the noun phrase?
- What does a prepositional phrase modify?
- Is the sentence grammatically valid?

### 5.2 Why syntax analysis is important

Word order and grammatical relations affect meaning.

Compare:

1. “The dog chased the cat.”
2. “The cat chased the dog.”

The same important words appear in both sentences, but their grammatical roles are reversed. A bag-of-words representation would miss this distinction, whereas syntactic analysis identifies the subject and object.

### 5.3 Grammar

A **grammar** is a formal specification of valid sentence structures in a language.

A grammar commonly includes:

- **Terminals:** Actual words or tokens
- **Non-terminals:** Grammatical categories such as sentence, noun phrase, or verb phrase
- **Production rules:** Rules describing how categories can be expanded
- **Start symbol:** Usually the sentence category

### 5.4 Context-Free Grammar (CFG)

A **Context-Free Grammar** represents grammatical rules in the form:

\\[ A \rightarrow \beta \\]

where \(A\) is a single non-terminal and \(\beta\) is a sequence of terminals and/or non-terminals.

Example grammar:

```text
S  → NP VP
NP → Det N
NP → ProperNoun
VP → V NP
Det → the | a
N  → student | book
V  → reads | buys
ProperNoun → Sita
```

Using this grammar, the sentence “Sita reads a book” can be derived as:

```text
S
├── NP
│   └── ProperNoun: Sita
└── VP
    ├── V: reads
    └── NP
        ├── Det: a
        └── N: book
```

### 5.5 Constituency or phrase-structure parsing

Constituency parsing divides a sentence into nested phrases or **constituents**.

Common phrase categories include:

- S: sentence
- NP: noun phrase
- VP: verb phrase
- PP: prepositional phrase
- AdjP: adjective phrase
- AdvP: adverb phrase

Example:

> “The smart student solved the problem.”

High-level structure:

```text
[S
  [NP The smart student]
  [VP solved [NP the problem]]
]
```

The parse indicates that “the smart student” acts as one noun phrase and “solved the problem” as one verb phrase.

### 5.6 Dependency parsing

Dependency parsing represents a sentence through direct relationships between words. Each relationship connects a **head** word to a **dependent** word.

Example:

> “The smart student solved the problem.”

Simplified dependencies:

```text
solved → student   (subject)
student → The      (determiner)
student → smart    (adjectival modifier)
solved → problem   (object)
problem → the      (determiner)
```

The main verb **solved** is the root. Dependency parsing directly identifies relations useful for information extraction, question answering, and semantic role labeling.

### 5.7 Constituency versus dependency parsing

| Feature | Constituency parsing | Dependency parsing |
|---|---|---|
| Focus | Phrases and nested constituents | Word-to-word relations |
| Representation | Phrase-structure tree | Dependency tree or graph |
| Main units | NP, VP, PP, and other phrases | Head and dependent words |
| Useful for | Phrase structure and grammar analysis | Grammatical relations and information extraction |
| Example relation | “[the red car]” is an NP | “red” modifies “car” |

### 5.8 Top-down parsing

Top-down parsing begins with the start symbol, usually **S**, and attempts to apply grammar rules until the input words are produced.

Process:

1. Begin with S.
2. Expand S using grammar rules.
3. Continue expanding non-terminals.
4. Compare generated terminals with the input.

**Advantages:**

- Uses the grammar's sentence-level expectations.
- Does not construct structures that cannot originate from the start symbol.

**Limitations:**

- May explore rules that do not match the input.
- Can suffer from backtracking and left recursion.

### 5.9 Bottom-up parsing

Bottom-up parsing begins with the input words and combines them into larger constituents until the start symbol S is obtained.

Process:

1. Identify word categories.
2. Combine words into phrases.
3. Combine phrases into larger phrases.
4. Continue until a complete sentence is formed.

**Advantages:**

- All constructed constituents are grounded in the input.
- Handles certain grammar structures more naturally.

**Limitations:**

- May build constituents that cannot form a valid full sentence.
- Ambiguous input may produce many alternatives.

### 5.10 Chart parsing

Chart parsing stores partial results so they are not repeatedly recomputed. It is useful for ambiguous sentences and grammars because several possible parses may share substructures.

Examples include:

- Earley parser
- CYK parser

Dynamic programming allows these algorithms to reuse previously computed constituents.

### 5.11 Syntactic ambiguity

Syntactic ambiguity occurs when a sentence has more than one valid parse tree.

#### Prepositional-phrase attachment ambiguity

> “I saw the man with a telescope.”

Parse 1: The prepositional phrase modifies **saw**.

```text
I [saw the man] [with a telescope].
Meaning: I used a telescope.
```

Parse 2: The prepositional phrase modifies **the man**.

```text
I saw [the man with a telescope].
Meaning: The man possessed a telescope.
```

#### Coordination ambiguity

> “old men and women”

Possible interpretations:

1. Both the men and women are old.
2. Only the men are old.

### 5.12 Agreement and grammatical constraints

A parser may enforce constraints such as:

- Subject–verb agreement
- Number agreement
- Person agreement
- Tense consistency
- Valid word order

Example:

> “The students reads a book.”

This violates number agreement because plural **students** normally requires **read**, not **reads**.

### 5.13 Probabilistic parsing

When several parse trees are grammatically possible, a system can assign probabilities to grammar rules and select the most likely tree.

In a Probabilistic Context-Free Grammar:

\\[ P(T,S) = \prod_{r \in T} P(r) \\]

where:

- \(T\) is a parse tree,
- \(S\) is the sentence,
- \(r\) represents each grammar rule used in the tree.

The parser commonly chooses:

\\[ T^* = \arg\max_T P(T \mid S) \\]

Statistical information, lexical preferences, and context can therefore help resolve syntactic ambiguity.

### 5.14 Limitations of syntax analysis

Syntactic correctness does not guarantee meaningfulness.

> “Colorless green ideas sleep furiously.”

This sentence follows a possible grammatical structure but is semantically unusual. Therefore, syntax analysis must be followed by semantic and pragmatic analysis.

---

## 6. Semantic Analysis

### 6.1 Meaning of semantics

**Semantics** is the study of meaning in words, phrases, and sentences.

**Semantic analysis** is the NLP stage that determines the literal or conventional meaning of a sentence by combining word meanings according to its syntactic structure.

It attempts to answer:

- What entities are mentioned?
- What event or state is described?
- Who performed the action?
- What was affected?
- Where and when did it happen?
- Which word senses are intended?
- Is the interpretation semantically valid?

### 6.2 Lexical semantics

Lexical semantics studies the meanings of words and relationships between them.

Important lexical relationships include:

| Relationship | Meaning | Example |
|---|---|---|
| Synonymy | Similar meaning | big / large |
| Antonymy | Opposite meaning | hot / cold |
| Homonymy | Same form, unrelated meanings | bank: financial institution / river bank |
| Polysemy | One word with related senses | mouth of a person / mouth of a river |
| Hyponymy | “Is a type of” relation | rose is a flower |
| Hypernymy | General category relation | vehicle is a hypernym of car |
| Meronymy | Part–whole relation | wheel is part of a car |

### 6.3 Word-sense disambiguation

**Word-Sense Disambiguation (WSD)** selects the correct meaning of a word from its possible senses using context.

Example:

> “The fisherman sat on the bank.”

Words such as **fisherman** and the surrounding situation make the river-side meaning of **bank** more likely.

> “She deposited money in the bank.”

Words such as **deposited** and **money** make the financial meaning more likely.

Knowledge sources used for WSD may include:

- Nearby words
- Syntactic relationships
- Domain information
- Dictionaries and lexical databases
- Statistical patterns learned from corpora
- Contextual word representations

### 6.4 Compositional semantics

The **principle of compositionality** states that the meaning of a complex expression depends on:

1. The meanings of its parts
2. The way those parts are syntactically combined

For example:

- “dog bites man”
- “man bites dog”

The words are similar, but their arrangement produces different meanings.

Compositionality is important but not sufficient for idioms such as “spill the beans,” whose intended meaning is not simply the sum of the meanings of the component words.

### 6.5 Semantic roles

Semantic-role analysis identifies the roles played by entities in an event.

Common semantic roles include:

| Role | Meaning | Example in “Maya sent Ram a letter from Pokhara on Monday” |
|---|---|---|
| Agent | Performer of an action | Maya |
| Theme or patient | Entity moved, affected, or described | a letter |
| Recipient | Entity receiving something | Ram |
| Source | Starting point | Pokhara |
| Destination or goal | Endpoint | Depends on further context |
| Instrument | Means used to perform an action | by email, if stated |
| Location | Place of the event | Pokhara, under a location reading |
| Time | Time of the event | Monday |
| Experiencer | Entity experiencing a feeling or perception | Sita in “Sita likes music” |

**Semantic Role Labeling (SRL)** is often summarized as finding “who did what to whom, when, where, why, and how.”

### 6.6 Selectional restrictions

Selectional restrictions specify the types of participants normally associated with a word.

For the verb **eat**:

- The agent is normally animate.
- The object is normally edible.

Sentence:

> “The stone ate a sandwich.”

The syntax is possible, but the ordinary semantic restrictions are violated because a stone is not animate. The sentence could still be meaningful in fiction or metaphor, showing why context remains important.

### 6.7 Meaning representation

A semantic analyzer often converts language into a formal or structured representation. A good representation should support inference and remain less ambiguous than the original sentence.

#### A. Predicate logic

Sentence:

> “Ram loves Sita.”

Representation:

\\[ Loves(Ram, Sita) \\]

Sentence:

> “Every student reads a book.”

One possible interpretation is:

\\[ \forall x\, [Student(x) \rightarrow \exists y\, (Book(y) \land Reads(x,y))] \\]

This formalization says that for every student, there exists at least one book that the student reads.

#### B. Semantic networks

A semantic network represents concepts as nodes and relations as labeled links.

Example facts:

```text
Sparrow --is-a--> Bird
Bird --has--> Wings
Bird --can--> Fly
```

The system may inherit general properties: because a sparrow is a bird, it normally has wings.

#### C. Frames

A frame is a structured collection of attributes or **slots** describing an object, situation, or event.

Example:

```text
FLIGHT-BOOKING frame
  Passenger: Sita
  Origin: Kathmandu
  Destination: Pokhara
  Date: 20 July
  Time: Morning
```

Frames are useful in task-oriented dialogue systems.

#### D. Case grammar

Case grammar represents a sentence in terms of a central verb and the semantic cases or roles connected to it, such as agent, object, instrument, source, and destination.

Example:

> “Ram opened the door with a key.”

```text
Action: open
Agent: Ram
Object: door
Instrument: key
```

#### E. Conceptual dependency

Conceptual dependency represents meaning using a small set of primitive actions. It aims to represent sentences with similar meanings in a common form.

For example, “Ram gave Sita a book” and “Sita received a book from Ram” describe the same underlying transfer from Ram to Sita.

### 6.8 Named-entity recognition

Named-Entity Recognition (NER) detects and classifies important entities.

Sentence:

> “Sita joined Alera Space in Kathmandu on 19 July 2026.”

Possible entities:

```text
Sita          → PERSON
Alera Space   → ORGANIZATION
Kathmandu     → LOCATION
19 July 2026  → DATE
```

NER supports search, question answering, information extraction, and knowledge-base construction.

### 6.9 Scope ambiguity

The scope of quantifiers, negation, or other operators may cause more than one semantic interpretation.

> “All students did not pass.”

Possible meanings:

1. No student passed.
2. Not all students passed; some may have passed.

The parser and semantic analyzer must use grammar, context, and conventions to select the intended interpretation.

### 6.10 Semantic analysis example

Sentence:

> “The teacher gave the student a book.”

Possible semantic representation:

```text
Event: GIVING
Agent: teacher
Recipient: student
Theme: book
Tense: past
```

Predicate-style representation:

\\[ Give(Teacher, Student, Book) \\]

### 6.11 Semantic ambiguity versus syntactic ambiguity

| Basis | Syntactic ambiguity | Semantic ambiguity |
|---|---|---|
| Cause | More than one grammatical structure | More than one meaning or interpretation |
| Main question | “How are the words grouped?” | “What does the sentence mean?” |
| Example | “I saw the man with a telescope.” | “Every student read a book.” |
| Typical solution | Parsing and structural preference | Word sense, quantifier scope, context, and world knowledge |

---

## 7. Pragmatic Analysis

### 7.1 Meaning of pragmatics

**Pragmatics** is the study of how context influences the interpretation of language.

**Pragmatic analysis** determines what a speaker intends to communicate in a particular situation, rather than relying only on the literal meaning of the words.

It considers:

- Speaker and listener
- Time and place
- Previous conversation
- Shared knowledge
- Social relationship
- Goals and intentions
- Cultural conventions
- Real-world knowledge

### 7.2 Semantics versus pragmatics

| Feature | Semantics | Pragmatics |
|---|---|---|
| Focus | Literal or conventional meaning | Intended meaning in context |
| Main input | Words and grammatical structure | Utterance plus situation and shared knowledge |
| Question | “What does this sentence mean?” | “What does the speaker mean here?” |
| Example | “Can you pass the salt?” asks about ability | It is normally a polite request |

### 7.3 Context in pragmatic analysis

#### Linguistic context

Information from surrounding language.

> “Hari dropped the glass. It broke.”

The preceding sentence helps identify **it** as the glass.

#### Physical or situational context

Information about the environment in which the utterance occurs.

> “Put it there.”

To understand this instruction, the system may need to know what object the speaker is pointing at and which location “there” indicates.

#### Social context

Information about the relationship, roles, and expected politeness between participants.

The expression used with a close friend may differ from one used with a teacher or official.

#### World knowledge

General knowledge about objects, events, causes, and ordinary human behavior.

> “The trophy would not fit in the suitcase because it was too large.”

World knowledge suggests that **it** refers to the trophy.

> “The trophy would not fit in the suitcase because it was too small.”

World knowledge suggests that **it** refers to the suitcase.

### 7.4 Speech acts

A **speech act** is an action performed through language.

Common speech-act categories include:

| Speech act | Purpose | Example |
|---|---|---|
| Assertive | State or report something | “The meeting starts at ten.” |
| Directive | Request or command an action | “Please close the door.” |
| Commissive | Commit the speaker to a future action | “I will send the report.” |
| Expressive | Express a feeling or attitude | “Thank you for your help.” |
| Declarative | Change an institutional state through the utterance | “You are appointed chairperson.” |

Sentence form and speech act do not always match directly.

> “Could you turn down the music?”

- Grammatical form: interrogative question
- Literal meaning: question about ability
- Intended speech act: request

### 7.5 Direct and indirect speech acts

A **direct speech act** uses a sentence form that directly matches its function.

> “Close the door.” — imperative used as a command

An **indirect speech act** uses one form to perform another function.

> “It is noisy outside.” — statement that may function as a request to close the door

Understanding indirect speech acts is essential for intelligent dialogue systems.

### 7.6 Deixis

**Deictic expressions** depend on the speaker's context for interpretation.

| Type | Examples | Required context |
|---|---|---|
| Person deixis | I, you, we, they | Speaker and listener |
| Place deixis | here, there, this place | Speaker's location |
| Time deixis | now, today, tomorrow | Time of speaking |
| Discourse deixis | this point, the following | Position in the discourse |
| Social deixis | titles and honorifics | Social relationship |

For example, the date represented by **tomorrow** changes according to when the sentence is spoken.

### 7.7 Reference and coreference

**Reference resolution** identifies the real or conceptual entity referred to by an expression.

**Coreference** occurs when two or more expressions refer to the same entity.

> “Maya bought a phone. She likes it.”

- Maya and she are coreferential.
- a phone and it are coreferential.

Types of referring expressions include:

- Proper names
- Pronouns
- Definite noun phrases
- Demonstratives such as this and that
- Descriptions such as “the project manager”

### 7.8 Presupposition

A **presupposition** is background information that a speaker assumes to be true.

> “Ram stopped smoking.”

Presupposition: Ram used to smoke.

> “Sita's brother arrived.”

Presupposition: Sita has a brother.

A system must recognize presuppositions to avoid incorrect or inappropriate responses.

### 7.9 Implicature

An **implicature** is meaning suggested or implied rather than directly stated.

Dialogue:

```text
A: Did all students pass the examination?
B: Some students passed.
```

B's answer literally states that at least some passed. In ordinary conversation, it often implies that not all passed.

### 7.10 Cooperative conversation

Effective communication normally assumes cooperation. A speaker is generally expected to provide information that is:

- Sufficient but not excessive
- Believed to be true
- Relevant
- Clear and orderly

When an utterance appears to violate these expectations, a listener may infer an unstated meaning.

Example:

```text
A: How was the lecture?
B: The chairs were comfortable.
```

B's apparently irrelevant answer may imply that the lecture itself was not good.

### 7.11 Plan and intention recognition

An intelligent system may need to infer the user's larger goal.

> “Where is the nearest hospital?”

The explicit request asks for a location. Depending on context, the user may urgently need medical help. A useful agent might provide directions, estimated travel time, and an emergency number rather than only naming the hospital.

### 7.12 Pragmatic analysis example

Utterance:

> “There is no light in this room.”

Possible interpretations include:

1. A factual statement about the room
2. A request to switch on a light
3. A report that electricity has failed
4. A complaint

The correct interpretation depends on the setting, recent events, speaker's tone, available devices, and shared knowledge.

### 7.13 Challenges of pragmatic analysis

- Context may be unavailable or incomplete.
- Different cultures express politeness and intention differently.
- Sarcasm can reverse literal meaning.
- Humor often depends on shared knowledge.
- People frequently communicate indirectly.
- Real-world knowledge is extremely broad.
- The same words can perform different speech acts in different situations.

For these reasons, pragmatic analysis is considered one of the most difficult levels of NLP.

---

## 8. Integrated Analysis of a Sentence

Consider the following dialogue:

```text
User: “Can you book the earliest flight to Pokhara tomorrow?”
Agent: “Yes. I found a 6:30 a.m. flight. Would you like me to reserve it?”
```

### 8.1 Lexical and morphological analysis

- **Can**: modal verb
- **book**: verb in this context, not a noun
- **earliest**: superlative form of early
- **flight**: noun
- **tomorrow**: time expression

### 8.2 Syntax analysis

- Surface form: interrogative sentence
- Subject: you
- Verb phrase: book the earliest flight to Pokhara tomorrow
- Object: the earliest flight
- Destination modifier: to Pokhara
- Time modifier: tomorrow

### 8.3 Semantic analysis

```text
Intent candidate: BOOK-FLIGHT
Destination: Pokhara
Date: tomorrow
Preference: earliest departure
```

The word **book** is interpreted as “reserve,” and **earliest** requires comparing available departure times.

### 8.4 Discourse and reference

In the agent's answer, **it** refers to the 6:30 a.m. flight.

### 8.5 Pragmatic analysis

Although the user asks “Can you…?”, the intended act is a request, not merely a question about the system's ability. Before completing a potentially consequential purchase, the agent seeks confirmation.

### 8.6 Natural Language Generation

The system selects the most relevant flight, presents its departure time, and generates a concise confirmation question.

---

## 9. Key Differences Among Syntax, Semantics, and Pragmatics

| Basis | Syntax | Semantics | Pragmatics |
|---|---|---|---|
| Concern | Grammatical structure | Literal meaning | Intended meaning in context |
| Basic unit examined | Words, phrases, clauses | Concepts, entities, events, propositions | Utterances in situations and discourse |
| Main question | “How is it structured?” | “What does it mean?” | “Why was it said and what is intended?” |
| Knowledge required | Grammar and word categories | Lexicon, composition, meaning relations | Context, intention, social and world knowledge |
| Typical output | Parse tree or dependencies | Logical form, frame, roles, relation graph | Speech act, resolved intention, implied meaning |
| Example | “with a telescope” attaches to verb or noun | bank means finance or river side | “Can you open the door?” is a request |

### One-sentence memory aid

> **Syntax builds the structure, semantics supplies the literal meaning, and pragmatics finds the intended meaning in context.**

---

## 10. Ambiguity at Different NLP Levels

| Type of ambiguity | Description | Example |
|---|---|---|
| Lexical | A word has multiple senses | “bank” |
| Morphological | A word can be divided or analyzed differently | “unlockable” = cannot be locked / can be unlocked |
| Part-of-speech | A word may belong to multiple grammatical classes | “book” as noun or verb |
| Syntactic | A sentence has multiple parse structures | “I saw the man with a telescope.” |
| Semantic | A sentence has multiple meaning representations | “Every student read a book.” |
| Referential | A reference has several possible antecedents | “Rita told Sita that she won.” |
| Pragmatic | Intended meaning depends on situation | “It is cold here.” |

### Why ambiguity resolution matters

If ambiguity is not resolved, an NLP system may:

- Translate a word incorrectly
- Perform the wrong command
- Retrieve irrelevant information
- Misidentify entities and relations
- Generate an inappropriate response

Resolution may use grammar, probability, surrounding text, domain knowledge, user history, and real-world context.

---

## 11. Knowledge Required for Natural Language Processing

A strong NLP system may require several forms of knowledge:

| Knowledge type | What it contains | Example use |
|---|---|---|
| Phonological | Sound patterns | Speech recognition |
| Morphological | Roots, prefixes, suffixes, inflection | Identifying “went” as a form of “go” |
| Lexical | Word categories and senses | Recognizing “book” as noun or verb |
| Syntactic | Grammar and word order | Identifying subject and object |
| Semantic | Concepts, relations, roles | Representing who did what to whom |
| Discourse | Relations across sentences | Resolving pronouns |
| Pragmatic | Intent and situational meaning | Interpreting a question as a request |
| World knowledge | General facts and causal expectations | Resolving trophy/suitcase reference |
| Domain knowledge | Specialized facts and terminology | Understanding medical or legal text |

No single level is sufficient by itself. Natural-language understanding depends on interactions among these types of knowledge.

---

## 12. Rule-Based, Statistical, and Modern Neural NLP

Although the syllabus emphasizes linguistic stages, exam answers may be strengthened by briefly explaining how NLP systems implement them.

### 12.1 Rule-based NLP

- Uses grammars, dictionaries, patterns, and logical rules.
- Useful when precision, explainability, and domain control are important.
- Has difficulty handling unrestricted language and exceptions.

### 12.2 Statistical NLP

- Uses frequencies and probability models learned from a text corpus.
- Selects likely word tags, parse trees, translations, or meanings.
- Handles ambiguity by comparing probabilities.

For example:

\\[ \hat{y} = \arg\max_y P(y \mid x) \\]

where \(x\) is the observed language input and \(y\) is a candidate interpretation.

### 12.3 Neural NLP

- Represents language using learned numerical vectors.
- Uses neural networks to learn complex relationships from data.
- Transformer-based language models can perform several stages jointly rather than through a strictly separated pipeline.
- Such models generate fluent output, but fluency alone does not guarantee factual accuracy or correct reasoning.

### 12.4 Why classical levels still matter

Even when a modern model does not expose an explicit parse tree or logical form, syntax, semantics, discourse, and pragmatics remain useful for:

- Explaining language problems
- Designing and evaluating systems
- Diagnosing errors
- Building controlled domain applications
- Understanding why the same sentence can receive different interpretations

---

## 13. Typical NLP System Architecture

An intelligent language agent may use the following architecture:

```mermaid
flowchart TD
    A[User text or speech] --> B[Input processing]
    B --> C[NLU: syntax, semantics, context]
    C --> D[Dialogue state or knowledge representation]
    D --> E[Reasoning, retrieval, or action]
    E --> F[NLG: plan and realize response]
    F --> G[Text or speech response]
```

### Component roles

1. **Input processing** obtains text and normalizes it.
2. **NLU** converts language into meaning and intent.
3. **Dialogue state or knowledge representation** records important information.
4. **Reasoning or task execution** decides what to do.
5. **NLG** expresses the result in natural language.
6. A speech system may use text-to-speech to produce audio.

---

## 14. Common NLP Challenges

### 14.1 Ambiguity

One form may have multiple meanings or structures.

### 14.2 Context dependence

Interpretation changes with speaker, time, place, or discourse.

### 14.3 Language variation

People use dialects, slang, spelling variations, abbreviations, code-switching, and informal grammar.

### 14.4 Resource scarcity

Many languages have fewer labeled datasets, dictionaries, parsers, and pretrained models than widely used languages such as English.

### 14.5 Multilinguality and code-switching

A speaker may combine languages in a single sentence. For example, a Nepali speaker may mix Nepali and English technical terms.

### 14.6 Figurative language

Idioms, metaphor, humor, and sarcasm often differ from literal meaning.

### 14.7 Long-range dependency

The interpretation of a word may depend on information many words or sentences away.

### 14.8 Domain dependence

The same term may have different meanings in different domains. **Virus** may refer to a biological virus or a computer-security threat.

### 14.9 Bias and fairness

Models trained on human language data may reproduce social stereotypes or unequal performance across languages and groups.

### 14.10 Reliability of generation

An NLG system may produce fluent but unsupported information. Applications must therefore verify facts, preserve constraints, and use human oversight where errors have serious consequences.

---

## 15. Exam-Oriented Answer Frameworks

### 15.1 “Define NLP and explain its major steps.”

Use this structure:

1. Define NLP.
2. State its purpose: interaction between computers and human language.
3. List the stages in order.
4. Explain each stage in one paragraph.
5. Use one sentence as a running example.
6. Conclude that the stages collectively move from language form to intended meaning and action.

### 15.2 “Differentiate NLU and NLG.”

Include:

- Definitions
- Direction of transformation
- Major tasks
- Input and output
- One intelligent-agent example
- A comparison table

### 15.3 “Explain syntax analysis.”

Include:

1. Definition of syntax and parsing
2. Role of grammar
3. CFG components and sample rules
4. Parse tree example
5. Constituency and dependency parsing
6. Top-down and bottom-up approaches
7. Syntactic ambiguity
8. Importance and limitations

### 15.4 “Explain semantic analysis.”

Include:

1. Definition
2. Lexical and compositional meaning
3. Word-sense disambiguation
4. Semantic roles
5. Selectional restrictions
6. Meaning representations
7. Semantic ambiguity
8. Example

### 15.5 “Explain pragmatic analysis.”

Include:

1. Definition
2. Difference between literal and intended meaning
3. Types of context
4. Speech acts
5. Deixis
6. Reference and coreference
7. Presupposition and implicature
8. World knowledge
9. Example and challenges

---

## 16. Important Short-Answer Questions and Model Answers

### Q1. What is NLP?

NLP is a branch of AI concerned with computational processing, analysis, understanding, and generation of human language.

### Q2. What is NLU?

NLU is the process of converting natural-language input into a structured representation of its meaning and intention that a computer can use.

### Q3. What is NLG?

NLG is the process of converting data, knowledge, or an internal meaning representation into grammatical and meaningful natural-language text or speech.

### Q4. What is parsing?

Parsing is the process of analyzing a sentence according to a grammar to determine its syntactic structure.

### Q5. What is a parse tree?

A parse tree is a hierarchical representation showing how a sentence is derived from grammar rules and how its words form phrases and clauses.

### Q6. What is a Context-Free Grammar?

A CFG is a formal grammar in which each production has one non-terminal on the left side and a sequence of terminals and/or non-terminals on the right side.

### Q7. What is word-sense disambiguation?

Word-sense disambiguation is the task of selecting the intended meaning of an ambiguous word by using linguistic context and other knowledge.

### Q8. What is semantic-role labeling?

Semantic-role labeling identifies the participants in an event and assigns roles such as agent, theme, recipient, instrument, location, and time.

### Q9. What is pragmatic analysis?

Pragmatic analysis interprets an utterance using context, speaker intention, shared knowledge, and real-world knowledge to determine its intended meaning.

### Q10. What is deixis?

Deixis is the use of context-dependent expressions such as I, here, now, this, and tomorrow, whose references depend on the speaking situation.

### Q11. What is coreference resolution?

Coreference resolution identifies expressions in a text that refer to the same entity, such as **Maya** and **she**.

### Q12. What is a speech act?

A speech act is an action performed through an utterance, such as asserting, requesting, promising, thanking, or declaring.

### Q13. Give one difference between stemming and lemmatization.

Stemming removes affixes using surface rules and may produce a non-word, whereas lemmatization uses vocabulary and grammatical information to return a valid base form.

### Q14. Why is pragmatic analysis harder than syntax analysis?

Syntax mainly uses grammatical rules, while pragmatic analysis may require incomplete situational context, speaker intentions, cultural conventions, and broad real-world knowledge.

---

## 17. Practice Questions

### 17.1 Very short questions

1. Define natural language.
2. Expand NLP, NLU, and NLG.
3. What is tokenization?
4. Define morphology.
5. What is a morpheme?
6. Define parsing.
7. What is a semantic role?
8. Define discourse.
9. What is an indirect speech act?
10. What is a presupposition?

### 17.2 Short-answer questions

1. Distinguish stemming from lemmatization with examples.
2. Explain lexical ambiguity with two examples.
3. Compare constituency and dependency parsing.
4. Explain top-down and bottom-up parsing.
5. What are selectional restrictions? Why are they useful?
6. Explain word-sense disambiguation.
7. Distinguish semantics from pragmatics.
8. Explain reference and coreference resolution.
9. Describe the main stages of NLG.
10. Why is natural language difficult for computers?

### 17.3 Long-answer questions

1. Define NLP and explain all major steps in a natural-language processing system with a suitable example.
2. Explain Natural Language Understanding and Natural Language Generation. Compare their goals, processes, inputs, outputs, and applications.
3. What is syntax analysis? Explain CFG, constituency parsing, dependency parsing, top-down parsing, bottom-up parsing, and syntactic ambiguity.
4. Explain semantic analysis in detail. Discuss lexical semantics, compositionality, word-sense disambiguation, semantic roles, selectional restrictions, and meaning representation.
5. Define pragmatic analysis and explain context, speech acts, deixis, reference, presupposition, implicature, and plan recognition.
6. Compare syntax, semantics, discourse, and pragmatics using one common example.
7. Discuss different kinds of ambiguity in natural language and the knowledge needed to resolve them.
8. Describe how NLU and NLG work together in an intelligent conversational agent.

### 17.4 Analytical practice

Analyze each sentence at the syntactic, semantic, and pragmatic levels.

1. “Can you open the door?”
2. “I saw the girl with binoculars.”
3. “The chicken is ready to eat.”
4. “Ramesh told Suresh that he had passed.”
5. “It is getting late.”

#### Hints

- Identify possible parse structures.
- Identify ambiguous words and references.
- Represent the event and semantic roles.
- State likely intentions in at least two different contexts.

---

## 18. Model Analytical Answers

### 18.1 “Can you open the door?”

- **Syntax:** Interrogative structure with modal **can**, subject **you**, verb **open**, and object **the door**.
- **Semantics:** Asks whether the listener has the ability to open a particular door.
- **Pragmatics:** Normally functions as a polite request for the listener to open it.

### 18.2 “I saw the girl with binoculars.”

- **Syntax:** The PP **with binoculars** can attach to **saw** or **girl**.
- **Semantics:** Either the speaker used binoculars, or the girl possessed binoculars.
- **Pragmatics:** Visual context or previous discourse helps select the intended meaning.

### 18.3 “The chicken is ready to eat.”

- **Syntax:** The infinitive phrase **to eat** is associated with **ready**, but the unexpressed participant is ambiguous.
- **Semantics:** Either the chicken is ready to eat some food, or the cooked chicken is ready for someone to eat.
- **Pragmatics:** A farm context favors the first reading; a restaurant context favors the second.

### 18.4 “Ramesh told Suresh that he had passed.”

- **Syntax:** The pronoun **he** is the subject of the subordinate clause.
- **Semantics:** The passing event concerns a male individual.
- **Pragmatics/discourse:** The antecedent could be Ramesh or Suresh; context is needed for resolution.

### 18.5 “It is getting late.”

- **Syntax:** Declarative sentence.
- **Semantics:** The current time is becoming late relative to an expected schedule.
- **Pragmatics:** It may imply “We should leave,” “End the meeting,” or “Hurry up,” depending on context.

---

## 19. Common Exam Mistakes

1. **Treating NLP and NLU as synonyms:** NLU is one part of NLP; NLP also includes generation and other processing tasks.
2. **Confusing syntax with semantics:** A grammatically valid sentence may still be meaningless or unusual.
3. **Defining pragmatics only as context:** Mention intention, shared knowledge, speech acts, and implied meaning as well.
4. **Listing NLP stages without examples:** A single running example makes the answer clearer and earns explanatory marks.
5. **Confusing semantic and syntactic ambiguity:** State whether the competing interpretations come from structure or meaning.
6. **Ignoring discourse:** Pronoun resolution and sentence-to-sentence coherence usually require more than isolated sentence analysis.
7. **Assuming NLG only means text templates:** Templates are one approach; rule-based, statistical, neural, and hybrid methods also exist.
8. **Equating fluency with understanding:** A generated sentence may sound natural while being factually incorrect.
9. **Drawing an unlabeled parse tree:** Clearly label S, NP, VP, PP, and word categories.
10. **Writing only modern-model descriptions:** When the syllabus asks for stages, explain the classical linguistic levels directly.

---

## 20. Quick Revision Sheet

### Core definitions

- **NLP:** Computer processing, understanding, and generation of human language.
- **NLU:** Language to machine-usable meaning.
- **NLG:** Machine data or meaning to human language.
- **Syntax:** Rules for grammatical structure.
- **Semantics:** Literal/conventional meaning.
- **Pragmatics:** Intended meaning in context.
- **Discourse:** Connected language across sentences.
- **Parsing:** Constructing grammatical structure from a sentence.

### NLP pipeline mnemonic

> **P–L–S–S–D–P–R**

1. **P**reprocessing
2. **L**exical/morphological analysis
3. **S**yntax analysis
4. **S**emantic analysis
5. **D**iscourse integration
6. **P**ragmatic analysis
7. **R**esponse or action

### NLG pipeline mnemonic

> **Choose → Organize → Phrase → Realize → Present**

1. Choose content.
2. Organize the document.
3. Plan phrases and references.
4. Realize grammatical sentences.
5. Present as text or speech.

### Three-level memory aid

```text
Syntax:     Is the structure valid, and how are words related?
Semantics:  What literal meaning does the structure express?
Pragmatics: What does the speaker intend in this situation?
```

### High-value examples to remember

| Concept | Example |
|---|---|
| Lexical ambiguity | “bank” |
| Syntactic ambiguity | “I saw the man with a telescope.” |
| Referential ambiguity | “Rita told Sita that she won.” |
| Semantic anomaly | “The stone ate a sandwich.” |
| Indirect speech act | “Can you pass the salt?” |
| Deixis | “Meet me here tomorrow.” |
| Presupposition | “Ram stopped smoking.” |
| Implicature | “Some students passed.” |

---

## 21. Glossary

| Term | Meaning |
|---|---|
| Anaphora | Reference to an earlier expression, commonly through a pronoun |
| Corpus | A collection of language data used for study or model training |
| Coreference | Two or more expressions referring to the same entity |
| Deixis | Context-dependent reference involving person, place, time, or discourse |
| Dependency | A grammatical head–dependent relationship between words |
| Discourse | Connected spoken or written language beyond one sentence |
| Entity | A person, place, object, organization, event, or other identifiable item |
| Grammar | Formal rules describing valid language structures |
| Lemma | Dictionary base form of a word |
| Lexicon | A structured vocabulary containing word information |
| Morpheme | Smallest meaningful unit of language |
| NER | Identification and classification of named entities |
| Parse tree | Tree representation of the grammatical structure of a sentence |
| Pragmatics | Study of intended meaning in context |
| Predicate | Expression describing a property or relationship |
| Semantic role | Role of an entity in an event, such as agent or theme |
| Semantics | Study of meaning |
| Speech act | Communicative action performed through language |
| Syntax | Rules governing the combination of words into sentences |
| Token | A basic processing unit, often a word or punctuation mark |
| WSD | Selection of the intended sense of an ambiguous word |

---