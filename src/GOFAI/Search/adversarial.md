# Adversarial Search

## 1. Learning Objectives

After studying this unit, you should be able to:

1. Explain why game playing is an **adversarial search problem**.
2. Represent a game using states, players, actions, results, terminal tests, and utility values.
3. Explain what an **optimal decision** means in a competitive game.
4. Construct and evaluate a game tree using the **minimax algorithm**.
5. Trace the values returned by `MAX-VALUE` and `MIN-VALUE`.
6. Explain the roles of **alpha** and **beta** in alpha–beta pruning.
7. Identify branches that can be safely pruned without changing the final minimax decision.
8. Formulate Tic-Tac-Toe as a search problem and determine optimal moves.
9. Distinguish deterministic games from stochastic games.
10. Evaluate chance nodes using expected utility and the **expectiminimax** algorithm.
11. Compare minimax, alpha–beta pruning, and expectiminimax in terms of assumptions, operation, and complexity.

---

## 2. Key Idea of the Unit

In ordinary search problems, an agent searches for a sequence of actions that reaches a goal. The environment is not normally trying to prevent the agent from succeeding.

In a competitive game, however, another player deliberately chooses actions that may reduce the agent's chance of winning. Therefore, a game-playing agent cannot evaluate only its own possible moves. It must also anticipate the opponent's best responses.

This leads to **adversarial search**:

> Adversarial search is a search process in which an agent chooses actions while considering the actions of one or more opponents whose goals conflict with its own.

The central assumption of classical game-playing algorithms is that both players behave rationally and choose the best move available to them.

---

# Part I — Fundamentals of Game Playing

## 3. What Is Game Playing in Artificial Intelligence?

Game playing is an important area of AI concerned with designing intelligent agents that can select effective actions in competitive environments.

Examples include:

- Tic-Tac-Toe
- Chess
- Checkers
- Go
- Connect Four
- Backgammon
- Card games
- Video-game strategy agents
- Competitive resource-allocation problems
- Security and defense simulations

Games are useful for AI research because they have clearly specified:

- Rules
- Legal actions
- Outcomes
- Success measures
- Opponents

At the same time, many games have extremely large search spaces. They therefore require efficient search, evaluation, pruning, probability, learning, or a combination of these techniques.

## 3.1 Why Game Playing Is Different from Ordinary Search

| Ordinary search | Game-playing search |
|---|---|
| Usually has one decision-making agent | Has two or more decision makers |
| Environment may be passive | Opponent actively tries to reduce the agent's success |
| A solution is usually a fixed path to a goal | A strategy must specify responses to different opponent moves |
| Path cost is often minimized | Utility, payoff, win, loss, or draw is considered |
| State transitions may be completely controlled by the agent | Future states depend on the opponent and possibly chance |

## 3.2 Historical Importance

Games have played a major role in AI because they provide a controlled environment for studying:

- Reasoning
- Planning
- Search
- Learning
- Decision-making under uncertainty
- Real-time action selection

Success in a game does not by itself mean that a system has general intelligence. A game program may be highly capable in one narrow domain while being unable to perform unrelated tasks.

---

## 4. Classification of Games

Game characteristics determine which AI method is appropriate.

### 4.1 Deterministic and Stochastic Games

**Deterministic game:** An action has a predictable result.

- Tic-Tac-Toe
- Chess
- Checkers

**Stochastic game:** Random events influence state transitions or outcomes.

- Backgammon, because dice are rolled
- Card games, because cards may be shuffled or drawn
- Board games involving spinners or dice

### 4.2 Perfect-Information and Imperfect-Information Games

**Perfect-information game:** Every player can observe the complete game state.

- Chess
- Go
- Tic-Tac-Toe

**Imperfect-information game:** Some relevant information is hidden.

- Poker
- Many card games
- Strategy games with hidden units

Do not confuse **stochastic** with **imperfect information**. A game may contain randomness even when all outcomes are visible, and it may contain hidden information even without random transitions.

### 4.3 Zero-Sum and Non-Zero-Sum Games

**Zero-sum game:** One player's gain is exactly the other player's loss.

For two players:

\\[ U_{MAX}(s) = -U_{MIN}(s) \\]

If `MAX` receives utility `+1`, `MIN` receives `-1`.

**Non-zero-sum game:** Players' interests are not exact opposites. Cooperation, negotiation, or outcomes that benefit both players may exist.

Classical minimax is most directly applicable to two-player, zero-sum games.

### 4.4 Turn-Taking and Simultaneous-Move Games

- In a **turn-taking game**, players act one after another.
- In a **simultaneous-move game**, players choose actions at the same time without first observing the other's current choice.

Minimax game trees are easiest to apply to turn-taking games. Simultaneous games are often represented using payoff matrices and may require mixed strategies.

### 4.5 Discrete and Continuous Games

- **Discrete game:** States and actions can be counted, as in chess or Tic-Tac-Toe.
- **Continuous game:** Actions or states may contain continuous values, as in some physical simulations.

### 4.6 Common Classification Table

| Game | Deterministic/Stochastic | Information | Players | Typical property |
|---|---|---|---:|---|
| Tic-Tac-Toe | Deterministic | Perfect | 2 | Zero-sum |
| Chess | Deterministic | Perfect | 2 | Zero-sum |
| Backgammon | Stochastic | Perfect after each roll | 2 | Zero-sum |
| Poker | Stochastic | Imperfect | Multiple possible | Strategic uncertainty |
| Monopoly | Stochastic | Mostly perfect | Multiple | Generally non-zero-sum until final outcome |

---

## 5. Formal Representation of a Game

A game can be defined using the following components.

### 5.1 Initial State

The state from which the game begins.

For Tic-Tac-Toe, it is an empty `3 × 3` board with `X` to move.

### 5.2 Player Function

`PLAYER(s)` identifies the player whose turn it is in state `s`.

### 5.3 Actions Function

`ACTIONS(s)` returns all legal moves available in state `s`.

In Tic-Tac-Toe, the legal actions are the currently empty squares.

### 5.4 Result Function

`RESULT(s, a)` returns the state produced by applying action `a` to state `s`.

### 5.5 Terminal Test

`TERMINAL-TEST(s)` returns true if the game has ended.

A Tic-Tac-Toe state is terminal when:

- `X` has three marks in a row,
- `O` has three marks in a row, or
- Every square is occupied and neither player has won.

### 5.6 Utility Function

`UTILITY(s, p)` gives the final numerical payoff to player `p` when terminal state `s` is reached.

