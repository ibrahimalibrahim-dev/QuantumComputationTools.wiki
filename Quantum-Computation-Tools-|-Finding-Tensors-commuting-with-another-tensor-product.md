
![image](https://github.com/EngrIbrahimAdnan/QuantumComputationTools/assets/123921774/e2e13c5d-2cae-43b6-bc31-9dbfc9f6373a)


### Problem Statement:
Find all $\( 4 \)$-tensors $\( a \otimes b \otimes c \)$ such that $\( (a \otimes b \otimes c) \cdot I_8 = I_8 \cdot (a \otimes b \otimes c) \)$, $\( (a \otimes b \otimes c) \cdot X_8 = X_8 \cdot (a \otimes b \otimes c) \)$, $\( (a \otimes b \otimes c) \cdot X_{ZY} = X_{ZY} \cdot (a \otimes b \otimes c) \)$, and $\( (a \otimes b \otimes c) \cdot I_{YZ} = I_{YZ} \cdot (a \otimes b \otimes c) \)$.

#### Mathematical Background:
The tensor product $\( a \otimes b \otimes c \)$ commutes with another tensor product $\( A \otimes B \otimes C \)$ if:

$$
\[
(a \otimes b \otimes c) \cdot (A \otimes B \otimes C) = (A \otimes B \otimes C) \cdot (a \otimes b \otimes c)
\]
$$

Given the identity matrix $\( I \)$ and Pauli matrices $\( X \)$, $\( Y \)$, and $\( Z \)$:

$$
\[
I = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}, \quad X = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}, \quad Y = \begin{pmatrix} 0 & -i \\ i & 0 \end{pmatrix}, \quad Z = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}
\]
$$

#### Steps:
1. Define $\( 8 \)$-dimensional identity and tensor products $\( I_8 \)$, $\( X_8 \)$, $\( X_{ZY} \)$, and $\( I_{YZ} \)$.
2. Iterate over all combinations of $\( a \)$, $\( b \)$, and $\( c \)$ being $\( I \)$, $\( X \)$, $\( Y \)$, and $\( Z \)$.
3. Check if $\( a \otimes b \otimes c \)$ commutes with $\( I_8 \)$, $\( X_8 \)$, $\( X_{ZY} \)$, and $\( I_{YZ} \)$.
4. Confirm the tensors are mutually orthogonal using their projectors $\( P \)$, $\( P_1 \)$, $\( P_2 \)$, and $\( P_3 \)$.

#### Implementation:

Define the identity matrix and Pauli matrices

$$
I = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}, \quad X = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}, \quad Y = \begin{pmatrix} 0 & -i \\ i & 0 \end{pmatrix}, \quad Z = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}
$$

Define 8-dimensional identity and tensor products

$$
I_8 = I \otimes I \otimes I, \quad X_8 = X \otimes X \otimes X, \quad XZY = X \otimes Z \otimes Y, \quad IYZ = I \otimes Y \otimes Z
$$

$$
\text{count} = 0;
$$

Iterate over all combinations of Pauli matrices for a, b, and c

$$
\text{for } i = 1:4
    \text{for } n = 1:4
        \text{for } m = 1:4
$$

$$
\quad \quad \quad \quad \text{Check commutativity with all tensors}
        \text{result} = (a \otimes b \otimes c)
$$

Check that projectors are mutually orthogonal

$$
I_3 = I \otimes I \otimes I, \quad X_3 = X \otimes X \otimes X, \quad XZY = X \otimes Z \otimes Y, \quad IYZ = I \otimes Y \otimes Z
$$

$$
P = \frac{1}{4} \left( I_3 + X_3 + XZY + IYZ \right)
$$

$$
A_1 = X \otimes Y \otimes Y, \quad A_2 = I \otimes Z \otimes Z, \quad A_{17} = Z \otimes X \otimes I, \quad A_{18} = Y \otimes I \otimes X, \quad A_{33} = I \otimes Z \otimes X, \quad A_{34} = X \otimes Y \otimes I
$$

$$
P_1 = A_1 \cdot P \cdot A_1, \quad P_2 = A_{17} \cdot P \cdot A_{17}, \quad P_3 = A_{34} \cdot P \cdot A_{34}
$$

$$
P + P_1 + P_2 + P_3
$$

$$
P \cdot P_3
$$


This script iterates through all combinations of $\( a \)$, $\( b \)$, and $\( c \)$ being $\( I \)$, $\( X \)$, $\( Y \)$, and $\( Z \)$, checking for commutativity with specified tensors. It also confirms the orthogonality of the resulting projectors.