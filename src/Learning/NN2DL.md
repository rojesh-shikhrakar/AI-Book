# Neural Networks &amp; Deep Learning

## Learning Outcomes

After studying this chapter, you should be able to:

1. Define an artificial neural network and explain its relationship to biological neurons.
2. Describe the mathematical model of an artificial neuron.
3. Explain weights, bias, net input, activation functions, layers, and network topology.
4. Distinguish feed-forward networks from feed-back or recurrent networks.
5. Realize basic Boolean gates using McCulloch–Pitts neurons or perceptrons.
6. Explain why XOR cannot be implemented by a single-layer perceptron.
7. Describe learning in neural networks and the role of a learning rule.
8. Derive and apply the backpropagation algorithm.
9. Explain the structure, learning, recall, energy function, and applications of a Hopfield network.
10. Explain the stochastic operation, energy model, learning process, and uses of Boltzmann machines.

---

## 1. Introduction to Artificial Neural Networks

### 1.1 What Is an Artificial Neural Network?

An **Artificial Neural Network (ANN)** is a computational model made of many interconnected processing units called **artificial neurons**. It learns relationships between inputs and outputs by adjusting the strengths of the connections between neurons.

An ANN is inspired by the nervous system, but it is a simplified mathematical model rather than an exact simulation of the human brain.

> **Exam definition:** An artificial neural network is a network of interconnected artificial neurons that processes information through weighted connections and learns by modifying those weights according to a learning rule.

An ANN normally has the following characteristics:

- It contains multiple interconnected processing elements.
- Information is stored in the connection weights.
- Processing may occur in parallel across neurons.
- It can learn from examples instead of being explicitly programmed with every rule.
- It can generalize from training examples to previously unseen data.
- It can tolerate incomplete, noisy, or partially incorrect input.
- Complex behavior emerges from the collective operation of simple neurons.

### 1.2 Biological Inspiration

A biological neuron has four important parts:

| Biological component | Main function | ANN equivalent |
|---|---|---|
| Dendrites | Receive signals | Input connections |
| Synapses | Control signal strength | Weights |
| Cell body or soma | Combines incoming signals | Summation function |
| Axon | Sends the output signal | Neuron output |

The analogy is useful, but an artificial neuron is much simpler than a biological neuron.

### 1.3 Why Neural Networks Are Useful

Traditional programs require a programmer to specify explicit rules. This is difficult when the required relationship is complex, uncertain, nonlinear, or cannot be easily expressed as rules.

Neural networks can learn such relationships from data. They are particularly useful for:

- Classification
- Prediction and forecasting
- Pattern recognition
- Function approximation
- Image and speech recognition
- Natural language processing
- Medical diagnosis
- Fraud detection
- Robotics and control
- Associative memory
- Optimization

### 1.4 Important Properties of Neural Networks

#### Learning ability

The network improves its behavior by changing its weights using examples or feedback.

#### Generalization

After training, the network can produce a reasonable answer for an input it did not see during training.

#### Nonlinearity

Nonlinear activation functions allow a neural network to represent complex decision boundaries and relationships.

#### Parallel processing

Many neurons can operate at the same time. This makes neural networks naturally suitable for parallel hardware.

#### Fault tolerance

Knowledge is often distributed across many weights. Damage to a small part of the network may reduce performance gradually rather than cause total failure.

#### Adaptivity

A network can be retrained or updated when the data or environment changes.

### 1.5 Neural Networks in a Learning Agent

A **learning agent** improves its performance through experience. Its commonly described components are:

- **Performance element:** Selects actions.
- **Learning element:** Improves the performance element.
- **Critic:** Evaluates the agent's behavior and supplies feedback.
- **Problem generator:** Suggests exploratory actions that may produce useful experience.

An ANN can serve as part of the learning element or performance element. For example, it may learn to classify a perceived object, estimate the value of an action, predict the next state, or directly choose an action.

---

## 2. Basic Terminology

| Term | Meaning |
|---|---|
| Neuron or node | Basic processing unit of a neural network |
| Input | A feature or signal supplied to a neuron or network |
| Weight | Numerical strength of a connection |
| Bias | An adjustable constant that shifts the activation threshold |
| Net input | Weighted sum of inputs plus bias |
| Activation function | Function that converts net input into neuron output |
| Layer | Group of neurons at the same level of processing |
| Architecture or topology | Arrangement of neurons and connections |
| Training example | Input, and possibly target output, used for learning |
| Epoch | One complete pass through the training set |
| Learning rate | Step size used during weight updates |
| Loss or error function | Measures disagreement between prediction and target |
| Inference or recall | Use of a trained network to produce an output |

### 2.1 Layers of a Neural Network

#### Input layer

The input layer accepts feature values. It generally distributes these values to the next layer rather than performing complex computation.

#### Hidden layer

A hidden layer lies between the input and output layers. Hidden neurons learn intermediate representations and allow the network to model nonlinear relationships.

#### Output layer

The output layer produces the network's final prediction or decision.

A network with no hidden layer is often called a **single-layer network**, because only the output layer has trainable computational neurons. A network with one or more hidden layers is a **multilayer network**.

---

## 3. Mathematical Model of an Artificial Neuron

### 3.1 Components of the Model

Suppose a neuron receives inputs

\\[ x_1, x_2, \ldots, x_n \\]

with corresponding connection weights

\\[ w_1, w_2, \ldots, w_n. \\]

The neuron first calculates the weighted sum:

\\[ \sum_{i=1}^{n} w_i x_i. \\]

After including a bias \\( b \\), the net input is

\\[ z = \sum_{i=1}^{n} w_i x_i + b. \\]

The output is obtained by applying an activation function \\( f \\):

\\[ y = f(z) = f\left(\sum_{i=1}^{n} w_i x_i + b\right). \\]

This is the basic mathematical model of an artificial neuron.

### 3.2 Vector Form

Let

\\[ \mathbf{x} =
\begin{bmatrix}
x_1 \\
x_2 \\
\vdots \\
x_n
\end{bmatrix},
\qquad
\mathbf{w} =
\begin{bmatrix}
w_1 \\
w_2 \\
\vdots \\
w_n
\end{bmatrix}. \\]

Then

\\[ z = \mathbf{w}^{T}\mathbf{x} + b \\]

and

\\[ y = f(\mathbf{w}^{T}\mathbf{x} + b). \\]

### 3.3 Threshold Form and Bias Form

An early neuron model uses a threshold \\( \theta \\):

\\[ y =
\begin{cases}
1, & \text{if } \sum_i w_i x_i \geq \theta,\\
0, & \text{otherwise.}
\end{cases} \\]

Since \\( b=-\theta \\), the same rule can be written as

\\[ y =
\begin{cases}
1, & \text{if } \sum_i w_i x_i+b \geq 0,\\
0, & \text{otherwise.}
\end{cases} \\]

The bias acts like the negative of a threshold. It enables a decision boundary that does not have to pass through the origin.

### 3.4 Interpretation of Weights

- A **large positive weight** strongly supports activation.
- A **large negative weight** strongly inhibits activation.
- A weight near zero gives the corresponding input little influence.
- Learning changes the weights so that the network produces more desirable outputs.

### 3.5 Activation Functions

An activation function decides how the net input is converted into output.

#### Binary step function

\\[ f(z)=
\begin{cases}
1, & z\geq 0,\\
0, & z<0.
\end{cases} \\]

**Uses:** Logic-gate realization, McCulloch–Pitts neuron, classical perceptron.

**Limitation:** It is not differentiable at zero and has zero derivative elsewhere, so ordinary gradient-based backpropagation cannot use it effectively.

#### Bipolar sign function

\\[ f(z)=
\begin{cases}
+1, & z\geq 0,\\
-1, & z<0.
\end{cases} \\]

**Uses:** Hopfield networks and bipolar pattern representation.

#### Logistic sigmoid function

\\[ \sigma(z)=\frac{1}{1+e^{-z}}. \\]

Its derivative is

