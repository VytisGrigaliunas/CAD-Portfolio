# Vytis Grigaliunas Nicolas | Mechanical Engineer

CAD, FEA and CAM projects. 📄 **[Full portfolio (PDF)](./Vytis_Grigaliunas_Portfolio_CAD_FEA.pdf)**

**Contact:** [vytisgnicolas@gmail.com](mailto:vytisgnicolas@gmail.com) | [LinkedIn](https://www.linkedin.com/in/vytis-grigaliunas-nicolas)

| # | Project | Tools | What it shows |
| :--- | :--- | :--- | :--- |
| **01** | [Wind Turbine with Wind Lens Diffuser](#01-wind-turbine-with-wind-lens-diffuser) | SolidWorks, Arduino | Design, 3D printing, wind tunnel testing |
| **02** | [Tubular Spaceframe Chassis](#02-tubular-spaceframe-chassis) | Abaqus | Analysis, construction and weight control |
| **03** | [3D Printed Trimaran](#03-3d-printed-trimaran) | Solid Edge, 3D printing | Race boat: 3rd place and best design award |
| **04** | [CNC Milling of Two Parts](#04-cnc-milling-of-two-parts) | Autodesk Fusion | CAM programming and simulation |
| **05** | [Bridge Design Iterations](#05-bridge-design-iterations) | Abaqus | Finite element analysis |
| **06** | [BAJA Engine Support Plate](#06-baja-engine-support-plate) | SolidWorks | Part design and drawing |
| **07** | [Soap Dispenser Pump](#07-soap-dispenser-pump) | Solid Edge | Reverse engineering and drawings |

---

## 01. Wind Turbine with Wind Lens Diffuser
*Bachelor thesis, Universidad Carlos III de Madrid, 2026. Graded 10/10 with Honours*

**Result: 33% more electrical power on average with the diffuser** (15 Ω load, wind speeds from 6 to 14 m/s).

| Final test in the wind tunnel | Assembly |
| :---: | :---: |
| ![Turbine in the wind tunnel](./01-wind-turbine/wind-tunnel-test.jpg) | ![Assembly animation](./01-wind-turbine/assembly-animation.gif) |

- **Goal:** measure how much extra power a brimmed diffuser gives a small wind turbine.
- **What I did:** designed all parts in SolidWorks, 3D printed them in PLA, built the Arduino measuring circuit and ran the wind tunnel tests.
- **Problems solved:** stiffer blades after the first rotors vibrated, a screwed sleeve after printed pins sheared, and a second floor anchor to stop the turbine turning.

<img src="./01-wind-turbine/results.png" alt="Electrical power with and without the diffuser at five wind speeds" width="520">

At 12 m/s the two measured loads differed, which understates the gain.

**[Drawings with GD&T](./01-wind-turbine/drawings)** | **[3D models](./01-wind-turbine/models)**

## 02. Tubular Spaceframe Chassis
*Vehicle Theory team project (group of three), 2025. Abaqus, balsa wood scale model*

**Result: 287 g chassis, under the 300 g limit, with a simulated torsional stiffness of 114 N·m/°.**

| Finished chassis | Von Mises stress (MPa) |
| :---: | :---: |
| ![Finished balsa chassis](./02-chassis-fea/finished-chassis.jpg) | ![Von Mises stress](./02-chassis-fea/von-mises-stress.jpg) |

- **Goal:** a chassis as stiff as possible in torsion, between 200 and 300 g, with a 500 mm wheelbase and a 300 mm track.
- **What we did:** compared several frame designs in Abaqus, fixing three wheel points and loading the fourth with 10 N, then built the final one from balsa bars.
- **Problem solved:** the first build weighed 310 g, so we removed the less critical bars and sanded the joints.

The simulated maximum was 0.145 mm of displacement and 0.24 MPa of Von Mises stress. The built chassis was changed during assembly, so its stiffness may differ. [All images](./02-chassis-fea).

## 03. 3D Printed Trimaran
*3D Printing Engineering Tournament, BEST Madrid Carlos III and Siemens, 2025. Team project, Solid Edge*

**Result: 3rd place in the race, and the award for best team theme and boat design.**

| Assembly | Central hull on the 3D printer |
| :---: | :---: |
| <img src="./03-trimaran/assembly.png" alt="Trimaran assembly" height="280"> | <img src="./03-trimaran/hull-on-printer.jpg" alt="Central hull on the 3D printer" height="280"> |

- **Goal:** design, 3D print and race a motor boat in a straight line, in two weeks.
- **What we did:** sketched, modelled, printed and assembled the boat, then balanced its weight and tested it in the water.
- **Design choices:** the motor and batteries sit in the central hull to reduce drag and keep the boat straight, and the side floats hook into slots in the deck.

**[Drawings](./03-trimaran/drawings)** | **[3D models](./03-trimaran/models)**

## 04. CNC Milling of Two Parts
*Autodesk Fusion CAM training, certificate issued November 2026*

Stock and setup definition, 2.5-axis and 3-axis toolpaths, and machining simulation. The CAD models were supplied with the course. Click a preview to play the full video.

| Cell Phone Plate | Cell Phone Stand |
| :---: | :---: |
| [![Cell phone plate CAM simulation](./04-cnc-milling/cell-phone-plate-preview.gif)](https://cdn.jsdelivr.net/gh/VytisGrigaliunas/CAD-Portfolio@main/04-cnc-milling/cell-phone-plate-cam.mp4) | [![Cell phone stand CAM simulation](./04-cnc-milling/cell-phone-stand-preview.gif)](https://cdn.jsdelivr.net/gh/VytisGrigaliunas/CAD-Portfolio@main/04-cnc-milling/cell-phone-stand-cam.mp4) |
| Facing, pocketing, drilling, M5 tapping, outer contour with tabs, chamfering | Roughing, flat finishing, 3D surface finishing, outer contour with tabs |

**[Drawings](./04-cnc-milling/drawings)** | **[3D models](./04-cnc-milling/models)**

## 05. Bridge Design Iterations
*Team project, Abaqus*

Six bridge shapes compared by Von Mises stress. [See all six](./05-bridge-fea).

| Iteration 3 | Iteration 6 |
| :---: | :---: |
| ![Bridge iteration 3](./05-bridge-fea/iteration-3.jpg) | ![Bridge iteration 6](./05-bridge-fea/iteration-6.jpg) |

## 06. BAJA Engine Support Plate
*UC3M student racing team (RAST), SolidWorks*

Steel plate, 245 x 160 x 3 mm, designed to mount the engine in the BAJA vehicle.

<img src="./06-baja-plate/engine-support-plate.png" alt="Drawing of the engine support plate" width="420">

## 07. Soap Dispenser Pump
*Technical drawing team project (group of three), 2021-2022. Solid Edge*

Reverse engineering of a real soap pump: we took it apart, measured its nine parts with a vernier caliper and rebuilt it in CAD. I modelled the housing and its cover.

| Assembly | Exploded view |
| :---: | :---: |
| <img src="./07-soap-dispenser/assembly.jpg" alt="Soap pump assembly" height="320"> | <img src="./07-soap-dispenser/exploded-view.jpg" alt="Exploded view of the nine parts" height="320"> |

**Drawings:** [housing](./07-soap-dispenser/drawings/housing.png) | [cover](./07-soap-dispenser/drawings/cover.png) | [assembly and parts list](./07-soap-dispenser/drawings/assembly-section.png)
