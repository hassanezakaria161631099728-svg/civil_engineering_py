```math
u_k = sat_{[-12.0 V, +12.0 V]}(K_p * i_k)   [units: V, A/LSB, LSB]
```

```math
u_k = sat[-12.0 V, +12.0 V](K_p * i_k)   [u_k: V, K_p: V/LSB, i_k: LSB]
```

# Hangar Analysis

## Chapter I: Wind Analysis

Coordinate system: $(x, y, z)$ axes.

```math
\begin{aligned}
L &:\ \text{gable dimension on } x \quad [\text{m}] \\
T &:\ \text{side dimension on } y \quad [\text{m}] \\
h &:\ \text{hangar height at summit } (z) \quad [\text{m}] \\
h_p &:\ \text{hangar height at sides } (z) \quad [\text{m}] \\
h &= h_p + 2 \quad [\text{m}]
&\textbf{\$z_e\$ determination} \\\
h_b &:\ z_e = h \quad [\text{unit}] \\\
b, 2h &:\ z_{e1} = b, \quad z_{e2} = h \quad [\text{unit}] \\[6pt]
&\textbf{\$C_{pe}\$ determination} \\\
\text{wd} &:\ \text{wind direction} \\\
d &:\ \text{distance } \parallel \text{ to wd} \quad [\text{unit}] \\\
b &:\ \text{distance } \perp \text{ to wd} \quad [\text{unit}] \\\
e &= \min(b,\; 2h) \quad [\text{unit}] \\\
A, B, C, D, E &:\ \text{lateral surfaces with individual } C_{pe} \quad [\text{dimensionless}] \\\
A, B, C &:\ \parallel \text{ to wd} \\\
D, E &:\ \perp \text{ to wd}
\end{aligned}
```

```math
\begin{aligned}
&\textbf{$z_e$ determination} \\
h_b &:\ z_e = h \quad [\text{unit}] \\
b, 2h &:\ z_{e1} = b, \quad z_{e2} = h \quad [\text{unit}] \\[6pt]
&\textbf{$C_{pe}$ determination} \\
\text{wd} &:\ \text{wind direction} \\
d &:\ \text{distance } \parallel \text{ to wd} \quad [\text{unit}] \\
b &:\ \text{distance } \perp \text{ to wd} \quad [\text{unit}] \\
e &= \min(b,\; 2h) \quad [\text{unit}] \\
A, B, C, D, E &:\ \text{lateral surfaces with individual } C_{pe} \quad [\text{dimensionless}] \\
A, B, C &:\ \parallel \text{ to wd} \\
D, E &:\ \perp \text{ to wd}
\end{aligned}
```






