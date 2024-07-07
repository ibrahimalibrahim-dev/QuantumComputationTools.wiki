
![image](https://github.com/EngrIbrahimAdnan/QuantumComputationTools/assets/123921774/389a2350-0340-4925-82a8-9c54950e3415)


### Find the average value of $\(\langle H \rangle\)$ of this observable with respect to $\(|v\rangle\)$ and $\(|w\rangle\)$

#### Problem Statement:
Given a quantum observable $\( H \)$ and state vectors $\(|v\rangle\)$ and $\(|w\rangle\)$, the objective is to find the expectation values $\(\langle H \rangle_v\)$ and $\(\langle H \rangle_w\)$.

#### Mathematical Background:
The expectation value (or average value) of an observable $\( H \)$ in a quantum state $\(|\psi\rangle\)$ is given by:

$$\[\langle H \rangle_\psi = \langle \psi | H | \psi \rangle\]$$

where $\(\langle \psi |\)$ is the conjugate transpose of $\(|\psi\rangle\)$.

#### Given State Vectors:
$$
\[
|v\rangle = \frac{1}{\sqrt{2}} \begin{pmatrix} 1 \\ 0 \\ -i \\ 0 \end{pmatrix}
\]
$$

$$
\[
|w\rangle = \begin{pmatrix} 0 \\ \frac{1}{\sqrt{2}} \\ -\frac{1}{\sqrt{2}} \\ 0 \end{pmatrix}
\]
$$

#### Steps:
1. Compute the conjugate transpose of $\(|v\rangle\)$ and $\(|w\rangle\)$.
2. Compute the expectation values $\(\langle H \rangle_v\)$ and $\(\langle H \rangle_w\)$.

### Explanation:

1. **Definition of the Observable \(H\)**:

$$
   \[
   H = \begin{pmatrix}
   1 & 0 & 0 & 1 \\
   0 & \frac{5}{2} & -\frac{5}{2} & 0 \\
   0 & -\frac{5}{2} & \frac{5}{2} & 0 \\
   1 & 0 & 0 & 1 \\
   \end{pmatrix}
   \]
$$

2. **State Vector $\(|v\rangle\)$**:

$$
   \[
   |v\rangle = \frac{1}{\sqrt{2}} \begin{pmatrix} 1 \\ 0 \\ -i \\ 0 \end{pmatrix}
   \]
   \[
   \langle v| = \left( \frac{1}{\sqrt{2}} \begin{pmatrix} 1 \\ 0 \\ -i \\ 0 \end{pmatrix} \right)^\dagger = \frac{1}{\sqrt{2}} \begin{pmatrix} 1 & 0 & i & 0 \end{pmatrix}
   \]
$$

3. **State Vector $\(|w\rangle\)$**:

$$
   \[
   |w\rangle = \begin{pmatrix} 0 \\ \frac{1}{\sqrt{2}} \\ -\frac{1}{\sqrt{2}} \\ 0 \end{pmatrix}
   \]
   \[
   \langle w| = \left( \begin{pmatrix} 0 \\ \frac{1}{\sqrt{2}} \\ -\frac{1}{\sqrt{2}} \\ 0 \end{pmatrix} \right)^\dagger = \begin{pmatrix} 0 & \frac{1}{\sqrt{2}} & -\frac{1}{\sqrt{2}} & 0 \end{pmatrix}
   \]
$$

4. **Expectation Values**:

$$
   \[
   \langle H \rangle_v = \langle v | H | v \rangle = \left( \frac{1}{\sqrt{2}} \begin{pmatrix} 1 & 0 & i & 0 \end{pmatrix} \right) \begin{pmatrix} 1 & 0 & 0 & 1 \\ 0 & \frac{5}{2} & -\frac{5}{2} & 0 \\ 0 & -\frac{5}{2} & \frac{5}{2} & 0 \\ 1 & 0 & 0 & 1 \end{pmatrix} \left( \frac{1}{\sqrt{2}} \begin{pmatrix} 1 \\ 0 \\ -i \\ 0 \end{pmatrix} \right)
   \]
$$

$$
   \[
   \langle H \rangle_w = \langle w | H | w \rangle = \left( \begin{pmatrix} 0 & \frac{1}{\sqrt{2}} & -\frac{1}{\sqrt{2}} & 0 \end{pmatrix} \right) \begin{pmatrix} 1 & 0 & 0 & 1 \\ 0 & \frac{5}{2} & -\frac{5}{2} & 0 \\ 0 & -\frac{5}{2} & \frac{5}{2} & 0 \\ 1 & 0 & 0 & 1 \end{pmatrix} \left( \begin{pmatrix} 0 \\ \frac{1}{\sqrt{2}} \\ -\frac{1}{\sqrt{2}} \\ 0 \end{pmatrix} \right)
   \]
$$

This method and Matlab code will calculate the expectation values correctly for the given vectors and observable.

### Find $\( S \)$ (length of Kronecker Product)

#### Problem Statement:
objective is to calculate the length of the Kronecker product of matrices $\( X \)$ and $\( X \)$.

#### Mathematical Background:
The Kronecker product of two matrices $\( A \in \mathbb{C}^{m \times n} \)$ and $\( B \in \mathbb{C}^{p \times q} \)$ is a block matrix:

$$
\[
A \otimes B = \begin{pmatrix}
a_{11}B & a_{12}B & \cdots & a_{1n}B \\
a_{21}B & a_{22}B & \cdots & a_{2n}B \\
\vdots & \vdots & \ddots & \vdots \\
a_{m1}B & a_{m2}B & \cdots & a_{mn}B \\
\end{pmatrix}
\]
$$

If $\( A \)$ is $\( 2 \times 2 \)$ and $\( B \)$ is $\( 2 \times 2 \)$, the Kronecker product $\( A \otimes B \)$ will be $\( 4 \times 4 \)$.

### Explanation:

1. **Definition of Pauli Matrix $\(X\)$**:

$$   
\[
   X = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}
   \]
