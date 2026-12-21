# What does each quantum gate do?

## Pauli Gates
### X-Gate
This gate flips the qubit from 0 to 1 and vice versa. This is analogous to the NOT gate in classical logic.
$$
X = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}
$$

### Y-Gate
This gate flips the qubit (like X) and also adds a phase: $Y|0\rangle = i|1\rangle$ and $Y|1\rangle = -i|0\rangle$.
$$
Y = \begin{pmatrix} 0 & -i \\ i & 0 \end{pmatrix}
$$

### Z-Gate
This gate leaves $|0\rangle$ unchanged and flips the sign of $|1\rangle$, changing the relative phase.
$$
Z = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}
$$

## Hadamard Gate
This creates a superposition state of the qubit.

$$ H = \frac{1}{\sqrt{2}} \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix} $$

$$ H|0\rangle = \frac{1}{\sqrt{2}} ( |0\rangle + |1\rangle ) $$
$$ H|1\rangle = \frac{1}{\sqrt{2}} ( |0\rangle - |1\rangle ) $$

## Toffoli Gate
Also called CCX (controlled-controlled-NOT). It flips the target qubit only when both control qubits are $|1\rangle$. It is universal for classical reversible computing.

$$
\text{Toffoli} = \begin{pmatrix}
1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 1 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 1 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 \\
0 & 0 & 0 & 0 & 0 & 0 & 1 & 0
\end{pmatrix}
$$

## S-Gate
This gate applies a $90^\circ$ phase shift to $|1\rangle$ (a quarter turn about the Z axis). It is the square root of Z: $S^2 = Z$.
$$
S = \begin{pmatrix} 1 & 0 \\ 0 & i \end{pmatrix}
$$

## Rotation Gate
Rotation gates turn the qubit by an angle $\theta$ about an axis of the Bloch sphere: $R_P(\theta) = e^{-i\theta P/2}$.

### RX-Gate
Rotation about the X axis.
$$
R_X(\theta) = \begin{pmatrix}
\cos\frac{\theta}{2} & -i\sin\frac{\theta}{2} \\
-i\sin\frac{\theta}{2} & \cos\frac{\theta}{2}
\end{pmatrix}
$$

### RY-Gate
Rotation about the Y axis.
$$
R_Y(\theta) = \begin{pmatrix}
\cos\frac{\theta}{2} & -\sin\frac{\theta}{2} \\
\sin\frac{\theta}{2} & \cos\frac{\theta}{2}
\end{pmatrix}
$$

### RZ-Gate
Rotation about the Z axis.
$$
R_Z(\theta) = \begin{pmatrix}
e^{-i\theta/2} & 0 \\
0 & e^{i\theta/2}
\end{pmatrix}
$$

## Two Qubits Gate
## CZ Gate
This gate applies Z to the target only when the control is $|1\rangle$, flipping the sign of $|11\rangle$. It is symmetric and entangling.
$$
CZ = \begin{pmatrix}
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & -1
\end{pmatrix}
$$

## SWAP Gate
This gate exchanges the states of two qubits.
$$
\text{SWAP} = \begin{pmatrix}
1 & 0 & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 0 & 1
\end{pmatrix}
$$