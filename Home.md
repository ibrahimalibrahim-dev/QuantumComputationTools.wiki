
![image](https://github.com/EngrIbrahimAdnan/QuantumComputationTools/assets/123921774/0cf0fbc9-e508-4308-a2b6-f5908b2f85d9)


## Projector Operators

### Checking Projector Properties
Projector operators are fundamental in quantum mechanics, used to represent measurements. A projector $\( P \)$ must satisfy two properties:
1. Hermitian: $\( P = P^\dagger \)$
2. Idempotent: $\( P^2 = P \)$

Given a vector $\( V_1 \)$:

$$
V_1 = \frac{1}{\sqrt{2}} \begin{pmatrix} 1 \\ i \end{pmatrix}
$$

The projector $\( P_1 \)$ is defined as:

$$
P_1 = V_1 V_1^\dagger
$$

**Proof for Projector Properties:**
1. **Hermitian Property**:

$$
P_1^\dagger = (V_1 V_1^\dagger)^\dagger = V_1 (V_1^\dagger)^\dagger = V_1 V_1^\dagger = P_1
$$
   
2. **Idempotent Property**:

$$
P_1^2 = (V_1 V_1^\dagger)(V_1 V_1^\dagger) = V_1 (V_1^\dagger V_1) V_1^\dagger
$$

Since $\( V_1^\dagger V_1 = 1 \)$ (because $\( V_1 \)$ is normalized),

$$
P_1^2 = V_1 V_1^\dagger = P_1
$$

## Von Neumann Measurement

### Defining Projectors for Measurement
In quantum mechanics, measurements can be represented by a set of projectors. For Von Neumann measurements, the projectors $\( P_1 \)$ and $\( P_2 \)$ are defined as follows:

$$
V_2 = \frac{1}{\sqrt{2}} \begin{pmatrix} 1 \\ -i \end{pmatrix}
$$

$$
P_2 = V_2 V_2^\dagger
$$

**Properties of Projectors:**
1. **Orthogonality**:

$$
P_1 P_2 = 0
$$

2. **Completeness**:

$$
P_1 + P_2 = I
$$

## Von Neumann Classical and Quantum Outputs

### Measurement Probabilities and Post-Measurement States

#### For State $\(|0\rangle\)$

The initial quantum state $\( |\psi\rangle \)$ is:

$$
\text{State} = \begin{pmatrix} 1 \\ 0 \end{pmatrix}
$$

This state represents the quantum state $\( |0\rangle \)$, which is the basis state where the first qubit (or system) is in the state $\( |0\rangle \)$ and the second qubit (or system) is in the state $\( |0\rangle \)$.

**Probability of Measurement Outcomes:**

The probabilities $\( \text{prob}_1 \)$ and $\( \text{prob}_2 \)$ for measurement outcomes associated with projectors $\( P_1 \)$ and $\( P_2 \)$ are calculated as:

$$
\text{prob}_1 = \langle 0 | P_1 | 0 \rangle
$$

$$
\text{prob}_2 = \langle 0 | P_2 | 0 \rangle
$$

Here, $\( P_1 \)$ and $\( P_2 \)$ are projector operators associated with the measurement outcomes. $\( \text{prob}_1 \)$ and $\( \text{prob}_2 \)$ represent the probabilities of obtaining outcomes corresponding to $\( P_1 \)$ and $\( P_2 \)$, respectively, when measuring the state $\( |0\rangle \)$.

These calculations determine the likelihood of observing each measurement outcome when starting in the quantum state $\( |0\rangle \)$.


**Post-Measurement States:**

After a measurement in quantum mechanics, the resulting states $\( v_1^{\text{output}} \)$ and $\( v_2^{\text{output}} \)$ for the state $\( |\psi\rangle = \frac{1}{\sqrt{2}}(|0\rangle + i|1\rangle) \)$ are calculated as follows:

$$
v_1^{\text{output}} = \frac{P_1 |\psi\rangle}{\sqrt{\text{prob}_1}}
$$

$$
v_2^{\text{output}} = \frac{P_2 |\psi\rangle}{\sqrt{\text{prob}_2}}
$$

Here, $\( P_1 \)$ and $\( P_2 \)$ are projector operators associated with the measurement outcomes. $\( \text{prob}_1 \)$ and $\( \text{prob}_2 \)$ represent the probabilities of obtaining outcomes corresponding to $\( P_1 \)$ and $\( P_2 \)$, respectively, when measuring the state $\( |\psi\rangle \)$.

#### For State $\( \frac{1}{\sqrt{2}}(|0\rangle + i|1\rangle) \)$

The initial quantum state $\( |\psi\rangle \)$ is:

$$
\text{State} = \frac{1}{\sqrt{2}} \begin{pmatrix} 1 \\ i \end{pmatrix}
$$

This state represents a quantum superposition of $\( |0\rangle \)$ and $\( |1\rangle \)$, with specific complex coefficients.

**Probability of Measurement Outcomes:**

The probabilities $\( \text{prob}_1 \)$ and $\( \text{prob}_2 \)$ for measurement outcomes associated with projectors $\( P_1 \)$ and $\( P_2 \)$ are calculated as:

$$
\text{prob}_1 = \langle \psi | P_1 | \psi \rangle
$$

$$
\text{prob}_2 = \langle \psi | P_2 | \psi \rangle
$$

These equations determine the likelihood of observing each measurement outcome when measuring the state $\( |\psi\rangle \)$.

These calculations illustrate how quantum measurement outcomes affect the quantum state $\( |\psi\rangle \)$, leading to new states $\( v_1^{\text{output}} \)$ and $\( v_2^{\text{output}} \)$ based on the probabilities $\( \text{prob}_1 \)$ and $\( \text{prob}_2 \)$.


**Post-Measurement States:**

After a measurement in quantum mechanics, the resulting states $\( v_1^{\text{output}} \)$ and $\( v_2^{\text{output}} \)$ for the state $\( |\psi\rangle = \frac{1}{\sqrt{2}}(|0\rangle - i|1\rangle) \)$ are calculated as follows:

$$
v_1^{\text{output}} = \frac{P_1 |\psi\rangle}{\sqrt{\text{prob}_1}}
$$

$$
v_2^{\text{output}} = \frac{P_2 |\psi\rangle}{\sqrt{\text{prob}_2}}
$$

Here, $\( P_1 \)$ and $\( P_2 \)$ are projector operators associated with the measurement outcomes. $\( \text{prob}_1 \)$ and $\( \text{prob}_2 \)$ represent the probabilities of obtaining outcomes corresponding to $\( P_1 \)$ and $\( P_2 \)$, respectively, when measuring the state $\( |\psi\rangle \)$.

#### For State $\( \frac{1}{\sqrt{2}}(|0\rangle - i|1\rangle) \)$

The initial quantum state $\( |\psi\rangle \)$ is:

$$
\text{State} = \frac{1}{\sqrt{2}} \begin{pmatrix} 1 \\ -i \end{pmatrix}
$$

This state is a superposition of $\( |0\rangle \)$ and $\( |1\rangle \)$ with specific complex coefficients, indicating a quantum superposition state.

These equations illustrate how measurement outcomes affect the quantum state $\( |\psi\rangle \)$, producing new states $\( v_1^{\text{output}} \)$ and $\( v_2^{\text{output}} \)$ based on the probabilities $\( \text{prob}_1 \)$ and $\( \text{prob}_2 \)$.

**Probability of Measurement Outcomes:**

The probability of measuring a specific outcome in quantum mechanics is calculated using the inner product between the initial quantum state $\( |\psi\rangle \)$ and the projector operator $\( P \)$. For the given state $\( |\psi\rangle \)$, the probabilities $\( \text{prob}_1 \)$ and $\( \text{prob}_2 \)$ for measurement outcomes associated with projectors $\( P_1 \)$ and $\( P_2 \)$ are determined as follows:

$$
\text{prob}_1 = \langle \psi | P_1 | \psi \rangle
$$

This equation computes the probability of observing the outcome corresponding to $\( P_1 \)$ when measuring the quantum state $\( |\psi\rangle \)$. Here, $\( P_1 \)$ is applied to $\( |\psi\rangle \)$, and the inner product $\( \langle \psi | P_1 | \psi \rangle \)$ quantifies this probability.

$$
\text{prob}_2 = \langle \psi | P_2 | \psi \rangle
$$

Similarly, $\( \text{prob}_2 \)$ calculates the probability associated with the measurement outcome represented by $\( P_2 \)$. Applying $\( P_2 \)$ to $\( |\psi\rangle \)$ yields $\( \langle \psi | P_2 | \psi \rangle \)$, indicating the likelihood of observing this particular measurement result.

These probabilities are fundamental in quantum mechanics for predicting measurement outcomes and understanding the statistical distribution of results based on the initial quantum state $\( |\psi\rangle \)$.


**Post-Measurement States:**

After a measurement in quantum mechanics, the state of the system changes according to the outcome obtained. For a given quantum state $\( |\psi\rangle \)$, the post-measurement states $\( v_1^{\text{output}} \)$ and $\( v_2^{\text{output}} \)$ are calculated as follows:

$$
v_1^{\text{output}} = \frac{P_1 |\psi\rangle}{\sqrt{\text{prob}_1}}
$$

This equation represents the state of the system after measuring with the projector $\( P_1 \)$. $\( P_1 \)$ is applied to the initial state $\( |\psi\rangle \)$, and the result is normalized by $\( \sqrt{\text{prob}_1} \)$, where $\( \text{prob}_1 \)$ is the probability of obtaining the measurement outcome associated with $\( P_1 \)$.

$$
v_2^{\text{output}} = \frac{P_2 |\psi\rangle}{\sqrt{\text{prob}_2}}
$$

Similarly, $\( v_2^{\text{output}} \)$ denotes the state after measuring with $\( P_2 \)$. Here, $\( P_2 \)$ is applied to $\( |\psi\rangle \)$, and the resulting vector is normalized by $\( \sqrt{\text{prob}_2} \)$, where $\( \text{prob}_2 \)$ represents the probability associated with $\( P_2 \)$.

These post-measurement states are crucial in understanding how quantum systems evolve following measurement events, capturing the probabilistic nature of quantum measurements and their impact on the system's quantum state.
