# Part 1 : Design

## 1. Specifications and Dimensionless Parameters

The objective of this project is to design an axial cooling fan for a standard 120 mm PC case.

### 1.1 Design Specifications

The nominal operating point is calibrated using a benchmark of commercial fans (such as the Noctua NF-A12x25 operating at 1800 rpm, one of the three reference fans). To ensure consistency across the entire project, this single operating point is used throughout the analytical design (D1, D2, and D3), the CFD simulations, and the experimental comparison.

| Parameter | Symbol | Value | Unit |
| :--- | :---: | :---: | :---: |
| Rotor Outer Diameter (Tip) | $D$ | 120.0 | mm |
| Hub Diameter | $D_h$ | 50.0 | mm |
| Number of Blades | $Z$ | 8 | // |
| Nominal Rotational Speed | $N$ ($\omega$) | 1800 - 188.50 | rpm - rad/s |
| Flow Rate | $Q$ | 95.0 - 0.02639 | m³/h - m³/s |
| Target Static Pressure Rise | $\Delta P_{\text{stat}}$ | 4.90 | Pa |
| Dynamic Pressure | $P_{\text{dyn}}$ | 4.78 | Pa |
| Target Total Pressure Rise | $\Delta P_0$ | 9.69 | Pa |
| Air Density at 20 °C | $\rho$ | 1.2 | kg/m³ |
| Air Dynamic Viscosity | $\mu$ | $1.8 \times 10^{-5}$ | Pa·s |

The target total pressure rise is obtained from $\Delta P_0 = \Delta P_{\text{stat}} + \frac{1}{2}\rho c_x^2$. From the Noctua NF-A12x25 characteristic curve at $Q = 95\text{ m}^3/\text{h}$, the static pressure rise is $\Delta P_{\text{stat}} = 0.5\text{ mmH}_2\text{O} = 4.90\text{ Pa}$. With a mean axial velocity of $c_x = 2.82\text{ m/s}$, the dynamic pressure is $P_{\text{dyn}} = \frac{1}{2}\rho c_x^2 = 4.78\text{ Pa}$, giving a target total pressure rise of $\Delta P_0 = 9.69\text{ Pa}$.

![Noctua fan](<Release_01_Images/noctua fan.png>)

### 1.2 Mean-Radius Kinematic Analysis (RMS)

To accurately represent the average flow across the span while dividing the annulus into two equal-area regions between hub and tip, the preliminary analysis is performed at the **Root-Mean-Square (RMS) radius**:

$$
r_m = \sqrt{\frac{r_t^2 + r_h^2}{2}} = \sqrt{\frac{0.060^2 + 0.025^2}{2}} = 0.0460\text{ m} \quad (45.96\text{ mm})
$$

From the annular flow area $A = \pi (r_t^2 - r_h^2) = 9.346 \times 10^{-3}\text{ m}^2$ and Euler's turbomachinery equation (assuming purely axial inlet flow, $c_{\theta 1} = 0$, and ideal hydraulic efficiency $\eta = 1$ for preliminary sizing):

- **Blade tangential velocity:** $U = \omega \cdot r_m = \mathbf{8.66\text{ m/s}}$
- **Axial velocity:** $c_x = \frac{Q}{A} = \mathbf{2.82\text{ m/s}}$
- **Outlet tangential air velocity (swirl):** $c_{\theta 2} = \frac{\Delta P_0}{\rho \cdot U} = \mathbf{0.93\text{ m/s}}$

### 1.3 Dimensionless Parameters and Cordier Diagram

Dimensional analysis characterizes the aerodynamic similarity of the fan and validates the choice of an axial architecture:

- **Flow Coefficient ($\phi$):**
  $$\phi = \frac{Q}{\omega D^3} = \mathbf{0.0810}$$
  (Classical flow coefficient for a compact PC cooling fan)

- **Head (Pressure) Coefficient ($\psi$):**
  $$\psi = \frac{\Delta P_0}{\rho \omega^2 D^2} = \mathbf{0.0158}$$
  (Low aerodynamic loading typical of low-pressure axial fans)

- **Ideal Power Coefficient ($\hat{P}$):**
  $$\hat{P} = \phi \cdot \psi = \mathbf{0.001278}$$
  (Corresponds to an ideal aerodynamic power output of approximately $0.26\text{ W}$)

