# Vytis Grigaliunas Nicolas | Mechanical Engineer

CAD, FEA and CAM projects. 📄 **[Full portfolio (PDF)](./Vytis_Grigaliunas_Portfolio_CAD_FEA.pdf)**

**Contact:** [vytisgnicolas@gmail.com](mailto:vytisgnicolas@gmail.com) | [LinkedIn](https://www.linkedin.com/in/vytis-grigaliunas-nicolas)

| # | Project | Tools | What it shows |
| :--- | :--- | :--- | :--- |
| **01** | [Wind Turbine with Wind Lens Diffuser](#01-wind-turbine-with-wind-lens-diffuser) | SolidWorks, Arduino | Design, 3D printing, wind tunnel testing |
| **02** | [Tubular Spaceframe Chassis](#02-tubular-spaceframe-chassis) | Abaqus | Finite element analysis |
| **03** | [CNC Milling of Two Parts](#03-cnc-milling-of-two-parts) | Autodesk Fusion | CAM programming and simulation |
| **04** | [Bridge Design Iterations](#04-bridge-design-iterations) | Abaqus | Finite element analysis |
| **05** | [BAJA Engine Support Plate](#05-baja-engine-support-plate) | SolidWorks | Part design and drawing |
| **06** | [Soap Dispenser Pump](#06-soap-dispenser-pump) | Solid Edge | Assembly and parts list |

---

## 01. Wind Turbine with Wind Lens Diffuser
*Bachelor thesis, Universidad Carlos III de Madrid, 2026*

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
*Team project, Abaqus*

Stress and displacement of a tubular car chassis under a point load.

| Von Mises stress | Total displacement |
| :---: | :---: |
| ![Von Mises stress](./02-chassis-fea/von-mises-stress.jpg) | ![Total displacement](./02-chassis-fea/displacement.jpg) |

## 03. CNC Milling of Two Parts
*Autodesk Fusion CAM training, certificate issued November 2026*

Stock and setup definition, 2.5-axis and 3-axis toolpaths, and machining simulation. The CAD models were supplied with the course. Click a preview to play the full video.

| Cell Phone Plate | Cell Phone Stand |
| :---: | :---: |
| [![Cell phone plate CAM simulation](./03-cnc-milling/cell-phone-plate-preview.gif)](https://cdn.jsdelivr.net/gh/VytisGrigaliunas/CAD-Portfolio@main/03-cnc-milling/cell-phone-plate-cam.mp4) | [![Cell phone stand CAM simulation](./03-cnc-milling/cell-phone-stand-preview.gif)](https://cdn.jsdelivr.net/gh/VytisGrigaliunas/CAD-Portfolio@main/03-cnc-milling/cell-phone-stand-cam.mp4) |
| Facing, pocketing, drilling, M5 tapping, outer contour with tabs, chamfering | Roughing, flat finishing, 3D surface finishing, outer contour with tabs |

**[Drawings](./03-cnc-milling/drawings)** | **[3D models](./03-cnc-milling/models)**

## 04. Bridge Design Iterations
*Team project, Abaqus*

Six bridge shapes compared by Von Mises stress. [See all six](./04-bridge-fea).

| Iteration 3 | Iteration 6 |
| :---: | :---: |
| ![Bridge iteration 3](./04-bridge-fea/iteration-3.jpg) | ![Bridge iteration 6](./04-bridge-fea/iteration-6.jpg) |

## 05. BAJA Engine Support Plate
*UC3M student racing team (RAST), SolidWorks*

Steel plate, 245 x 160 x 3 mm, designed to mount the engine in the BAJA vehicle.

<img src="./05-baja-plate/engine-support-plate.png" alt="Drawing of the engine support plate" width="420">

## 06. Soap Dispenser Pump
*Team project, Solid Edge*

I designed the housing and the cover, the main hub and lid that hold the pump together.

<img src="./06-soap-dispenser/assembly-section.png" alt="Section view and parts list of the pump" width="600">
