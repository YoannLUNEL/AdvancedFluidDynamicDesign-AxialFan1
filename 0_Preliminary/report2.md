# Part 1 : Design

## 1. Specifications and Dimensionless Parameters

The objective of this project is to design an axial cooling fan for a standard 120 mm PC case.

### 1.1 Design Specifications

The nominal operating point is calibrated from a benchmark of commercial fans, specifically the Noctua NF-A12x25 running at 1800 rpm. This single operating point is used across the analytical design (D1 to D4), the 3D CAD model, the CFD simulations, and the experimental comparison.

| Parameter | Symbol | Value | Unit |
| :--- | :---: | :---: | :---: |
| Rotor Outer Diameter (Tip) | $D$ | 120.0 | mm |
| Hub Diameter | $D_h$ | 50.0 | mm |
| Number of Blades | $Z$ | 8 | - |
| Nominal Rotational Speed | $N$ ($\omega$) | 1800 (188.50) | rpm (rad/s) |
| Flow Rate | $Q$ | 95.0 (0.02639) | m³/h (m³/s) |
| Target Static Pressure Rise | $\Delta P_{\text{stat}}$ | 4.903 | Pa |
| Dynamic Pressure | $P_{\text{dyn}}$ | 4.783 | Pa |
| Target Total Pressure Rise | $\Delta P_0$ | 9.69 | Pa |
| Air Density at 20 °C | $\rho$ | 1.2 | kg/m³ |
| Air Dynamic Viscosity | $\mu$ | $1.8 \times 10^{-5}$ | Pa·s |

The target total pressure rise is given by $\Delta P_0 = \Delta P_{\text{stat}} + \frac{1}{2}\rho c_x^2$. From the Noctua NF-A12x25 characteristic curve at $Q = 95\text{ m}^3/\text{h}$, the static pressure rise is $\Delta P_{\text{stat}}$ = $0.5\text{ mmH}_2\text{O}$ = $0.5 \times 9.80665$ = $4.903\text{ Pa}$. _With a mean axial velocity of_ $c_{x} = 2.82\text{ m/s}$, the dynamic pressure is $P_{\text{dyn}}$ = $\frac{1}{2}\rho c_x^2$ = $4.783\text{ Pa}$, giving $\Delta P_0$ = $4.903 + 4.783$ = $9.686 \approx 9.69\text{ Pa}$.

![Noctua fan](<Release_01_Images/noctua fan.png>)

### 1.2 Mean-Radius Kinematic Analysis (RMS)

To represent the average flow across the span while dividing the annulus into two equal-area regions between hub and tip, the preliminary analysis is performed at the Root-Mean-Square (RMS) radius:

$$r_m = \sqrt{\frac{r_t^2 + r_h^2}{2}} = \sqrt{\frac{0.060^2 + 0.025^2}{2}} = 0.0460\text{ m} \quad (45.96\text{ mm})$$

From the annular flow area $A = \pi (r_t^2 - r_h^2) = 9.346 \times 10^{-3}\text{ m}^2$ and Euler's turbomachinery equation (assuming purely axial inlet flow, $c_{\theta 1} = 0$, and ideal hydraulic efficiency $\eta = 1$ for preliminary sizing):

- Blade tangential velocity: $U = \omega \cdot r_m = 8.66\text{ m/s}$
- Axial velocity: $c_x = \frac{Q}{A} = 2.82\text{ m/s}$
- Outlet tangential air velocity (swirl): $c_{\theta 2} = \frac{\Delta P_0}{\rho \cdot U} = 0.93\text{ m/s}$

### 1.3 Dimensionless Parameters and Cordier Diagram

Dimensional analysis characterizes the aerodynamic similarity of the fan and confirms the choice of an axial architecture:

- Flow Coefficient ($\phi$):
  $$\phi = \frac{Q}{\omega D^3} = 0.0810$$
  (Standard flow coefficient for a compact PC cooling fan.)

- Head (Pressure) Coefficient ($\psi$):
  $$\psi = \frac{\Delta P_0}{\rho \omega^2 D^2} = 0.0158$$
  (Low aerodynamic loading typical of low-pressure axial fans.)