A common Tic-Tac-Toe utility assignment from `X`'s perspective is:

\\[ UTILITY(s) =
\begin{cases}
+1, & \text{if X wins} \\
0, & \text{if the game is drawn} \\
-1, & \text{if O wins}
\end{cases} \\]

Utilities may also represent money, points, territory, score difference, or another measure of preference.

### 5.7 Game Tree

A **game tree** is a search tree in which:

- The root is the current game state.
- Edges represent legal actions.
- Nodes represent game states.
- Levels alternate between players.
- Leaves are terminal states or cutoff states.
- Leaf values represent utilities or heuristic evaluations.

### 5.8 Ply

One move by one player is called a **ply**.

Two plies usually make one complete round: one move by `MAX` and one move by `MIN`.

### 5.9 Branching Factor and Depth

- **Branching factor (`b`)**: Average number of legal actions from a state.
- **Depth (`m`)**: Number of plies from the current state to a terminal state.

The approximate number of nodes in a full game tree is exponential:

\\[ 1+b+b^2+\cdots+b^m = O(b^m) \\]

This rapid growth is called **combinatorial explosion**.

---

# Part II — Optimal Decisions in Games

## 6. Meaning of an Optimal Decision

An optimal decision is the move that gives a player the best achievable outcome when the opponent also plays optimally.

It is not enough to choose a move that can lead to a win if the opponent makes a mistake. The agent must ask:

> What outcome can I guarantee against the opponent's best possible response?

## 6.1 MAX and MIN

In the standard two-player model:

- **MAX** tries to maximize the utility value.
- **MIN** tries to minimize MAX's utility value.

`MAX` is not necessarily the player who moves first in every game. It is simply the player from whose perspective the tree is currently evaluated.

## 6.2 Optimal Strategy

A **strategy** is a rule that tells a player which action to take in every game state the player may encounter.

An optimal strategy gives the best result that can be guaranteed against an optimal opponent.

## 6.3 Minimax Value

The **minimax value** of a state is the utility that can be achieved when both players act optimally from that state onward.

For a deterministic, two-player, zero-sum, perfect-information game:

\\[ MINIMAX(s) =
\begin{cases}
UTILITY(s), & \text{if } s \text{ is terminal} \\
\max\limits_{a \in ACTIONS(s)} MINIMAX(RESULT(s,a)), & \text{if PLAYER}(s)=MAX \\
\min\limits_{a \in ACTIONS(s)} MINIMAX(RESULT(s,a)), & \text{if PLAYER}(s)=MIN
\end{cases} \\]

## 6.4 Principle of Rational Opponent Modeling

When `MAX` considers a move, it assumes `MIN` will select the response that is worst for `MAX`. Similarly, `MIN` assumes `MAX` will choose the highest-valued continuation.

This is a conservative or worst-case form of reasoning.

## 6.5 Minimax Decision

At the root state `s`, MAX selects:

\\[ MINIMAX\text{-}DECISION(s)
= \arg\max_{a \in ACTIONS(s)} MINIMAX(RESULT(s,a)) \\]

`arg max` returns the action that produces the maximum value, not the value itself.

## 6.6 Important Assumptions

The standard optimal-decision model normally assumes:

1. Two players take turns.
2. The game is deterministic.
3. Both players can see the complete state.
4. The game is zero-sum.
5. Both players act rationally.
6. Legal actions and terminal conditions are known.
7. The search can reach terminal states, or a meaningful evaluation function is available.

If these assumptions change, the algorithm may need to change as well.

---

# Part III — Minimax Algorithm

## 7. Introduction to Minimax

The **minimax algorithm** is a recursive adversarial-search algorithm used to select an optimal move in a deterministic, two-player, zero-sum, perfect-information game.

It explores the game tree and backs values upward:

- At a `MAX` node, choose the largest child value.
- At a `MIN` node, choose the smallest child value.
- At a terminal node, return its utility.

## 7.1 Main Intuition

Suppose MAX has three possible moves. Each move allows MIN several replies. MAX should not select a move only because one reply is favorable. MAX assumes MIN will choose the least favorable reply for MAX.

Therefore:

1. Evaluate terminal outcomes.
2. At MIN levels, keep the minimum value.
3. At MAX levels, keep the maximum value.
4. Continue until a value reaches the root.
5. Choose the root action with the highest value.

## 7.2 Standard Minimax Pseudocode

```text
function MINIMAX-DECISION(state):
    bestAction = null
    bestValue = -∞

    for each action in ACTIONS(state):
        value = MIN-VALUE(RESULT(state, action))
        if value > bestValue:
            bestValue = value
            bestAction = action

    return bestAction


function MAX-VALUE(state):
    if TERMINAL-TEST(state):
        return UTILITY(state)

    value = -∞
    for each action in ACTIONS(state):
        value = max(value, MIN-VALUE(RESULT(state, action)))

    return value


function MIN-VALUE(state):
    if TERMINAL-TEST(state):
        return UTILITY(state)

    value = +∞
    for each action in ACTIONS(state):
        value = min(value, MAX-VALUE(RESULT(state, action)))

    return value
```

## 7.3 Why the Initial Values Are Infinite

- `MAX-VALUE` starts with `−∞` so that any real child value will be larger.
- `MIN-VALUE` starts with `+∞` so that any real child value will be smaller.

## 7.4 Worked Example 1: Two-Ply Game Tree

Consider the following tree:

```text
                         MAX
                /         |         \
               A          B          C
              MIN        MIN        MIN
             / | \       / | \      / | \
            3  5  2     9  1  4    7  6  8
```

Evaluate the `MIN` nodes first:

\\[ A = \min(3,5,2)=2 \\]

\\[ B = \min(9,1,4)=1 \\]

\\[ C = \min(7,6,8)=6 \\]

Now evaluate the root:

\\[ MAX = \max(2,1,6)=6 \\]

Therefore, `MAX` chooses action `C`, and the minimax value is `6`.

### Interpretation

- If MAX chooses `A`, MIN can force the outcome down to `2`.
- If MAX chooses `B`, MIN can force the outcome down to `1`.
- If MAX chooses `C`, the worst response still gives MAX `6`.
- Therefore, `C` is the safest optimal action.

## 7.5 Worked Example 2: Three-Ply Tree

```text
                              MAX
                         /             \
                       L                 R
                     MIN                MIN
                  /       \          /       \
                L1         L2       R1         R2
               MAX        MAX      MAX        MAX
              /  \       /  \     /  \       /  \
             3    5     6    9   1    2     0    -1
```

