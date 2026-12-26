Normally before you even start to design a PCB, you (or more likely, your boss) will write a document characterizing all of the requirements for that board. This would include defining power levels, inputs, outputs, etc. For this onboarding project, however, the board's requirements are very simple for the sake of learning:

Inputs:

- 24V Power, through a pair of banana connectors

Outputs:

- 48V Power, through another pair of bananas
> Though this project uses banana connectors, XT-30 cables are standard to RoboMaster power components.
> We don't use them in this project, but JST-GH cables are also standard to RoboMaster, for data connections. This includes CAN, UART, and other proprietary standards in DJI's components.

### Size & Shape:

- Rectangular with filleted corners (rounded)
   - There are two rectangles in the .kicad_pcb file showing area constraints for your PCB (not including the C2000 beyond its connection point). Your PCB should fit within the larger one, but see if you can fit it inside the smaller dotted one!
   - Often the board size and exact shape is directly constrained by the Mechanical team, here I've kept it simpler
- 4 Screw hole reliefs in board corners

**These characteristics are required for the onboarding project. I will not count it as completed until all these requirements are met.**

# Circuit Theory
This project assumes basic circuit knowledge (up to DC circuit analysis and basic understanding of inductor/capacitor behavior) and will definitely benefit from it. (For ECE majors, ECE 402 will cover it.) If you're totally new to circuits, the [Khan academy Electrical Engineering course](https://www.khanacademy.org/science/electrical-engineering/introduction-to-ee) from Unit 1 through Unit 2 - Natural and forced response can provide the bare minimum knowledge.

Assuming this knowledge, taking ~20 minutes to read this [overview on switched power supplies](https://www.electronics-tutorials.ws/power/switch-mode-power-supply.html) will be highly beneficial. This project is an implementation of the Boost Switch Mode Power Supply topology discussed in the tutorial.

# Next Steps
See [Schematic Design](https://github.com/ut-ras/rm_electrical_onboarding/wiki/Schematic-Design)