- Ideal Power Coefficient ($\hat{P}$):
  $$\hat{P} = \phi \cdot \psi = 0.001278$$
  (Corresponds to an ideal aerodynamic power output of about $0.26\text{ W}$.)

- Machine Reynolds Number ($Re_D$):
  $$Re_D = \frac{\rho c_x D}{\mu} = 2.26 \times 10^4$$
  (Low-Reynolds transitional regime, meaning the blades are sensitive to laminar boundary layer separation.)

- Specific Diameter ($D_s$):
  $$D_s = \frac{D (\Delta P_0 / \rho)^{1/4}}{Q^{1/2}} = 1.2451$$
  (Falls inside the optimal Cordier band for axial turbomachines.)

- Specific Speed ($\Omega_s$):
  $$\Omega_s = \frac{\omega Q^{1/2}}{(\Delta P_0 / \rho)^{3/4}} = 6.3940$$
  (Since $\Omega_s > 2.5$, an axial fan architecture is well suited for these high-flow, low-pressure specifications.)

![Cordier diagram](<Release_01_Images/cordier.png>)

---

## 2. Geometric Description of the Axial Fan Components

The fan assembly consists of four main components designed to fit a standard $120 \times 120 \times 25\text{ mm}$ PC mounting envelope (105 mm mounting hole spacing with four $\varnothing 4.3\text{ mm}$ holes):

1. Hub: Central cylindrical core with an outer diameter of $D_h = 50\text{ mm}$ (hub-to-tip ratio $\nu = D_h / D = 0.417$). It houses the 12 V brushless DC motor, permanent magnets, and bearing assembly, and supports the blade roots.
2. Impeller Blades: A set of $Z = 8$ twisted airfoil blades extending from the hub ($r_h = 25\text{ mm}$) to the tip ($r_t = 60\text{ mm}$). The annulus height is $h = 35.0\text{ mm}$, which gives a blade span of $34.5\text{ mm}$ with a $0.5\text{ mm}$ radial tip clearance.
3. Frame / Shroud: Outer square housing ($120 \times 120\text{ mm}$) with an internal cylindrical duct. A radial tip clearance of about $0.5\text{ mm}$ is kept between the blade tips and the shroud to prevent contact while limiting tip leakage vortices.
4. Support Struts: Four thin stator struts connecting the rear motor mount to the outer frame, with streamlined cross-sections to reduce wake drag and rotor-stator interaction noise.

---

## 3. Materials and Characteristics / Justification

Material selection is based on three main requirements: high stiffness under centrifugal loading (to keep tight tip clearances and avoid creep), low rotational inertia, and vibration damping. The selected materials match those used in the Noctua and Corsair reference fans.

| Component | Recommended Industrial Material | Technical Justification |
| :--- | :--- | :--- |
| Impeller (Hub + Blades) | LCP-GF30 (Liquid Crystal Polymer) or PBT-GF30 | High Young's modulus limits radial elongation under centrifugal force, with good dimensional stability and fatigue resistance. |
| Frame (Shroud) | PBT / ABS-GF30 (30% glass-fiber reinforced) | Good stiffness-to-cost ratio and structural rigidity for case mounting. |
| Bearings | Fluid Dynamic Bearing (FDB / SSO2) or miniature ball bearings | Low friction, long service life ($> 150\,000\text{ h}$ industrially), and quiet operation at 1800 rpm. |

---

## 4. Mean-Line Analysis (2D Cascade Analysis)

The two-dimensional cascade analysis at the mean radius ($r_m = 45.96\text{ mm}$) follows the method from Dixon & Hall and Lewis (1996), using relative velocities ($\mathbf{w}$) and relative flow angles ($\beta$) measured from the axial direction.

### 4.1 Relative Velocity Triangles

In the rotor's relative frame of reference ($w_{\theta 1} = U$ and $w_{\theta 2} = U - c_{\theta 2}$):

- Relative inlet flow angle: $\beta_1 = \arctan\left(\frac{U}{c_x}\right) = 71.95^\circ$ (relative velocity $w_1 = \sqrt{c_x^2 + U^2} = 9.11\text{ m/s}$)
- Relative outlet flow angle: $\beta_2 = \arctan\left(\frac{U - c_{\theta 2}}{c_x}\right) = 69.94^\circ$ (relative velocity $w_2 = 8.23\text{ m/s}$)
- Nominal flow deflection: $\epsilon^* = \beta_1 - \beta_2 = 2.01^\circ$
- Mean relative flow angle: $\beta_\infty = \arctan\left(\frac{\tan\beta_1 + \tan\beta_2}{2}\right) = 71.00^\circ$

