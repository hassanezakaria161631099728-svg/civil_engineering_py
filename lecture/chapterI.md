```math
u_k = sat_{[-12.0 V, +12.0 V]}(K_p * i_k)   [units: V, A/LSB, LSB]
```

```text
[EQ-01] u_k = sat(K_p * i_k, -12.0_V, +12.0_V)
  i_k : int16 in LSB   (1 LSB = 1 mA)
  K_p : fixed in V/A
  u_k : float/fixed in V
```

```math
u_k = \operatorname{sat}_{[-12.0\,\mathrm{V},\,12.0\,\mathrm{V}]}(K_p \cdot i_k) \quad [\text{where } u_k:\,\mathrm{V},\; K_p:\,\mathrm{V/LSB},\; i_k:\,\mathrm{LSB}]
```

```math
u_k = sat[-12.0 V, +12.0 V](K_p * i_k)   [u_k: V, K_p: V/LSB, i_k: LSB]
```
```math
hangar analysis 

chapter I wind analysis

the hangar is on x,y,z axis system    

L :gable dimension on x

T :side dimension on y

h :hangar height  on summit (z of course)

h_p :hangar height  on sides (z of course)

h = h_p + 2
```

hangar analysis 
chapter I wind analysis
the hangar is on x,y,z axis system    
L :gable dimension on x
T :side dimension on y
h :hangar height  on summit (z of course)
hp :hangar height  on sides (z of course)
h = hp + 2