- **Machine Reynolds Number ($Re_D$):**
  $$Re_D = \frac{\rho c_x D}{\mu} = \mathbf{2.26 \times 10^4}$$
  (Low-Reynolds / transitional regime, meaning the blades are sensitive to laminar boundary layer separation)

- **Specific Diameter ($D_s$):**
  $$D_s = \frac{D (\Delta P_0 / \rho)^{1/4}}{Q^{1/2}} = \mathbf{1.2451}$$
  (Falls directly within the optimal Cordier band for axial turbomachines)

- **Specific Speed ($\Omega_s$):**
  $$\Omega_s = \frac{\omega Q^{1/2}}{(\Delta P_0 / \rho)^{3/4}} = \mathbf{6.3940}$$
  (Since $\Omega_s > 2.5$, this confirms that an **axial fan** architecture is the optimal choice for these high-flow, low-pressure specifications.)

![Cordier diagram](<Release_01_Images/cordier.png>)

---

## 2. Geometric Description of the Axial Fan Components

The fan assembly consists of four main mechanical and aerodynamic sub-components designed to fit a standard $120 \times 120 \times 25\text{ mm}$ PC mounting envelope (105 mm mounting hole spacing with four $\varnothing 4.3\text{ mm}$ holes):

1. **Hub:** Central cylindrical core with an outer diameter of $D_h = 50\text{ mm}$ (hub-to-tip ratio $\nu = D_h / D = 0.417$). It houses the brushless DC motor (12 V), permanent magnets, and bearing assembly, while providing structural support for the blade roots.
2. **Impeller Blades:** A set of $Z = 8$ twisted airfoil blades extending from the hub ($r_h = 25\text{ mm}$) to the tip ($r_t = 60\text{ mm}$). This gives a theoretical annulus height of $h = 35.0\text{ mm}$, corresponding to an actual blade span of $34.5\text{ mm}$ with a $0.5\text{ mm}$ radial tip clearance.
3. **Frame / Shroud:** Outer square housing ($120 \times 120\text{ mm}$) incorporating an internal cylindrical duct. A minimal **radial tip clearance** ($\approx 0.5\text{ mm}$) is maintained between the blade tips and the shroud to prevent mechanical contact while minimizing tip leakage vortices.
4. **Support Struts:** Four thin stator struts connecting the rear motor mount to the outer frame. Their cross-section is streamlined to minimize wake drag and tonal noise from rotor–stator interaction.

---

## 3. Materials and Characteristics / Justification

Material selection is driven by three core requirements: **high stiffness under centrifugal loading** (to maintain tight tip clearances and prevent creep), **low rotational inertia**, and **vibration damping**. We choose materials similar to those used in the Noctua and Corsair reference fans.

| Component | Recommended Industrial Material | Technical Justification |
| :--- | :--- | :--- |
| **Impeller (Hub + Blades)** | **LCP-GF30** (Liquid Crystal Polymer) or **PBT-GF30** | High Young's modulus minimizes radial elongation under centrifugal force, with excellent dimensional stability and fatigue resistance. |
| **Frame (Shroud)** | **PBT / ABS-GF30** (30% glass-fiber reinforced) | Optimal stiffness-to-cost ratio and good structural rigidity for case mounting. |
| **Bearings** | **Fluid Dynamic Bearing (FDB / SSO2)** or miniature ball bearings | Low friction, long service life ($> 150,000\text{ h}$ industrially), and quiet operation at 1800 rpm. |

---

## 4. Mean-Line Analysis (2D Cascade Analysis)

The two-dimensional cascade analysis at the mean radius ($r_m = 45.96\text{ mm}$) follows the methodology established by Dixon & Hall and Lewis (1996), using relative velocities ($\mathbf{w}$) and relative flow angles ($\beta$) measured from the axial direction.

### 4.1 Relative Velocity Triangles

In the rotor's relative frame of reference ($w_{\theta 1} = U$ and $w_{\theta 2} = U - c_{\theta 2}$):

- **Relative inlet flow angle:** $\beta_1 = \arctan\left(\frac{U}{c_x}\right) = \mathbf{71.95^\circ}$ (relative velocity $w_1 = \sqrt{c_x^2 + U^2} = \mathbf{9.11\text{ m/s}}$)
- **Relative outlet flow angle:** $\beta_2 = \arctan\left(\frac{U - c_{\theta 2}}{c_x}\right) = \mathbf{69.94^\circ}$ (relative velocity $w_2 = \mathbf{8.23\text{ m/s}}$)
- **Nominal flow deflection:** $\epsilon^* = \beta_1 - \beta_2 = \mathbf{2.01^\circ}$
- **Mean relative flow angle:** $\beta_\infty = \arctan\left(\frac{\tan\beta_1 + \tan\beta_2}{2}\right) = \mathbf{71.00^\circ}$

