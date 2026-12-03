```math
u_k = sat_{[-12.0 V, +12.0 V]}(K_p * i_k)   [units: V, A/LSB, LSB]
```

```math
u_k = sat[-12.0 V, +12.0 V](K_p * i_k)   [u_k: V, K_p: V/LSB, i_k: LSB]
```

# Hangar Analysis

## Chapter I: Wind Analysis

Coordinate system: $(x, y, z)$ axes.

$L$: gable dimension on $x$ $\quad [\mathrm{m}]$

$T$: side dimension on $y$ $\quad [\mathrm{m}]$

$h$: hangar height at summit ($z$) $\quad [\mathrm{m}]$

$h_p$: hangar height at sides ($z$) $\quad [\mathrm{m}]$

$h = h_p + 2 \quad [\mathrm{m}]$

**$z_e$ determination**

$(h \le b) \Rightarrow (z_e = h) \quad [\mathrm{m}]$

$(b \le h \le 2b) \Rightarrow (z_{e1} = b) \text{ and } (z_{e2} = h) \quad [\mathrm{m}]$

**$C_{pe}$ determination**

```math
\begin{aligned}
&L :\ \text{gable dimension on } x \quad [\text{m}] \\
&T :\ \text{side dimension on } y \quad [\text{m}] \\
&h :\ \text{hangar height at summit } (z) \quad [\text{m}] \\
&h_p :\ \text{hangar height at sides } (z) \quad [\text{m}] \\
&h = h_p + 2 \quad [\text{m}] \\
&\mathbf{z_e\ \text{determination}} \\
&(h \le b) \Rightarrow (z_e = h) \quad [\text{m}] \\
&(b \le h \le 2b) \Rightarrow (z_{e1} = b) \text{ and } (z_{e2} = h) \quad [\text{m}] \\
&\mathbf{C_{pe}\ \text{determination}} \\
&\text{wd} :\ \text{wind direction} \\
&d :\ \text{distance } \parallel \text{ to wd} \quad [\text{unit}] \\
&b :\ \text{distance } \perp \text{ to wd} \quad [\text{unit}] \\
&e = \min(b, 2h) \quad [\text{unit}] \\
&A, B, C, D, E : \text{lateral surfaces with individual } C_{pe} \quad [\text{dimensionless}] \\
&A, B, C : \parallel \text{ to wd} \\
&D, E :\ \perp \text{ to wd} \\
&I = \{0,\dots,M-1\},\; J = \{0,\dots,N-1\}:\quad P_{i,j} = C_{pe,j} \cdot q_i \cdot \mathbf{1}_{d_i \le e} \quad [\text{Pa}]
\end{aligned}
```