Evaluate the bottom `MAX` nodes:

\\[ L1=\max(3,5)=5 \\]

\\[ L2=\max(6,9)=9 \\]

\\[ R1=\max(1,2)=2 \\]

\\[ R2=\max(0,-1)=0 \\]

Evaluate the `MIN` nodes:

\\[ L=\min(5,9)=5 \\]

\\[ R=\min(2,0)=0 \\]

Evaluate the root:

\\[ MAX=\max(5,0)=5 \\]

MAX therefore chooses `L`.

## 7.6 Properties of Minimax

### Completeness

Minimax is complete if:

- The game tree is finite, and
- All legal successor states are generated correctly.

### Optimality

Minimax is optimal against an optimal opponent when its assumptions hold and the complete tree is searched to terminal states.

### Time Complexity

If `b` is the average branching factor and `m` is the maximum tree depth:

\\[ Time = O(b^m) \\]

### Space Complexity

With depth-first recursive generation:

\\[ Space = O(bm) \\]

Some simplified analyses state `O(m)` when only one path and minimal iterator information are stored. In standard tree-search analysis, `O(bm)` is commonly used.

## 7.7 Advantages of Minimax

- Produces the optimal decision under its assumptions.
- Provides a clear mathematical model of rational play.
- Is easy to understand and implement for small games.
- Forms the foundation of many advanced game-playing methods.

## 7.8 Limitations of Minimax

- Time grows exponentially with depth.
- Full search is impractical for large games.
- It assumes the opponent behaves optimally.
- Basic minimax does not directly model random events.
- It does not directly handle hidden information.
- Its quality in depth-limited search depends on the evaluation function.

---

## 8. Cutting Off Search and Evaluation Functions

For games such as chess, searching all the way to terminal states is usually impossible. Instead, the search stops at a selected depth.

### 8.1 Cutoff Test

A **cutoff test** replaces the ordinary terminal test for depth-limited game search.

```text
if TERMINAL-TEST(state) or depth = depthLimit:
    return EVALUATION(state)
```

Terminal states should still receive their true utilities.

### 8.2 Evaluation Function

An **evaluation function** estimates the expected utility of a non-terminal state.

For a board game, a simple linear evaluation may be:

\\[ EVAL(s)=w_1f_1(s)+w_2f_2(s)+\cdots+w_nf_n(s) \\]

where:

- `f_i(s)` is a measurable feature of state `s`.
- `w_i` is the importance or weight of that feature.

Possible chess features include:

- Material advantage
- King safety
- Piece mobility
- Control of the center
- Pawn structure

Possible Tic-Tac-Toe features include:

- Number of open winning lines for MAX
- Number of open winning lines for MIN
- Center control
- Number of possible forks

### 8.3 Requirements of a Good Evaluation Function

A useful evaluation function should be:

- Fast to compute
- Strongly related to the probability of winning
- Consistent in its interpretation
- Able to distinguish strategically different positions
- Accurate enough near the chosen cutoff depth

### 8.4 Horizon Effect

The **horizon effect** occurs when an important event lies just beyond the search cutoff, causing the current state to be evaluated misleadingly.

Example: A program delays losing a valuable piece until just beyond the search horizon and incorrectly treats the position as safe.

One response is **quiescence search**, which continues searching unstable positions until a relatively quiet state is reached.

---

# Part IV — Alpha–Beta Pruning

## 9. Introduction to Alpha–Beta Pruning

**Alpha–beta pruning** is an optimization of minimax that avoids evaluating branches that cannot influence the final decision.

Most important fact:

> Alpha–beta pruning returns exactly the same minimax value and optimal move as ordinary minimax, provided both search the same tree to the same depth using the same evaluation values.

It changes search efficiency, not the result.

## 9.1 Why Pruning Is Safe

Suppose MAX already has an alternative worth `5`. While examining another move, MAX discovers that MIN can force that alternative to at most `3`. MAX will never choose the new move because it already has a guaranteed value of `5`.

The remaining descendants of the inferior move do not need to be examined.

## 9.2 Meaning of Alpha and Beta

### Alpha (`α`)

`α` is the best, or highest, value found so far for MAX along the current path.

- MAX tries to increase alpha.
- Alpha begins at `−∞`.
- It acts as a lower bound on MAX's currently guaranteed outcome.

### Beta (`β`)

`β` is the best, or lowest, value found so far for MIN along the current path.

- MIN tries to decrease beta.
- Beta begins at `+∞`.
- It acts as an upper bound on what MAX can obtain along the current path.

## 9.3 Cutoff Condition

A branch can be pruned when:

\\[ \alpha \geq \beta \\]

Equivalent descriptions are:

- At a MAX node, prune when the current value is `≥ β`.
- At a MIN node, prune when the current value is `≤ α`.

## 9.4 Types of Cutoff

### Alpha Cutoff

An alpha cutoff normally occurs at a `MIN` node.

If MIN finds a value `≤ α`, MAX already has an equal or better choice elsewhere. The remaining children of that MIN node can be pruned.

### Beta Cutoff

A beta cutoff normally occurs at a `MAX` node.

If MAX finds a value `≥ β`, MIN already has an equal or better choice elsewhere. The remaining children of that MAX node can be pruned.

## 9.5 Alpha–Beta Pseudocode

```text
function ALPHA-BETA-SEARCH(state):
    bestAction = null
    alpha = -∞
    beta = +∞

    for each action in ACTIONS(state):
        value = MIN-VALUE(RESULT(state, action), alpha, beta)
        if value > alpha:
            alpha = value
            bestAction = action

    return bestAction


function MAX-VALUE(state, alpha, beta):
    if TERMINAL-TEST(state):
        return UTILITY(state)

    value = -∞

    for each action in ACTIONS(state):
        value = max(value,
                    MIN-VALUE(RESULT(state, action), alpha, beta))

        if value >= beta:
            return value              // beta cutoff

        alpha = max(alpha, value)

    return value


function MIN-VALUE(state, alpha, beta):
    if TERMINAL-TEST(state):
        return UTILITY(state)

    value = +∞

    for each action in ACTIONS(state):
        value = min(value,
                    MAX-VALUE(RESULT(state, action), alpha, beta))

        if value <= alpha:
            return value              // alpha cutoff

        beta = min(beta, value)

    return value
```

## 9.6 Detailed Worked Example

Assume nodes are examined from left to right.

