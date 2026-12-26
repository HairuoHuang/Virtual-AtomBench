# Virtual AtomBench

Created by [HairuoHuang](https://github.com/HairuoHuang) · [Watch the English video tour](https://hairuohuang.github.io/Virtual-AtomBench/tour.mp4)

**A physics-based virtual laboratory for learning and exploring neutral-atom quantum computing.**

[Launch the laboratory](https://hairuohuang.github.io/Virtual-AtomBench/) · [Experiment manual](https://hairuohuang.github.io/Virtual-AtomBench/manual.html) · [Download PDF](https://hairuohuang.github.io/Virtual-AtomBench/manual.pdf)

Build an optical path, investigate how light reaches an atom array, and compile a small quantum circuit. Virtual AtomBench runs in your browser without an account or installation.

**What can you learn from a run?** Change one parameter and compare the results. For example, increase the number of trap sites at fixed optical power and examine how the power per site and predicted loading probability change. These are simulated estimates, not measurements or performance predictions for a particular machine.

[![Virtual AtomBench: optical table with mirrors, polarization optics, irises and a vacuum cell](bench.png)](https://hairuohuang.github.io/Virtual-AtomBench/)

## Experiments

**Fiber bend loss** · In the 3D room, expand Fiber bend loss, reduce the corner setback and compare the minimum radius and loss on each routed cord. Toggle the loss model to isolate its effect. A and B show launched power; the next receiver takes the attenuated power. The 420 nm and 1013 nm transmissions scale the two-photon coupling. Missing routes show a dash and add no modeled bend loss to the standalone gate.

The model integrates an illustrative loss per turn over the tangent angle of each rounded bend: L = L20 × exp((20 − R)/6), with R in mm and L20 = 0.04, 0.06 and 0.08 dB/turn at 420, 852 and 1013 nm respectively. Transmission = 10^(−total dB / 10). These are not measured fiber specifications or safe routing limits. Corner setback controls the geometry, not the minimum radius directly. Microbending, polarization evolution and stress are excluded.

**[Enter the 3D laboratory](https://hairuohuang.github.io/Virtual-AtomBench/#room)** · Select A, B or C to edit an optical table. Select D to set the relative powers of the 420 nm and 1013 nm beams. Introduce a pointing offset, then enable PID on the rack (R) and compare residual error. Change AWG phase depth or pulse duration and run a CZ circuit on the linked array. Switch off one beam to test the interlock.

The room shows schematic links. D has fixed optics. The normalized two-photon drive, discrete pointing controller and trigger logic illustrate dependencies, not calibrated hardware or electronics. A simulated CZ return probability is not a measured gate fidelity.

**Linked zones:** In Empty Optical Table, open Linked zones. A sends 852 nm light to B, which modulates it and feeds C. A and B show launched fiber power, C shows total array input. Switch RF · AOM off to interrupt the example, or move the transmitter in A by 1 mm in Z to observe coupling loss. The launch model assumes matched Gaussian modes of 1 mm radius. Each receiver resets the phase, polarization and spatial pattern. Zone edits and undo histories are independent. The single-table design remains separate.

**Hardware database:** Open [Empty Optical Table](https://hairuohuang.github.io/Virtual-AtomBench/#design) and choose **Folded path**. Follow the two turning mirrors to the PBS, the monitor arm and the array. Search for a manufacturer or part in **Hardware database**. Select L7 and swap the lens, then offset its Z position by 5 mm to compare steering. An on-axis chief ray alone will not reveal a change of focal length. Changing the table preserves the layout in millimeters. Snap to holes affects new placements and dragging, not existing positions.

The metric tables follow the dimensions and hole grids of the [Newport M-RS4000-36-12](https://www.newport.com/p/M-RS4000-36-12) and [M-RPR-N-48-8](https://www.newport.com/p/M-RPR-N-48-8). No support legs, damping performance, mounting adapters or vibration spectra are modeled. Compare the schematic with [Caltech's Endres Lab tour](https://www.youtube.com/watch?v=ij_cGdu_0Rk) and [Amsterdam Strontium Lab photos](https://www.strontiumbec.com/gallery). Neither lab's equipment list is implied.

**Diffraction & vacuum:** Load the array example and enable this option in the inspector. Compare zero defocus with 4 µm. The blue curve shows the radial intensity of a single trap relative to an ideal untruncated focus. T is transmitted power fraction, not peak intensity. Change pump speed or conductance and compare the amber H₂ pressure trace with survival after the hold. The default example starts at 10 nPa and reaches about 0.646 nPa after 5 s. Both effects feed the modeled site probabilities used by Circuit lab.

The option applies to all VAC ports, not the integrated RF preset. It uses scalar diffraction of a Gaussian through a circular pupil and a single well-mixed 300 K H₂ volume with constant gas load. It does not propagate vector fields through the whole bench or simulate multi-species vacuum transport.

[![Custom optical table and a simulated 3 × 3 atom loading shot](design.png)](https://hairuohuang.github.io/Virtual-AtomBench/#design)

**Array example:** Open [Empty Optical Table](https://hairuohuang.github.io/Virtual-AtomBench/#design) and choose **Array example**. Follow LAS → L → AOM → EOM → AOD → OBJ → VAC. Change AOD5 from 3 to 4 sites per side to redistribute the available power across 16 traps. Try increasing the waist at OBJ6 or reducing the drive at AOM3. Hover over a site to inspect power, depth and loading probability. Filled dots are one simulated loading shot; the refresh button draws another. Circuit lab uses the modeled probabilities, not the individual shot.

This is an idealized 852 nm model. The thin lens steers the chief ray, the AOM uses an 80 MHz drive model, and EOM phase is tracked without interference. AOD and SLM represent uniform square grids with illustrative efficiencies of 50% and 70%; the last grid sets the pattern. OBJ sets the waist at the cell, with 5 µm site spacing. No wavefront propagation or real vacuum dynamics are inferred.

[Empty Optical Table](https://hairuohuang.github.io/Virtual-AtomBench/#design) · Click a component to place it or drag it onto the table. Set the surface normal in degrees from +X toward +Z. Positions are in mm, with at least 60 mm between centers. The browser retains the last layout when local storage is available. Standard bench returns to the original experiment.

Try **Load example**: a 30 mW laser passes through HWP2 at 22.5° and PBS3. PM4 and RF5 should each read 15 mW. Set HWP2 to 0° to send all power to RF5 or 45° to darken it. With one RF array illuminated, **Circuit lab** uses the four modeled sites. RF combines the relay, AOM, AOD and objective. This 852 nm chief-ray model does not simulate diffraction, interference or mechanical obstructions.

Use the language menu beside References to switch between English, 简体中文, Español, Français and Deutsch without resetting the experiment. The manual is in English.

[Circuit lab](https://hairuohuang.github.io/Virtual-AtomBench/#circuit) · Edit a 2–4 qubit program, assign atoms to traps and compile rotations, CZ pulses and estimated moves. Compare ideal and projected results. [Circuit guide](https://hairuohuang.github.io/Virtual-AtomBench/manual.html#circuit). Uses [jsqubits](https://github.com/davidbkemp/jsqubits) for state-vector operations. The compiler is a teaching model, not a hardware backend.

Start with **Alignment**: Auto-align → Next → Split equally → Next → Load example. Close the task panel to see all instrument controls or select a preset from **More labs**. In Evered CZ, record a run and vary laser power to compare fidelity against your own baseline.

[Lab setup](https://hairuohuang.github.io/Virtual-AtomBench/#lab) shows hardware, physics and experiment protocol together. Preview a preset or explore either standalone paper model. [Study guide and checks](https://hairuohuang.github.io/Virtual-AtomBench/manual.html#platforms).

- [Evered · laser sensitivity](https://hairuohuang.github.io/Virtual-AtomBench/#gate): adjust drive powers and pointing, integrate thermal motion and loss, and fit a simulated odd CZ train.
- [Bluvstein · zoned processor](https://hairuohuang.github.io/Virtual-AtomBench/#bluvstein): replay acceleration-limited transport, propagate X and Z faults through a transversal CNOT and compare ideal and noisy checks. A teaching subset of the [Nature paper](https://doi.org/10.1038/s41586-023-06927-3), not an experimental logical error benchmark.

[3D controls and model limits](https://hairuohuang.github.io/Virtual-AtomBench/manual.html#processor) · The processor views are schematics, not calibrated optical layouts. JSON includes the trial parameters, source DOI and simulated results.

**[Paper study: Evered et al. (2023)](https://hairuohuang.github.io/Virtual-AtomBench/#evered)** · Reconstruct the fixed-amplitude CZ pulse from [Fig. 1c and Methods Eq. (1)](https://doi.org/10.1038/s41586-023-06481-y). Compare ideal and finite blockade, switch the interaction off and export both simulated trajectories. This is not a reproduction of the experimental fidelity benchmark. [Study guide](https://hairuohuang.github.io/Virtual-AtomBench/manual.html#evered).

**[Workstation](https://hairuohuang.github.io/Virtual-AtomBench/manual.html#station)** runs three scans from the current bench: M2 yaw, release time and double excitation versus interaction. Set a range, points, shots and seed. Inspect the mean and uncertainty at each point, overlay a previous run, and add notes in Results. The notebook is local to your browser. Export CSV, JSON or a printable report before clearing site data.

In **Optics**, use **Beam** to toggle the 852 nm overlay without changing power or hiding component labels. Filter the trap or monitor path. Choose **M2** for a close-up and click the mirror mount to open Alignment. The appearance is illustrative, not a vendor CAD replica.

**New to the bench?** [Follow the beam from the laser to your first image](https://hairuohuang.github.io/Virtual-AtomBench/manual.html#walkthrough). The guided run explains why PM, AOM and AOD start outside the beam and how to check each stage. Then try [Rearrangement](https://hairuohuang.github.io/Virtual-AtomBench/#moves) to compare four center targets before and after two moves.

The current demo includes 11 presets and 13 guided experiments. Open **Lab manual** beside the experiment selector for step-by-step instructions, reference outputs and troubleshooting. All reported values are simulations.

Quick starts: [RF array](https://hairuohuang.github.io/Virtual-AtomBench/#array) · [Rearrangement](https://hairuohuang.github.io/Virtual-AtomBench/#moves) · [Ramsey](https://hairuohuang.github.io/Virtual-AtomBench/#ramsey) · [Spin echo](https://hairuohuang.github.io/Virtual-AtomBench/#echo)

### 1. Align two irises

Use **Top** and drag M1, M2, I1 or I2 by the mount or label. ΔX follows the table length and ΔZ the depth. Use the coordinate inputs for 0.01 mm adjustments. The lock prevents accidental edits to the selected mount; the adjacent reset arrow zeros its offsets. Presets and full resets replace the layout. Try moving I1 from ΔZ = 0 to 5 mm and then 30 mm: the housing first blocks the light and then clears the beam. Return it to zero before alignment. Travel is bounded; other equipment is not freely placeable.

In **Optics**, set both **Yaw** and **Pitch** on mirror M2 to 0 mrad. The estimated power before the objective should rise from about 1.98 to 2.38 mW. Sweep M2 yaw around zero and export the transmission curve as CSV. Select **Beam → Power meter** to intercept the beam before it reaches the atoms.

### 2. Split the beam

Select **Polarization** under Experiments. With the half-wave plate at 22.5°, the monitor receives half of the 2.4 mW input. At 45° the monitor receives all of it. The iris markers still show the geometric axis even when the transmitted beam is dark.

### 3. Release and recapture

In **Tweezer**, start with the independent reference settings. Change the release time and compare two temperatures at the same random seed. To couple this experiment to the optics, select **Beam → Objective** and enable **Use transmitted power from the optical bench**. The simulation stops outside its harmonic approximation.

### 4. Observe Rydberg blockade

In **Atom pair**, set Ω / 2π to 1 MHz, Δ / 2π to zero, V / h to zero and pulse duration to 0.5 µs. Both atoms reach the excited state. Now increase V / h to 10 MHz and compare the double-excitation curves. This idealized two-atom model is independent of the tweezer and camera.

### 5. Classify fluorescence

Restore defaults. In **Imaging**, capture 50 shots and select **Analyze last batch**. Adjust the threshold to compare false positives and missed atoms across 800 simulated site readings. Repeat with a 10 ms delay: exposure now misses the light pulse. Occupancy labels are simulation ground truth, not measured data.

### 6. Drive a crossed deflector

In **RF array**, select **Insert RF stage**. Change the number of X and Y tones or the frequency spacing. Select a focal spot and compare its power with the total. Switch RF off, then capture a new image. The upstream power meter can still read light while the first diffracted order is dark. Bypassing the stage restores the independent 4 × 4 imaging example. The RF response and loading estimates are illustrative, not hardware settings.

### 7. Measure a short pulse

Open **Scope** in the inserted RF stage. Compare a 400 ns gate with a 10 ns gate. Lower the PD bandwidth and compare the receiver peak with the optical peak. This is a separate virtual test, not the polarization monitor or a camera trigger.

### 8. Couple array geometry to two atoms

Use a square 2 × 2 RF array and select site #1. In **Atom pair**, enable **Use RF array geometry**. Switch the partner from #2 to #4. The diagonal interaction is one eighth of the adjacent interaction in this inverse-sixth-power model. The [70S reference point](https://arxiv.org/pdf/1707.04344#page=3) is 24 MHz at 5.74 µm. Both sites are assumed occupied; other atoms are ignored.

### 9. Rearrange an imperfect array

Restore defaults. Insert the RF stage, set four tones per axis and a loading temperature of 5 µK. Capture an image with seed 42, then select **Rearrange**. Click sites in the initial readout to change the target. The plan uses only detected signals. The final column shows a new noisy readout after simulated moves with a separate ideal moving tweezer. Compare the measured result with the simulated truth.

### 10. Move the focus

In **RF array**, insert the stage and open **Relay**. Change the gap error by 1500 µm. Compare the waist at the actual focus with the radius at the nominal focal plane. The ABCD model assumes thin lenses and a paraxial Gaussian beam; aperture clipping reduces power without reshaping the wavefront.

### 11. Separate atom supply from trap power

In **MOT**, couple preparation to the RF array and insert the RF stage. Close the source shutter and take another image. Light is still delivered to the traps, but no atoms are loaded. Compare the loading curve with survival during a separate hold. The source and collision parameters come from different references; the transfer model is illustrative.

### 12. Run a pulse sequence and read out the pair

With an illuminated RF array and **Use RF array geometry** enabled, open **Pulse sequence**. Choose Rabi, Ramsey or Spin echo. Run repeated shots and compare simulated double excitation given initial double occupancy against bright pairs turning dark. The denominators differ. Vary common detuning noise or include trap-off thermal motion. A dark site does not necessarily mean Rydberg excitation.

### 13. Adjust a mirror and measure repeatability

Open **Alignment** and insert the meter. Turn the yaw and pitch controls, then collect 100 samples. Compare the effect of independent angular jitter and fixed gain bias. The large static reading excludes the batch perturbations. Retract the meter before using the downstream traps.

## Scope

Virtual AtomBench supports teaching, parameter studies and exploratory modeling. **References** identifies published values and device specifications. The laboratory also uses illustrative settings and simplifying assumptions.

**What is connected:** In the custom optical table, the array model passes site positions, powers and loading probabilities to the circuit compiler. A displayed loading shot is one random sample, not the compiler's input.

**What is independent:** The paper-based gate and processor studies use separate models. Comparing their trends with a paper is not a reproduction of its measured fidelity. The full system has not been calibrated or validated against a single physical processor. It is not a digital twin or a hardware control system.

For the 3D view, use a modern browser with WebGL 2. For offline use, keep `index.html`, `manual.html` and `manual.pdf` together. The public distribution contains the browser demo and its bundled third-party notices. Research tools and experimental data are not included.

© HairuoHuang. All rights reserved for original project materials. Third-party components retain their respective licenses.

You are welcome to try the public demo and share its URL. Please credit HairuoHuang and link to Virtual AtomBench when presenting the project. For permission to redistribute, adapt or commercially reuse original project materials, contact the author. This notice does not limit rights granted by applicable law, GitHub's terms or third-party licenses.