### 4.2 Initial Sizing via the Diffusion Factor ($DF = 0.50$)

To prevent boundary layer separation on the suction side of the blades, Lieblein's Diffusion Factor is initially constrained to $DF = 0.50$:

$$
DF = \left(1 - \frac{\cos\beta_1}{\cos\beta_2}\right) + \frac{1}{2}\left(\frac{s}{l}\right)\cos\beta_1\big(\tan\beta_1 - \tan\beta_2\big)
$$

For $Z = 8$ blades, the circumferential pitch at the mean radius is $s = \frac{2\pi r_m}{Z} = \mathbf{36.10\text{ mm}}$. Assuming a typical profile drag coefficient $C_D = 0.02$, the initial cascade yields:

- **Maximum pitch-to-chord ratio:** $s/l = \mathbf{7.889}$ (solidity $\sigma = l/s = 0.127$)
- **Minimum chord length:** $l_{\min} = \frac{s}{s/l} = \mathbf{4.58\text{ mm}}$
- **Ideal lift coefficient ($C_D = 0$):** $C_{L,0} = 2\left(\frac{s}{l}\right)\cos\beta_\infty(\tan\beta_1 - \tan\beta_2) = \mathbf{1.696}$
- **Actual lift coefficient ($C_D = 0.02$):** $C_L = C_{L,0} - C_D\tan\beta_\infty = \mathbf{1.637}$

Although $DF = 0.50$ satisfies the diffusion limit, the resulting lift coefficient ($C_L = 1.637$) is too high compared to the recommended limit ($C_L \le 1.0$). At low Reynolds numbers, this excessive loading can cause stall and severe efficiency drops. In addition, at $s/l = 7.889$, the denominator of Howell's correlation ($1 - m\sqrt{s/l} = -0.039$) becomes negative, meaning the correlation is mathematically invalid for this initial geometry.

### 4.3 Solidity Optimization for $C_L = 1.00$ and Blade Geometry (Howell's Rule)

To bring the lift coefficient down to **$C_L = 1.00$**, the pitch-to-chord ratio $s/l$ is reduced (increasing both solidity $\sigma$ and chord length $l$) by inverting the lift equation:

$$
\left(\frac{s}{l}\right)_{\text{opt}} = \frac{C_{L,\text{target}} + C_D \tan\beta_\infty}{2 \cos\beta_\infty (\tan\beta_1 - \tan\beta_2)} = \mathbf{4.923} \quad (\sigma = 0.203)
$$

Using **Howell's correlation** for a circular-arc camber line ($a/l = 0.5$, rotor exponent $n = 0.5$) and assuming zero incidence ($i = 0^\circ \implies \beta'_1 = \beta_1$), the camber angle ($\theta$), nominal deviation ($\delta^*$), blade angles ($\beta'_1$ and $\beta'_2 = \beta_2 - \delta^*$), and stagger angle ($\xi$) are computed as:

$$
m = 0.23\left(\frac{2a}{l}\right)^2 + \frac{\beta_2}{500} = 0.3699 \quad ; \quad \theta = \frac{\epsilon^*}{1 - m(s/l)^n} \quad ; \quad \delta^* = m\theta\left(\frac{s}{l}\right)^n
$$

The table below compares the initial cascade ($DF = 0.50$) and the optimized design ($C_L = 1.00$) for **$Z = 8$ blades**:

