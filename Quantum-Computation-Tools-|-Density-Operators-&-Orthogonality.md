# Quantum Computation Tools Documentation

## Density Operator

### Checking if $\( \rho \)$ is a Density Operator

A density operator $\( \rho \)$ must satisfy the following properties:
1. Hermitian: $\( \rho = \rho^\dagger \)$
2. Non-negative eigenvalues: All eigenvalues must be non-negative.
3. Trace is 1: $\( \text{Tr}(\rho) = 1 \)$

Given the matrix $\( p \)$:

$$
p = \begin{pmatrix}
\frac{1}{8} & 0 & 0 & \frac{1}{8} \\
0 & \frac{3}{8} & -\frac{3}{8} & 0 \\
0 & -\frac{3}{8} & \frac{3}{8} & 0 \\
\frac{1}{8} & 0 & 0 & \frac{1}{8}
\end{pmatrix}
$$

**Proof for Density Operator Properties:**
1. **Hermitian Property**:

$$
p^\dagger = p
$$

2. **Non-negative Eigenvalues**:
Eigenvalues of \( p \) must be non-negative.

3. **Trace Property**:

$$
\text{Tr}(p) = 1
$$

**Matlab Implementation:**
```matlab
% Define matrix p
p = [1/8 0 0 1/8; 0 3/8 -3/8 0; 0 -3/8 3/8 0; 1/8 0 0 1/8];

% Check that p is Hermitian
disp('p is Hermitian:');
disp(p');
disp(p);

% Calculate and display eigenvalues of p
[V, D] = eig(p);
disp('Eigenvalues of p:');
disp(D);

% Check that the trace of p is 1
disp('Trace of p:');
disp(trace(p));
```

## Pure State vs. Mixed State

### Checking if $\( \rho \)$ Defines a Pure State or Mixed State

For a density matrix $\( \rho \)$:
- If $\( \text{Tr}(\rho^2) = 1 \)$, it represents a pure state.
- If $\( \text{Tr}(\rho^2) < 1 \)$, it represents a mixed state.

**Matlab Implementation:**
```matlab
% Check whether p defines a pure state or mixed state
disp('Trace of p^2:');
disp(trace(p^2));
```

## Unitary Transformation on Density Operator

### Applying a Unitary Transformation to $\( \rho \)$

Given the Pauli matrices:

$$
I = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}, \quad
X = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}, \quad
Y = \begin{pmatrix} 0 & -i \\ i & 0 \end{pmatrix}, \quad
Z = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}
$$

The new density operator $\( p' \)$ after applying a unitary transformation $\( U \)$ is given by:

$$
p' = U p U^\dagger
$$

**Matlab Implementation:**
```matlab
% Define Pauli matrices
I = [1 0; 0 1];
X = [0 1; 1 0];
Y = [0 -1i; 1i 0];
Z = [1 0; 0 -1];

% Define unitary transformation U
U = kron(Y, X);

% Calculate new density operator p'
p_new = U * p * U';

disp('New density operator p'':');
disp(p_new);
```

## Projector Operators for Quantum Measurement

### Checking Properties of Projectors

Given projectors $\( P_1 \)$, $\( P_2 \)$, and $\( P_3 \)$:

$$
P_1 = \begin{pmatrix}
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0
\end{pmatrix}
$$

$$
P_2 = \frac{1}{2} \begin{pmatrix}
0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & 1 & 1 \\
0 & 0 & 1 & 1
\end{pmatrix}
$$

$$
P_3 = \frac{1}{2} \begin{pmatrix}
0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & 1 & -1 \\
0 & 0 & -1 & 1
\end{pmatrix}
$$

**Properties to Check:**
1. **Idempotent Property**:

$$
P_i^2 = P_i \quad \text{for all } i
$$

2. **Hermitian Property**:

$$
P_i^\dagger = P_i \quad \text{for all } i
$$

3. **Orthogonality**:

$$
P_i P_j = 0 \quad \text{for } i \ne j
$$

4. **Completeness**:

$$
P_1 + P_2 + P_3 = I_4
$$

**Matlab Implementation:**
```matlab
% Define projectors P_1, P_2, and P_3
P_1 = [1 0 0 0; 0 1 0 0; 0 0 0 0; 0 0 0 0];
P_2 = 1/2 * [0 0 0 0; 0 0 0 0; 0 0 1 1; 0 0 1 1];
P_3 = 1/2 * [0 0 0 0; 0 0 0 0; 0 0 1 -1; 0 0 -1 1];

% Check idempotent property
disp('P_i * P_i = P_i for all i:');
disp(P_1 * P_1);
disp(P_2 * P_2);
disp(P_3 * P_3);

% Check Hermitian property
disp('P_i^\dagger = P_i:');
if P_1' == P_1 
    disp('P_1 passes'); 
end
if P_2' == P_2 
    disp('P_2 passes'); 
end
if P_3' == P_3 
    disp('P_3 passes'); 
end

% Check orthogonality
disp('P_i * P_j = 0 for all i ≠ j:');
disp(P_1 * P_2);
disp(P_1 * P_3);
disp(P_2 * P_3);

% Check completeness
disp('P_1 + P_2 + P_3 = I_4:');
disp(P_1 + P_2 + P_3);
```