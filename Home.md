# Quantum Computation Tools Documentation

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

**Matlab Implementation:**
```matlab
% Define vector V_1
V_1 = (1/sqrt(2)) * [1; 1i];

% Compute the projector P_1
P_1 = V_1 * V_1';

% Check that P_1 is Hermitian
disp('P_1 is Hermitian:');
disp(P_1');
disp(P_1);

% Check that P_1 is idempotent
disp('P_1 is Idempotent:');
disp(P_1 * P_1);
```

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

**Matlab Implementation:**
```matlab
% Define vector V_2
V_2 = (1/sqrt(2)) * [1; -1i];

% Compute the projector P_2
P_2 = V_2 * V_2';

% Check that P_1 and P_2 are orthogonal
disp('P_1 * P_2 = 0:');
disp(P_1 * P_2);

% Check that the sum of P_1 and P_2 is the identity matrix
disp('P_1 + P_2 = I:');
disp(round(P_1 + P_2));
```

## Von Neumann Classical and Quantum Outputs

### Measurement Probabilities and Post-Measurement States

#### For State $\(|0\rangle\)$

$$
\text{State} = \begin{pmatrix} 1 \\ 0 \end{pmatrix}
$$

**Probability of Measurement Outcomes:**

$$
\text{prob}_1 = \langle 0 | P_1 | 0 \rangle
$$

$$
\text{prob}_2 = \langle 0 | P_2 | 0 \rangle
$$

**Post-Measurement States:**

$$
v_1^{\text{output}} = \frac{P_1 |0\rangle}{\sqrt{\text{prob}_1}}
$$

$$
v_2^{\text{output}} = \frac{P_2 |0\rangle}{\sqrt{\text{prob}_2}}
$$

**Matlab Implementation:**
```matlab
% Define state |0>
State = [1; 0];

% Calculate probabilities for state |0>
prob_1 = State' * P_1 * State;
prob_2 = State' * P_2 * State;

disp('Probability 1 for state |0>:');
disp(prob_1);
disp('Probability 2 for state |0>:');
disp(prob_2);

% Calculate post-measurement states for |0>
v_1_output = P_1 * State / sqrt(prob_1);
v_2_output = P_2 * State / sqrt(prob_2);

disp('First Output for |0> state:');
disp(v_1_output);
disp('Second Output for |0> state:');
disp(v_2_output);
```

#### For State $\(|1\rangle\)$

$$
\text{State} = \begin{pmatrix} 0 \\ 1 \end{pmatrix}
$$

**Probability of Measurement Outcomes:**

$$
\text{prob}_1 = \langle 1 | P_1 | 1 \rangle
$$

$$
\text{prob}_2 = \langle 1 | P_2 | 1 \rangle
$$

**Post-Measurement States:**

$$
v_1^{\text{output}} = \frac{P_1 |1\rangle}{\sqrt{\text{prob}_1}}
$$

$$
v_2^{\text{output}} = \frac{P_2 |1\rangle}{\sqrt{\text{prob}_2}}
$$

**Matlab Implementation:**
```matlab
% Define state |1>
State = [0; 1];

% Calculate probabilities for state |1>
prob_1 = State' * P_1 * State;
prob_2 = State' * P_2 * State;

disp('Probability 1 for state |1>:');
disp(prob_1);
disp('Probability 2 for state |1>:');
disp(prob_2);

% Calculate post-measurement states for |1>
v_1_output = P_1 * State / sqrt(prob_1);
v_2_output = P_2 * State / sqrt(prob_2);

disp('First Output for |1> state:');
disp(v_1_output);
disp('Second Output for |1> state:');
disp(v_2_output);
```

#### For State $\((1/\sqrt{2})(|0\rangle + i|1\rangle)\)$

$$
\text{State} = \frac{1}{\sqrt{2}} \begin{pmatrix} 1 \\ i \end{pmatrix}
$$

**Probability of Measurement Outcomes:**

$$
\text{prob}_1 = \langle \psi | P_1 | \psi \rangle
$$

$$
\text{prob}_2 = \langle \psi | P_2 | \psi \rangle
$$

**Post-Measurement States:**

$$
v_1^{\text{output}} = \frac{P_1 |\psi\rangle}{\sqrt{\text{prob}_1}}
$$

$$
v_2^{\text{output}} = \frac{P_2 |\psi\rangle}{\sqrt{\text{prob}_2}}
$$

**Matlab Implementation:**
```matlab
% Define state (1/sqrt(2))(|0> + i|1>)
State = (1/sqrt(2)) * [1; 1i];

% Calculate probabilities for state (1/sqrt(2))(|0> + i|1>)
prob_1 = State' * P_1 * State;
prob_2 = State' * P_2 * State;

disp('Probability 1 for state (1/sqrt(2))(|0> + i|1>):');
disp(prob_1);
disp('Probability 2 for state (1/sqrt(2))(|0> + i|1>):');
disp(prob_2);

% Calculate post-measurement states for (1/sqrt(2))(|0> + i|1>)
v_1_output = P_1 * State / sqrt(prob_1);
v_2_output = P_2 * State / sqrt(prob_2);

disp('First Output for (1/sqrt(2))(|0> + i|1>) state:');
disp(v_1_output);
disp('Second Output for (1/sqrt(2))(|0> + i|1>) state:');
disp(v_2_output);
```

#### For State $\((1/\sqrt{2})(|0\rangle - i|1\rangle)\)$

$$
\text{State} = \frac{1}{\sqrt{2}} \begin{pmatrix} 1 \\ -i \end{pmatrix}
$$

**Probability of Measurement Outcomes:**

$$
\text{prob}_1 = \langle \psi | P_1 | \psi \rangle
$$

$$
\text{prob}_2 = \langle \psi | P_2 | \psi \rangle
$$

**Post-Measurement States:**

$$
v_1^{\text{output}} = \frac{P_1 |\psi\rangle}{\sqrt{\text{prob}_1}}
$$

$$
v_2^{\text{output}} = \frac{P_2 |\psi\rangle}{\sqrt{\text{prob}_2}}
$$

**Matlab Implementation:**
```matlab
% Define state (1/sqrt(2))(|0> - i|1>)
State = (1/sqrt(2)) * [1; -1i];

% Calculate probabilities for state (1/sqrt(2))(|0> - i|1>)
prob_1 = State' * P_1 * State;
prob_2 = State' * P_2 * State;

disp('Probability 1 for state (1/sqrt(2))(|0> - i|1>):');
disp(prob_1);
disp('Probability 2 for state (1/sqrt(2))(|0> - i|1>):');
disp(prob_2);

% Calculate post-measurement states for (1/sqrt(2))(|0> - i|1>)
v_1_output = P_1 * State / sqrt(prob_1);
v_2_output = P_2 * State / sqrt(prob_2);

disp('First Output for (1/sqrt(2))(|0> - i|1>) state:');
disp(v_1_output);
disp('Second Output for (1/sqrt(2))(|0> - i|1>) state:');
disp(v_2_output);
```