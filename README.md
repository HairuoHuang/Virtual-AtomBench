# Virtual AtomBench

**A virtual laboratory for neutral-atom quantum computing**

[Launch the laboratory](https://hairuohuang.github.io/Virtual-AtomBench/)

Align a beam on a 3D optical table, explore a single optical tweezer, drive a pair of atoms and analyze simulated fluorescence. All calculations run in your browser. No installation or account is required.

[![Virtual AtomBench: optical table with mirrors, polarization optics, irises and a vacuum cell](bench.png)](https://hairuohuang.github.io/Virtual-AtomBench/)

## Experiments

### 1. Align two irises

In **Optics**, set both **Yaw** and **Pitch** on mirror M2 to 0 mrad. The estimated power before the objective should rise from about 1.98 to 2.38 mW. Sweep M2 yaw around zero and export the transmission curve as CSV. Select **Beam → Power meter** to intercept the beam before it reaches the atoms.

### 2. Split the beam

With the mirrors aligned, select **Beam splitter**. Turn the half-wave plate to 22.5°. The monitor should receive half of the 2.4 mW input. At 45° the monitor receives all of it. The iris markers still show the geometric axis even when the transmitted beam is dark.

### 3. Release and recapture

In **Tweezer**, start with the independent reference settings. Change the release time and compare two temperatures at the same random seed. To couple this experiment to the optics, select **Beam → Objective** and enable **Use transmitted power from the optical bench**. The simulation stops outside its harmonic approximation.

### 4. Observe Rydberg blockade

In **Atom pair**, set Ω / 2π to 1 MHz, Δ / 2π to zero, V / h to zero and pulse duration to 0.5 µs. Both atoms reach the excited state. Now increase V / h to 10 MHz and compare the double-excitation curves. This idealized two-atom model is independent of the tweezer and camera.

### 5. Classify fluorescence

Restore defaults. In **Imaging**, capture 50 shots and select **Analyze last batch**. Adjust the threshold to compare false positives and missed atoms across 800 simulated site readings. Repeat with a 10 ms delay: exposure now misses the light pulse. Occupancy labels are simulation ground truth, not measured data.

## Scope

This is an uncalibrated teaching simulation, not a validated model of one specific apparatus. **References** lists literature values and device specifications. The experiments use distinct approximations. They do not constitute a single end-to-end processor simulation.

For the 3D view, use a modern browser with WebGL 2. The page also runs offline when downloaded as `index.html`. The public distribution contains the browser demo and its bundled third-party notices. Research tools and experimental data are not included.

© HairuoHuang. All rights reserved for original project materials. Third-party components retain their respective licenses.
