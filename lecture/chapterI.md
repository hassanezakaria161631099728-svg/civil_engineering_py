```math
u_k = sat_{[-12.0 V, +12.0 V]}(K_p * i_k)   [units: V, A/LSB, LSB]
```

```text
[EQ-01] u_k = sat(K_p * i_k, -12.0_V, +12.0_V)
  i_k : int16 in LSB   (1 LSB = 1 mA)
  K_p : fixed in V/A
  u_k : float/fixed in V
```