```text
                          MAX
                    /       |       \
                   A        B        C
                  MIN      MIN      MIN
                /  |  \   / | \    / | \
               3   5   4 2  9  8  4  1  7
```

### Step 1: Evaluate A

At node `A`:

\\[ A=\min(3,5,4)=3 \\]

The root updates:

\\[ \alpha=\max(-\infty,3)=3 \\]

MAX can now guarantee at least `3`.

### Step 2: Evaluate B

At node `B`, the first child has value `2`.

So:

\\[ \beta=2 \\]

Because:

\\[ \beta \leq \alpha \quad \Rightarrow \quad 2 \leq 3 \\]

MIN can force the value of `B` to at most `2`. MAX already has option `A` worth `3`, so MAX will never choose `B`.

The remaining leaves `9` and `8` are pruned.

### Step 3: Evaluate C

At node `C`, the first child is `4`.

Current beta becomes `4`. Because `4 > 3`, continue.

The second child is `1`.

Current beta becomes:

\\[ \beta=\min(4,1)=1 \\]

Now:

\\[ 1 \leq 3 \\]

The final child `7` is pruned.

### Final Decision

The root keeps action `A` with value `3`.

Ordinary minimax would examine all nine leaves. Alpha–beta pruning examines only six leaves in this ordering.

## 9.7 A Deeper Beta-Cutoff Example

Suppose a MIN node has already found an option worth `4`, so `β = 4`. It then examines another child that is a MAX node.

If that MAX node finds a child worth `6`, its value is at least `6`. Because:

\\[ 6 \geq \beta=4 \\]

MIN will never select that MAX branch; MIN already has an option worth `4`. The remaining children of that MAX node can be pruned. This is a beta cutoff.

## 9.8 Effect of Move Ordering

The number of pruned nodes depends heavily on the order in which moves are examined.

### Best-Case Ordering

If the best moves are examined first:

\\[ Time = O(b^{m/2}) \\]

This allows alpha–beta search to examine roughly twice as many plies as minimax using a similar amount of computation.

### Worst-Case Ordering

If poor moves are examined first:

\\[ Time = O(b^m) \\]

This is the same asymptotic time complexity as ordinary minimax.

### Average Case

Performance lies between the best and worst cases and depends on how effectively moves are ordered.

## 9.9 Move-Ordering Techniques

Common methods include:

- Search likely captures or winning moves first.
- Use domain knowledge.
- Examine the move that was best at a shallower depth first.
- Use iterative deepening.
- Store previously examined positions in a transposition table.
- Use learned move-ordering policies.

## 9.10 Properties of Alpha–Beta Search

| Property | Alpha–beta pruning |
|---|---|
| Result | Same as minimax |
| Completeness | Complete for a finite tree |
| Optimality | Optimal under minimax assumptions |
| Worst-case time | `O(b^m)` |
| Best-case time | `O(b^(m/2))` |
| Depth-first space | `O(bm)` |
| Main benefit | Searches fewer nodes |

## 9.11 Frequent Alpha–Beta Mistakes

1. **Pruning because a value merely looks poor.** Prune only when a valid bound proves that the remaining branch cannot affect the decision.
2. **Using `α` as MIN's value.** Alpha is MAX's best guaranteed value.
3. **Using `β` as MAX's value.** Beta is MIN's best guaranteed value.
4. **Changing both bounds at every node.** MAX normally updates alpha; MIN normally updates beta.
5. **Forgetting the cutoff equality.** A cutoff is valid when `α ≥ β`, including equality.
6. **Claiming pruning changes the answer.** Correct alpha–beta pruning changes only the number of examined nodes.
7. **Ignoring traversal order.** You must know the child-examination order before identifying exact pruned branches.

---

# Part V — Tic-Tac-Toe as a Game-Playing Problem

## 10. Overview of Tic-Tac-Toe

Tic-Tac-Toe is a two-player game played on a `3 × 3` grid.

- Player `X` and player `O` take turns.
- A player wins by placing three marks in a horizontal, vertical, or diagonal line.
- If all nine squares are filled without a winner, the game is a draw.

Tic-Tac-Toe is a useful teaching problem because it is small enough to solve completely but still demonstrates adversarial reasoning.

## 10.1 Classification

Tic-Tac-Toe is:

- Two-player
- Turn-taking
- Deterministic
- Perfect-information
- Zero-sum
- Finite

## 10.2 Problem Formulation

### State

A state contains:

- The contents of all nine squares
- The player whose turn comes next

Each square contains `X`, `O`, or blank.

### Initial State

```text
   |   |  
---+---+---
   |   |  
---+---+---
   |   |  
```

`X` normally moves first.

### Actions

Place the current player's mark in any empty square.

### Result Function

The selected empty square receives the current player's mark, and the turn changes to the other player.

### Terminal Test

The state is terminal if:

- A row contains three identical nonblank marks,
- A column contains three identical nonblank marks,
- A diagonal contains three identical nonblank marks, or
- No empty square remains.

### Utility

From X's perspective:

- X win: `+1`
- Draw: `0`
- O win: `−1`

If faster victories are preferred, depth may be incorporated:

\\[ UTILITY(s)=
\begin{cases}
10-d, & \text{if MAX wins at depth } d \\
0, & \text{if draw} \\
d-10, & \text{if MIN wins at depth } d
\end{cases} \\]

The depth-sensitive form prefers earlier wins and later losses. It is an implementation refinement, not a requirement of basic minimax.

## 10.3 Size of the Search Space

At the beginning, there are `9` legal moves. After one move there are at most `8`, then `7`, and so on.

An easy upper bound on full move sequences is:

\\[ 9! = 362{,}880 \\]

The actual number of complete legal games is smaller because play stops as soon as someone wins. Many paths also reach equivalent positions under rotation or reflection.

Tic-Tac-Toe is therefore small enough for complete minimax search.

## 10.4 Board Encoding

A program may represent the board as:

- A one-dimensional array of length `9`
- A `3 × 3` array
- A string such as `"XO__X_O__"`
- Bitboards for efficient computation

An indexed board is convenient:

```text
 0 | 1 | 2
---+---+---
 3 | 4 | 5
---+---+---
 6 | 7 | 8
```

The eight winning lines are:

```text
(0,1,2), (3,4,5), (6,7,8),
(0,3,6), (1,4,7), (2,5,8),
(0,4,8), (2,4,6)
```

## 10.5 Minimax for Tic-Tac-Toe