| Cascade Parameter | Initial ($DF = 0.50$, $Z = 8$) | Optimized ($C_L = 1.00$, $Z = 8$) |
| :--- | :---: | :---: |
| Pitch-to-chord ratio ($s/l$) | 7.889 | **4.923** |
| Solidity ($\sigma = l/s$) | 0.127 | **0.203** |
| Circumferential pitch ($s$) | 36.10 mm | **36.10 mm** |
| Chord length ($l$) | 4.58 mm | **7.33 mm** |
| Diffusion Factor ($DF$) | 0.500 | **0.348** |
| Lift coefficient ($C_L$, $C_D = 0.02$) | 1.637 | **1.000** |
| Camber angle ($\theta$) | *N/A (Howell breakdown)* | **11.21°** *(uncertain)* |
| Deviation angle ($\delta^*$) | *N/A (Howell breakdown)* | **9.20°** *(uncertain)* |
| Blade inlet angle ($\beta'_1$) | 71.95° | **71.95°** |
| Blade outlet angle ($\beta'_2 = \beta_2 - \delta^*$) | *N/A* | **60.74°** *(uncertain)* |
| Stagger angle ($\xi = \frac{\beta'_1 + \beta'_2}{2}$) | *N/A* | **66.34°** *(uncertain)* |

Increasing the solidity from $\sigma = 0.127$ to $\sigma = 0.203$ increases the chord length from $4.58\text{ mm}$ to $7.33\text{ mm}$ and lowers the Diffusion Factor to **$DF = 0.348$**, providing a wide safety margin against flow separation. Accounting for flow deviation at the trailing edge ($\beta'_2 = \beta_2 - \delta^* = 60.74^\circ$) yields a stagger angle of **$\xi = 66.34^\circ$**.

**Limitation of Howell's Correlation:** Howell's empirical correlation was fitted for compressor cascades with pitch-to-chord ratios of about $s/l \in [0.5,\, 1.5]$. Even after optimizing for $C_L = 1.00$, the present design operates at $s/l = 4.923$ ($\sigma = 0.203$), well outside this range. At such low solidity, blade-to-blade aerodynamic interaction is weak and the blades behave more like isolated airfoils than a dense cascade. Therefore, the deviation ($\delta^* = 9.20^\circ$), camber ($\theta = 11.21^\circ$), and stagger ($\xi = 66.34^\circ$) estimates are subject to high uncertainty. Moreover, the small chord ($l = 7.33\text{ mm}$) results in a very low chord Reynolds number ($Re_c \approx 4\,240$), which confirms the need to extend the design to 3D and validate it through CFD.

---

## 5. Three-Dimensional Blade Design (Radial Equilibrium Analysis)

### 5.1 Radial Equilibrium Equation (ISRE)

While the 1D and 2D mean-line analyses provide a preliminary estimate at $r_m$, the actual flow inside an axial fan is three-dimensional. Because the blade speed $U(r) = \omega r$ increases linearly from hub ($4.71\text{ m/s}$) to tip ($11.31\text{ m/s}$) and the downstream swirl generates a centrifugal force, a radial static pressure gradient develops across the annulus to maintain radial force balance:

$$
\frac{dp}{dr} = \rho \frac{c_{\theta 2}^2}{r}
$$

This pressure gradient redistributes the axial velocity $c_{x2}(r)$ along the span. For an incompressible, inviscid, axisymmetric flow with uniform inlet total enthalpy ($h_{01} = \text{const}$) and no inlet swirl ($c_{\theta 1} = 0$), combining the radial equilibrium balance with Euler's equation ($h_{02} - h_{01} = \omega r c_{\theta 2}$) gives the **Incompressible Simple Radial Equilibrium (ISRE)** equation (Lewis, Eq. 5.14):

$$
\frac{d(c_{x2}^2)}{dr} = 2\left(\omega - \frac{c_{\theta 2}}{r}\right)\frac{d(r c_{\theta 2})}{dr}
$$

This equation is solved in two ways: the **Inverse (Design) approach**, which determines the 3D blade geometry from a chosen swirl distribution $c_{\theta 2}(r)$, and the **Direct (Analysis) approach**, which predicts the fan performance from a fixed blade geometry across different flow rates.

### 5.2 Inverse Design: Mixed-Vortex Distribution and 3D Blade Geometry

A pure **Free-Vortex** law ($c_{\theta 2} = a/r$) maintains a uniform axial velocity $c_{x2}$, but produces high aerodynamic loading at the hub and reaches $s/l = 7.35$ at the tip (causing Howell's correlation to break down). On the other hand, a pure **Forced-Vortex** law ($c_{\theta 2} = b r$) unloads the hub too strongly and triggers hub reverse flow even at the nominal design point.

To balance these two effects, a **Mixed-Vortex** swirl distribution (Lewis, Section 5.5.2) is selected:

$$
c_{\theta 2}(r) = \frac{a}{r} + b r
$$

Integrating the ISRE equation from the hub radius $r_h$ to radius $r$ gives the downstream axial velocity profile:

$$
c_{x2}(r)^2 - c_{x2,\text{hub}}^2 = 2b(\omega - b)(r^2 - r_h^2) - 4ab\ln\left(\frac{r}{r_h}\right)
$$

Using a 50% free-vortex and 50% forced-vortex split at the mean radius $r_m$, and imposing continuity ($Q = 95.0\text{ m}^3/\text{h}$) together with the target mass-averaged total pressure rise ($\overline{\Delta P_0} = 9.69\text{ Pa}$), the vortex constants are $a = 0.02066\text{ m}^2/\text{s}$ and $b = 9.78\text{ s}^{-1}$.

The blade is discretized into **7 radial stations** from hub ($25.00\text{ mm}$) to tip ($60.00\text{ mm}$) for 3D CAD modeling, with $C_D = 0.02$ and $Z = 8$ blades. Rather than imposing a constant lift coefficient across the span—which would produce overly narrow outer chords ($l \approx 8.5\text{ mm}$) and push $s/l$ up to $5.57$ at the tip—we prescribe a **linearly decreasing spanwise lift distribution from $C_L = 0.85$ at the hub to $C_L = 0.30$ at the tip**. This matches commercial PC fan design practice: unloading the high-speed tip region widens the outer chord for mechanical stiffness, increases the local chord Reynolds number, lowers tip noise and stall risk, and keeps the solidity closer to Howell's calibration range. Because $c_{x2}(r)$ varies along the span, the local cascade calculations use the mean axial velocity through the rotor, $c_{xm} = \frac{1}{2}(c_{x1} + c_{x2})$, and the exact 3D relative velocities ($w_1$, $w_2$, $w_\infty$):

$$
C_L(r) = 2\left(\frac{s}{l}\right)\frac{c_{\theta 2}}{w_\infty} - C_D\tan\beta_\infty \qquad ; \qquad DF = \left(1 - \frac{w_2}{w_1}\right) + \frac{1}{2}\left(\frac{s}{l}\right)\frac{c_{\theta 2}}{w_1}
$$

| $r$ [mm] | $U$ [m/s] | $c_{x2}$ [m/s] | $c_{\theta 2}$ [m/s] | $\Delta P_0$ [Pa] | $\beta_1$ [°] | $\beta_2$ [°] | $C_L$ | $s/l$ | $DF$ | $l$ [mm] | $\theta$ [°] | $\delta^*$ [°] | $\xi$ [°] |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 25.00 | 4.71 | 1.87 | 1.07 | 6.06 | 63.55 | 57.23 | 0.85 | 1.98 | 0.448 | 9.91 | 12.27 | 5.95 | 57.41 |
| 30.83 | 5.81 | 2.11 | 0.97 | 6.78 | 67.01 | 63.00 | 0.76 | 2.42 | 0.365 | 10.00 | 8.98 | 4.97 | 62.52 |
| 36.67 | 6.91 | 2.38 | 0.92 | 7.65 | 69.36 | 66.50 | 0.67 | 2.70 | 0.303 | 10.66 | 7.07 | 4.22 | 65.82 |
| 42.50 | 8.01 | 2.68 | 0.90 | 8.67 | 71.04 | 68.84 | 0.57 | 2.81 | 0.255 | 11.88 | 5.74 | 3.54 | 68.17 |
| 48.33 | 9.11 | 2.99 | 0.90 | 9.84 | 72.31 | 70.51 | 0.48 | 2.75 | 0.214 | 13.78 | 4.68 | 2.88 | 69.97 |
| 54.17 | 10.21 | 3.31 | 0.91 | 11.16 | 73.29 | 71.76 | 0.39 | 2.55 | 0.178 | 16.65 | 3.80 | 2.27 | 71.39 |
| 60.00 | 11.31 | 3.63 | 0.93 | 12.64 | 74.08 | 72.73 | 0.30 | 2.23 | 0.146 | 21.12 | 3.07 | 1.72 | 72.54 |

**Analysis of the 3D Design:**

- **Flared Blade Geometry and Manufacturability:** Reducing $C_L(r)$ linearly toward the tip produces a smooth, flared blade planform whose chord grows monotonically from $9.91\text{ mm}$ at the hub to $21.12\text{ mm}$ at the tip. The axial projection $l\cos\xi$ stays between $4.37\text{ mm}$ and $6.34\text{ mm}$, fitting comfortably inside the $25\text{ mm}$ fan shroud while raising the tip chord Reynolds number to $Re_c \approx 1.59 \times 10^4$.
- **Aerodynamic Loading and Twist:** The Diffusion Factor remains strictly below $0.50$ everywhere along the span—dropping from $DF = 0.448$ at the hub to $0.146$ at the tip—which provides a large stall margin in the outer sections. The camber angle decreases smoothly from $\theta = 12.27^\circ$ at the root to $3.07^\circ$ at the tip, while the stagger angle increases monotonically from $\xi = 57.41^\circ$ to $72.54^\circ$.
- **Improved Solidity and Howell Validity:** Unloading the tip significantly lowers the pitch-to-chord ratio to $s/l \in [1.98,\, 2.81]$ (compared to $5.57$ with a constant $C_L = 0.85$), reducing the predicted tip deviation to a more realistic $\delta^* = 1.72^\circ$. Although $s/l$ still slightly exceeds Howell's $[0.5,\, 1.5]$ calibration range, the extrapolation uncertainty is strongly reduced and will be validated in the 3D CFD simulations.

### 5.3 Direct Verification and Off-Design Performance

To verify the Inverse design and study off-design behavior, the exit flow angle distribution $\tan\beta_{2,\text{exit}}(r) = \frac{U(r) - c_{\theta 2}(r)}{c_{x2}(r)}$ is kept fixed and the Direct ISRE equation is solved for flow rates between $35\%$ and $140\%$ of $Q_{\text{design}}$:

| Load (% $Q_{\text{des}}$) | Flow Rate $Q$ [m³/h] | Mass-Averaged $\overline{\Delta P_0}$ [Pa] | $c_{x2,\text{hub}}$ [m/s] | $c_{x2,\text{tip}}$ [m/s] | Hub Incidence $i_{\text{hub}}$ [°] | Flow Regime |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 35% | 33.25 | 59.11 | **-1.76** | 2.39 | +26.44 | Reverse Flow (Hub) |
| 50% | 47.50 | 46.71 | **-0.92** | 2.68 | +23.49 | Reverse Flow (Hub) |
| 75% | 71.25 | 27.81 | 0.47 | 3.15 | +11.09 | High Incidence / Stall |
| **100%** | **95.00** | **9.69** | **1.87** | **3.63** | **0.00** | **Normal Operation (Design)** |
| 125% | 118.75 | -8.13 | 3.26 | 4.10 | -9.32 | Turbine / Windmilling |
| 140% | 133.00 | -18.74 | 4.10 | 4.39 | -14.05 | Turbine / Windmilling |

**Discussion of Off-Design Behavior:**

1. **Design Point Verification ($100\%$ $Q_{\text{des}}$):** The Direct model reproduces the Inverse design results exactly ($Q = 95.00\text{ m}^3/\text{h}$, $\overline{\Delta P_0} = 9.69\text{ Pa}$, $c_{x2,\text{hub}} = 1.87\text{ m/s}$, $c_{x2,\text{tip}} = 3.63\text{ m/s}$, and $i_{\text{hub}} = 0.00^\circ$), validating the 3D calculations.
2. **Low Flow Rates ($\le 75\%$ $Q_{\text{des}}$):** Reducing the flow rate lowers the axial velocity while rotational speed remains constant, causing the hub incidence angle to increase sharply ($+11.09^\circ$ at $75\%$) and triggering **aerodynamic stall** near the hub. At the same time, the stronger swirl amplifies the radial pressure gradient, pushing the flow outward toward the tip. Below roughly $65\%$ of $Q_{\text{des}}$, the axial velocity at the hub becomes negative ($c_{x2,\text{hub}} = -0.92\text{ m/s}$ at $50\%$ and $-1.76\text{ m/s}$ at $35\%$), indicating **hub reverse flow** (recirculation). The high inviscid pressure rises calculated in this zone are purely theoretical from the ISRE model; in practice, viscous losses and stall significantly reduce the actual pressure rise.
3. **High Flow Rates ($\ge 125\%$ $Q_{\text{des}}$):** Above the design flow rate, the inlet incidence becomes strongly negative ($-9.32^\circ$ at $125\%$ and $-14.05^\circ$ at $140\%$) and the exit swirl turns negative. As a result, $\overline{\Delta P_0}$ drops below zero ($-8.13\text{ Pa}$ at $125\%$ and $-18.74\text{ Pa}$ at $140\%$): the rotor stops acting as a fan and enters a **turbine (windmilling)** regime, where it resists the airflow instead of adding energy to it.

These corrected 1D, 2D, and 3D parameters define the consistent design baseline used for the CAD geometry and the CFD simulations.
