
![image](https://github.com/EngrIbrahimAdnan/QuantumComputationTools/assets/123921774/f497f011-ad1e-4242-aad9-6dc2e6ce1427)


## Measurement of $\( \rho \)$ with Respect to Projectors $\( P_1 \)$, $\( P_2 \)$, and $\( P_3 \)$: Calculating Measurement Probabilities

Given projectors $\( P_1 \)$, $\( P_2 \)$, and $\( P_3 \)$, and the density operator $\( \rho \)$, the probability of measuring $\( \rho \)$ with respect to each projector is given by:

$$
\text{Prob}_i = \text{Tr}(P_i \rho) \quad \text{for } i = 1, 2, 3
$$

The new density operator after the measurement is given by:

$$
\rho_i = \frac{P_i \rho P_i}{\text{Prob}_i}
$$


## Reduced Density Operators

### Constructing Reduced Density Operators

Given basis vectors $\( B_1 \)$ and $\( B_2 \)$:

$$
B_1 = \frac{1}{\sqrt{2}} \begin{pmatrix} 0 \\ 1 \\ 1 \\ 0 \end{pmatrix}, \quad B_2 = \frac{1}{\sqrt{2}} \begin{pmatrix} 1 \\ 0 \\ 0 \\ -1 \end{pmatrix}
$$

The corresponding density operators are constructed as:

$$
\rho_{AB} = B_i B_i^\dagger \quad \text{for } i = 1, 2
$$

**Proof for $\( B_1 \)$:**

1. Calculate $\( B_1 B_1^\dagger \)$:

$$
B_1 B_1^\dagger = \left( \frac{1}{\sqrt{2}} \begin{pmatrix} 0 \\ 1 \\ 1 \\ 0 \end{pmatrix} \right) \left( \frac{1}{\sqrt{2}} \begin{pmatrix} 0 & 1 & 1 & 0 \end{pmatrix} \right)
$$

2. Simplify the expression:

$$
B_1 B_1^\dagger = \frac{1}{2} \begin{pmatrix} 
   0 & 0 & 0 & 0 \\ 
   0 & 1 & 1 & 0 \\ 
   0 & 1 & 1 & 0 \\ 
   0 & 0 & 0 & 0 
   \end{pmatrix}
$$

**Proof for $\( B_2 \)$:**

1. Calculate $\( B_2 B_2^\dagger \)$:

$$
B_2 B_2^\dagger = \left( \frac{1}{\sqrt{2}} \begin{pmatrix} 1 \\ 0 \\ 0 \\ -1 \end{pmatrix} \right) \left( \frac{1}{\sqrt{2}} \begin{pmatrix} 1 & 0 & 0 & -1 \end{pmatrix} \right)
$$

2. Simplify the expression:

$$
B_2 B_2^\dagger = \frac{1}{2} \begin{pmatrix} 
   1 & 0 & 0 & -1 \\ 
   0 & 0 & 0 & 0 \\ 
   0 & 0 & 0 & 0 \\ 
   -1 & 0 & 0 & 1 
   \end{pmatrix}
$$

## Spectral Decomposition

### Performing Spectral Decomposition

Given a Hermitian matrix $\( H \)$:

$$
H = \begin{pmatrix}
1 & 0 & 0 & 1 \\
0 & \frac{5}{2} & -\frac{5}{2} & 0 \\
0 & -\frac{5}{2} & \frac{5}{2} & 0 \\
1 & 0 & 0 & 1
\end{pmatrix}
$$

The spectral decomposition of $\( H \)$ is found by calculating the eigenvalues and eigenvectors of $\( H \)$. This decomposition is expressed as:

$$
H = V D V^\dagger
$$

where $\( V \)$ is the matrix of eigenvectors and $\( D \)$ is the diagonal matrix of eigenvalues.

**Steps to Perform Spectral Decomposition:**

1. **Find the Eigenvalues**:
   Solve the characteristic equation $\( \text{det}(H - \lambda I) = 0 \)$ to find the eigenvalues $\( \lambda_i \)$.

2. **Find the Eigenvectors**:
   For each eigenvalue $\( \lambda_i \)$, solve the equation $\( (H - \lambda_i I)v_i = 0 \)$ to find the corresponding eigenvector $\( v_i \)$.

3. **Construct the Spectral Decomposition**:
   Use the eigenvalues and eigenvectors to construct $\( H \)$ as:

$$
H = \sum_i \lambda_i v_i v_i^\dagger
$$

By following these steps, the matrix $\( H \)$ is decomposed into its spectral components, providing a clear representation of its eigenvalues and eigenvectors.

## Density Operator from Mixed State
Given vectors $\( v_1 \)$ and $\( v_2 \)$:

$$
v_1 = \frac{1}{\sqrt{2}} \begin{pmatrix} 0 \\ 1 \\ -1 \\ 0 \end{pmatrix}, \quad v_2 = \frac{1}{\sqrt{2}} \begin{pmatrix} 1 \\ 0 \\ 0 \\ 1 \end{pmatrix}
$$

#### Explanation:

In quantum mechanics, a mixed state density operator $\( \rho \)$ represents a statistical ensemble of different quantum states. It is particularly useful for describing systems that are not in a pure state but rather in a probabilistic mixture of several pure states.

The mixed state density operator $\( \rho \)$ for a system with states $\( v_1 \)$ and $\( v_2 \)$ can be written as a weighted sum of the outer products of these states. The weights correspond to the probabilities of the system being in each state.

#### Density Operator Formula:

Given the vectors $\( v_1 \)$ and $\( v_2 \)$, the density operator $\( \rho \)$ is defined as:

$$
\rho = \frac{3}{4} v_1 v_1^\dagger + \frac{1}{4} v_2 v_2^\dagger
$$

Here:
- $\( \frac{3}{4} \)$ and $\( \frac{1}{4} \)$ are the probabilities of the system being in the states $\( v_1 \)$ and $\( v_2 \)$, respectively.
- $\( v_i v_i^\dagger \)$ represents the projector associated with the state $\( v_i \)$.

#### Calculation of Projectors:

1. **Projector for $v_1$:**

$$
v_1 v_1^\dagger = \left( \frac{1}{\sqrt{2}} \begin{pmatrix} 0 \\ 1 \\ -1 \\ 0 \end{pmatrix} \right) \left( \frac{1}{\sqrt{2}} \begin{pmatrix} 0 & 1 & -1 & 0 \end{pmatrix} \right)
$$

   $$
   = \frac{1}{2} \begin{pmatrix} 
   0 & 0 & 0 & 0 \\ 
   0 & 1 & -1 & 0 \\ 
   0 & -1 & 1 & 0 \\ 
   0 & 0 & 0 & 0 
   \end{pmatrix}
   $$

2. **Projector for $v_2$:**

$$
v_2 v_2^\dagger = \left( \frac{1}{\sqrt{2}} \begin{pmatrix} 1 \\ 0 \\ 0 \\ 1 \end{pmatrix} \right) \left( \frac{1}{\sqrt{2}} \begin{pmatrix} 1 & 0 & 0 & 1 \end{pmatrix} \right)
$$ 


   $$
   = \frac{1}{2} \begin{pmatrix} 
   1 & 0 & 0 & 1 \\ 
   0 & 0 & 0 & 0 \\ 
   0 & 0 & 0 & 0 \\ 
   1 & 0 & 0 & 1 
   \end{pmatrix}
   $$

#### Constructing the Density Operator:

Combining these projectors with their respective probabilities:

$$
\rho = \frac{3}{4} \left( \frac{1}{2} \begin{pmatrix} 
0 & 0 & 0 & 0 \\ 
0 & 1 & -1 & 0 \\ 
0 & -1 & 1 & 0 \\ 
0 & 0 & 0 & 0 
\end{pmatrix} \right) + \frac{1}{4} \left( \frac{1}{2} \begin{pmatrix} 
1 & 0 & 0 & 1 \\ 
0 & 0 & 0 & 0 \\ 
0 & 0 & 0 & 0 \\ 
1 & 0 & 0 & 1 
\end{pmatrix} \right)
$$

Simplifying this expression:

$$
\rho = \frac{3}{8} \begin{pmatrix} 
0 & 0 & 0 & 0 \\ 
0 & 1 & -1 & 0 \\ 
0 & -1 & 1 & 0 \\ 
0 & 0 & 0 & 0 
\end{pmatrix} + \frac{1}{8} \begin{pmatrix} 
1 & 0 & 0 & 1 \\ 
0 & 0 & 0 & 0 \\ 
0 & 0 & 0 & 0 \\ 
1 & 0 & 0 & 1 
\end{pmatrix}
$$

Combining the matrices:

$$
\rho = \begin{pmatrix} 
\frac{1}{8} & 0 & 0 & \frac{1}{8} \\ 
0 & \frac{3}{8} & -\frac{3}{8} & 0 \\ 
0 & -\frac{3}{8} & \frac{3}{8} & 0 \\ 
\frac{1}{8} & 0 & 0 & \frac{1}{8} 
\end{pmatrix}
$$

#### Conclusion:

The density operator $\( \rho \)$ encapsulates the mixed state of the system, representing a probabilistic mixture of the states $\( v_1 \)$ and $\( v_2 \)$. This operator is crucial for describing the statistical properties of quantum systems that are not in pure states, providing a comprehensive picture of the quantum state probabilities and their respective projectors.


## Projectors for Quantum Measurement
### Calculating Projectors

Given eigenvectors $\( v_1, v_2, v_3, \)$ and $\( v_4 \)$:

$$
P_i = v_i v_i^\dagger \quad \text{for } i = 1, 2, 3, 4
$$

#### Explanation:

In quantum mechanics, projectors $\( P_i \)$ are operators that project a quantum state onto specific subspaces corresponding to eigenvectors $\( v_i \)$. Here's a detailed explanation of the notation and process:

- **Projector Definition:** Each projector $\( P_i \)$ is defined as the outer product $\( v_i v_i^\dagger \)$, where $\( v_i^\dagger \)$ denotes the conjugate transpose of $\( v_i \)$.

- **Mathematical Representation:** For each $\( i \)$ from 1 to 4:

  $$\( P_i = v_i v_i^\dagger \)$$

  This expression computes the projector $\( P_i \)$ by multiplying the eigenvector $\( v_i \)$ with its conjugate transpose $\( v_i^\dagger \)$.

#### Mathematical Proofs:

1. **Hermitian Property:**

$$
   \[ P_i^\dagger = (v_i v_i^\dagger)^\dagger = (v_i^\dagger)^\dagger v_i^\dagger = v_i v_i^\dagger = P_i \]
   $$

   Thus, $\( P_i \)$ is Hermitian.

2. **Idempotent Property:**

$$
   \[ P_i^2 = (v_i v_i^\dagger)(v_i v_i^\dagger) = v_i (v_i^\dagger v_i) v_i^\dagger = v_i v_i^\dagger = P_i \]
  $$
 
   Since $\( v_i^\dagger v_i = \|v_i\|^2 = 1 \)$ (assuming $\( v_i \)$ is normalized),
   $\[ P_i^2 = v_i v_i^\dagger = P_i \]$

These properties confirm that each $\( P_i \)$ defined as $\( v_i v_i^\dagger \)$ satisfies the necessary conditions of being a projector in quantum mechanics: it is Hermitian (self-adjoint) and idempotent (applying it twice yields the same result as applying it once).

This approach ensures that $\( P_i \)$ accurately represents the measurement operator corresponding to the quantum state associated with $\( v_i \)$. These projectors are fundamental tools in quantum mechanics for describing measurements and states in terms of their eigenstates.


## Probabilities of Measurement Outcomes

### Calculating Probabilities for Given Vectors

Given a vector $\( v \)$:

$$
v = \frac{1}{\sqrt{2}} \begin{pmatrix} 1 \\ 0 \\ 0 \\ 1 \end{pmatrix}
$$

The probability of measuring $\( v \)$ with respect to each projector $\( P_i \)$ is given by:

$$
\text{Prob}_i = v^\dagger P_i v \quad \text{for } i = 1, 2, 3
$$

Here, $\( v^\dagger \)$ denotes the conjugate transpose of $\( v \)$, and $\( P_i \)$ represents each projector matrix.

### Calculating Probabilities for Another Vector

Given another vector $\( w \)$:

$$
w = \begin{pmatrix} 0 \\ \frac{1}{\sqrt{2}} \\ -\frac{1}{\sqrt{2}} \\ 0 \end{pmatrix}
$$

Similarly, the probability of measuring $\( w \)$ with respect to each projector $\( P_i \)$ is:

$$
\text{Prob}_i = w^\dagger P_i w \quad \text{for } i = 1, 2, 3
$$

These calculations determine the likelihood of observing each vector $\( v \)$ or $\( w \)$ when measuring with the projectors $\( P_1, P_2, \)$ and $\( P_3 \)$ in quantum mechanics.