```text
function TICTACTOE-MINIMAX(board, maximizingPlayer):
    if X has won:
        return +1
    if O has won:
        return -1
    if board is full:
        return 0

    if maximizingPlayer:
        best = -∞
        for each empty square:
            place X
            score = TICTACTOE-MINIMAX(board, false)
            remove X
            best = max(best, score)
        return best

    else:
        best = +∞
        for each empty square:
            place O
            score = TICTACTOE-MINIMAX(board, true)
            remove O
            best = min(best, score)
        return best
```

To choose an action, the program tries each legal move and selects the one with the best returned score.

## 10.6 Worked Tic-Tac-Toe Position

Assume `X` is MAX and it is X's turn.

```text
 X | O | X
---+---+---
 O | X |  
---+---+---
   |   | O
```

The empty squares are `5`, `6`, and `7`.

If X plays square `6`, the board becomes:

```text
 X | O | X
---+---+---
 O | X |  
---+---+---
 X |   | O
```

X completes the diagonal `(2,4,6)` and wins immediately. This successor has utility `+1`. Therefore, any correct minimax agent selects square `6`.

## 10.7 Example Requiring Defense

Assume it is O's turn and O is MIN.

```text
 X | X |  
---+---+---
 O |   |  
---+---+---
   |   |  
```

If O ignores square `2`, X can play there on the next turn and win. Minimax recognizes this future loss and blocks at square `2`.

This demonstrates why the agent must search beyond the immediate board appearance.

## 10.8 Optimal Tic-Tac-Toe Strategy

With perfect play from both players, Tic-Tac-Toe ends in a draw.

A useful priority order is:

1. Win immediately if possible.
2. Block an opponent's immediate win.
3. Create a fork: two simultaneous winning threats.
4. Block the opponent's fork.
5. Take the center if available.
6. Take the opposite corner when appropriate.
7. Take an empty corner.
8. Take an empty side.

These rules summarize good play, but minimax derives the correct decision systematically from the game tree.

## 10.9 Using Alpha–Beta Pruning in Tic-Tac-Toe

Alpha–beta pruning can reduce the number of positions evaluated. Good ordering includes:

1. Immediate winning moves
2. Immediate blocks
3. Center
4. Corners
5. Sides

Because Tic-Tac-Toe is small, minimax alone is sufficient. Alpha–beta pruning is nevertheless valuable for demonstrating how the same method scales to larger games.

## 10.10 Common Implementation Errors

- Failing to undo a trial move during recursive search
- Evaluating a draw before checking whether the last move produced a win
- Using utility from the wrong player's perspective
- Allowing play to continue after a terminal state
- Alternating MAX and MIN incorrectly
- Returning a score when the calling function expects an action
- Treating a side square as a corner

---

# Part VI — Stochastic Games

## 11. Introduction to Stochastic Games

A **stochastic game** is a game in which state transitions or outcomes are influenced by random events as well as player actions.

Randomness may be introduced by:

- Dice
- Shuffled cards
- Randomly generated events
- Probabilistic action outcomes
- Uncertain environmental changes

Examples include Backgammon, Ludo, Monopoly, and many card or strategy games.

## 11.1 Why Ordinary Minimax Is Insufficient

Minimax assumes that each successor is chosen by MAX or MIN. In a stochastic game, some successors are selected by chance according to known or estimated probabilities.

Treating chance as an adversary would be too pessimistic. Treating chance as a cooperative player would be too optimistic. Instead, the algorithm calculates an expected value.

## 11.2 Chance Nodes

A game tree for a stochastic game may contain three types of internal nodes:

- **MAX node:** Selects the maximum child value.
- **MIN node:** Selects the minimum child value.
- **CHANCE node:** Calculates the probability-weighted average of child values.

For a chance node `s`:

\\[ V(s)=\sum_i P(i)\,V(RESULT(s,i)) \\]

where:

- `i` is a possible random outcome.
- `P(i)` is the probability of that outcome.
- The probabilities sum to `1`.

## 11.3 Expected Utility

If outcomes have utilities `u_1,u_2,\ldots,u_n` and probabilities `p_1,p_2,\ldots,p_n`, expected utility is:

\\[ EU=\sum_{i=1}^{n}p_i u_i \\]

with:

\\[ \sum_{i=1}^{n}p_i=1 \\]

The rational action under a risk-neutral expected-utility model is the action with the greatest expected utility.

## 11.4 Expectiminimax

**Expectiminimax** extends minimax by adding chance nodes.

\\[ EXPECTIMINIMAX(s)=
\begin{cases}
UTILITY(s), & \text{if } s \text{ is terminal} \\
\max\limits_a EXPECTIMINIMAX(RESULT(s,a)), & \text{if } s \text{ is a MAX node} \\
\min\limits_a EXPECTIMINIMAX(RESULT(s,a)), & \text{if } s \text{ is a MIN node} \\
\sum\limits_i P(i)EXPECTIMINIMAX(RESULT(s,i)), & \text{if } s \text{ is a CHANCE node}
\end{cases} \\]

## 11.5 Expectiminimax Pseudocode

```text
function EXPECTIMINIMAX(state):
    if TERMINAL-TEST(state):
        return UTILITY(state)

    if NODE-TYPE(state) = MAX:
        value = -∞
        for each action in ACTIONS(state):
            value = max(value,
                        EXPECTIMINIMAX(RESULT(state, action)))
        return value

    if NODE-TYPE(state) = MIN:
        value = +∞
        for each action in ACTIONS(state):
            value = min(value,
                        EXPECTIMINIMAX(RESULT(state, action)))
        return value

    if NODE-TYPE(state) = CHANCE:
        value = 0
        for each outcome in OUTCOMES(state):
            value = value + PROBABILITY(outcome) ×
                            EXPECTIMINIMAX(RESULT(state, outcome))
        return value
```

## 11.6 Worked Example 1: Choosing Between Two Risky Actions

MAX must choose action `A` or `B`.

```text
                         MAX
                       /     \
                      A       B
                   CHANCE   CHANCE
                   /   \     /   \
              0.5 /     \0.5 0.5/ \0.5
                 6       0     4    3
```

For action `A`:

\\[ EU(A)=0.5(6)+0.5(0)=3 \\]

For action `B`:

\\[ EU(B)=0.5(4)+0.5(3)=3.5 \\]

Therefore, a risk-neutral expectiminimax agent chooses `B` because:

\\[ 3.5>3 \\]

## 11.7 Worked Example 2: Unequal Probabilities

