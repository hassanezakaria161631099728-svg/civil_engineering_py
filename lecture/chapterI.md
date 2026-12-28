
# Hangar Analysis

## Chapter I: Wind Analysis

Coordinate system: $(x, y, z)$ axes.

$L$: gable dimension on $x$ $\quad [\mathrm{m}]$

$T$: side dimension on $y$ $\quad [\mathrm{m}]$

$h$: hangar height at summit ($z$) $\quad [\mathrm{m}]$

$h_p$: hangar height at sides ($z$) $\quad [\mathrm{m}]$

$h = h_p + 2 \quad [\mathrm{m}]$

$wd$: wind direction

$wd = 1 \Rightarrow wd ∥ y \Rightarrow  b=L \text{ and } d=T$ 

$wd = 2 \Rightarrow wd ∥ x \Rightarrow  b=T \text{ and } d=L$  

**$z_e$ determination**

$h \le b \Rightarrow z_e = h \quad [\mathrm{m}]$

$b \le h \le 2b \Rightarrow z_{e1} = b \text{ and } (z_{e2} = h) \quad [\mathrm{m}]$

**dynamic pressure determination**

$q_{p}(z_{e})$: dynamic pressure $\quad [\mathrm{N/m2}]$

$q_{p}(z_{e}) = q_{ref} * C_{e}(z_{e})  \quad [\mathrm{N/m2}]$

$C_{e}(z_{e}) = C_{t}(z_{e})^2 * C_{r}(z_{e})^2 * (1+7*I_{v}(z_{e})) \quad [\mathrm{dimensionless}]$

$z_{min} \le z \le 200 \quad [\mathrm{m}] \Rightarrow (C_{r}(z) = K_{T} * ln(\frac{z}{z_{0}}))  \quad [\mathrm{dimensionless}]$

$z \le z_{min} \Rightarrow (C_{r}(z) = K_{T} * ln(\frac{z_{min}}{z_{0}}))  \quad [\mathrm{dimensionless}]$

$z_{min} \le z \Rightarrow (I_{v}(z) = \frac{1}{C_{t}(z) * ln(\frac{z}{z_{0}})})  \quad [\mathrm{dimensionless}]$

$z \le z_{min} \Rightarrow (I_{v}(z) = \frac{1}{C_{t}(z) * ln(\frac{z_{min}}{z_{0}})})  \quad [\mathrm{dimensionless}]$

**$C_{pe}$ determination**

wd : wind direction

d : distance $\parallel$ wd $\quad [\mathrm{m}]$ 

b : distance $\perp$ wd $\quad [\mathrm{m}]$

$e = min(b, 2h)$ $\quad [\mathrm{m}]$
```math
\begin{aligned}
\{A, B, C, D, E\}  \text{ lateral surfaces with individual } C_{pe} \quad [\mathrm{dimensionless}] \\
\{A, B, C\}  \parallel \text{wd} \\
\{D, E\} \perp \text{wd}
\end{aligned}
```
$e<d  \Rightarrow dA=e/5;dB=4e/5;dC=d-e$

$e>d  \Rightarrow dA=e/5;dB=d-e/5;dC=0$

$e>5d \Rightarrow dA=d;dB=0;dC=0$

$SA=dA.hp;SB=dB.hp;SC=dC.hp$

$wd ∥ y \Rightarrow  b=L \text{ and } d=T \Rightarrow SD = SE = h_p * L + L$

$wd ∥ x \Rightarrow  b=T \text{ and } d=L \Rightarrow SD = SE = h_p * T$ 
```math
\begin{aligned}
S \in \{D,A,B,C,E\} \quad [\mathrm{m}] \\
d \in \{A,B,C\} \quad [\mathrm{m}] \\
\forall S \in  \{D,A,B,C,E\}
\end{aligned}
```
$S < 1 \Rightarrow Cpe=Cpe1$

$1 \le S \le 10  \Rightarrow Cpe=Cpe1+(Cpe10-Cpe1)logS$

$S > 10  \Rightarrow Cpe=Cpe10$

```math
q \in  \{f,u\}
```

$f$ : $q$ of reference 

$u$ : $q$ of temperature

$wz$ : wind zone

```math
\begin{aligned}
f = \{375,435,500,575\} \\
u = \{270,313,360,415\} \\
z = \{I,II,III,IV\}
\end{aligned}
```

$f,u,z$ are arrays matching together

**$C_{pi}$ determination**  

openings on all surfaces  $\parallel z \Rightarrow$  no dominant surface  

now we look for openings surfaces  

**openings surfaces determination:**  

$oa$ : horizontal distance  

$ob$ : vertical distance

$OS = n * oa *ob$
```math
\{n,oa,ob\} \in \{door,window\} \in  \{front,side\}
```

$oa,ob$ are openings dimensions

$n$ : number of openings

in a hangar there are two fronts and two sides

$Up = \frac{OS_-}{OST}$
 
$OS_-$ : sum of surface of openings where $C_{pe}<0$ meaning surface of openings in zones A,B,C,E 

$wd \parallel y \Rightarrow  b = L \text{ and } d = T \Rightarrow OS-=2OSs+OSg$

$wd \parallel x \Rightarrow b = T  \text{ and }  d = L \Rightarrow OS-=OSs+2OSg$

$wd$ : wind zone

$OS_g$ : surface of openings in gable

$OS_s$ : surface of openings in side

$OS_T$ : total surface of openings

$OS_T=2(OSs+OSg)$

$\frac{h}{d}=0.25 \Rightarrow Cpi = 0.726-1.14up$

$\frac{h}{d}=1 \Rightarrow Cpi = 0.802-1.371up$

$I = \{0,\dots,M-1\},\; J = \{0,\dots,N-1\}:\quad P_{i,j} = C_{pe,j} \cdot q_i \cdot \mathbf{1}_{d_i \le e} \quad [\text{Pa}]$

```math
q = \frac{1}{2} \rho v^2 \quad [\text{units: } \rho\text{ in }\mathrm{kg/m^3},\; v\text{ in }\mathrm{m/s}]
```