\\[ \sigma'(z)=\sigma(z)\left(1-\sigma(z)\right). \\]

**Range:** \\( (0,1) \\)

**Advantages:** Smooth and differentiable; output can be interpreted as a probability in suitable binary-classification models.

**Limitations:** Saturation can produce very small gradients, and the function is not zero-centered.

#### Hyperbolic tangent function

\\[ \tanh(z)=\frac{e^z-e^{-z}}{e^z+e^{-z}}. \\]

Its derivative is

\\[ \frac{d}{dz}\tanh(z)=1-\tanh^2(z). \\]

**Range:** \\( (-1,1) \\)

It is zero-centered, but it can also suffer from saturation and vanishing gradients.

#### Rectified Linear Unit

\\[ \operatorname{ReLU}(z)=\max(0,z). \\]

Its derivative is usually taken as

\\[ \operatorname{ReLU}'(z)=
\begin{cases}
1, & z>0,\\
0, & z<0.
\end{cases} \\]

**Advantages:** Simple, computationally efficient, and widely used in deep feed-forward networks.

**Limitation:** A neuron may become inactive for all inputs if it remains in the negative region.

### 3.6 Comparison of Common Activation Functions

| Function | Output range | Differentiable? | Typical use |
|---|---:|---|---|
| Binary step | \\( \{0,1\} \\) | Not at zero | Logic gates, perceptron |
| Sign | \\( \{-1,+1\} \\) | Not at zero | Hopfield networks |
| Sigmoid | \\( (0,1) \\) | Yes | Binary output, classical backpropagation |
| Tanh | \\( (-1,1) \\) | Yes | Hidden states and bipolar outputs |
| ReLU | \\( [0,\infty) \\) | Except at zero | Modern hidden layers |

> **Exam tip:** When asked for the mathematical model of a neuron, draw or describe the flow **inputs \\( \rightarrow \\) weighted sum plus bias \\( \rightarrow \\) activation function \\( \rightarrow \\) output**, and write both the scalar and vector equations.

---

## 4. Mathematical Model of a Layer and Network

For a layer containing several neurons, let:

- \\( \mathbf{a}^{(l-1)} \\) be the output from the previous layer,
- \\( \mathbf{W}^{(l)} \\) be the weight matrix of layer \\( l \\),
- \\( \mathbf{b}^{(l)} \\) be the bias vector,
- \\( \mathbf{z}^{(l)} \\) be the net-input vector,
- \\( \mathbf{a}^{(l)} \\) be the activation vector.

Then

\\[ \mathbf{z}^{(l)}=\mathbf{W}^{(l)}\mathbf{a}^{(l-1)}+\mathbf{b}^{(l)} \\]

and

\\[ \mathbf{a}^{(l)}=f^{(l)}\left(\mathbf{z}^{(l)}\right). \\]

The input is represented by

\\[ \mathbf{a}^{(0)}=\mathbf{x}. \\]

For a network with \\( L \\) layers, the final prediction is

\\[ \hat{\mathbf{y}}=\mathbf{a}^{(L)}. \\]

The output of one layer becomes the input to the next. Training searches for weight matrices and bias vectors that minimize a loss function.

---

## 5. Types of Neural Networks

Neural networks can be classified by their connection pattern, direction of signal flow, learning method, or purpose. This syllabus emphasizes **feed-forward** and **feed-back** networks.

## 5.1 Feed-Forward Neural Networks

A **feed-forward neural network** sends information in only one direction:

\\[ \text{input layer} \longrightarrow \text{hidden layer(s)} \longrightarrow \text{output layer}. \\]

There are no directed cycles or loops. The output of a neuron does not return to the same neuron or to an earlier layer during the same forward computation.

### Main characteristics

- Connections move forward only.
- The network has no internal dynamic memory of earlier inputs unless history is explicitly included as input.
- The same input normally produces the same output after training.
- Training is commonly performed using the perceptron rule or backpropagation.
- It is widely used for classification and function approximation.

### Types of feed-forward networks

#### Single-layer feed-forward network

Input units connect directly to output neurons. It has no hidden layer.

It can solve only **linearly separable** classification problems.

Examples: AND, OR, and NOT gates.

#### Multilayer feed-forward network

The network has one or more hidden layers. It is also called a **multilayer perceptron (MLP)** when it uses fully connected layers.

With nonlinear activation functions, it can model nonlinear relationships such as XOR.

### Advantages

- Simple information flow
- Efficient forward evaluation
- Suitable for supervised learning
- Capable of approximating complex functions when hidden layers are used

### Limitations

- No natural internal state or sequence memory
- Training may require many examples
- Deep networks can face vanishing or exploding gradients
- The learned model may be difficult to interpret

## 5.2 Feed-Back Neural Networks

A **feed-back neural network** contains one or more cyclic or recurrent connections. A signal can return to a neuron or an earlier part of the network.

It is also commonly called a **recurrent neural network** in the broad architectural sense.

### Main characteristics

- The connection graph contains loops.
- The network has an internal state.
- Its current output may depend on both the current input and previous state.
- The network can evolve over time until it reaches a stable state or produces a sequence.
- It is suitable for memory, sequence processing, optimization, and dynamic systems.

### Examples

- Hopfield network
- Boltzmann machine
- Elman network
- Jordan network
- Modern recurrent neural networks such as LSTM and GRU

### General state equation

A recurrent network may be represented as

\\[ \mathbf{h}_t=f\left(\mathbf{W}_{xh}\mathbf{x}_t+
\mathbf{W}_{hh}\mathbf{h}_{t-1}+\mathbf{b}_h\right), \\]

\\[ \mathbf{y}_t=g\left(\mathbf{W}_{hy}\mathbf{h}_t+\mathbf{b}_y\right), \\]

where \\( \mathbf{h}_{t-1} \\) is the previous hidden state. It gives the network a form of memory.

### Advantages

- Represents temporal and sequential relationships
- Maintains an internal state
- Supports associative memory
- Can settle into stable patterns

### Limitations

- More difficult to analyze and train
- May become unstable or oscillatory if poorly designed
- General recurrent learning can be computationally expensive
- Long dependencies may produce vanishing or exploding gradients

## 5.3 Feed-Forward vs. Feed-Back Networks

| Basis | Feed-forward network | Feed-back network |
|---|---|---|
| Signal direction | Forward only | Contains loops or recurrent paths |
| Memory | No inherent dynamic memory | Has internal state or memory |
| Output depends on | Current input and learned parameters | Current input, parameters, and network state |
| Behavior | Direct input-to-output mapping | Dynamic evolution over time |
| Complexity | Relatively simpler | Relatively more complex |
| Typical learning | Perceptron rule, backpropagation | Recurrent learning, energy-based learning, Hebbian learning |
| Applications | Classification, regression | Sequence processing, associative memory, optimization |
| Examples | Perceptron, MLP | Hopfield network, Boltzmann machine |

---

## 6. Linear Separability

A dataset is **linearly separable** if a straight line in two dimensions, a plane in three dimensions, or a hyperplane in higher dimensions can completely separate its classes.

A single threshold neuron produces the decision boundary

\\[ \mathbf{w}^{T}\mathbf{x}+b=0. \\]

Therefore, a single-layer perceptron can learn only a linear decision boundary.

- AND is linearly separable.
- OR is linearly separable.
- NAND and NOR are linearly separable.
- XOR is **not** linearly separable.

This limitation explains why hidden layers are necessary for many problems.

---

## 7. Gate Realization Using Neural Networks

### 7.1 General Method

Use a binary step neuron:

\\[ y = H(w_1x_1+w_2x_2+b), \\]

where

\\[ H(z)=
\begin{cases}
1, & z\geq 0,\\
0, & z<0.
\end{cases} \\]

For each possible input combination:

1. Calculate \\( z=w_1x_1+w_2x_2+b \\).
2. Apply the step function.
3. Verify that the output matches the truth table.

The weights given below are convenient solutions, but they are not unique.

## 7.2 AND Gate

The AND gate produces 1 only when both inputs are 1.

| \\( x_1 \\) | \\( x_2 \\) | \\( x_1 \land x_2 \\) |
|---:|---:|---:|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

Choose

\\[ w_1=1,\qquad w_2=1,\qquad b=-1.5. \\]

Therefore,

\\[ y=H(x_1+x_2-1.5). \\]

| Input | Net input \\( z \\) | Output |
|---|---:|---:|
| \\( (0,0) \\) | \\( -1.5 \\) | 0 |
| \\( (0,1) \\) | \\( -0.5 \\) | 0 |
| \\( (1,0) \\) | \\( -0.5 \\) | 0 |
| \\( (1,1) \\) | \\( 0.5 \\) | 1 |

In threshold notation, \\( w_1=w_2=1 \\) and \\( \theta=1.5 \\).

## 7.3 OR Gate

The OR gate produces 1 if at least one input is 1.

| \\( x_1 \\) | \\( x_2 \\) | \\( x_1 \lor x_2 \\) |
|---:|---:|---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

Choose

\\[ w_1=1,\qquad w_2=1,\qquad b=-0.5. \\]

Thus,

\\[ y=H(x_1+x_2-0.5). \\]

| Input | Net input \\( z \\) | Output |
|---|---:|---:|
| \\( (0,0) \\) | \\( -0.5 \\) | 0 |
| \\( (0,1) \\) | \\( 0.5 \\) | 1 |
| \\( (1,0) \\) | \\( 0.5 \\) | 1 |
| \\( (1,1) \\) | \\( 1.5 \\) | 1 |

## 7.4 NOT Gate

The NOT gate reverses a binary input.

| \\( x \\) | \\( \lnot x \\) |
|---:|---:|
| 0 | 1 |
| 1 | 0 |

Choose

\\[ w=-1,\qquad b=0.5. \\]

Then

\\[ y=H(-x+0.5). \\]

| Input | Net input \\( z \\) | Output |
|---|---:|---:|
| 0 | \\( 0.5 \\) | 1 |
| 1 | \\( -0.5 \\) | 0 |

## 7.5 NAND Gate

NAND is the negation of AND.

Choose

\\[ w_1=-1,\qquad w_2=-1,\qquad b=1.5. \\]

Therefore,

\\[ y=H(-x_1-x_2+1.5). \\]

This gives output 0 only for \\( (1,1) \\).

## 7.6 NOR Gate

NOR is the negation of OR.

Choose

\\[ w_1=-1,\qquad w_2=-1,\qquad b=0.5. \\]

Therefore,

\\[ y=H(-x_1-x_2+0.5). \\]

This gives output 1 only for \\( (0,0) \\).

## 7.7 XOR Gate

XOR produces 1 when its inputs are different.

| \\( x_1 \\) | \\( x_2 \\) | \\( x_1\oplus x_2 \\) |
|---:|---:|---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

The positive patterns \\( (0,1) \\) and \\( (1,0) \\) lie on opposite corners of the input space. No single straight line can separate them from both negative patterns. Therefore, XOR cannot be implemented by one threshold neuron.

It can be implemented using a multilayer network based on

\\[ x_1\oplus x_2=(x_1\lor x_2)\land(x_1\operatorname{\ NAND\ }x_2). \\]

Use two hidden neurons:

\\[ h_1=H(x_1+x_2-0.5) \qquad \text{(OR)} \\]

\\[ h_2=H(-x_1-x_2+1.5) \qquad \text{(NAND)} \\]

and the output neuron:

\\[ y=H(h_1+h_2-1.5) \qquad \text{(AND)}. \\]

| \\( x_1 \\) | \\( x_2 \\) | \\( h_1 \\) (OR) | \\( h_2 \\) (NAND) | \\( y \\) (AND) |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 1 | 0 |
| 0 | 1 | 1 | 1 | 1 |
| 1 | 0 | 1 | 1 | 1 |
| 1 | 1 | 1 | 0 | 0 |

### Gate-realization summary

| Gate | \\( w_1 \\) | \\( w_2 \\) | Bias \\( b \\) | Single neuron? |
|---|---:|---:|---:|---|
| AND | 1 | 1 | \\( -1.5 \\) | Yes |
| OR | 1 | 1 | \\( -0.5 \\) | Yes |
| NAND | \\( -1 \\) | \\( -1 \\) | \\( 1.5 \\) | Yes |
| NOR | \\( -1 \\) | \\( -1 \\) | \\( 0.5 \\) | Yes |
| NOT | \\( -1 \\) | — | \\( 0.5 \\) | Yes |
| XOR | — | — | — | No; requires a hidden layer |

> **Common mistake:** A bias of \\( -1.5 \\) means a threshold of \\( +1.5 \\). Do not use the same sign for both unless the equation has been defined differently.

---

## 8. Learning in Neural Networks

### 8.1 Meaning of Learning

Learning is the process of modifying a network's adjustable parameters—mainly weights and biases—so that its performance improves with experience.

Let the current weight be \\( w_{ij}(t) \\). A general weight-update rule is

\\[ w_{ij}(t+1)=w_{ij}(t)+\Delta w_{ij}(t), \\]

where \\( \Delta w_{ij}(t) \\) is determined by a learning rule.

### 8.2 Main Learning Paradigms

#### Supervised learning

Each training input has a desired target output.

\\[ (\mathbf{x},\mathbf{y}) \\]

The network predicts \\( \hat{\mathbf{y}} \\), measures the error between \\( \hat{\mathbf{y}} \\) and \\( \mathbf{y} \\), and changes the parameters to reduce that error.

Examples: Perceptron learning and backpropagation.

#### Unsupervised learning

The training data contains inputs but no target labels. The network discovers structure, similarity, clusters, or useful representations.

Examples: Competitive learning, self-organizing maps, and some forms of Hebbian learning.

#### Reinforcement learning

The learner receives rewards or penalties rather than a correct target for every action. It learns a policy that maximizes long-term reward.

A neural network may approximate a policy, state value, or action value.

### 8.3 Common Neural Learning Rules

#### Hebbian learning

The basic idea is that a connection becomes stronger when its pre-synaptic and post-synaptic neurons are active together.

\\[ \Delta w_{ij}=\eta x_i y_j, \\]

where \\( \eta \\) is the learning rate.

A common summary is: **neurons that fire together wire together**.

Hebbian learning is used in associative-memory models such as Hopfield networks.

#### Error-correction learning

Weights change in response to the difference between desired and actual outputs.

For a simple neuron:

\\[ e=d-y, \\]

\\[ \Delta w_i=\eta e x_i. \\]

The perceptron rule and delta rule are examples.

#### Competitive learning

Neurons compete to respond to an input, and often only the winner or a small neighborhood updates its weights. It is typically unsupervised.

#### Energy-based or stochastic learning

The network learns a probability distribution by lowering the energy of desirable configurations and raising the relative energy of undesirable configurations. Boltzmann machines use this approach.

### 8.4 Batch, Stochastic, and Mini-Batch Learning

| Method | Parameters updated after | Main property |
|---|---|---|
| Batch | Entire training set | Stable gradient but potentially slow and memory-intensive |
| Stochastic | One example | Frequent, noisy updates |
| Mini-batch | Small group of examples | Efficient compromise; widely used |

### 8.5 Important Training Terms

- **Learning rate \\( \eta \\):** Controls update size. Too high may cause divergence; too low causes slow learning.
- **Epoch:** One complete pass through all training examples.
- **Loss:** Numerical measure of prediction error.
- **Convergence:** State in which further training produces little improvement.
- **Underfitting:** Model is too simple or insufficiently trained to capture the pattern.
- **Overfitting:** Model memorizes training data but performs poorly on new data.
- **Training set:** Used to update parameters.
- **Validation set:** Used to select settings and monitor generalization.
- **Test set:** Used only for final evaluation.

---

## 9. Backpropagation Algorithm

### 9.1 Definition

**Backpropagation** is a supervised learning algorithm for multilayer feed-forward neural networks. It computes how much each weight contributes to the output error by applying the chain rule from the output layer backward through the hidden layers.

The complete learning process has two main passes:

1. **Forward pass:** Compute network activations and output.
2. **Backward pass:** Propagate error gradients backward and update weights and biases.

Backpropagation computes gradients. An optimization rule such as gradient descent uses those gradients to change the parameters.

### 9.2 Conditions for Backpropagation

- The network is normally a multilayer feed-forward network.
- Activation functions used during gradient calculation must be differentiable almost everywhere.
- A differentiable loss function is required.
- Training examples include target outputs.
- Weights are usually initialized to small random values.

If all neurons in a layer begin with identical weights, they receive identical gradients and learn identical features. Random initialization breaks this symmetry.

### 9.3 Forward Pass

For layer \\( l \\):

\\[ \mathbf{z}^{(l)}=\mathbf{W}^{(l)}\mathbf{a}^{(l-1)}+\mathbf{b}^{(l)}, \\]

\\[ \mathbf{a}^{(l)}=f^{(l)}\left(\mathbf{z}^{(l)}\right). \\]

For the output layer \\( L \\):

\\[ \hat{\mathbf{y}}=\mathbf{a}^{(L)}. \\]

### 9.4 Loss Function

For one output neuron and squared error:

\\[ E=\frac{1}{2}(y-\hat{y})^2. \\]

For multiple output neurons:

\\[ E=\frac{1}{2}\sum_k(y_k-a_k^{(L)})^2. \\]

The factor \\( \frac{1}{2} \\) makes the derivative simpler.

For binary classification, binary cross-entropy is often used:

\\[ E=-\left[y\ln(\hat{y})+(1-y)\ln(1-\hat{y})\right]. \\]

### 9.5 Output-Layer Error Signal

Define the error signal at output neuron \\( k \\) as

\\[ \delta_k^{(L)}=\frac{\partial E}{\partial z_k^{(L)}}. \\]

With squared-error loss,

\\[ \delta_k^{(L)}=left(a_k^{(L)}-y_k\right)
f'\left(z_k^{(L)}\right). \\]

For a sigmoid output neuron,

\\[ \delta_k^{(L)}=left(a_k^{(L)}-y_k\right)
a_k^{(L)}\left(1-a_k^{(L)}\right). \\]

With sigmoid activation and binary cross-entropy together, the expression simplifies to

\\[ \delta_k^{(L)}=a_k^{(L)}-y_k. \\]

### 9.6 Hidden-Layer Error Signal

For hidden neuron \\( j \\) in layer \\( l \\):

\\[ \delta_j^{(l)}=
f'\left(z_j^{(l)}\right)
\sum_k w_{kj}^{(l+1)}\delta_k^{(l+1)}. \\]

In vector form:

\\[ \boldsymbol{\delta}^{(l)}=
\left(\mathbf{W}^{(l+1)T}\boldsymbol{\delta}^{(l+1)}\right)
\odot f'\left(\mathbf{z}^{(l)}\right), \\]

where \\( \odot \\) denotes element-wise multiplication.

This equation distributes the downstream error to a hidden neuron according to the connection weights and multiplies it by the local activation derivative.

### 9.7 Gradients

For the weight from neuron \\( i \\) in layer \\( l-1 \\) to neuron \\( j \\) in layer \\( l \\):

\\[ \frac{\partial E}{\partial w_{ji}^{(l)}}=
\delta_j^{(l)}a_i^{(l-1)}. \\]

For the bias:

\\[ \frac{\partial E}{\partial b_j^{(l)}}=\delta_j^{(l)}. \\]

### 9.8 Gradient-Descent Update

Weights and biases are updated in the negative-gradient direction:

\\[ w_{ji}^{(l)}\leftarrow
w_{ji}^{(l)}-\eta\delta_j^{(l)}a_i^{(l-1)}, \\]

\\[ b_j^{(l)}\leftarrow b_j^{(l)}-\eta\delta_j^{(l)}. \\]

Here \\( \eta>0 \\) is the learning rate.

Some textbooks define the error signal with the opposite sign, such as \\( (y-a)f'(z) \\). They then use a plus sign in the update. Both conventions are correct if used consistently.

### 9.9 Step-by-Step Backpropagation Algorithm

**Input:** Training data, network architecture, learning rate \\( \eta \\), and stopping condition.

1. Select the number of input, hidden, and output neurons.
2. Initialize weights and biases to small random values.
3. For each epoch:
   1. For each training example \\( (\mathbf{x},\mathbf{y}) \\):
      1. Set the input-layer activation to \\( \mathbf{x} \\).
      2. Propagate activations forward layer by layer.
      3. Compute the output and loss.
      4. Calculate output-layer error signals.
      5. Propagate error signals backward through hidden layers.
      6. Calculate weight and bias gradients.
      7. Update all weights and biases.
   2. Evaluate total or average error.
4. Stop when an error tolerance, maximum epoch count, or validation criterion is reached.

### 9.10 Pseudocode

```text
initialize W and b to small random values

repeat for each epoch:
    for each training pair (x, y):
        a[0] = x

        # Forward pass
        for l = 1 to L:
            z[l] = W[l] a[l-1] + b[l]
            a[l] = f[l](z[l])

        # Output error
        delta[L] = dE/da[L] elementwise-multiplied by f'[L](z[L])

        # Backward pass
        for l = L-1 down to 1:
            delta[l] = (transpose(W[l+1]) delta[l+1])
                       elementwise-multiplied by f'[l](z[l])

        # Gradient-descent update
        for l = 1 to L:
            W[l] = W[l] - eta * delta[l] * transpose(a[l-1])
            b[l] = b[l] - eta * delta[l]

until stopping condition is satisfied
```

### 9.11 Worked Example: One Backpropagation Update

Consider a \\( 2 \\)–\\( 2 \\)–\\( 1 \\) network with sigmoid activation throughout.

#### Given values

Input and target:

\\[ \mathbf{x}=(1,0),\qquad y=1. \\]

Input-to-hidden weights and hidden biases:

\\[ w_{x_1h_1}=0.1,\quad w_{x_2h_1}=0.2,\quad b_{h_1}=0, \\]

\\[ w_{x_1h_2}=-0.1,\quad w_{x_2h_2}=0.1,\quad b_{h_2}=0. \\]

Hidden-to-output weights and output bias:

\\[ v_1=0.3,\qquad v_2=-0.2,\qquad b_o=0. \\]

Learning rate:

\\[ \eta=0.5. \\]

Use

\\[ E=\frac{1}{2}(y-o)^2. \\]

#### Step 1: Hidden-layer forward pass

For \\( h_1 \\):

\\[ z_{h_1}=0.1(1)+0.2(0)+0=0.1, \\]

\\[ h_1=\sigma(0.1)\approx 0.52498. \\]

For \\( h_2 \\):

\\[ z_{h_2}=-0.1(1)+0.1(0)+0=-0.1, \\]

\\[ h_2=\sigma(-0.1)\approx 0.47502. \\]

#### Step 2: Output forward pass

\\[ z_o=0.3(0.52498)-0.2(0.47502)\approx 0.06249, \\]

\\[ o=\sigma(0.06249)\approx 0.51562. \\]

The initial error is

\\[ E=\frac{1}{2}(1-0.51562)^2\approx 0.11731. \\]

#### Step 3: Output error signal

\\[ \delta_o=(o-y)o(1-o), \\]

\\[ \delta_o=(0.51562-1)(0.51562)(1-0.51562)
\approx -0.12098. \\]

#### Step 4: Hidden error signals

Use the old output weights when calculating both hidden deltas:

\\[ \delta_{h_1}=h_1(1-h_1)v_1\delta_o
\approx (0.52498)(0.47502)(0.3)(-0.12098)
\approx -0.00905, \\]

\\[ \delta_{h_2}=h_2(1-h_2)v_2\delta_o
\approx (0.47502)(0.52498)(-0.2)(-0.12098)
\approx 0.00603. \\]

#### Step 5: Update output weights and bias

\\[ v_1^{\text{new}}
=0.3-0.5(-0.12098)(0.52498)
\approx 0.33176, \\]

\\[ v_2^{\text{new}}
=-0.2-0.5(-0.12098)(0.47502)
\approx -0.17127, \\]

\\[ b_o^{\text{new}}=0-0.5(-0.12098)\approx 0.06049. \\]

#### Step 6: Update input-to-hidden weights and biases

For \\( h_1 \\):

\\[ w_{x_1h_1}^{\text{new}}
=0.1-0.5(-0.00905)(1)
\approx 0.10453, \\]

\\[ w_{x_2h_1}^{\text{new}}
=0.2-0.5(-0.00905)(0)=0.2, \\]

\\[ b_{h_1}^{\text{new}}
=0-0.5(-0.00905)
\approx 0.00453. \\]

For \\( h_2 \\):

\\[ w_{x_1h_2}^{\text{new}}
=-0.1-0.5(0.00603)(1)
\approx -0.10302, \\]

\\[ w_{x_2h_2}^{\text{new}}
=0.1-0.5(0.00603)(0)=0.1, \\]

\\[ b_{h_2}^{\text{new}}
=0-0.5(0.00603)
\approx -0.00302. \\]

Because \\( x_2=0 \\), weights originating from \\( x_2 \\) receive no update for this particular example.

### 9.12 Why Backpropagation Works

Every network output is a nested composition of functions. The chain rule decomposes the derivative of the total error into local derivatives. Backpropagation reuses intermediate values while moving backward, making gradient calculation much more efficient than independently differentiating the error with respect to every weight.

### 9.13 Advantages of Backpropagation

- Trains multilayer networks.
- Learns nonlinear input-output relationships.
- Provides an efficient gradient-calculation method.
- Works with many architectures, activation functions, and differentiable losses.
- Supports classification, regression, and representation learning.

### 9.14 Limitations of Backpropagation

- May converge slowly.
- Can become trapped near poor local solutions, saddle points, or flat regions.
- Requires differentiable operations for ordinary gradient calculation.
- Deep networks may suffer from vanishing or exploding gradients.
- Results depend on architecture, initialization, learning rate, and data preparation.
- May overfit the training data.
- Requires labeled data in its ordinary supervised form.

### 9.15 Common Remedies

| Problem | Common remedy |
|---|---|
| Slow or unstable learning | Normalize inputs; choose a suitable learning rate |
| Oscillation | Reduce learning rate or use momentum |
| Vanishing gradients | ReLU-family activations, careful initialization, normalization |
| Exploding gradients | Gradient clipping and careful initialization |
| Overfitting | Validation, early stopping, regularization, dropout, more data |
| Symmetry between neurons | Random weight initialization |

### 9.16 Momentum Extension

Momentum includes part of the previous update:

\\[ \Delta w(t)=-\eta\frac{\partial E}{\partial w}
+\alpha\Delta w(t-1), \\]

\\[ w(t+1)=w(t)+\Delta w(t), \\]

where \\( \alpha \\) is the momentum coefficient. Momentum may accelerate movement in a consistent direction and reduce oscillation.

---

## 10. Hopfield Network

### 10.1 Definition

A **Hopfield network** is a single-layer, fully interconnected recurrent neural network that acts as an associative memory and energy-minimization system.

It was popularized by John Hopfield in 1982. Stored patterns correspond to stable states or local minima of the network's energy function.

> **Exam definition:** A Hopfield network is a recurrent neural network with symmetric connections and no self-connections that stores patterns as stable attractor states and retrieves them by minimizing an energy function.

### 10.2 Architecture

For a network of \\( N \\) neurons:

- Every neuron may connect to every other neuron.
- Connections are bidirectional.
- Weights are symmetric:

\\[ w_{ij}=w_{ji}. \\]

- A neuron does not connect to itself:

\\[ w_{ii}=0. \\]

- Neuron states are often bipolar:

\\[ s_i\in\{-1,+1\}. \\]

- The network usually updates until it reaches a stable state.

### 10.3 Associative Memory

Conventional memory uses an exact address to retrieve stored information. A Hopfield network uses the content of a partial or corrupted pattern to retrieve the nearest stored pattern. It is therefore called **content-addressable memory** or **associative memory**.

For example, if a binary image is stored, a noisy or incomplete version may converge to the complete stored image.

### 10.4 Storing Patterns with the Hebbian Rule

Suppose \\( P \\) bipolar patterns are to be stored:

\\[ \boldsymbol{\xi}^{1},\boldsymbol{\xi}^{2},\ldots,
\boldsymbol{\xi}^{P}, \\]

where \\( \xi_i^\mu \\) is the state of neuron \\( i \\) in pattern \\( \mu \\).

A common Hebbian weight formula is

\\[ w_{ij}=\frac{1}{N}\sum_{\mu=1}^{P}
\xi_i^\mu\xi_j^\mu,\qquad i\neq j, \\]

and

\\[ w_{ii}=0. \\]

Some textbooks omit the factor \\( 1/N \\). This changes the scale of the local field but not its sign when thresholds are zero.

### 10.5 Recall or Update Rule

The local field for neuron \\( i \\) is

\\[ u_i=\sum_{j=1}^{N}w_{ij}s_j-\theta_i. \\]

The neuron updates according to

\\[ s_i\leftarrow \operatorname{sgn}(u_i). \\]

Equivalently, with bias \\( b_i=-\theta_i \\):

\\[ s_i\leftarrow \operatorname{sgn}\left(\sum_jw_{ij}s_j+b_i\right). \\]

Updates continue until no neuron changes state.

### 10.6 Asynchronous and Synchronous Update

#### Asynchronous update

One neuron is updated at a time, using the most recent state values. With symmetric weights and zero self-connections, asynchronous deterministic updates do not increase the energy. This gives the standard convergence guarantee to a stable state.

#### Synchronous update

All neurons calculate their new values from the old state and update simultaneously. This is computationally parallel, but the network may enter a two-state cycle instead of reaching a single fixed point.

> **Exam point:** The standard proof of monotonically non-increasing energy applies to asynchronous updates under the symmetry and no-self-connection conditions.

### 10.7 Energy Function

For bipolar units and thresholds \\( \theta_i \\), the Hopfield energy is

\\[ E=-\frac{1}{2}\sum_i\sum_jw_{ij}s_is_j
+\sum_i\theta_i s_i. \\]

Using biases \\( b_i=-\theta_i \\), this may be written as

\\[ E=-\frac{1}{2}\sum_i\sum_jw_{ij}s_is_j
-\sum_i b_i s_i. \\]

The factor \\( \frac{1}{2} \\) prevents double-counting symmetric connections.

During valid asynchronous updates, energy decreases or remains unchanged:

\\[ \Delta E\leq 0. \\]

Because a finite network has a finite number of states, it eventually reaches a local energy minimum. That minimum is a stable attractor.

### 10.8 Worked Example: Storing and Correcting a Pattern

Store the bipolar pattern

\\[ \boldsymbol{\xi}=(1,-1,1,-1)^T. \\]

Using

\\[ \mathbf{W}=\frac{1}{4}
\left(\boldsymbol{\xi}\boldsymbol{\xi}^{T}
-\mathbf{I}\right) \\]

for this bipolar pattern gives

\\[ \mathbf{W}=\frac{1}{4}
\begin{bmatrix}
0 & -1 & 1 & -1\\
-1 & 0 & -1 & 1\\
1 & -1 & 0 & -1\\
-1 & 1 & -1 & 0
\end{bmatrix}. \\]

Suppose the first bit is corrupted, so the initial state is

\\[ \mathbf{s}=(-1,-1,1,-1)^T. \\]

For neuron 1:

\\[ u_1=w_{12}s_2+w_{13}s_3+w_{14}s_4, \\]

\\[ u_1=left(-\frac14\right)(-1)
+\left(\frac14\right)(1)
+\left(-\frac14\right)(-1)
=\frac34. \\]

Therefore,

\\[ s_1\leftarrow \operatorname{sgn}\left(\frac34\right)=1. \\]

The corrected state becomes

\\[ (1,-1,1,-1)^T, \\]

which is the stored pattern.

### 10.9 Capacity

The exact usable capacity depends on the patterns and the required accuracy. For large networks storing random, independent bipolar patterns with the basic Hebbian rule, a commonly quoted approximate capacity is

\\[ P_{\max}\approx 0.138N. \\]

This is not an absolute limit for every variant, but it is an important classical estimate. As more patterns are stored, cross-talk increases and recall becomes less reliable.

### 10.10 Spurious States

A Hopfield network may converge to an energy minimum that is not one of the intended stored patterns. Such an unwanted stable configuration is called a **spurious state**.

Sources include:

- Mixtures of stored patterns
- Negatives of stored bipolar patterns
- Excessive storage load
- Highly correlated training patterns

### 10.11 Applications

- Associative or content-addressable memory
- Pattern completion
- Noise removal
- Error correction
- Image restoration
- Constraint satisfaction
- Combinatorial optimization, such as the travelling-salesperson problem

### 10.12 Advantages

- Simple recurrent architecture
- Retrieves full patterns from partial or noisy input
- Has a clear mathematical energy interpretation
- Converges under appropriate update conditions

### 10.13 Limitations

- Limited storage capacity
- Can recall spurious patterns
- May converge to the wrong local minimum
- Basic model is mainly suitable for fixed-size binary or bipolar patterns
- Synchronous updates can oscillate
- Ordinary Hebbian storage performs poorly with strongly correlated patterns

### 10.14 Hopfield Recall Algorithm

```text
store patterns by calculating the symmetric weight matrix W
set all diagonal weights to zero
initialize state s with the noisy or incomplete input

repeat:
    select a neuron i
    u_i = sum_j(W[i,j] * s_j) - theta_i
    s_i = sign(u_i)
until no state changes

return the stable state
```

---

## 11. Boltzmann Machines

### 11.1 Definition

A **Boltzmann machine** is a stochastic recurrent neural network composed of symmetrically connected binary units. It learns a probability distribution over configurations by assigning low energy to likely patterns and high energy to unlikely patterns.

It combines ideas from neural networks and statistical mechanics. The name comes from the Boltzmann distribution.

> **Exam definition:** A Boltzmann machine is a stochastic, symmetric, energy-based neural network whose units change state probabilistically and whose equilibrium distribution follows the Boltzmann distribution.

### 11.2 Structure

A Boltzmann machine can contain:

- **Visible units:** Represent observed data.
- **Hidden units:** Learn dependencies and latent features not directly observed.

In a general Boltzmann machine, units may have connections within and between these groups, but the weights must be symmetric:

\\[ w_{ij}=w_{ji},\qquad w_{ii}=0. \\]

### 11.3 Deterministic vs. Stochastic Units

A Hopfield neuron uses a deterministic rule: the local field directly determines whether its state becomes \\( -1 \\) or \\( +1 \\).

A Boltzmann unit changes state probabilistically. For binary state \\( s_i\in\{0,1\} \\),

\\[ P(s_i=1\mid \mathbf{s}_{\setminus i})
=\sigma\left(\frac{\sum_jw_{ij}s_j+b_i}{T}\right), \\]

where:

- \\( \sigma \\) is the logistic sigmoid,
- \\( T \\) is the temperature,
- \\( \mathbf{s}_{\setminus i} \\) denotes the states of all other units.

At high temperature, updates are more random. At low temperature, the network strongly favors lower-energy choices.

### 11.4 Energy Function

For binary units \\( s_i\in\{0,1\} \\), one common convention is

\\[ E(\mathbf{s})=-\sum_{i<j}w_{ij}s_is_j-\sum_i b_is_i. \\]

For visible units \\( \mathbf{v} \\) and hidden units \\( \mathbf{h} \\), the energy is written as \\( E(\mathbf{v},\mathbf{h}) \\).

Different textbooks may use bipolar states or slightly different signs. The probability-energy relationship remains the key idea: lower energy means higher probability.

### 11.5 Boltzmann Distribution

The probability of a configuration \\( \mathbf{s} \\) is

\\[ P(\mathbf{s})=
\frac{e^{-E(\mathbf{s})/T}}{Z}, \\]

where

\\[ Z=\sum_{\mathbf{s}}e^{-E(\mathbf{s})/T} \\]

is the **partition function**.

The partition function normalizes the probabilities so that they sum to 1. Calculating it exactly generally requires considering all possible states and becomes infeasible for large networks.

### 11.6 Role of Temperature

| Temperature | Network behavior |
|---|---|
| High \\( T \\) | Nearly random exploration; even higher-energy states may occur |
| Moderate \\( T \\) | Mix of exploration and preference for low-energy states |
| Low \\( T \\) | Strong preference for low-energy states; nearly deterministic |

Gradually reducing temperature is called **annealing**. It helps the system explore the state space early and settle into low-energy states later.

### 11.7 Learning Objective

The goal is to make observed training patterns more probable. Equivalently, learning lowers the energy of data-compatible states relative to other states.

For maximum-likelihood learning, a weight update has the form

\\[ \Delta w_{ij}=\eta
\left(
\langle s_is_j\rangle_{\text{data}}
-
\langle s_is_j\rangle_{\text{model}}
\right). \\]

Similarly, for a bias:

\\[ \Delta b_i=\eta
\left(
\langle s_i\rangle_{\text{data}}
-
\langle s_i\rangle_{\text{model}}
\right). \\]

The angle brackets denote expected values.

### 11.8 Positive and Negative Phases

#### Positive phase

The visible units are clamped to training data. The network measures correlations associated with the data:

\\[ \langle s_is_j\rangle_{\text{data}}. \\]

This phase tends to strengthen configurations that explain the data.

#### Negative phase

The network runs freely and samples from its current model distribution:

\\[ \langle s_is_j\rangle_{\text{model}}. \\]

This phase reduces correlations that the model generates too frequently without support from the data.

The difference between these two correlations provides the learning signal.

### 11.9 General Training Procedure

1. Initialize weights and biases to small values.
2. Clamp visible units to a training example.
3. Sample hidden and unclamped units until approximately reaching equilibrium.
4. Estimate data-dependent correlations.
5. Release the visible units and allow the network to run freely.
6. Estimate model-dependent correlations.
7. Update weights and biases using the difference between the two estimates.
8. Repeat across examples and gradually adjust temperature if annealing is used.

Exact training of a general Boltzmann machine is slow because equilibrium sampling and model expectations are computationally expensive.

### 11.10 Restricted Boltzmann Machine

A **Restricted Boltzmann Machine (RBM)** is a simpler Boltzmann machine with:

- One visible layer
- One hidden layer
- Connections between visible and hidden units
- No visible-to-visible connections
- No hidden-to-hidden connections

Its energy is commonly written as

\\[ E(\mathbf{v},\mathbf{h})=
-\sum_i a_iv_i
-\sum_j b_jh_j
-\sum_i\sum_jv_iw_{ij}h_j. \\]

Because there are no connections within a layer, hidden units are conditionally independent given the visible units, and visible units are conditionally independent given the hidden units. This makes sampling and learning much more efficient than in a general Boltzmann machine.

RBMs are often trained approximately using **contrastive divergence**.

### 11.11 Applications

- Generative modeling
- Feature learning
- Dimensionality reduction
- Pattern completion
- Recommendation systems
- Collaborative filtering
- Pretraining deep belief networks
- Combinatorial optimization

### 11.12 Advantages

- Models probability distributions rather than only deterministic mappings
- Can learn hidden features
- Can generate new samples
- Stochastic behavior helps escape some local minima
- Offers a principled energy-based interpretation

### 11.13 Limitations

- General Boltzmann-machine learning is computationally expensive
- Exact partition-function calculation is usually intractable
- Equilibrium sampling can be very slow
- Training may have high variance
- Performance is sensitive to hyperparameters and convergence diagnostics

---

## 12. Hopfield Network vs. Boltzmann Machine

| Basis | Hopfield network | Boltzmann machine |
|---|---|---|
| Unit behavior | Deterministic | Stochastic |
| Typical states | Bipolar \\( \{-1,+1\} \\) | Often binary \\( \{0,1\} \\) |
| Main purpose | Associative memory, optimization | Probability modeling, generation, feature learning |
| Architecture | Symmetric recurrent network | Symmetric recurrent network with visible and possibly hidden units |
| Update rule | Sign of local field | Probability based on sigmoid and temperature |
| Learning | Often Hebbian outer-product rule | Positive-phase minus negative-phase correlations |
| Temperature | Not normally used | Central to stochastic behavior |
| Stable behavior | Settles into an energy minimum | Samples from a Boltzmann distribution |
| Hidden units | Not required in basic model | Commonly used |
| Noise | Usually used only in the input | Built into neuron updates |
| Major difficulty | Limited capacity and spurious states | Very slow equilibrium learning |

### Relationship

A Hopfield network can be viewed as a deterministic, zero-temperature-like energy network. A Boltzmann machine adds stochastic updates and a probabilistic interpretation. Both use symmetric weights and energy functions, but their goals and learning procedures differ.

---

## 13. Comparison of Major Networks in This Unit

| Feature | Single-layer perceptron | Multilayer feed-forward network | Hopfield network | Boltzmann machine |
|---|---|---|---|---|
| Direction | Feed-forward | Feed-forward | Feed-back | Feed-back |
| Hidden layer | No | One or more | No in basic form | May contain hidden units |
| Output behavior | Deterministic | Usually deterministic | Deterministic state update | Stochastic state update |
| Learning | Perceptron or delta rule | Backpropagation | Hebbian rule | Energy-based likelihood learning |
| Main task | Linear classification | Nonlinear mapping | Associative recall | Probability modeling |
| Can solve XOR? | No | Yes | Not normally framed as XOR classifier | Can represent complex distributions |

---

## 14. Frequently Confused Concepts

### Weight vs. bias

- A weight controls the influence of a particular input.
- A bias shifts the overall activation threshold.

### Threshold vs. bias

If the neuron fires when

\\[ \sum_iw_ix_i\geq\theta, \\]

then the equivalent bias is

\\[ b=-\theta. \\]

### Perceptron learning vs. backpropagation

- Perceptron learning is mainly for a single-layer threshold network and linearly separable data.
- Backpropagation trains multilayer differentiable networks and handles nonlinear mappings.

### Backpropagation vs. gradient descent

- Backpropagation efficiently calculates gradients.
- Gradient descent uses those gradients to update parameters.

### Feed-back network vs. supervised feedback

A feed-back network is defined by cyclic connections. It does not mean simply that a teacher supplies an error signal.

### Hopfield recall vs. Boltzmann sampling

- Hopfield recall moves toward a stable local minimum.
- A Boltzmann machine probabilistically explores configurations according to their energy.

### Hidden layer vs. hidden unit in an energy model

In an MLP, hidden units transform an input during a directed forward computation. In a Boltzmann machine, hidden units are unobserved random variables in an undirected probabilistic model.

---

## 15. Common Exam Mistakes

1. Omitting bias from the neuron equation.
2. Using threshold and bias with the same sign without defining the convention.
3. Claiming that a single perceptron can solve XOR.
4. Describing backpropagation only as “error moves backward” without showing the chain rule, deltas, and weight update.
5. Updating hidden deltas with already-updated output weights during a hand calculation.
6. Forgetting the activation derivative in the error signal.
7. Applying a binary step function in ordinary backpropagation despite its unusable derivative.
8. Claiming that a feed-forward network has memory because its weights store knowledge. Static parameter storage is not the same as recurrent state memory.
9. Forgetting the Hopfield conditions \\( w_{ij}=w_{ji} \\) and \\( w_{ii}=0 \\).
10. Claiming that Hopfield energy always decreases under any update method. The standard guarantee is associated with asynchronous updates under the required weight conditions.
11. Treating the Boltzmann machine as deterministic.
12. Forgetting the partition function \\( Z \\) in the Boltzmann probability.
13. Confusing a general Boltzmann machine with an RBM.
14. Saying lower energy means lower probability; the reverse is true.

---

## 16. How to Write High-Scoring Answers

### For a 2-mark question

- Give a precise definition.
- Add one key equation, property, or example.

### For a 5-mark question

- Start with a definition.
- Explain the architecture or components.
- Include the central equation.
- Describe the working steps.
- Add one advantage, limitation, or application.

### For an 8- or 10-mark question

- Give the definition and purpose.
- Draw or clearly describe the architecture.
- Define all symbols.
- Derive or explain the main equations.
- Present the algorithm step by step.
- Include a small numerical or truth-table example.
- State advantages, limitations, and applications.
- End with a short conclusion or comparison.

---

## 17. Likely Exam Questions and Answer Outlines

### Q1. Define an artificial neural network. Explain the mathematical model of an artificial neuron.

**Answer outline:**

- Definition of ANN
- Inputs \\( x_i \\), weights \\( w_i \\), bias \\( b \\)
- Net input \\( z=\sum_iw_ix_i+b \\)
- Output \\( y=f(z) \\)
- Function of weights, bias, and activation
- Examples of activation functions
- Biological analogy

### Q2. Differentiate between feed-forward and feed-back neural networks.

**Answer outline:**

- Define both architectures
- Direction of connections
- Presence or absence of cycles
- Memory and state
- Nature of computation
- Applications
- Examples
- Present a comparison table

### Q3. Realize AND, OR, and NOT gates using artificial neurons.

**Answer outline:**

- Define the binary step function
- Present each truth table
- Choose valid weights and bias
- Calculate net inputs for every row
- Verify the outputs

### Q4. Why can XOR not be implemented by a single-layer perceptron? Show its multilayer realization.

**Answer outline:**

- Give XOR truth table
- Explain linear separability
- State that no single linear boundary separates the classes
- Use hidden OR and NAND neurons
- Combine with an output AND neuron
- Verify using a table

### Q5. Explain the backpropagation algorithm with equations.

**Answer outline:**

- Definition and purpose
- Network and initialization
- Forward equations
- Loss function
- Output delta
- Hidden delta
- Gradient equations
- Update equations
- Stopping condition
- Advantages and limitations

### Q6. Explain the architecture and operation of a Hopfield network.

**Answer outline:**

- Definition as recurrent associative memory
- Fully connected, symmetric weights, no self-connections
- Bipolar neuron states
- Hebbian storage rule
- Recall update rule
- Energy function
- Asynchronous convergence
- Applications and limitations

### Q7. What is a Boltzmann machine? Explain its energy function and learning process.

**Answer outline:**

- Definition as stochastic symmetric energy-based network
- Visible and hidden units
- Conditional activation probability
- Energy equation
- Boltzmann probability and partition function
- Temperature and annealing
- Positive and negative learning phases
- Limitations of exact training

### Q8. Compare Hopfield networks and Boltzmann machines.

**Answer outline:**

- Deterministic vs. stochastic
- Recall vs. probabilistic modeling
- State representation
- Learning rule
- Role of temperature
- Energy behavior
- Applications and computational difficulty

### Q9. What is learning in a neural network? Explain major learning paradigms.

**Answer outline:**

- Define learning as parameter adjustment
- General weight-update equation
- Supervised learning
- Unsupervised learning
- Reinforcement learning
- Give an example of each

### Q10. Explain activation functions used in neural networks.

**Answer outline:**

- Purpose of activation
- Step, sigmoid, tanh, and ReLU equations
- Output ranges
- Derivatives where relevant
- Uses, advantages, and limitations

---

## 18. Practice Problems

### Problem 1: Neuron output

A neuron has inputs \\( \mathbf{x}=(1,0,1) \\), weights \\( \mathbf{w}=(0.8,-0.4,0.6) \\), and bias \\( b=-1 \\). Find the output using a binary step function.

**Solution:**

\\[ z=0.8(1)-0.4(0)+0.6(1)-1=0.4. \\]

Since \\( z\geq0 \\),

\\[ y=1. \\]

### Problem 2: Identify the gate

A neuron uses \\( w_1=w_2=-1 \\) and \\( b=1.5 \\). Which gate does it implement?

**Solution:**

\\[ y=H(-x_1-x_2+1.5). \\]

The output is zero only when both inputs are 1. Therefore, it implements **NAND**.

### Problem 3: Sigmoid calculation

Find the output of a sigmoid neuron when \\( z=\ln 3 \\).

**Solution:**

\\[ \sigma(\ln3)=\frac{1}{1+e^{-\ln3}}
=\frac{1}{1+\frac13}=\frac34=0.75. \\]

### Problem 4: Output delta

A sigmoid output neuron produces \\( o=0.8 \\) for target \\( y=1 \\). Using squared-error loss, calculate its output delta.

**Solution:**

\\[ \delta_o=(o-y)o(1-o)
=(0.8-1)(0.8)(0.2)=-0.032. \\]

### Problem 5: One weight update

For the neuron in Problem 4, the preceding activation is \\( a=0.5 \\) and \\( \eta=0.1 \\). If the old weight is \\( 0.4 \\), find the updated weight.

**Solution:**

\\[ w^{\text{new}}=w-\eta\delta_o a, \\]

\\[ w^{\text{new}}=0.4-0.1(-0.032)(0.5)=0.4016. \\]

### Problem 6: Hopfield conditions

State whether the following matrix satisfies the basic Hopfield weight conditions:

\\[ \mathbf{W}=
\begin{bmatrix}
0 & 1 & -1\\
1 & 0 & 2\\
-1 & 2 & 0
\end{bmatrix}. \\]

**Solution:** The diagonal is zero and the matrix is symmetric, so it satisfies the basic weight conditions.

### Problem 7: Boltzmann probability ratio

At temperature \\( T=1 \\), state \\( A \\) has energy \\( E_A=1 \\) and state \\( B \\) has energy \\( E_B=3 \\). Find \\( P(A)/P(B) \\).

**Solution:**

\\[ \frac{P(A)}{P(B)}=
\frac{e^{-E_A}}{e^{-E_B}}
=e^{E_B-E_A}=e^2. \\]

Therefore, state \\( A \\) is approximately \\( 7.39 \\) times as probable as state \\( B \\).

### Problem 8: Conceptual diagnosis

A network receives the same current input twice but produces different outputs because its internal state differs. Is it feed-forward or feed-back?

**Solution:** It is a feed-back or recurrent network because the output depends on internal state as well as current input.

---

## 19. Additional Self-Test Questions

### Very short questions

1. What is a neuron?
2. What is the function of a bias?
3. Define an epoch.
4. What is an activation function?
5. What is linear separability?
6. Name two feed-back neural networks.
7. Why are random initial weights used?
8. What is an associative memory?
9. What is a spurious state?
10. What is the partition function?
11. What is annealing?
12. What makes an RBM restricted?

### Short-answer questions

1. State four characteristics of ANNs.
2. Explain the role of nonlinear activation functions.
3. Distinguish a weight from a bias.
4. Explain supervised learning in neural networks.
5. Differentiate batch and stochastic learning.
6. Explain the two passes of backpropagation.
7. State the conditions required for Hopfield convergence.
8. Explain the effect of temperature in a Boltzmann machine.

### Long-answer questions

1. Derive the backpropagation equations for a network with one hidden layer.
2. Explain logic-gate realization and demonstrate why XOR requires a multilayer network.
3. Describe Hopfield storage and recall with a numerical example.
4. Explain the architecture, probabilistic operation, energy function, and learning of a Boltzmann machine.
5. Compare feed-forward, Hopfield, and Boltzmann architectures in terms of information flow, learning, memory, and applications.

---

## 20. Quick Revision Sheet

### Core neuron equations

\\[ z=\sum_iw_ix_i+b=\mathbf{w}^{T}\mathbf{x}+b \\]

\\[ y=f(z) \\]

### Sigmoid and derivative

\\[ \sigma(z)=\frac{1}{1+e^{-z}} \\]

\\[ \sigma'(z)=\sigma(z)(1-\sigma(z)) \\]

### Layer equation

\\[ \mathbf{z}^{(l)}=\mathbf{W}^{(l)}\mathbf{a}^{(l-1)}+\mathbf{b}^{(l)} \\]

\\[ \mathbf{a}^{(l)}=f(\mathbf{z}^{(l)}) \\]

### Backpropagation

Output delta with squared error:

\\[ \boldsymbol{\delta}^{(L)}=
(\mathbf{a}^{(L)}-\mathbf{y})\odot f'(\mathbf{z}^{(L)}) \\]

Hidden delta:

\\[ \boldsymbol{\delta}^{(l)}=
(\mathbf{W}^{(l+1)T}\boldsymbol{\delta}^{(l+1)})
\odot f'(\mathbf{z}^{(l)}) \\]

Gradient:

\\[ \frac{\partial E}{\partial \mathbf{W}^{(l)}}=
\boldsymbol{\delta}^{(l)}\mathbf{a}^{(l-1)T} \\]

Update:

\\[ \mathbf{W}^{(l)}\leftarrow
\mathbf{W}^{(l)}-\eta
\frac{\partial E}{\partial \mathbf{W}^{(l)}} \\]

### Logic-gate weights

| Gate | Equation |
|---|---|
| AND | \\( H(x_1+x_2-1.5) \\) |
| OR | \\( H(x_1+x_2-0.5) \\) |
| NOT | \\( H(-x+0.5) \\) |
| NAND | \\( H(-x_1-x_2+1.5) \\) |
| NOR | \\( H(-x_1-x_2+0.5) \\) |

XOR requires a hidden layer because it is not linearly separable.

### Hopfield network

\\[ w_{ij}=\frac{1}{N}\sum_{\mu=1}^{P}\xi_i^\mu\xi_j^\mu,
\quad i\neq j;qquad w_{ii}=0 \\]

\\[ s_i\leftarrow\operatorname{sgn}\left(\sum_jw_{ij}s_j-\theta_i\right) \\]

\\[ E=-\frac12\sum_i\sum_jw_{ij}s_is_j+\sum_i\theta_is_i \\]

Remember: **symmetric weights, zero diagonal, associative memory, asynchronous convergence, local energy minima**.

### Boltzmann machine

\\[ E(\mathbf{s})=-\sum_{i<j}w_{ij}s_is_j-\sum_i b_is_i \\]

\\[ P(\mathbf{s})=\frac{e^{-E(\mathbf{s})/T}}{Z} \\]

\\[ \Delta w_{ij}=\eta
\left(\langle s_is_j\rangle_{\text{data}}
-\langle s_is_j\rangle_{\text{model}}\right) \\]

Remember: **stochastic units, visible and hidden units, temperature, energy, probability distribution, positive and negative phases**.

---

## 21. One-Minute Final Recap

- An ANN learns by adjusting connection weights and biases.
- A neuron computes \\( f(\mathbf{w}^{T}\mathbf{x}+b) \\).
- Feed-forward networks have no cycles; feed-back networks have recurrent connections and state.
- A single threshold neuron can implement linearly separable gates such as AND and OR.
- XOR requires a multilayer network.
- Backpropagation uses the chain rule to compute gradients from output to input layers.
- A Hopfield network is a deterministic recurrent associative memory that moves toward local energy minima.
- A Boltzmann machine is a stochastic energy-based network that assigns probabilities according to the Boltzmann distribution.
- Hopfield learning is commonly Hebbian; Boltzmann learning compares data correlations with model correlations.