Suppose action `P` produces utility `10` with probability `0.2` and utility `2` with probability `0.8`.

\\[ EU(P)=0.2(10)+0.8(2)=2+1.6=3.6 \\]

Action `Q` guarantees utility `3`.

\\[ EU(Q)=1.0(3)=3 \\]

A risk-neutral agent chooses `P` because `3.6 > 3`, even though `Q` is safer.

## 11.8 Risk Attitude and Utility

Expected monetary value and expected utility are not always the same.

- A **risk-neutral** agent cares about expected numerical payoff.
- A **risk-averse** agent may prefer a smaller but more certain outcome.
- A **risk-seeking** agent may prefer higher variance.

Risk attitude can be represented by applying a utility function to outcomes before taking the expectation.

## 11.9 Stochastic Game as a State-Transition Model

A more general stochastic or Markov game may be described by:

- A set of states `S`
- A set of players
- An action set for each player
- A transition probability `P(s' | s, a)`
- A reward or payoff function `R_i`
- A discount factor `γ` for future rewards

In a two-player zero-sum setting, a simplified backup may be expressed as:

\\[ V(s)=\max_a \min_b \sum_{s'} P(s'\mid s,a,b)
\left[R(s,a,b,s')+\gamma V(s')\right] \\]

This equation says:

1. MAX selects action `a`.
2. MIN selects counteraction `b`.
3. The next state `s'` occurs according to a probability distribution.
4. The current reward and discounted future value are combined.

This is a more general model than the simple turn-taking chance tree normally required for introductory exam problems.

## 11.10 Complexity of Stochastic Search

Chance nodes increase the effective branching factor.

If each decision node has about `b` actions and each chance node has about `c` outcomes, a tree containing `d` action–chance pairs may grow approximately as:

\\[ O((bc)^d) \\]

The exact expression depends on the order and number of MAX, MIN, and CHANCE levels. The important point is that random outcomes create additional branches and make full search more expensive.

## 11.11 Pruning in Stochastic Games

Ordinary alpha–beta pruning relies on strict lower and upper bounds created by MAX and MIN choices. A chance node combines all successors using a weighted average, so a single examined child normally does not determine the complete value.

Pruning is still possible if strong bounds on remaining outcomes are known, but it is more difficult and usually less effective than ordinary alpha–beta pruning.

## 11.12 Evaluation Functions in Stochastic Games

Evaluation functions must be more carefully calibrated because chance nodes calculate numerical averages.

In deterministic minimax, any order-preserving transformation of evaluation scores often preserves action ordering. In expectiminimax, the actual numerical magnitudes matter because values are multiplied by probabilities and added.

For example, changing scores nonlinearly can change which expected value is highest.

## 11.13 Limitations of Expectiminimax

- It requires probabilities for chance outcomes.
- The tree can grow very quickly.
- Incorrect probability estimates produce poor decisions.
- It normally assumes rational opponents.
- Hidden information requires additional belief-state reasoning.
- Expected utility may not capture practical risk preferences unless the utility function is designed appropriately.

---

# Part VII — Comparisons and Connections

## 12. Minimax vs. Alpha–Beta vs. Expectiminimax

| Feature | Minimax | Alpha–beta pruning | Expectiminimax |
|---|---|---|---|
| Main purpose | Optimal adversarial decision | Efficient minimax search | Decision-making with opponents and chance |
| Node types | MAX, MIN | MAX, MIN | MAX, MIN, CHANCE |
| Random events | Not directly supported | Not directly supported | Supported |
| Backup at MAX | Maximum | Maximum | Maximum |
| Backup at MIN | Minimum | Minimum | Minimum |
| Backup at chance | Not applicable | Not applicable | Probability-weighted average |
| Final result | Minimax value | Same minimax value | Expected minimax value |
| Worst-case time | `O(b^m)` | `O(b^m)` | Larger due to chance branches |
| Best-case improvement | None | `O(b^(m/2))` with ideal ordering | Standard alpha–beta does not directly apply |
| Typical example | Tic-Tac-Toe | Chess/Tic-Tac-Toe optimization | Backgammon |

## 12.1 Game Search vs. Single-Agent Search

| Concept | Single-agent search | Game search |
|---|---|---|
| Tree levels | Same agent/environment transitions | Often alternate between MAX and MIN |
| Objective | Reach goal or minimize cost | Maximize utility against an opponent |
| Solution | Path or action sequence | Strategy contingent on opponent actions |
| Leaf value | Goal test/path cost | Utility or evaluation score |
| Uncertainty source | Environment or unknown state | Opponent and possibly chance |

## 12.2 Terminal Utility vs. Evaluation Function

| Terminal utility | Evaluation function |
|---|---|
| Used at a true end state | Used at a non-terminal cutoff state |
| Exact outcome value | Estimate of future outcome |
| Examples: win `+1`, draw `0`, loss `−1` | Examples: material balance, mobility, open lines |
| Does not need to predict beyond the state | Must predict strategic promise |

---

# Part VIII — Exam-Focused Problem-Solving Methods

## 13. How to Solve a Minimax Tree in an Exam

Use the following method:

1. Mark every level clearly as `MAX` or `MIN`.
2. Start at the deepest internal nodes.
3. At every MAX node, write the maximum child value.
4. At every MIN node, write the minimum child value.
5. Continue backing values upward.
6. At the root, circle the selected action and state the minimax value.
7. Add one sentence explaining the result.

### Quick Memory Rule

> MAX takes the maximum; MIN takes the minimum; leaves provide the evidence.

## 14. How to Trace Alpha–Beta Pruning in an Exam

1. Write the traversal order, usually left to right.
2. Initialize `α = −∞` and `β = +∞` at the root.
3. Carry both bounds down the current path.
4. At MAX, update `α` using `α = max(α, value)`.
5. At MIN, update `β` using `β = min(β, value)`.
6. When `α ≥ β`, mark the remaining siblings as pruned.
7. Never use values from pruned leaves.
8. State that the selected move remains the same as minimax.

### Bound Table Template

| Visited node | Node type | Child value | Updated `α` | Updated `β` | Cutoff? |
|---|---|---:|---:|---:|---|
| ... | MAX/MIN | ... | ... | ... | Yes/No |

## 15. How to Solve an Expectiminimax Question

1. Identify MAX, MIN, and CHANCE nodes.
2. Begin from the leaves.
3. At chance nodes, multiply each value by its probability and add.
4. Check that the probabilities at each chance node sum to `1`.
5. At MIN nodes, take the minimum expected value.
6. At MAX nodes, take the maximum expected value.
7. State both the chosen action and its expected utility.

