# Quantum Computation Tools Documentation

## Measurement of $\( \rho \)$ with Respect to Projectors $\( P_1 \)$, $\( P_2 \)$, and $\( P_3 \)$

### Calculating Measurement Probabilities

Given projectors $\( P_1 \)$, $\( P_2 \)$, and $\( P_3 \)$, and the density operator $\( \rho \)$, the probability of measuring $\( \rho \)$ with respect to each projector is given by:

$$
\text{Prob}_i = \text{Tr}(P_i \rho) \quad \text{for } i = 1, 2, 3
$$

The new density operator after the measurement is given by:

$$
\rho_i = \frac{P_i \rho P_i}{\text{Prob}_i}
$$

**Matlab Implementation:**
```matlab
% Define projectors P_1, P_2, and P_3
P_1 = [1 0 0 0; 0 1 0 0; 0 0 0 0; 0 0 0 0];
P_2 = 1/2 * [0 0 0 0; 0 0 0 0; 0 0 1 1; 0 0 1 1];
P_3 = 1/2 * [0 0 0 0; 0 0 0 0; 0 0 1 -1; 0 0 -1 1];

% Calculate probabilities of measuring rho with respect to P_1, P_2, and P_3
Prob_1 = trace(P_1 * p);
Prob_2 = trace(P_2 * p);
Prob_3 = trace(P_3 * p);

disp('Probabilities:');
disp(Prob_1);
disp(Prob_2);
disp(Prob_3);

% Calculate new density operators after measurement
rho_1 = P_1 * p * P_1 / Prob_1;
rho_2 = P_2 * p * P_2 / Prob_2;
rho_3 = P_3 * p * P_3 / Prob_3;

disp('New density operators:');
disp(rho_1);
disp(rho_2);
disp(rho_3);
```

## Reduced Density Operators

### Constructing Reduced Density Operators

Given basis vectors $\( B_1 \)$ and $\( B_2 \)$:

$$
B_1 = \frac{1}{\sqrt{2}} \begin{pmatrix} 0 \\ 1 \\ 1 \\ 0 \end{pmatrix}, \quad B_2 = \frac{1}{\sqrt{2}} \begin{pmatrix} 1 \\ 0 \\ 0 \\ -1 \end{pmatrix}
$$

The corresponding density operators are:

$$
\rho_{AB} = B_i B_i^\dagger \quad \text{for } i = 1, 2
$$

**Matlab Implementation:**
```matlab
% Define basis vectors B_1 and B_2
B_1 = (1/sqrt(2)) * [0; 1; 1; 0];
B_2 = (1/sqrt(2)) * [1; 0; 0; -1];

% Calculate reduced density operators
rho_AB_1 = B_1 * B_1';
rho_AB_2 = B_2 * B_2';

disp('Reduced density operators:');
disp(rho_AB_1);
disp(rho_AB_2);
```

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

The spectral decomposition is found by calculating the eigenvalues and eigenvectors of $\( H \)$:

$$
H = V D V^\dagger
$$

**Matlab Implementation:**
```matlab
% Define Hermitian matrix H
H = [1 0 0 1; 0 5/2 -5/2 0; 0 -5/2 5/2 0; 1 0 0 1];

% Perform spectral decomposition
[V, D] = eig(H);

disp('Eigenvalues and eigenvectors:');
disp(D);
disp(V);

% Check if the matrix is correctly decomposed
v_1 = 1/sqrt(2) * [0; 1; 1; 0];
v_2 = 1/sqrt(2) * [1; 0; 0; -1];
v_3 = 1/sqrt(2) * [1; 0; 0; 1];
v_4 = 1/sqrt(2) * [0; 1; -1; 0];

H_rec = 0*v_1*v_1' + 0*v_2*v_2' + 2*v_3*v_3' + 5*v_4*v_4';

disp('Reconstructed matrix H:');
disp(H_rec);
```

## Density Operator from Mixed State

### Constructing a Mixed State Density Operator

Given vectors $\( v_1 \)$ and $\( v_2 \)$:

$$
v_1 = \frac{1}{\sqrt{2}} \begin{pmatrix} 0 \\ 1 \\ -1 \\ 0 \end{pmatrix}, \quad v_2 = \frac{1}{\sqrt{2}} \begin{pmatrix} 1 \\ 0 \\ 0 \\ 1 \end{pmatrix}
$$

The mixed state density operator is:

$$
\rho = \frac{3}{4} v_1 v_1^\dagger + \frac{1}{4} v_2 v_2^\dagger
$$

**Matlab Implementation:**
```matlab
% Define vectors v_1 and v_2
v_1 = 1/sqrt(2) * [0; 1; -1; 0];
v_2 = 1/sqrt(2) * [1; 0; 0; 1];

% Construct mixed state density operator
rho = (3/4) * v_1 * v_1' + (1/4) * v_2 * v_2';

disp('Mixed state density operator:');
disp(rho);
```

## Projectors for Quantum Measurement

### Calculating Projectors

Given eigenvectors $\( v_1 \)$, $\( v_2 \)$, $\( v_3 \)$, and $\( v_4 \)$:

$$
P_i = v_i v_i^\dagger \quad \text{for } i = 1, 2, 3, 4
$$

**Matlab Implementation:**
```matlab
% Define eigenvectors
v_1 = 1/sqrt(2) * [0; 1; -1; 0];
v_2 = 1/sqrt(2) * [1; 0; 0; 1];
v_3 = 1/sqrt(2) * [1; 0; 0; -1];
v_4 = 1/sqrt(2) * [0; 1; 1; 0];

% Calculate projectors
P_1 = v_1 * v_1' + v_2 * v_2';
P_2 = v_3 * v_3';
P_3 = v_4 * v_4';

disp('Projectors:');
disp(P_1);
disp(P_2);
disp(P_3);
```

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

**Matlab Implementation:**
```matlab
% Define vector v
v = [1/sqrt(2); 0; 0; 1/sqrt(2)];

% Calculate probabilities
prob_1 = v' * P_1 * v;
prob_2 = v' * P_2 * v;
prob_3 = v' * P_3 * v;

disp('Probabilities for vector v:');
disp(prob_1);
disp(prob_2);
disp(prob_3);

% Confirming vector v'
disp("Confirming vector |v'⟩:");
disp(P_1 * v / sqrt(prob_1));
disp(P_2 * v / sqrt(prob_2));
disp(P_3 * v / sqrt(prob_3));
```

### Calculating Probabilities for Another Vector

Given another vector $\( w \)$:

$$
w = \begin{pmatrix} 0 \\ \frac{1}{\sqrt{2}} \\ -\frac{1}{\sqrt{2}} \\ 0 \end{pmatrix}
$$

**Matlab Implementation:**
```matlab
% Define vector w
w = [0; 1/sqrt(2); -1/sqrt(2); 0];

% Calculate probabilities
prob_1 = w' * P_1 * w;
prob_2 = w' * P_2 * w;
prob_3 = w' * P_3 * w;

disp('Probabilities for vector w:');
disp(prob_1);
disp(prob_2);
disp(prob_3);

% Confirming vector |w'⟩:
disp("Confirming vector |w'⟩:");
disp(P_1 * w / sqrt(prob_1));
disp(P_2 * w / sqrt(prob_2));
disp(P_3 * w / sqrt(prob_3));
```