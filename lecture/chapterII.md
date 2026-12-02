```math
\begin{aligned}
\text{Given: } & i_k \in [-32768, 32767]\,\mathrm{LSB}, \quad K_p = 1.5\,\mathrm{A/LSB}, \quad \Delta t = 1.0\,\mathrm{ms} \\
\text{Compute: } & u_k = \operatorname{sat}_{[-12.0,\,12.0]\,\mathrm{V}}\!\left(K_p \cdot i_k\right) \\
\text{Update: } & t_{k+1} = t_k + \Delta t
\end{aligned}
```
