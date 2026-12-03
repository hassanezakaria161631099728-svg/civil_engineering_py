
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

wd : wind direction

d : distance $\parallel$ wd $\quad [\mathrm{m}]$ 

b : distance $\perp$ wd $\quad [\mathrm{m}]$

$e = min(b, 2h)$ $\quad [\mathrm{m}]$

$A, B, C, D, E : \text{lateral surfaces with individual } C_{pe} \quad [\mathrm{dimensionless}]$

$A, B, C : \parallel \text{wd}$

$D, E :\perp \text{wd}$

$I = \{0,\dots,M-1\},\; J = \{0,\dots,N-1\}:\quad P_{i,j} = C_{pe,j} \cdot q_i \cdot \mathbf{1}_{d_i \le e} \quad [\text{Pa}]$

```math
\begin{aligned}
&A, B, C, D, E : \text{lateral surfaces with individual } C_{pe} \quad [\text{dimensionless}] \\
&A, B, C : \parallel \text{ to wd} \\
&D, E :\ \perp \text{ to wd} \\
&I = \{0,\dots,M-1\},\; J = \{0,\dots,N-1\}:\quad P_{i,j} = C_{pe,j} \cdot q_i \cdot \mathbf{1}_{d_i \le e} \quad [\text{Pa}]
\end{aligned}
```





