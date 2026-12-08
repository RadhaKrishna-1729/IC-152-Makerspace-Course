<div align="center">

# 🛠️ IC-152: Makerspace · Project Portfolio

**Hands-on engineering projects from the IC-152 Makerspace course at IIT Indore (Spring 2026)**

CAD · 3D printing · laser cutting · embedded control · analog electronics · aerodynamics · manufacturing

![Institute](https://img.shields.io/badge/IIT-Indore-blue)
![Course](https://img.shields.io/badge/course-IC--152%20Makerspace-orange)
![Team](https://img.shields.io/badge/team-Batch%20B1%20%C2%B7%20Group%205-green)
![Projects](https://img.shields.io/badge/projects-5-lightgrey)

<img src="01-cycloidal-gearbox/images/cad_assembly.jpg" height="190" alt="Cycloidal gearbox"/>
<img src="02-line-follower-robot/images/robot_side.jpg" height="190" alt="Line follower robot"/>
<img src="04-glider/images/glider_angle.jpg" height="190" alt="Glider"/>
<img src="03-rc-filter-characterization/images/bandpass_response.jpg" height="190" alt="Band-pass response"/>

</div>

---

## At a glance

| # | Project | Discipline | Highlight | Report |
|---|---|---|---|---|
| 1 | [**Cycloidal Gearbox**](#1-cycloidal-gearbox) | Mechanical · CAD · 3D printing | 🏆 **The only working cycloidal gearbox of all groups**, and it worked on the first print | [PDF](01-cycloidal-gearbox/Cycloidal_Gearbox_Report.pdf) |
| 2 | [**Line Follower Robot**](#2-line-follower-robot) | Robotics · embedded · CAD | 6-sensor weighted error, proportional steering, pivot turns and lost-line search | [PDF](02-line-follower-robot/Line_Follower_Report.pdf) |
| 3 | [**RC Filter Characterization**](#3-rc-filter-characterization) | Analog electronics | Low-, high- and band-pass filters, with measured cutoffs matching theory | [PDF](03-rc-filter-characterization/RC_Filter_Report.pdf) |
| 4 | [**Glider**](#4-glider) | Aerodynamics · fabrication | Built for **Rs 40** (budget Rs 100); stable flight after 3 design iterations | [PDF](04-glider/Glider_Report.pdf) |
| 5 | [**Makerspace Apron**](#5-makerspace-apron) | Manufacturing · textiles | Drafted from body measurements and stitched from raw fabric | [PDF](05-makerspace-apron/Apron_Report.pdf) |

---

## 1. Cycloidal Gearbox

> **Mechanical project** · Fusion 360 CAD → tolerance tuning → FDM 3D printing → assembly · [Full report](01-cycloidal-gearbox/Cycloidal_Gearbox_Report.pdf)

A **cycloidal drive** reduces speed with a lobed disc that *rolls* inside a ring of fixed pins, instead of sliding gear teeth. Many lobes are in contact at once, which gives **very low backlash, high single-stage reduction and good shock-load tolerance**. That's why cycloidal drives are used in robot joints and CNC rotary tables.

**Design**
- **Reduction ratio:** with *L* lobes and *P = L + 1* pins, the ratio is simply **L : 1**.
- **Disc profile:** generated from the parametric cycloid equations, using pin-circle radius, pin radius, number of lobes and the eccentricity of the input cam.
- **Output carrier:** the holes in the disc are sized as **D<sub>hole</sub> = D<sub>pin</sub> + 2 × eccentricity**, so the carrier pins can orbit freely without jamming.
- **Built in 8 steps:** each component sketched and extruded, then joints and linked motion were added to **simulate the whole mechanism in CAD** before printing ([motion video](https://drive.google.com/file/d/14M1L2wWE4DkwGy-hOzTSxapfeiwVfENQ/view?usp=sharing)).

<p align="center">
  <img src="01-cycloidal-gearbox/images/profile_equations.jpg" width="48%" alt="Cycloid profile equations"/>
  <img src="01-cycloidal-gearbox/images/disc_profile_sketch.jpg" width="40%" alt="Cycloidal disc sketch"/>
</p>
<p align="center">
  <img src="01-cycloidal-gearbox/images/cad_with_motion.jpg" width="55%" alt="Full CAD assembly with input handle"/>
  <img src="01-cycloidal-gearbox/images/cad_assembly.jpg" width="33%" alt="Assembled gearbox (CAD)"/>
</p>

**Result:** after careful work on print clearances, the gearbox **ran smoothly on the very first print**. It was **the only fully working cycloidal gearbox among all groups**.

**Key lesson:** tolerances matter more than anything else. An error of even **0.1 mm** made the disc bind, so the clearances were tuned and checked with digital calipers.

---

## 2. Line Follower Robot

> **Robotics project** · laser-cut chassis · 3D-printed wheels and body · Arduino control · [Full report](02-line-follower-robot/Line_Follower_Report.pdf) · [Videos](https://drive.google.com/drive/folders/1qp_fYpiqnMgcSKkGgOwJ5B-TfvbONGkC?usp=sharing)

<p align="center">
  <img src="02-line-follower-robot/images/robot_side.jpg" height="300" alt="Robot"/>
  <img src="02-line-follower-robot/images/robot_top.jpg" height="300" alt="Robot on track"/>
</p>

**Hardware**

| Part | Component |
|---|---|
| Controller | Arduino UNO R4 |
| Line sensing | SmartElex RLS-06 analog/digital line-sensor array (6 channels) |
| Motor driver | DRV8833 dual H-bridge |
| Drive | 2 × BO DC motors, 3D-printed wheels, caster wheel |
| Extra sensors | Ultrasonic distance sensor, TCS34725 colour sensor |
| Power | Li-ion cells, TP4056 charger, voltage regulator, switch |
| Body | Chassis designed in Autodesk Fusion and **CNC laser-cut**; wheels, walls and top cover **3D-printed** (with our own Batman-logo spoiler 🦇) |

<p align="center">
  <img src="02-line-follower-robot/images/chassis_cad.jpg" height="220" alt="Chassis CAD"/>
  <img src="02-line-follower-robot/images/wheel_cad.jpg" height="220" alt="Wheel CAD"/>
  <img src="02-line-follower-robot/images/top_cover_cad.jpg" height="220" alt="Top cover CAD"/>
  <img src="02-line-follower-robot/images/circuit.jpg" height="220" alt="Wiring"/>
</p>

**Control algorithm**
1. **Weighted line error:** each of the 6 sensors has a weight from −2.5 (far left) to +2.5 (far right). The error is the average weight of the sensors that see the line.
2. **Proportional steering:** motor offset = `Kp × error` with **Kp = 80**. Base speed drops as the error grows, so the robot slows into curves.
3. **Sharp-turn pivot:** if |error| > 1.2 (line only on the outermost sensors), the robot pivots in place with one wheel forward and one reversed.
4. **Lost-line search:** it remembers the last direction the line went and spins that way to find it again.
5. **Live tuning:** Kp and the speeds can be changed over the serial monitor without re-flashing.

**Challenges:** sensor calibration across lighting conditions, track width and curve variation, mechanical alignment of sensors and motors, and tuning the controller.

---

## 3. RC Filter Characterization

> **Electrical project** · oscilloscope, function generator, multimeter, DC supply · [Full report](03-rc-filter-characterization/RC_Filter_Report.pdf)

We designed first-order passive **low-pass, high-pass and band-pass** RC filters, swept them with a function generator, and measured gain (V<sub>out</sub>/V<sub>in</sub>) on an oscilloscope to compare the measured cutoff with theory:

$$f_c = \frac{1}{2\pi RC}$$

| Filter | R | C | Theoretical f<sub>c</sub> |
|---|---|---|---|
| Low-pass | 1200 Ω | 1 µF | 132.7 Hz |
| Low-pass | 1500 Ω | 1 µF | 106.1 Hz |
| Low-pass | 900 Ω | 1 µF | 176.9 Hz |
| High-pass | 1200 Ω | 1 µF | 132.7 Hz |
| High-pass | 600 Ω | 2 µF | 132.7 Hz |
| High-pass | 1500 Ω | 1 µF | 106.1 Hz |
| Band-pass | 1500 Ω / 800 Ω | 2.5 µF / 2 µF | 42.5 Hz – 99.5 Hz |
| Band-pass | 1700 Ω / 600 Ω | 2.5 µF / 2 µF | 37.5 Hz – 132.6 Hz |
| Band-pass | 1900 Ω / 600 Ω | 2.5 µF / 2 µF | 33.5 Hz – 132.6 Hz |

<p align="center">
  <img src="03-rc-filter-characterization/images/bandpass_response.jpg" width="60%" alt="Measured band-pass response"/>
</p>
<p align="center"><i>Measured band-pass response (33.5–132.6 Hz design), with the −3 dB (0.707 × peak) threshold.</i></p>

<details>
<summary><b>Low-pass, high-pass and band-pass measurement pages</b></summary>
<p align="center">
  <img src="03-rc-filter-characterization/images/lowpass_page.jpg" width="32%"/>
  <img src="03-rc-filter-characterization/images/highpass_page.jpg" width="32%"/>
  <img src="03-rc-filter-characterization/images/bandpass_page.jpg" width="32%"/>
</p>
</details>

**Result:** the measured frequency responses agreed closely with the calculated cutoffs. The small deviations come from component tolerances, noise and measurement error.

---

## 4. Glider

> **Design & fabrication project** · [Full report](04-glider/Glider_Report.pdf)

<p align="center">
  <img src="04-glider/images/glider_angle.jpg" width="32%" alt="Glider"/>
  <img src="04-glider/images/glider_top.jpg" width="32%" alt="Glider top view"/>
  <img src="04-glider/images/glider_front.jpg" width="32%" alt="Glider front view"/>
</p>

| | |
|---|---|
| **Cost** | **Rs 40**, against a budget of Rs 100 |
| **Materials** | Eco-friendly: hard cardboard, foam board, wooden sticks, glue and tape |
| **Wings** | Hard cardboard, **80 cm span × 12 cm constant chord**, set at a slight angle of attack, with taped edges to reduce drag and protect against wear |
| **Fuselage** | Foam board reinforced with wooden sticks, 55 cm × 3.5 cm, thinner towards the tail to balance the wing weight |
| **Stability** | **V-tail**, plus a battery cell in the nose as **counterweight** to place the centre of gravity correctly |

**Iterating to a working design**

| Attempt | What happened | Fix |
|---|---|---|
| 1st | Flew well indoors but lost balance outdoors (too light) | Rework weight distribution |
| 2nd | Better fuselage, but the wing aspect ratio was too low and lift suffered | Longer, higher-aspect-ratio wings |
| 3rd | ✅ Stable, balanced, good glide ratio and safe landings in all conditions | Final design |

**Result:** the glider survived many launches from different heights undamaged, and it **flies smoothly and lands safely every time**.

---

## 5. Makerspace Apron

> **Manufacturing project (individual)** · [Full report](05-makerspace-apron/Apron_Report.pdf)

A lab apron made from **2 m of raw fabric**, for use in later Makerspace work.

1. **Measured** shoulder, chest, waist, hips and collar lengths.
2. **Converted** them to plotting lengths with drafting formulas, e.g. chest plot = (chest + 4)/4 + 1.
3. **Drafted** the pattern on fabric with a tailor's L-square, French curve and chalk.
4. **Cut and stitched** it on a sewing machine, then finished the seams.

<p align="center">
  <img src="05-makerspace-apron/images/pattern_draft.jpg" width="48%" alt="Pattern draft"/>
  <img src="05-makerspace-apron/images/apron_front.jpg" height="260" alt="Finished apron, front"/>
  <img src="05-makerspace-apron/images/apron_back.jpg" height="260" alt="Finished apron, back"/>
</p>

---

## Skills

| Area | Tools and techniques |
|---|---|
| **Design** | Autodesk Fusion 360 CAD, parametric sketches, joints and motion simulation, tolerance design |
| **Fabrication** | FDM 3D printing, CNC laser cutting, hand fabrication, sewing and pattern drafting |
| **Electronics** | Arduino programming, motor drivers, sensor integration, breadboard prototyping, RC filter design |
| **Measurement** | Oscilloscope, function generator, multimeter, DC power supply, digital calipers |
| **Engineering process** | Iterative prototyping, testing, documentation and teamwork |

---

## Repository layout

```
IC-152-Makerspace-Course/
├── 01-cycloidal-gearbox/          Cycloidal_Gearbox_Report.pdf + images/
├── 02-line-follower-robot/        Line_Follower_Report.pdf     + images/
├── 03-rc-filter-characterization/ RC_Filter_Report.pdf         + images/
├── 04-glider/                     Glider_Report.pdf            + images/
└── 05-makerspace-apron/           Apron_Report.pdf             + images/
```

---

## 🙏 Team & Acknowledgements

**Batch B1 · Group 5**

| Member | |
|---|---|
| **K Radha Krishna** | Group Leader |
| Gajjala Nikhil Mani | |
| George Francis | |
| Govind Meena | |
| G Prashanth | |
| Harshit Gautam | |

**A heartfelt thank-you to my teammates: Nikhil, George, Govind, Prashanth and Harshit.** Every project here was a real team effort: long hours re-printing gearbox parts until the tolerances were right, tuning the line follower track run after track run, rebuilding the glider three times, and taking filter readings point by point. Your patience, ideas and good humour through all of it made this course one of the best parts of the semester. It was a privilege to lead this group. Thank you! 💙

We are also grateful to:
- **The Makerspace engineers, Mr. Sumit and Mr. Adnan Khan**, for their constant guidance on the machines and techniques.
- **The Makerspace faculty and teaching assistants** at IIT Indore, for their support, feedback and practical tips from previous sessions.
- **Anshu, Ayusman, Anshuman, Sharan and Yashwanth**, batchmates during the apron project, for their company.