### 4.2 Initial Sizing via the Diffusion Factor ($DF = 0.50$)

To avoid boundary layer separation on the suction side of the blades, Lieblein's Diffusion Factor is initially set to $DF = 0.50$:

$$DF = \left(1 - \frac{\cos\beta_1}{\cos\beta_2}\right) + \frac{1}{2}\left(\frac{s}{l}\right)\cos\beta_1\big(\tan\beta_1 - \tan\beta_2\big)$$

For $Z = 8$ blades, the circumferential pitch at the mean radius is $s = \frac{2\pi r_m}{Z} = 36.10\text{ mm}$. Assuming a profile drag coefficient $C_D = 0.02$, the initial cascade gives:

- Maximum pitch-to-chord ratio: $s/l = 7.889$ (solidity $\sigma = l/s = 0.127$)
- Minimum chord length: $l_{\min} = \frac{s}{s/l} = 4.58\text{ mm}$
- Ideal lift coefficient ($C_D = 0$): $C_{L,0} = 2\left(\frac{s}{l}\right)\cos\beta_\infty(\tan\beta_1 - \tan\beta_2) = 1.696$
- Actual lift coefficient ($C_D = 0.02$): $C_L = C_{L,0} - C_D\tan\beta_\infty = 1.637$

Although $DF = 0.50$ meets the diffusion criterion, the resulting lift coefficient ($C_L = 1.637$) is above the recommended limit ($C_L \le 1.0$). At low Reynolds numbers, this level of loading can trigger stall and a sharp drop in efficiency. In addition, at $s/l = 7.889$, the denominator of Howell's correlation ($1 - m\sqrt{s/l} = -0.039$) becomes negative, so the correlation cannot be used for this initial geometry.

### 4.3 Solidity Optimization for $C_L = 1.00$ and Blade Geometry (Howell's Rule)

To lower the lift coefficient to $C_L = 1.00$, the pitch-to-chord ratio $s/l$ is reduced (increasing both solidity $\sigma$ and chord length $l$) by inverting the lift equation:

$$\left(\frac{s}{l}\right)_{\text{opt}} = \frac{C_{L,\text{target}} + C_D \tan\beta_\infty}{2 \cos\beta_\infty (\tan\beta_1 - \tan\beta_2)} = 4.923 \quad (\sigma = 0.203)$$

Using Howell's correlation for a circular-arc camber line ($a/l = 0.5$, rotor exponent $n = 0.5$) and assuming zero incidence ($i = 0^\circ \implies \beta_1' = \beta_1$), the camber angle ($\theta$), nominal deviation ($\delta^{\ast}$), blade angles ($\beta_1'$ and $\beta_2' = \beta_2 - \delta^{\ast}$), and stagger angle ($\xi$) are computed as:

$$
m = 0.23\left(\frac{2a}{l}\right)^2 + \frac{\beta_2}{500} = 0.3699 \quad ; \quad \theta = \frac{\epsilon^{\ast}}{1 - m(s/l)^n} \quad ; \quad \delta^{\ast} = m\theta\left(\frac{s}{l}\right)^n
$$

The table below compares the initial cascade ($DF = 0.50$) and the optimized design ($C_L = 1.00$) for $Z = 8$ blades:

