# On-Chip Resonant Gate Driver with Charge Recycling for Power MOSFETs (180 nm)

🗃️ Resonant gate driver with a reservoir capacitor and self-adjusting control | Cadence Virtuoso, Spectre, 180 nm CMOS<br>
📌 Research Internship, LP-CAS, IIT Gandhinagar, Prof. Madhav Pathak<br>
🗓️ May '26 – Oct '26

**What you will find here:** the problem with existing gate drivers, how the proposed driver recycles gate charge through a reservoir capacitor, its six operating modes and self-adjusting controller, and the simulated results against standard resonant and totem-pole drivers. All figures are from the project paper [9].

## Highlights

- Designed an **on-chip resonant gate driver** with charge recycling for a low-side NMOS in **180 nm CMOS** (Cadence Virtuoso), eliminating large current spikes and reverse current injection into the supply rail.
- Designed a frequency-adaptive pre-charge timing circuit supporting PWM duty cycles from **2 %** to **98 %** across switching frequencies and gate capacitances without manual tuning.
- Achieved **1.59×** / **8.05×** lower power than standard resonant / totem-pole drivers and **4.87×** / **6.55×** faster gate rise time, with **25.5 %** lower peak supply current (100 kHz, 5 V, 2 nF).

## Problem

Higher switching frequencies shrink the passive components of power converters [1], but raise the switching losses of the power MOSFET. A gate driver charges and discharges the gate capacitance C<sub>G</sub> of the power MOSFET every cycle. A conventional totem-pole driver draws this charge from the supply and dumps it to ground, losing C<sub>G</sub>V<sub>g</sub><sup>2</sup>f<sub>sw</sub> [2], which limits converter efficiency as the switching frequency rises. Resonant gate drivers [3]–[8] add an inductor that forms a resonant tank with C<sub>G</sub>, so the gate charge is delivered and recovered without this loss. In the standard resonant driver, however, the recovered charge is returned to the supply, so the supply sees a sharp current spike at every turn-on and a reverse current at every turn-off. This needs a large decoupling capacitor and a capable auxiliary converter for the driver supply. Many resonant drivers are also built from discrete off-chip components [3]–[5]. A reservoir capacitor that pre-charges the inductor appears in [5], but the recovered current is still fed back to the supply.

<p align="center"><img src="images/fig1_architectures.png" width="900" alt="Driver architectures"></p>
<p align="center"><sub>Driver architectures: (a) conventional totem-pole, (b) standard resonant, (c) proposed resonant driver.</sub></p>

## Proposed Driver

An external reservoir capacitor C<sub>r</sub> stores the gate charge locally. At turn-on, C<sub>r</sub> transfers its charge to C<sub>G</sub> through a resonant inductor L<sub>r</sub>; at turn-off, C<sub>G</sub> returns the charge to C<sub>r</sub>. The supply V<sub>DD</sub> only tops up the small losses of each cycle and never receives current back, which isolates it from the resonant transients.

One switching cycle has six modes, controlled by seven switches.

1. **Pre-charge.** C<sub>r</sub> discharges into L<sub>r</sub>, so the inductor current is already high when the PWM edge arrives.
2. **Turn-on.** L<sub>r</sub> charges C<sub>G</sub> to V<sub>DD</sub>. If C<sub>r</sub> is too small, a top-up switch completes the charge from V<sub>DD</sub>.
3. **Energy return.** If C<sub>r</sub> is too large, the remaining inductor energy is returned to C<sub>r</sub>.
4. **Turn-off.** At the PWM falling edge, C<sub>G</sub> discharges through L<sub>r</sub>, building a reverse current.
5. **Recovery.** The reverse current recharges C<sub>r</sub>.
6. **Top-up.** C<sub>r</sub> is briefly topped up to V<sub>DD</sub> for the next cycle.

<p align="center">
<img src="images/fig2_timing.png" width="400" alt="Timing sequence">
<img src="images/fig3_modes.png" width="480" alt="Operation modes">
</p>
<p align="center"><sub>Left: timing sequence of the switches, inductor current i<sub>L</sub>, gate voltage V<sub>gs</sub> and reservoir voltage V<sub>Cr</sub>. Right: current paths in Modes I–VI.</sub></p>

**Optimal reservoir capacitance.** Parasitic losses require C<sub>r</sub> slightly larger than C<sub>G</sub>. A smaller C<sub>r</sub> forces a non-resonant top-up of C<sub>G</sub>, and a larger one forces the extra energy-return step, both adding loss, so an optimum ratio C<sub>r</sub>/C<sub>G</sub> exists. The driver still works away from the optimum, at a small cost in efficiency.

**Self-adjusting control.** Two comparators monitor the voltages of C<sub>r</sub> and of the gate, and two zero-crossing detectors monitor the inductor current, so the controller sequences the modes automatically for any C<sub>G</sub> and for PWM duty cycles from 2 % to 98 %. The pre-charge pulse must end just before the PWM rising edge. An on-chip resistor R<sub>c</sub> and an off-chip timing capacitor C<sub>c</sub> generate a delay proportional to the switching period, which starts the pulse at 98 % of T<sub>sw</sub>, so it is bounded to 2 % of the period; the pulse ends when C<sub>r</sub> reaches zero. C<sub>c</sub> = 0.98 T<sub>sw</sub> / (R<sub>c</sub> ln(V<sub>DD</sub>/(V<sub>DD</sub> − V<sub>ref</sub>))).