### Quick Memory Rule

> MAX chooses high, MIN chooses low, and CHANCE computes the weighted average.

---

# Part IX — Practice Problems with Solutions

## 16. Practice Problem 1: Basic Minimax

A MAX root has three MIN children:

- `A` has leaves `4, 7, 2`.
- `B` has leaves `3, 6, 5`.
- `C` has leaves `8, 1, 9`.

Find the minimax value and optimal action.

### Solution

\\[ A=\min(4,7,2)=2 \\]

\\[ B=\min(3,6,5)=3 \\]

\\[ C=\min(8,1,9)=1 \\]

\\[ MAX=\max(2,3,1)=3 \\]

**Answer:** MAX chooses `B`, and the minimax value is `3`.

## 17. Practice Problem 2: Alpha–Beta Pruning

A MAX root examines three MIN nodes from left to right:

- `A`: leaves `5, 6, 7`
- `B`: leaves `4, 8, 9`
- `C`: leaves `6, 2, 10`

Identify the pruned leaves.

### Solution

At `A`:

\\[ A=\min(5,6,7)=5 \\]

Root alpha becomes `5`.

At `B`, the first leaf is `4`. Therefore beta becomes `4`. Since:

\\[ \beta=4 \leq \alpha=5 \\]

the leaves `8` and `9` are pruned.

At `C`, first examine `6`, so beta is `6`; no cutoff because `6 > 5`. Next examine `2`, so beta becomes `2`. Since `2 ≤ 5`, leaf `10` is pruned.

**Answer:** The pruned leaves are `8`, `9`, and `10`. The root retains action `A` with value `5`.

## 18. Practice Problem 3: Expected Utility

MAX has two actions:

- `A` produces `10` with probability `0.3` and `0` with probability `0.7`.
- `B` produces `5` with probability `0.6` and `2` with probability `0.4`.

Which action should a risk-neutral agent choose?

### Solution

\\[ EU(A)=0.3(10)+0.7(0)=3 \\]

\\[ EU(B)=0.6(5)+0.4(2)=3+0.8=3.8 \\]

**Answer:** Choose `B`, because its expected utility is `3.8`, which is greater than `3`.

## 19. Practice Problem 4: Conceptual Question

**Question:** Why does alpha–beta pruning not change the move selected by minimax?

### Model Answer

Alpha–beta pruning removes only branches whose values cannot affect the decision at an ancestor node. Alpha records MAX's best guaranteed value, while beta records MIN's best guaranteed value. When `α ≥ β`, one player already has a better alternative, so the unexplored descendants cannot change the ancestor's choice. Therefore, alpha–beta search returns the same minimax value and action while evaluating fewer nodes.

## 20. Practice Problem 5: Tic-Tac-Toe Formulation

**Question:** Formulate Tic-Tac-Toe as a game-search problem.

### Model Answer

Tic-Tac-Toe is a deterministic, two-player, zero-sum, perfect-information game. A state consists of the nine board cells and the player to move. The initial state is an empty board with X to move. Legal actions place the current player's mark in an empty cell. The result function returns the updated board and changes the player. A state is terminal if X or O has three marks in a row or the board is full. From X's perspective, the utility is `+1` for an X win, `0` for a draw, and `−1` for an O win. Minimax can search the complete finite tree and select an optimal move.

## 21. Practice Problem 6: True or False

1. Alpha–beta pruning may change the minimax value.  
   **False.** Correct pruning preserves it.

2. A chance node returns its largest child value.  
   **False.** It returns a probability-weighted average.

3. Tic-Tac-Toe is a stochastic game.  
   **False.** It is deterministic.

4. Minimax assumes the opponent plays optimally.  
   **True.**

5. Alpha is MAX's best value found so far along the path.  
   **True.**

6. Good move ordering improves alpha–beta pruning.  
   **True.**

7. A terminal utility and a heuristic evaluation are always the same thing.  
   **False.** One is exact; the other normally estimates a non-terminal state's value.

8. At a MIN node, beta can only stay the same or decrease during child evaluation.  
   **True.**

---

# Part X — Important Long-Answer Topics

## 22. “Explain the Minimax Algorithm with an Example”

A strong answer should include:

1. Definition of adversarial search
2. MAX and MIN roles
3. Game-tree representation
4. Recursive minimax equation
5. Pseudocode
6. A small solved tree
7. Completeness and optimality
8. Time and space complexity
9. Advantages and limitations

## 23. “Explain Alpha–Beta Pruning”

A strong answer should include:

1. Definition and purpose
2. Statement that it returns the same result as minimax
3. Meanings of alpha and beta
4. Initial values `−∞` and `+∞`
5. Cutoff condition `α ≥ β`
6. Alpha and beta cutoff explanations
7. Pseudocode
8. A traced example showing pruned nodes
9. Best- and worst-case time complexity
10. Importance of move ordering

## 24. “Describe Tic-Tac-Toe as an AI Problem”

A strong answer should include:

1. Classification of the game
2. State representation
3. Initial state
4. Legal actions
5. Result function
6. Terminal test
7. Utility values
8. Use of minimax
9. Search-space discussion
10. Optimal-play result: draw when both players play perfectly

## 25. “What Are Stochastic Games?”

A strong answer should include:

1. Definition
2. Examples
3. Difference from deterministic games
4. Chance-node explanation
5. Expected-utility equation
6. Expectiminimax equation or pseudocode
7. A short numerical example
8. Complexity and limitations
9. Comment on risk preferences or utility when relevant

---

# Part XI — Frequently Confused Concepts

## 26. Minimax Value vs. Utility Value

- **Utility value** is assigned directly to a terminal state.
- **Minimax value** is backed up from descendants and can belong to any game state.

A terminal node's minimax value equals its utility. An internal node's minimax value is calculated from its children.

## 27. Action vs. Value

- `max(...)` returns the largest value.
- `arg max(...)` returns the action associated with the largest value.

An exam answer should usually state both the selected action and the value.

## 28. Alpha–Beta Pruning vs. Depth Cutoff

- **Alpha–beta pruning** skips a branch because it cannot affect the minimax decision.
- **Depth cutoff** stops search because of a computational limit and uses an estimated evaluation.

Alpha–beta pruning is exact relative to the searched tree. A depth cutoff introduces approximation unless the cutoff states happen to be terminal.