$$

2. **Kronecker Product**:

$$
   \[
   X \otimes X = \begin{pmatrix}
   0 \cdot X & 1 \cdot X \\
   1 \cdot X & 0 \cdot X \\
   \end{pmatrix} = \begin{pmatrix}
   0 & 0 & 1 & 0 \\
   0 & 0 & 0 & 1 \\
   1 & 0 & 0 & 0 \\
   0 & 1 & 0 & 0 \\
   \end{pmatrix}
   \]
$$

   The result is a $\( 4 \times 4 \)$ matrix, so the length (number of elements in one dimension) is 4.

### Verification of Inner Product

#### Problem Statement:
Objective is to calculate the inner product of vectors $\([0; 1]\)$ and $\([0, 1]\)$.

#### Mathematical Background:
The inner product of two vectors $\(\mathbf{a}\)$ and $\(\mathbf{b}\)$ is given by:

$$
\[
\mathbf{a} \cdot \mathbf{b} = \mathbf{a}^T \mathbf{b}
\]
$$

### Explanation:

1. **Definition of Vectors**:

$$
   \[
   \mathbf{a} = \begin{pmatrix} 0 \\ 1 \end{pmatrix}, \quad \mathbf{b} = \begin{pmatrix} 0 & 1 \end{pmatrix}
   \]
$$

2. **Inner Product Calculation**:

$$   
\[
   \mathbf{a} \cdot \mathbf{b} = \begin{pmatrix} 0 & 1 \end{pmatrix} \begin{pmatrix} 0 \\ 1 \end{pmatrix} = 0 \cdot 0 + 1 \cdot 1 = 1
   \]
$$

This will yield the correct inner product.

By following these detailed explanations and calculations,  accuracy and clarity can be achieved in understanding the quantum mechanical concepts and their corresponding Matlab implementations.