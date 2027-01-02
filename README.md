# Virtual AtomBench

Created by [HairuoHuang](https://github.com/HairuoHuang) · [Watch the English video tour](https://hairuohuang.github.io/Virtual-AtomBench/tour.mp4)

**A physics-based virtual laboratory for learning and exploring neutral-atom quantum computing.**

[Launch the laboratory](https://hairuohuang.github.io/Virtual-AtomBench/) · [Experiment manual](https://hairuohuang.github.io/Virtual-AtomBench/manual.html) · [Download PDF](https://hairuohuang.github.io/Virtual-AtomBench/manual.pdf)

Run a Bell experiment on the [⁸⁷Rb reference machine](https://hairuohuang.github.io/Virtual-AtomBench/#machine), inspect the [instruments](https://hairuohuang.github.io/Virtual-AtomBench/#metrology), or follow the light on the Standard Bench. Virtual AtomBench runs in your browser without an account or installation.

[![⁸⁷Rb reference machine with a simulated Bell trial, assembly frames and final fluorescence readout](machine.png)](https://hairuohuang.github.io/Virtual-AtomBench/#machine)

## First run: from loading to readout

1. Open the [reference machine](https://hairuohuang.github.io/Virtual-AtomBench/#machine). Choose **Bell**, 32 shots and seed 42. **Step** advances the batch one stage at a time. Each shot starts with fresh loading. Compare the first image with the verification image after rearrangement in **Register**.
2. In **Pulses**, follow the pair from storage to the gate zone and back. A spatial light modulator (SLM) forms the static traps. Acousto-optic modulators (AOMs) set branch powers; crossed deflectors (AODs) steer the moving tweezers. Raman pulses rotate individual qubits. The 420 nm and 1013 nm beams drive the Rydberg CZ.
3. In **Results**, compare the ideal distribution with the camera readings. Expect mostly `00` and `11`. A completed batch accounts for every attempt: rejected preparations + losses after verification + camera readings = shots. The simulation labels losses separately. A real image alone cannot distinguish loss from a dark qubit. Choose **Export batch** to keep a JSON record.
4. Change **Gate separation** from 2 to 4 µm, leaving the storage pitch unchanged. Select **Run batch**. In this model, the interaction drops by a factor of 64. Does the same pulse still produce the same Bell state? Compare double excitation and fidelity, not just the bit counts. [Step-by-step guide](https://hairuohuang.github.io/Virtual-AtomBench/manual.html#machine).

The machine accepts 2–4 qubits and a [restricted OpenQASM 2.0 program](https://hairuohuang.github.io/Virtual-AtomBench/manual.html#circuit). Transport and open-system CZ dynamics now affect each run, including Bell scans. Simulated state fidelity, coherence and the entanglement witness assume a verified register and retain subsequent losses. Initialization and spectator removal are idealized. A histogram in one basis cannot certify entanglement.

**Follow the optics.** Open **Power budget** to compare the static and mobile branches. Both AOM inputs are tilted to align the +1 order at 80 MHz (assumed sound speed 4,200 m/s). The X and Y AODs have a 4f relay with two 50 mm lenses. The view shows their nominal axes, not individual Bragg angles or higher orders. PBS2 combines both branches before a shared 200 mm lens. The beam expansion factors are 5 × 200/375 and 200/75, respectively. A dichroic combines 795 nm Raman light with 420 nm light; 1013 nm enters from the opposite direction. The camera collects fluorescence through the shared objective and a dichroic.

**Model assumptions.** By default the SLM divides power uniformly across a square grid. Its 58% efficiency, the 50% peak AOD-pair efficiency and 90% relay transmission are model settings, not measured performance. Loading uses a phenomenological curve capped at 75% per site before MOT supply and vacuum losses. Each batch repeats exactly at a fixed seed. The first two stage counters refer to the selected trial; verification and readout totals refer to the whole batch. After rearrangement the display favors a verified trial with movement. Use **Trial** to inspect others.

**Try a small algorithm.** Select **Grover · 11**. A CZ oracle marks the two-bit word 11, then a diffusion step amplifies it. In **Pulses**, each OUT or BACK segment moves one atom with one XY tone pair. The first atom waits in a static trap. A 1.6 µm clearance rule avoids occupied sites. In **Loss budget**, compare the temperatures at the two gates. Heating from the first round trip can affect the second.

## Instruments: test the hardware behind a Bell run

Start with Bell. Select **Instruments** on the reference machine or [open the instrument workspace](https://hairuohuang.github.io/Virtual-AtomBench/#metrology). Shorten **Handoff** from 24 to 8 µs while holding seed, speed and power fixed. Inspect the draft, then **Apply to machine** and run the batch again. The nonideal example also uses 8 µs but changes several other controls. [Worked example](https://hairuohuang.github.io/Virtual-AtomBench/manual.html#budget).

| Tab | Try this | Read the result |
| --- | --- | --- |
| Hardware | Enable **Use supplied waist** and change **Waist input**. | The machine recomputes the local depths. Imported static traps keep their own waist. |
| Timing | Give 1013 nm a 40 ns lead and lag around 420 nm, then set **IR skew** to 60 ns. | The infrared beam starts 20 ns too late. Restore zero skew, change AWG phase depth and inspect the controller CSV. |
| Motion | Inspect the first outward transfer, including any turns, waits and recapture after the traps switch off for CZ. | Compare capture and heating. Precooling acts once after verification and before state preparation. |
| Open CZ | Inspect the first CZ. Compare the Doppler widths of the two atoms after transport with the initial thermal widths. | Clear **Use post-transfer Doppler width** to change the broadening input, not the transport survival. |
| [Loss budget](https://hairuohuang.github.io/Virtual-AtomBench/#budget) | Follow the register from verification through transport and CZ to readout. | Predicted losses are per verified register. Conditional fidelity divides state fidelity by the surviving logical weight. |
| Calibration | Scan synthetic reference frames and Raman pulse durations. | Check classification on separate frames and the fit on 12 held-out durations. **Use fit** copies accepted settings to the draft. |
| Validation | Compare six published quantities with fixed predictions. | Residual = predicted minus reported. The CSV keeps the earlier baselines. |

**What travels between stages?** Rearrangement samples survival before verification. Only verified registers enter the circuit. The model uses the mean energy at each accepted site to estimate a temperature. It passes energy-equivalent temperatures between transfers, discarding detailed phase-space distributions and classical motion correlations. Each CZ acts on the register density matrix, including coherences. Logical return, residual Rydberg population and loss sum to one for a normalized input. Return can include wrong answers. Do not multiply the displayed single-gate fidelity into the batch again.

**When do gas collisions count?** Pumping continues after the hold. Before verification the machine samples losses at individual sites. From verification to the start of the last image, it estimates register survival for each accepted trial using its gas exposure and the static trap depths, then averages the probabilities. The budget lists vacuum loss separately. It stops evaluating collisions when the final exposure starts.

**Bring your own array.** First illuminate the [Standard Bench RF array](https://hairuohuang.github.io/Virtual-AtomBench/#array) or connect one active array in [Designer](https://hairuohuang.github.io/Virtual-AtomBench/#design). Stay in the same tab. In Hardware, choose **Array input** and check site positions, powers and depths. **Designer / linked room** recognizes linked zones and also supplies their CZ drive. The snapshot replaces the static array, not the moving tweezers, MOT, vacuum or camera. The machine computes loading once. Reopen the machine to refresh the snapshot after changing the source.

**Which specifications apply?** The strict RF check uses the [AA DTSXY-400-850](https://aaoptoelectronic.com/dtsxy-400-850/) nominal response of 1 µs/mm of beam diameter at the modeled deflector. Its listed wavelength is 851 ± 1 nm. The [Hamamatsu ORCA-Quest C15550-20UP, p. 25](https://www.hamamatsu.com/content/dam/hamamatsu-photonics/sites/documents/99_SALES_LIBRARY/sys/SCAS0154E_C15550-20UP_tec.pdf#page=25) lists a typical full well of 7,000 electrons and read noise of 0.43 or 0.27 electrons rms. The optional frame-time floor uses 120 or 5 fps at full resolution over CoaXPress. These are not measured timings for the simulated crop. A zero handoff time means abrupt switching, not perfect transfer.

**What if the register is empty?** The 4 × 4 Standard Bench pattern spreads 0.73 mW over 16 traps. At 12 µK this example can fail to assemble even a pair. Try two RF tones per axis on the Standard Bench, then select its array in Hardware and set the reference machine to 5 µK. Check both the verification rate and the fraction that return.

**Where does the model disagree?** The comparisons are retrospective, not a calibration of the whole machine.

- **852 nm trap.** [Chin et al.](https://arxiv.org/pdf/1611.08048#page=1) measured 13.8(1) kHz axially. Inferring a circular waist from the two radial frequencies gives 17.53 kHz (+27.06%). Using the [reported 1.4 µm trap waist](https://arxiv.org/pdf/1611.08048#page=4) at the same depth gives 14.35 kHz (+4.00%). It is unclear whether that waist was measured independently. The circular well still predicts 104.78 kHz along both radial axes, versus 107 and 124 kHz.
- **Hydrogen.** [Shen et al.](https://arxiv.org/pdf/2209.02900#page=9) inferred a total collision coefficient of 3.8(2) × 10⁻¹⁵ m³/s. Replacing the [semiclassical estimate](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=935360#page=35) of 4.9 with the [independent quantum calculation](https://doi.org/10.1063/5.0124062) of 3.9 changes the difference from +28.95% to +2.63%. The standard hold uses this shallow-trap limit at 300 K. Only the reference machine subtracts glancing collisions, limiting the correction to its value at 1 mK. The total-rate check does not test this correction.
- **Rydberg pairs.** Check [collective enhancement](https://arxiv.org/pdf/0810.2960#page=4) and [62D interactions](https://arxiv.org/pdf/1302.4262#page=3). The two 62D points share a distance systematic. The distance sensitivity band is not an independent statistical error on each point.

## Bell verification: the same counts, three different states

[![Bell verification: an independently sampled parity scan with error bars and camera counts](bell.png)](https://hairuohuang.github.io/Virtual-AtomBench/#bell)

Open [Bell verification](https://hairuohuang.github.io/Virtual-AtomBench/#bell) for an automatic Φ+ scan, or select **Bell verification** on the reference machine and press **Run scan**. Keep **32 shots per setting**, **seed 42** and **16 phase points**. Export CSV or JSON, change **Source** from Φ+ to Φ− and select **Run scan**. Repeat with the 50:50 mixture of 00 and 11. Under **Compare scans at matching settings**, compare their ZZ distributions. Which measurements separate the states?

| Ideal source | XX | YY | ZZ | Parity after a shared π/2 pulse |
| --- | ---: | ---: | ---: | --- |
| Φ+ | +1 | −1 | +1 | −cos(2φ) |
| Φ− | −1 | +1 | +1 | +cos(2φ) |
| 50:50 mixture | 0 | 0 | +1 | 0 |

1. **Pauli bases.** For each basis, subtract the fraction of different bits from the fraction of equal bits. The Bell states have opposite correlations in XX and YY. The mixture has neither correlation in the ideal limit.
2. **Parity oscillation.** Compare phase as well as amplitude. The two ideal Bell fringes differ by π. When the fitted amplitude is smaller than its estimated uncertainty, the phase is uninformative. See [Zhang et al. (2010), Fig. 4](https://doi.org/10.1103/PhysRevA.82.030306) for an experimental example.
3. **Tomography.** Find row 00, column 11 of the density matrix. Ideally its real part is +½, −½ or 0, respectively. The reconstruction uses nine Pauli bases and projects the noisy estimate onto the set of physical states. See [Guţă et al. (2020), §4.1.3](https://doi.org/10.1088/1751-8121/ab8111) for the measurement method.

A default scan makes 800 attempts across 25 settings. Each setting uses fresh preparations and only its successful camera readings for the estimates. The scan reports rejected preparations and later losses separately. It does not correct preparation, analysis pulse or readout errors. Try **Current circuit** with a two-qubit program of your own. [How to interpret the witness and tomography](https://hairuohuang.github.io/Virtual-AtomBench/manual.html#bell).

## Compare experiments

In the [experiment atlas](https://hairuohuang.github.io/Virtual-AtomBench/#atlas), filter by **Assembly** and compare [Endres et al.](https://doi.org/10.1126/science.aah3752) with [Barredo et al.](https://doi.org/10.1126/science.aah3778). Both use images to rearrange atoms. One compresses a line of traps by sweeping RF tones; the other uses a moving tweezer over a static array. The reference machine uses the second approach. Search by instrument or DOI, filter by isotope or design role, then **Download filtered CSV**.

The gate model draws on [Evered et al. (2023)](https://doi.org/10.1038/s41586-023-06481-y) and the separate gate zone on [Bluvstein et al. (2024)](https://doi.org/10.1038/s41586-023-06927-3). The atlas reports results from each paper under its own experimental conditions. The simulator combines selected ideas; it does not reproduce a specific laboratory or predict the performance of its hardware.

[![Virtual AtomBench: optical table with mirrors, polarization optics, irises and a vacuum cell](bench.png)](https://hairuohuang.github.io/Virtual-AtomBench/)

## Experiments

**Fiber bend loss** · In the 3D room, expand Fiber bend loss, reduce the corner setback and compare the minimum radius and loss on each routed cord. Toggle the loss model to isolate its effect. A and B show launched power; the next receiver takes the attenuated power. The 420 nm and 1013 nm transmissions scale the two-photon coupling. A missing excitation route disables the linked CZ drive. The standalone gate study is independent.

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

In **Optics**, use **Beam** to toggle the overlay without changing power. Filter the trap, monitor, MOT or imaging path. The cyan arrows trace the fluorescence collection path, not signal brightness. Choose **M2** for a close-up and click the mirror mount to open Alignment. The appearance is illustrative, not a vendor CAD replica.

**New to the bench?** [Follow the beam from the laser to your first image](https://hairuohuang.github.io/Virtual-AtomBench/manual.html#walkthrough). The guided run explains why PM, AOM and AOD start outside the beam and how to check each stage. Then try [Rearrangement](https://hairuohuang.github.io/Virtual-AtomBench/#moves) to compare four center targets before and after two moves.

The current demo includes 11 presets and 13 guided experiments. Open **Lab manual** beside the experiment selector for step-by-step instructions, reference outputs and troubleshooting. Trial readings are simulated. Validation and the atlas identify published comparison values separately.

Quick starts: [RF array](https://hairuohuang.github.io/Virtual-AtomBench/#array) · [Rearrangement](https://hairuohuang.github.io/Virtual-AtomBench/#moves) · [Ramsey](https://hairuohuang.github.io/Virtual-AtomBench/#ramsey) · [Spin echo](https://hairuohuang.github.io/Virtual-AtomBench/#echo)

### 1. Align two irises

Use **Top** and drag M1, M2, I1 or I2 by the mount or label. ΔX follows the table length and ΔZ the depth. Use the coordinate inputs for 0.01 mm adjustments. The lock prevents accidental edits to the selected mount; the adjacent reset arrow zeros its offsets. Presets and full resets replace the layout. Try moving I1 from ΔZ = 0 to 5 mm and then 30 mm: the housing first blocks the light and then clears the beam. Return it to zero before alignment. Travel is bounded; other equipment is not freely placeable.

In **Optics**, set both **Yaw** and **Pitch** on mirror M2 to 0 mrad. With the default beam, power accepted by the objective should rise from about 1.98 to 2.38 mW. The alignment lesson requires light through both irises and a maximum error of **0.05 mm**. It checks both iris centers and the incident beam's straight-line projection against the fixed axis at I1 and the objective. Moving both irises to follow a displaced beam or clearing the housings does not count. A wider beam can be centered despite lower transmission.

Sweep M2 yaw around zero and export the transmission curve as CSV. The readout and sweep follow the selected port: the inserted power meter (PM), the AOM entrance with the RF stage inserted, or the objective pupil in bypass. Inserting PM intercepts the beam; the other two readings are estimates, not simultaneous meter measurements.

**Standard Bench model.** The monitor branch starts at the PBS splitting plane. The model projects finite apertures onto a common Gaussian beam: PM (9.5 mm diameter), AOM (illustrative 6 mm radius), AOD (7.5 mm square), relay lenses, dichroic and objective pupil, as applicable. L1 is 20 mm beyond the AOD exit reference. Steering changes where the focus or array lands. This first-order model estimates clipping loss, not diffraction from aperture edges.

### 2. Split the beam

Select **Polarization** under Experiments. With the half-wave plate at 22.5°, the monitor receives half of the 2.4 mW input. At 45° the monitor receives all of it. The iris markers still show the geometric axis even when the transmitted beam is dark.

### 3. Release and recapture

In **Tweezer**, start with the independent reference settings. Change the release time and compare two temperatures at the same random seed. To follow the bench, select **Beam → Objective** and enable optical coupling. Both power and waist now come from the selected RF spot or the single direct focus. In bypass, the waist is λf/(πw), about 2.63 µm for an incident radius w = 0.32 mm, λ = 852 nm and f = 3.1 mm. The simulation stops outside its harmonic approximation.

### 4. Observe Rydberg blockade

In **Atom pair**, set Ω / 2π to 1 MHz, Δ / 2π to zero, V / h to zero and pulse duration to 0.5 µs. Both atoms reach the excited state. Now increase V / h to 10 MHz and compare the double-excitation curves. This idealized two-atom model is independent of the tweezer and camera.

### 5. Classify fluorescence

Restore defaults. In **Imaging**, capture 50 shots and select **Analyze last batch**. With all sites in view, a single focus gives 50 readings, a 2 × 2 RF array gives 200 and a 4 × 4 array gives 800. The software flags incomplete 7 × 7 pixel regions and excludes them from classification rather than counting them as dark. Adjust the threshold to compare false positives and misses. Repeat with a 10 ms delay: exposure now misses the light pulse.

**What the camera sees.** The model collects 780.24 nm fluorescence through the objective and dichroic. A 96 × 96 crop covers 43.2 µm per side (4.6 µm pixels, 10.22× magnification). The effective NA of 0.65 gives a Gaussian approximation to the diffraction core with 0.617 µm full width at half maximum. The model integrates over pixels and adds shot and read noise. With the assumed scattering rate and detection losses, one occupied site gives about 600 signal electrons in 5 ms before cropping and noise. This is a simulation, not a calibrated photon budget.

### 6. Drive a crossed deflector

In **RF array**, select **Insert RF stage**. Change the number of X and Y tones or the frequency spacing. Select a focal spot and compare its power with the total. Switch RF off, then capture a new image. Light can reach the AOM while the first diffracted order is dark. Bypassing the stage instead sends one infrared beam through the dichroic to the objective, producing one focus. The RF response and loading estimates are illustrative, not hardware settings.

**Try steering with the carrier.** Align M2 first. In the default 2 × 2 RF array at 30 dBm, change Carrier from 80 to 85 MHz. Site #1 moves from x ≈ −3.01 to −1.85 µm and total power falls from 0.937 to 0.468 mW. At 75 MHz, x ≈ −4.17 µm. The AOM +1 order is aligned at 80 MHz; a ±5 MHz change adds about ±1.014 mrad before the 4f relay (assumed acoustic speed 4,200 m/s). Side paths to beam dumps are schematic, not actual angles. The AOD's unselected light need not all be zero order. Its 50% central two-axis efficiency is a model setting, not a guaranteed result.

### 7. Measure a short pulse

Open **Scope** in the inserted RF stage. Compare a 400 ns gate with a 10 ns gate. Lower the PD bandwidth and compare the receiver peak with the optical peak. This separate receiver samples the AOM +1 order, not the polarization monitor. It does not trigger the camera. A carrier sweep CSV records the command, relative AOM angle and selected spot coordinates at each point.

### 8. Couple array geometry to two atoms

Use a square 2 × 2 RF array and select site #1. In **Atom pair**, enable **Use RF array geometry**. Switch the partner from #2 to #4. The diagonal interaction is one eighth of the adjacent interaction in this inverse-sixth-power model. The [70S reference point](https://arxiv.org/pdf/1707.04344#page=3) is 24 MHz at 5.74 µm. Both sites are assumed occupied; other atoms are ignored.

### 9. Rearrange an imperfect array

Restore defaults. Insert the RF stage, set four tones per axis and a loading temperature of 5 µK. Capture an image with seed 42, then select **Rearrange**. Click sites in the initial readout to change the target. The plan uses only detected signals. The final column shows a new noisy readout after simulated moves with a separate ideal moving tweezer. Compare the measured result with the simulated truth.

### 10. Move the focus

In **RF array**, insert the stage and open **Relay**. Change the gap error by 1500 µm. Compare the waist at the actual focus with the radius at the nominal focal plane. The ABCD model assumes thin lenses and a paraxial Gaussian beam; aperture clipping reduces power without reshaping the wavefront.

### 11. Separate atom supply from trap power

In **MOT**, select **Beam** to see the three retroreflected beam pairs. Alternatively choose **Optics → MOT · D2 / D1 → Cell**. Cooling and repump light share each axis. Each switch controls its color on all three axes.

Turn on **Couple to tweezer loading**. With both colors on and the source shutter open, capture an image. Switch off **Repump** and capture again. Trap light remains, but fresh loading stops in both direct and RF modes. Switching off **Cooling** or closing the shutter has the same effect. With coupling off, these controls do not affect trap occupancy. The model uses a loading curve and a separate hold survival estimate; it does not solve cooling dynamics.

The ⁸⁷Rb transitions follow [Samoylenko et al., p. 2](https://arxiv.org/pdf/2001.02979#page=2): D2 cooling at −24 MHz and resonant D1 repumping. The Standard Bench uses three orthogonal axes, an AOD array and a simulated CMOS detector. In the paper two axes were about 20° apart, an SLM formed the traps and a single-photon counting module detected fluorescence.

### 12. Run a pulse sequence and read out the pair

With **Use RF array geometry** enabled, choose two illuminated sites and open **Pulse sequence**. Both readout regions must fit on the sensor to run. Choose Rabi, Ramsey or Spin echo. Compare simulated double excitation given initial double occupancy against bright pairs turning dark. The denominators differ. Vary common detuning noise or include trap-off thermal motion. A dark site does not necessarily mean Rydberg excitation.

### 13. Adjust a mirror and measure repeatability

Open **Alignment** and insert the meter. Collect 100 samples. Set angle and power jitter to zero, then change gain bias. Both the static reading and batch now shift together. Jitter affects only the samples. The CSV separates commanded values from sampled values and leaves out-of-range readings blank. Retract the meter before using the downstream traps.

## Scope

Virtual AtomBench supports teaching, parameter studies and exploratory modeling. Open **References** for the parameter comparison above the source list. Check which values come from papers or device specifications and which are assumptions.

**What is connected:** Load the [array preset](https://hairuohuang.github.io/Virtual-AtomBench/#array), open **Circuit lab** and choose **Live optical bench** instead of the example array. Compile Bell, change the 852 nm input power on the bench and compile again. Compare the site mapping and joint loading probability. The exported JSON includes the live setup, power budget and sites in `plan.optics`. The compiler uses modeled loading probabilities, not one camera shot.

**Circuit lab versus the reference machine:** Circuit lab shots assume successful loading. The modeled probability of loading all required sites and returning to the computational space is the product of joint loading and conditional return probability. It is not gate fidelity: a wrong computational result also counts as a return. Circuit lab readout is independent of the camera. The reference machine instead simulates preparation, verification and camera readout for the batch, with its own settings.

**What is independent:** The paper-based gate and processor studies use separate models. Comparing their trends with a paper is not a reproduction of its measured fidelity. The full system has not been calibrated or validated against a single physical processor. It is not a digital twin or a hardware control system.

For the 3D view, use a modern browser with WebGL 2. For offline use, keep `index.html`, `manual.html` and `manual.pdf` together. The public distribution contains the browser demo, selected published reference values and bundled third-party notices. It excludes private research tools and unpublished experimental records.

© HairuoHuang. All rights reserved for original project materials. Third-party components retain their respective licenses.

You are welcome to try the public demo and share its URL. Please credit HairuoHuang and link to Virtual AtomBench when presenting the project. For permission to redistribute, adapt or commercially reuse original project materials, contact the author. This notice does not limit rights granted by applicable law, GitHub's terms or third-party licenses.