## 29. Chance vs. Opponent

- An opponent deliberately selects an action according to its strategy.
- Chance selects an outcome according to a probability distribution.

Therefore, opponent nodes use `min` or `max`, whereas chance nodes use a weighted average.

## 30. Perfect Information vs. Determinism

- **Perfect information** concerns what players can observe.
- **Determinism** concerns whether actions have predictable outcomes.

The two properties answer different questions.

---

# Part XII — Rapid Revision Sheet

## 31. Essential Definitions

- **Adversarial search:** Search in an environment containing competing agents.
- **Game tree:** Tree of possible game states and moves.
- **MAX:** Player that tries to maximize utility.
- **MIN:** Player that tries to minimize MAX's utility.
- **Minimax value:** Best guaranteed outcome against an optimal opponent.
- **Utility function:** Exact payoff assigned to a terminal state.
- **Evaluation function:** Estimated desirability of a non-terminal state.
- **Alpha:** Highest value MAX can currently guarantee along the path.
- **Beta:** Lowest value MIN can currently guarantee along the path.
- **Alpha–beta pruning:** Elimination of branches that cannot affect the minimax decision.
- **Chance node:** Node whose outgoing branches represent random outcomes.
- **Expectiminimax:** Minimax extended with probability-weighted chance nodes.
- **Ply:** One move by one player.
- **Horizon effect:** Error caused by an important event lying beyond the search cutoff.

## 32. Essential Formulas

### Minimax

\\[ MINIMAX(s)=
\begin{cases}
UTILITY(s), & \text{terminal} \\
\max_a MINIMAX(RESULT(s,a)), & MAX \\
\min_a MINIMAX(RESULT(s,a)), & MIN
\end{cases} \\]

### Alpha–Beta Cutoff

\\[ \alpha \geq \beta \\]

### Expected Utility

\\[ EU=\sum_i p_i u_i \\]

### Minimax Time

\\[ O(b^m) \\]

### Alpha–Beta Best Case

\\[ O(b^{m/2}) \\]

## 33. One-Minute Comparison

```text
MINIMAX:
MAX → maximum
MIN → minimum

ALPHA–BETA:
Same answer as minimax
Prune when α ≥ β
Good ordering gives more pruning

EXPECTIMINIMAX:
MAX → maximum
MIN → minimum
CHANCE → Σ probability × value
```

## 34. Final Exam Checklist

Before the exam, make sure you can:

- [ ] Define adversarial search and game playing.
- [ ] Classify a game by determinism, information, and payoff structure.
- [ ] List all components of a formal game representation.
- [ ] Draw a game tree and label MAX/MIN levels.
- [ ] Solve a minimax tree correctly.
- [ ] Write the minimax recursive equation.
- [ ] Write or explain minimax pseudocode.
- [ ] State minimax time and space complexity.
- [ ] Define alpha and beta precisely.
- [ ] Trace alpha–beta pruning left to right.
- [ ] Explain why pruned branches cannot change the answer.
- [ ] State best- and worst-case alpha–beta complexity.
- [ ] Formulate Tic-Tac-Toe as a game-search problem.
- [ ] Explain why perfect Tic-Tac-Toe play ends in a draw.
- [ ] Calculate expected utility at chance nodes.
- [ ] Distinguish minimax from expectiminimax.
- [ ] Explain the horizon effect and evaluation functions.

---

# Part XIII — Additional Practice Questions

## 35. Very Short Questions

1. What is adversarial search?
2. Define a game tree.
3. What is a ply?
4. What is the role of MAX?
5. What is the role of MIN?
6. What is a terminal state?
7. Define a utility function.
8. What does `arg max` return?
9. Define the minimax value of a state.
10. What is alpha in alpha–beta pruning?
11. What is beta in alpha–beta pruning?
12. State the alpha–beta cutoff condition.
13. Does alpha–beta pruning change the final minimax result?
14. What is move ordering?
15. Why is Tic-Tac-Toe deterministic?
16. What is a chance node?
17. State the expected-utility formula.
18. Name one stochastic game.
19. What is an evaluation function?
20. Define the horizon effect.

## 36. Short-Answer Questions

1. Differentiate ordinary search from adversarial search.
2. Differentiate deterministic and stochastic games.
3. Differentiate perfect- and imperfect-information games.
4. Explain the role of rationality in minimax.
5. Explain how values are backed up in a minimax tree.
6. Why does minimax have exponential time complexity?
7. Explain alpha and beta using lower and upper bounds.
8. Why does move ordering affect pruning?
9. Describe the terminal test for Tic-Tac-Toe.
10. Why is an evaluation function needed in complex games?
11. Explain how a chance node is evaluated.
12. Why is pruning harder in expectiminimax trees?

## 37. Long-Answer Questions

1. Explain game playing as an adversarial-search problem and describe the formal components of a game.
2. Derive and explain the minimax algorithm with pseudocode and an example.
3. Explain alpha–beta pruning, including alpha and beta bounds, cutoff conditions, pseudocode, complexity, and move ordering.
4. Formulate Tic-Tac-Toe as a game-search problem and explain how minimax produces optimal play.
5. Explain stochastic games and the expectiminimax algorithm with a numerical example.
6. Compare minimax, alpha–beta pruning, and expectiminimax.
7. Discuss the limitations of full game-tree search and the role of cutoff tests and evaluation functions.

## 38. Numerical Exercises for Self-Practice

### Exercise A

A MAX root has MIN children with leaves:

- `P = {2, 8, 5}`
- `Q = {3, 4, 7}`
- `R = {1, 9, 6}`

Find the optimal action and minimax value.

**Answer:** `Q`, value `3`.

### Exercise B

Trace alpha–beta pruning from left to right:

- `P = {7, 8, 9}`
- `Q = {5, 10, 11}`
- `R = {8, 4, 12}`

All three are MIN children of a MAX root.

**Answer:** After `P`, root `α = 7`. At `Q`, seeing `5` causes pruning of `10` and `11`. At `R`, inspect `8`, then `4`; the value `4 ≤ 7` prunes `12`. Root selects `P`, value `7`.

### Exercise C

Action `A` gives utility `12` with probability `0.25` and utility `4` with probability `0.75`. Action `B` gives utility `7` with probability `0.6` and utility `5` with probability `0.4`.

**Answer:**

\\[ EU(A)=0.25(12)+0.75(4)=6 \\]

\\[ EU(B)=0.6(7)+0.4(5)=6.2 \\]

Choose `B`.
