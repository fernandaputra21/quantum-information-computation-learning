# What does each quantum gate do?

## Pauli Gates
### X-Gate
This gate flips the qubit from 0 to 1 and vice versa. This is analogous to the NOT gate in classical logic.
$$
X = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}
$$

**Example:**
$$
X|0\rangle = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}\begin{pmatrix} 1 \\ 0 \end{pmatrix} = \begin{pmatrix} 0 \\ 1 \end{pmatrix} = |1\rangle
$$
```python
qc.x(0)
```

### Y-Gate
This gate flips the qubit (like X) and also adds a phase: $Y|0\rangle = i|1\rangle$ and $Y|1\rangle = -i|0\rangle$.
$$
Y = \begin{pmatrix} 0 & -i \\ i & 0 \end{pmatrix}
$$

**Example:**
$$
Y|0\rangle = \begin{pmatrix} 0 & -i \\ i & 0 \end{pmatrix}\begin{pmatrix} 1 \\ 0 \end{pmatrix} = \begin{pmatrix} 0 \\ i \end{pmatrix} = i|1\rangle
$$
```python
qc.y(0)
```

### Z-Gate
This gate leaves $|0\rangle$ unchanged and flips the sign of $|1\rangle$, changing the relative phase.
$$
Z = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}
$$

**Example:**
$$
Z|+\rangle = Z\,\frac{|0\rangle + |1\rangle}{\sqrt{2}} = \frac{|0\rangle - |1\rangle}{\sqrt{2}} = |-\rangle
$$
```python
qc.z(0)
```

## Hadamard Gate
This creates a superposition state of the qubit.

$$ H = \frac{1}{\sqrt{2}} \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix} $$

$$ H|0\rangle = \frac{1}{\sqrt{2}} ( |0\rangle + |1\rangle ) $$
$$ H|1\rangle = \frac{1}{\sqrt{2}} ( |0\rangle - |1\rangle ) $$

**Example:** applying H twice returns the original state.
$$
H\,H|0\rangle = H|+\rangle = |0\rangle
$$
```python
qc.h(0)
```

## S-Gate
This gate applies a $90^\circ$ phase shift to $|1\rangle$ (a quarter turn about the Z axis). It is the square root of Z: $S^2 = Z$.
$$
S = \begin{pmatrix} 1 & 0 \\ 0 & i \end{pmatrix}
$$

**Example:**
$$
S|+\rangle = \frac{|0\rangle + i|1\rangle}{\sqrt{2}} = |{+i}\rangle
$$
```python
qc.s(0)
```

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

**Example:** a $\pi$ rotation acts like X (up to a global phase).
$$
R_X(\pi)|0\rangle = \cos\frac{\pi}{2}|0\rangle - i\sin\frac{\pi}{2}|1\rangle = -i|1\rangle
$$
```python
qc.rx(pi, 0)
```

### RY-Gate
Rotation about the Y axis.
$$
R_Y(\theta) = \begin{pmatrix}
\cos\frac{\theta}{2} & -\sin\frac{\theta}{2} \\
\sin\frac{\theta}{2} & \cos\frac{\theta}{2}
\end{pmatrix}
$$

**Example:** a $\pi/2$ rotation creates an equal superposition.
$$
R_Y\!\left(\tfrac{\pi}{2}\right)|0\rangle = \cos\frac{\pi}{4}|0\rangle + \sin\frac{\pi}{4}|1\rangle = \frac{|0\rangle + |1\rangle}{\sqrt{2}} = |+\rangle
$$
```python
qc.ry(pi / 2, 0)
```

### RZ-Gate
Rotation about the Z axis.
$$
R_Z(\theta) = \begin{pmatrix}
e^{-i\theta/2} & 0 \\
0 & e^{i\theta/2}
\end{pmatrix}
$$

**Example:** RZ changes only the relative phase, so it has no effect on $|0\rangle$ measurement probabilities but rotates a superposition around the equator.
$$
R_Z(\pi)|+\rangle = \frac{-i|0\rangle + i|1\rangle}{\sqrt{2}} = -i|-\rangle
$$
```python
qc.rz(pi, 0)
```


# Two Qubits Gate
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

**Example:** (controls are the first two qubits, target is the third)
$$
\text{Toffoli}\,|110\rangle = |111\rangle \qquad \text{Toffoli}\,|100\rangle = |100\rangle
$$
```python
qc.ccx(0, 1, 2)
```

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

**Example:**
$$
CZ\,|11\rangle = -|11\rangle
$$
$$
CZ\,|{+}{+}\rangle = \frac{1}{2}\left(|00\rangle + |01\rangle + |10\rangle - |11\rangle\right) \quad \text{(entangled)}
$$
```python
qc.cz(0, 1)
```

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

**Example:**
$$
\text{SWAP}\,|01\rangle = |10\rangle \qquad \text{SWAP}\,(|0\rangle \otimes |+\rangle) = |+\rangle \otimes |0\rangle
$$
```python
qc.swap(0, 1)
```