| Cascade Parameter | Initial ($DF = 0.50$, $Z = 8$) | Optimized ($C_L = 1.00$, $Z = 8$) |
| :--- | :---: | :---: |
| Pitch-to-chord ratio ($s/l$) | 7.889 | 4.923 |
| Solidity ($\sigma = l/s$) | 0.127 | 0.203 |
| Circumferential pitch ($s$) | 36.10 mm | 36.10 mm |
| Chord length ($l$) | 4.58 mm | 7.33 mm |
| Diffusion Factor ($DF$) | 0.500 | 0.348 |
| Lift coefficient ($C_L$, $C_D = 0.02$) | 1.637 | 1.000 |
| Camber angle ($\theta$) | N/A (Howell breakdown) | 11.21° (uncertain) |
| Deviation angle ($\delta^*$) | N/A (Howell breakdown) | 9.20° (uncertain) |
| Blade inlet angle ($\beta'_1$) | 71.95° | 71.95° |
| Blade outlet angle ($\beta'_2 = \beta_2 - \delta^*$) | N/A | 60.74° (uncertain) |
| Stagger angle ($\xi = \frac{\beta'_1 + \beta'_2}{2}$) | N/A | 66.34° (uncertain) |

Increasing the solidity from $\sigma = 0.127$ to $\sigma = 0.203$ raises the chord length from $4.58\text{ mm}$ to $7.33\text{ mm}$ and lowers the Diffusion Factor to $DF = 0.348$, giving a comfortable margin against flow separation. Accounting for trailing-edge deviation ($\beta'_2 = \beta_2 - \delta^* = 60.74^\circ$) gives a stagger angle of $\xi = 66.34^\circ$.

Limitation of Howell's correlation: Howell's correlation was fitted for compressor cascades with pitch-to-chord ratios of roughly $s/l \in [0.5,\, 1.5]$. Even after setting $C_L = 1.00$, this design sits at $s/l = 4.923$ ($\sigma = 0.203$), well outside that range. At such low solidity, blade-to-blade interaction is weak and the blades behave closer to isolated airfoils than a dense cascade. The deviation ($\delta^* = 9.20^\circ$), camber ($\theta = 11.21^\circ$), and stagger ($\xi = 66.34^\circ$) values therefore carry high uncertainty. In addition, the small chord ($l = 7.33\text{ mm}$) leads to a low chord Reynolds number ($Re_c \approx 4\,240$), which justifies moving to a 3D blade design and checking it in CFD.

---

## 5. Three-Dimensional Blade Design

### 5.1 Why a 3D Approach Is Needed

The mean-line analysis of Section 4 sizes the blade at a single radius. Along the span, however, the blade speed increases from $4.71\text{ m/s}$ at the hub to $11.31\text{ m/s}$ at the tip, while the inlet axial velocity stays near $2.82\text{ m/s}$. The flow therefore meets the blade at a different angle at each radius, so a single set of angles cannot fit the whole span. In addition, the swirl leaving the rotor creates a radial pressure gradient that pushes the flow outward and makes the exit axial velocity non-uniform. This is modeled with the Incompressible Simple Radial Equilibrium equation (ISRE, Lewis, Eq. 5.14), which links the chosen exit swirl distribution $c_{\theta 2}(r)$ to the exit axial velocity profile $c_{x2}(r)$:

$$\frac{d(c_{x2}^2)}{dr} = 2\left(\omega - \frac{c_{\theta 2}}{r}\right)\frac{d(r c_{\theta 2})}{dr}$$

### 5.2 Inverse Design: Swirl Distribution and Blade Loading

A free vortex ($c_{\theta 2} \propto 1/r$) keeps the axial velocity uniform, but loads the hub heavily and reaches $s/l = 7.35$ at the tip, where Howell's correlation breaks down. A forced vortex ($c_{\theta 2} \propto r$) unloads the hub too much and causes reverse flow even at the design point. We therefore choose a mixed vortex, $c_{\theta 2} = a/r + b\,r$, with equal free- and forced-vortex contributions at the mean radius. Fixing continuity ($Q = 95\text{ m}^3/\text{h}$) and the mass-averaged pressure rise ($\overline{\Delta P_0} = 9.69\text{ Pa}$) yields $a = 0.02066\text{ m}^2/\text{s}$ and $b = 9.78\text{ s}^{-1}$.

The resulting swirl is $1.07\text{ m/s}$ at the hub, about $0.90\text{ m/s}$ near mid-span, and $0.93\text{ m/s}$ at the tip, consistent with the mean-line value of $0.93\text{ m/s}$. The exit axial velocity grows from $1.87$ to $3.63\text{ m/s}$, and the local total pressure rise goes from $6.06\text{ Pa}$ at the hub to $12.64\text{ Pa}$ at the tip, averaging to $9.69\text{ Pa}$.

For the blade loading, keeping $C_L$ constant across the span would produce narrow outer chords ($l \approx 8.5\text{ mm}$) and $s/l = 5.57$ at the tip. Instead, $C_L$ decreases linearly from $0.85$ at the hub to $0.30$ at the tip. Because the tip moves faster, it already produces most of the pressure rise at low lift; unloading it widens the outer chord for stiffness, raises the local Reynolds number, reduces tip noise and stall risk, and brings $s/l$ closer to Howell's range. At each of the 7 stations, the local cascade is computed as in Section 4 using the mean axial velocity $c_{xm} = (c_{x1} + c_{x2})/2$ for the angles and $C_L$, while the Diffusion Factor uses the actual inlet and outlet axial velocities ($c_{x1}$ and $c_{x2}$), which is more conservative.

| $r$ [mm] | $c_{x2}$ [m/s] | $c_{\theta 2}$ [m/s] | $C_L$ | $s/l$ | $l$ [mm] | $DF$ | $\theta$ [°] | $\xi_{\text{D3}}$ [°] |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 25.00 | 1.87 | 1.07 | 0.85 | 1.98 | 9.91 | 0.448 | 12.27 | 57.41 |
| 30.83 | 2.11 | 0.97 | 0.76 | 2.42 | 10.00 | 0.365 | 8.98 | 62.52 |
| 36.67 | 2.38 | 0.92 | 0.67 | 2.70 | 10.66 | 0.303 | 7.07 | 65.82 |
| 42.50 | 2.68 | 0.90 | 0.57 | 2.81 | 11.88 | 0.255 | 5.74 | 68.17 |
| 48.33 | 2.99 | 0.90 | 0.48 | 2.75 | 13.78 | 0.214 | 4.68 | 69.97 |
| 54.17 | 3.31 | 0.91 | 0.39 | 2.55 | 16.65 | 0.178 | 3.80 | 71.39 |
| 60.00 | 3.63 | 0.93 | 0.30 | 2.23 | 21.12 | 0.146 | 3.07 | 72.54 |

The resulting blade is flared: the chord grows from $9.91\text{ mm}$ at the hub to $21.12\text{ mm}$ at the tip, while the camber drops from $12.27^\circ$ to $3.07^\circ$ and the stagger rises from $57.41^\circ$ to $72.54^\circ$. The Diffusion Factor stays below $0.45$ everywhere, leaving a good margin against separation, especially on the outer half. The pitch-to-chord ratio ($1.98 \le s/l \le 2.81$) remains above Howell's $0.5$ to $1.5$ calibration band, but is much closer to it than in Section 4, reducing the uncertainty on the deviation estimates.

At the mean radius, this 3D design differs from the mean-line design of Section 4 ($C_L \approx 0.5$, $l \approx 13\text{ mm}$, and $\xi \approx 69^\circ$ instead of $C_L = 1.0$, $l = 7.3\text{ mm}$, and $\xi = 66.3^\circ$) because $C_L \le 1$ is only an upper bound. Designing right at $C_L = 1$ would give a $7\text{ mm}$ chord with $Re_c \approx 4\,240$ and $s/l = 4.9$, far outside Howell's range, so the CAD follows the 3D design.

### 5.3 Off-Design Behavior

To check the design, the exit flow angles are kept fixed and the radial equilibrium equation is solved over a range of flow rates:

| $Q/Q_{\text{des}}$ | $\overline{\Delta P_0}$ [Pa] | $c_{x2}$ hub [m/s] | Regime |
| :---: | :---: | :---: | :--- |
| 35% | 59.11 | -1.76 | Hub reverse flow |
| 50% | 46.71 | -0.92 | Hub reverse flow |
| 75% | 27.81 | 0.47 | Hub stall (incidence +11.1°) |
| **100%** | **9.69** | **1.87** | **Design point** |
| 125% | -8.13 | 3.26 | Windmilling |
| 140% | -18.74 | 4.10 | Windmilling |

At 100%, the direct solver reproduces the inverse design exactly, validating the calculation. Below the design flow rate, hub incidence rises quickly and the hub axial velocity turns negative below roughly 65% of $Q_{\text{des}}$, meaning the hub stalls first. The high pressure rises predicted in this zone are an artifact of the inviscid model; in practice, stall and viscous losses reduce them significantly. Above the design flow rate, incidence becomes negative and the pressure rise drops below zero, so the rotor behaves