<p align="center"><img src="images/fig4_top_level.png" width="900" alt="Top-level architecture and switching controller"></p>
<p align="center"><sub>Top-level architecture of the driver with the block diagram of the switching controller.</sub></p>

<p align="center"><img src="images/fig5_mode1_timing.png" width="420" alt="Mode I pulse generation"></p>
<p align="center"><sub>Mode I pulse generation from the timing capacitor C<sub>c</sub>, bounded to 2 % of T<sub>sw</sub>.</sub></p>

**Inductor sizing.** The gate rise and fall times are limited to 2 % of T<sub>sw</sub>. Since the gate charges over a quarter of the L<sub>r</sub>–C<sub>G</sub> resonant period, (π/2)√(L<sub>r</sub>C<sub>G</sub>), this bounds L<sub>r</sub>; the same bound applies to the L<sub>r</sub>–C<sub>r</sub> pre-charge.

All switches use 5 V transistors in 180 nm CMOS. The two switches connecting to C<sub>r</sub> and C<sub>G</sub> are transmission gates, so both capacitors swing fully between ground and V<sub>DD</sub>.

## Results

Simulated with V<sub>DD</sub> = V<sub>gs</sub> = 5 V, C<sub>G</sub> = 2 nF, f<sub>sw</sub> = 100 kHz and L<sub>r</sub> = 10 µH. The totem-pole and standard resonant drivers used for comparison have the same total switch width as the proposed driver.

| Quantity | Proposed | Standard resonant | Totem-pole |
|---|---|---|---|
| Power loss at 100 kHz | 1× | 1.59× | 8.05× |
| Gate rise time | 168 ns | 818 ns | 1100 ns |
| Peak supply current at 100 kHz | 25.5 % lower than standard resonant | Reference | |

- **Optimal reservoir capacitance.** Sweeping C<sub>r</sub> at 100 kHz gives a minimum loss of 1.95 mW at C<sub>r</sub>/C<sub>G</sub> = 1.3, that is C<sub>r</sub> = 2.6 nF.
- **Frequency range.** Correct operation from 10 kHz to 100 kHz, with the rise time fixed at 168 ns by the resonant charging, independent of f<sub>sw</sub>.
- **Controller power.** About 0.6 mW.

<p align="center">
<img src="images/fig6_loss_vs_ratio.png" width="420" alt="Power loss vs capacitor ratio">
<img src="images/fig8_power_loss.png" width="420" alt="Power loss comparison">
</p>
<p align="center"><sub>Left: power loss versus C<sub>r</sub>/C<sub>G</sub>, minimum at 1.3. Right: power loss of the three drivers from 10 kHz to 100 kHz.</sub></p>

<p align="center">
<img src="images/fig7_freq_risetime.png" width="440" alt="Operation across frequency and rise-time comparison">
<img src="images/fig9_peak_current.png" width="420" alt="Peak supply current comparison">
</p>
<p align="center"><sub>Left: (a) gate voltage at 10, 50 and 100 kHz, (b) gate rise time of the three drivers. Right: peak supply current of the proposed and standard resonant drivers.</sub></p>

## References

[1] Y. Wang, O. Lucia, Z. Zhang, S. Gao, Y. Guan and D. Xu, "A Review of High Frequency Power Converters and Related Technologies," *IEEE Open Journal of the Industrial Electronics Society*, 2020, doi: 10.1109/OJIES.2020.3023691.

[2] Y. Ren, M. Xu, J. Zhou and F. C. Lee, "Analytical loss model of power MOSFET," *IEEE Transactions on Power Electronics*, vol. 21, no. 2, pp. 310–319, Mar. 2006, doi: 10.1109/TPEL.2005.869743.

[3] Y. Chen, F. C. Lee, L. Amoroso and H. Wu, "A Resonant MOSFET Gate Driver With Efficient Energy Recovery," *IEEE Transactions on Power Electronics*, vol. 19, no. 2, Mar. 2004.

[4] W. Eberle, Y.-F. Liu and P. C. Sen, "A New Resonant Gate-Drive Circuit With Efficient Energy Recovery and Low Conduction Loss," *IEEE Transactions on Industrial Electronics*, vol. 55, no. 5, pp. 2213–2221, May 2008, doi: 10.1109/TIE.2008.918636.

[5] J. Zhang, H. Wu, J. Zhao, Y. Zhang and Y. Zhu, "A Resonant Gate Driver for Silicon Carbide MOSFETs," *IEEE Access*, vol. 6, pp. 78394–78401, 2018, doi: 10.1109/ACCESS.2018.2885023.

[6] S. Pan and P. K. Jain, "A new pulse resonant MOSFET gate driver with efficient energy recovery," *37th IEEE Power Electronics Specialists Conference*, Jeju, 2006, pp. 1–5, doi: 10.1109/pesc.2006.1712156.

[7] M. Bathily, B. Allard, J. Verdier and F. Hasbani, "Resonant gate drive for silicon integrated DC/DC converters," *IEEE Energy Conversion Congress and Exposition*, San Jose, 2009, pp. 3876–3880, doi: 10.1109/ECCE.2009.5316115.

[8] I. A. Mashhadi, E. Ovaysi, E. Adib and H. Farzanehfard, "A Novel Current-Source Gate Driver for Ultra-Low-Voltage Applications," *IEEE Transactions on Industrial Electronics*, vol. 63, no. 8, pp. 4796–4804, Aug. 2016, doi: 10.1109/TIE.2016.2554539.

[9] "Resonant Gate Driver with Optimal Charge Recycling for Power MOSFET," project paper, LP-CAS, IIT Gandhinagar, 2026.
