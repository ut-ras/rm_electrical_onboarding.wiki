# Footprint Assignment
In the schematic, you placed "symbols", which represent the different components you chose to place. These abstract away the physical details and retain only the pins and their names/functionality. However, when moving onto layout, you will need the components "footprint", which details the conductive pads, drill holes, etc. that specify how the component sits on the PCB and all the mechanical requirements to mount that component. Sometimes if you search for specific components, they will have their footprints already assigned with the symbols, but many basic symbols like capacitors, resistors, etc. won't have preassigned footprints.

In the schematic editor hit the <img width="58" height="51" alt="image" src="https://github.com/user-attachments/assets/0776a443-95a7-4403-821a-93602e8e7c43" /> icon to open the footprint assignment dialog. You can also edit footprint assignments for specific symbols by opening their properties dialogs.

<p align="center">
<img width="750" height="881" alt="Screenshot 2026-12-23 120602" src="https://github.com/user-attachments/assets/4614df97-6b5a-4048-9f64-75c769206b83" />
</p>

The above shows the dialog and what the assignments should be. Your reference numbers **will be different** than mine, so you should match the footprints by looking at the component values. I've provided most of the footprints here for you, but as practice you'll find and import the footprint files yourself.

# Looking for a Component
First, in order to find freely available CAD files for components, you'll need an account for [componentsearchengine.com](https://componentsearchengine.com/), make an account now.

We use the vendor [mouser](https://www.mouser.com/) to source all of our components, since they're based in Dallas and can ship quickly to us. You will find an inductor that matches our requirements, which will just be the inductance value for this project. On Mouser, hit Inductors, Chokes & Coils, then filter the inductors by value. For the purposes of onboarding, I won't require you to find an inductor that is exactly 170uH, any inductor in the 160 to 180 uH range should be fine. In other projects, however, there may be more specifications or tighter specifications for components.

<img width="869" height="352" alt="image" src="https://github.com/user-attachments/assets/33729c1a-7ba0-4595-9163-8d3cfac9e508" />

After you've found a component that also has ECAD files available, hit the green "ECAD Model" button and download the files, using the login you made earlier.

<img width="522" height="392" alt="image" src="https://github.com/user-attachments/assets/070494d9-2064-4b92-a160-319897c1840d" />

Extract the zip file (outside of your project directory) and look for the KiCad folder in the extracted files. The `.kicad_mod` and `.kicad_sym` files are the footprint and symbol files respectively, which will be the only file types we'll care about when importing components. The rest are for legacy versions of KiCad.

<img width="517" height="201" alt="image" src="https://github.com/user-attachments/assets/b72d45e3-8f46-42a4-8e53-86def99ebb28" />

In your project directory, create a directory `Example_Library` and copy in the `.kicad_mod` file for the component. Then, in KiCad hit Preferences > Manage Footprint Libraries, and the dialog below should show.

**Make sure you are looking at project specific libraries!** We will never add global libraries.

Add a row to the bottom of the table, name the new footprint library `RM_Example` and assign the library path to `Example_Library`.

<img width="882" height="579" alt="image" src="https://github.com/user-attachments/assets/b7d92a5e-305d-493a-a246-3369885f9b46" />

This creates the footprint library `Example_Library` that contains just the footprint for the inductor that you found. All imported libraries in KiCad for both symbols and footprints follow this structure. However, for actual projects in Stampede, you'll add these files to the KiCad_Library repository and commit them in for use across every project.

# Board Layout
If you haven't already, look at these [slides](https://docs.google.com/presentation/d/1-Ia8v5md-MzGnrWI_42ITpRAjh6hs1jIOr2Is40xTJk/edit?usp=sharing) for context of the whole design process.

Layout is where the "art" of PCB design really starts to show, for one schematic there's thousands of ways to create a valid layout. I highly recommend you take a look at my layout with a separate copy of the repo looking at my branch `Morris_Lin`. Additionally, reference the [Kicad PCB docs](https://docs.kicad.org/9.0/en/pcbnew/pcbnew.html#introduction_to_the_kicad_pcb_editor) for guidance and details on how the editor works, you don't need to read the whole thing but the table of contents can point you in the right direction for whatever questions you have.

To get started, hit the <img width="54" height="54" alt="image" src="https://github.com/user-attachments/assets/e5577852-4845-499d-8841-0ae76d7a1440" /> "Update PCB from Schematic" button in the PCB editor window on the top toolbar. **You HAVE to do this** every time you change your schematic, KiCad will not automatically sync changes in. This will import components from the schematic, based on your footprint assignments, and will warn you if there are issues with your footprint assignments. Place them down and you can begin on layout. 

## Arranging components
Generally, I start layout by arranging components while looking at the rat's nest, the mess of bright blue lines on the layout. These are the nets governing the connections on the PCB. On the right there is a "Nets" tab, these are all the different connections that are defined by the schematic. All the ones named `Net-(something-something)` are auto-generated names that come from wires drawn in your schematic, while some the others with actual names come from manually created labels or power symbols. You can hit the eyeballs to toggle the visibility of the nets, or right click to group hide/show nets.

Normally you should hide GND and power nets, as with 4 layers or more you can reserve entire layers for GND or power pours. The onboarding project is a 4-layer board (`F.Cu`, `In1.Cu`, `In2.Cu`, and `B.Cu` in KiCad), so you have internal copper layers available for planes and pours in addition to the front and back. A good approach is to hide GND and high-current power nets while you're first arranging parts so the rat's nest stays readable, then bring power nets back into view when you're ready to route or configure pours and zones. 

<img width="1118" height="686" alt="Screenshot 2026-12-23 190944" src="https://github.com/user-attachments/assets/0c5356ba-74cb-4851-b265-5f458d87cad1" />

Notice how the blue net lines generally never cross. Mess around with your component placement until you can get most of the net lines to avoid crossing, as they will dictate the paths for your actual traces and pours for the board.

**General Placement Rules:**
* **Follow priority order:** Critical loops first, then gate driver loops, then power-path minimization. The microcontroller/C2000 side comes last.
* **Place before you pour:** Lock down general component placement before drawing traces or filling copper zones.
* **Bypass caps at the pins:** Place decoupling/bypass capacitors as close as possible to the physical pins of each IC (including the gate driver's `0.01 µF || 0.1 µF` and bootstrap caps).
* **Minimize loop area:** Keep cross-sectional loop areas small throughout layout.
* **Pair I/O connectors:** Keep your input and output connectors paired up cleanly for wiring and mechanical sanity.

# Critical Loops
***Critical switching loops***<br><br>
<p align="center">
<img width="839" height="231" alt="Screenshot 2026-12-23 193706" src="https://github.com/user-attachments/assets/e012d45a-e87d-4a2c-a48e-dbb5ed707612" />
</p>
A switching loop is the main power path where current snaps back and forth between the switching devices and the bus/decoupling capacitors. Keeping this loop physically small matters because a larger loop area creates more parasitic inductance, which fights fast changes in current and causes ringing and voltage spikes.
<p align="center">
<img width="347" height="233" alt="Screenshot 2026-12-23 193736" src="https://github.com/user-attachments/assets/423ba62e-abfc-459b-8203-b8d2bc39a2f6" />
</p>
On the 4-layer onboarding board, anchor your placement around the central switching cluster—specifically the pads for `Net-(U1-IP+)`, `Vsw`, and the nearby decoupling capacitors. Pack those parts tightly so the loop perimeter stays as small as possible, and treat `Vsw` as a noisy node that sensitive signals shouldn't crowd. <br><br>

***Gate driver loops***<br><br>
Gate drive loops are the short command paths that charge and discharge each MOSFET's gate. Even though they carry less total energy than the main power loop, they switch fast and need to stay tight:
* **High-side loop ($Q_2$):** Charged via $C_{\text{boot}}$; gate drive runs from `HO` (`IC1-OUT_H`) through `R3` to turn $Q_2$ on and returns through `Vsw` to turn it off.
* **Low-side loop ($Q_1$):** Gate drive runs from `LO` (`IC1-OUT_L`) through `R4` to turn $Q_1$ on and returns to `GND`.
<p align="center">
<img width="332" height="233" alt="Screenshot 2026-12-23 194557" src="https://github.com/user-attachments/assets/e709ca73-ed38-4678-882e-315e5578b110" />
</p>

Keeping both gate loops short and tucked close to their return paths prevents extra inductance from slowing down switching or causing ringing and false turn-ons. *(Note: in this crop, the `Q1`/`Q2` silkscreen labels are mostly occluded by the copper/pads.)*

## Noisy Nodes, Sense Routing & Board-Level Checks
Once the critical and gate driver loops are tight, keep high $\frac{di}{dt}$ and $\frac{dv}{dt}$ switching energy from coupling into the rest of the board:

* **Minimize & isolate noisy nodes (`Vsw`):** Keep the switch-node copper compact and separated from nearby signal traces so fast voltage edges don't radiate noise across the board. Place the gate driver close to the MOSFETs, but avoid sitting it directly on top of the switch node.
* **Isolate sensitive analog & sense traces:** Route current-sensor (`CT416` / `Ip+`, `Ip-`) and voltage-sense lines away from `Vsw`, `HO`/`LO`, and high $\frac{di}{dt}$ loops so switching noise doesn't corrupt measurements.
* **Watch periodic return currents:** Low-side switching return currents can lift the local ground reference. If they share a ground plane, keep sensitive parts like the gate driver and current sensor out of the direct high-current return path.
* **Place surrounding blocks last:** Route and place the 3.3V/12V supplies, protection circuitry, and C2000/microcontroller connections last, tucked away from the switching cluster.

## Zones and Pours/Fills
Sometimes you have a net with tons of components connecting to it (which is almost always power or GND), or a net that needs to carry a lot of current. It's annoying to try to route everything with traces, but it's also suboptimal as they will both limit current capacity and potentially force current into larger loops, which can affect signal integrity and noise. For these reasons, **use copper planes/pours where possible for power nets**, and reserve traces for signals and low-power lines.

<img width="781" height="592" alt="image" src="https://github.com/user-attachments/assets/06baf43f-3b22-4974-8429-64d984568b21" />

Above you can see the various zones in my design. Zones define the areas where you want KiCad to automatically fill with pours. The ones for the inductor (the footprint with two giant pads) as well as the input `+12V` and output `VCC` are pours for the purpose of current capacity. They don't necessarily have to be pours (they could be thicker traces), but using pours rather than traces prevents issues with capacity. The large, surrounding zone is for `GND`, and I have configured it to exist on both the layers.

<img width="689" height="480" alt="image" src="https://github.com/user-attachments/assets/cf715f91-9701-442d-bf6f-49d2edb4c20b" />

The above shows a config for a zone. This one is for my `GND` pours, and it's configured for both the front and back copper layers, as well as a priority of 0. This means that any other zones drawn crossing or within this `GND` zone with a priority greater than 0 will take priority and cut through this `GND` zone (given they are on the same layer). You'll need to configure these if you choose to do additional pours for the power and high-current nets.

Controls for zones:
- `Ctrl + Shift + Z`: Shortcut to start drawing a polygon for a zone
- `Backspace`: Delete the previously placed point of that polygon, useful if you messed up a corner
- `B`: Activate KiCad's zone filling. This will fill the zones with actual copper pours
- `Ctrl + B`: Unfill all zones. This will remove the copper pours so you can click through them and see the design more easily

## Differential Pairs
Differential pairs have special characteristics to give signal connections high EMI resistance; the CAN communication standard is a differential pair. You can read about their details [here](https://jlcpcb.com/blog/pcb-basics-differential-pair-in-pcb-design).

For the onboarding project, the two CAN connectors should be routed as a differential pair. On the top menu, hit "Route" > Route differential pair or hit `6` to route a pair of pins as a differential pair.

<img width="700" height="438" alt="image" src="https://github.com/user-attachments/assets/622b1ec3-c3b7-4ce1-9ef1-08de76aebe81" />

This will keep the traces close together for correct differential pair routing, and should mostly work the same as routing a trace. You'll likely need to fiddle with the corner placement and the component placement to orient the pins correctly.

## Debugging, Silkscreen & 3D Check
Before running DRC and exporting, do one quick pass for bring-up and mechanical fit:
* **Probe points:** Place test/probe points as close as possible to the signal you want to measure to minimize oscilloscope probe-loop inductance and keep waveforms clean.
* **Silkscreen labels:** Clearly label connectors, test points, key parts, and board regions—future you will thank yourself during debugging.
* **3D View (`Alt+3` on Windows / `Option+3` on Mac):** Check for:
  * Any intersecting or colliding components
  * Easy access/orientation for banana connectors
  * Proper MOSFET orientation so the heatsink can attach (the metallic tab faces outward, matching the segmented side of the silkscreen)

# Running DRC
<img width="801" height="512" alt="image" src="https://github.com/user-attachments/assets/356cb619-a3aa-458f-9ae0-33c2858b9166" />

The PCB editor's DRC works the same as the schematic editor's ERC. If you're using the lab rules file (`aisler-4-layer-hd-drc.kicad_dru`), load it in Board Setup before running DRC and fix any errors you see. If needed, adjust your schematic to make changes easier—and remember you **MUST** hit the "Update PCB from Schematic" button to sync those changes over.

# Next Steps
See [Fabrication Output & Submission](https://github.com/ut-ras/rm_electrical_onboarding/wiki/Fabrication-Output-&-Submission)
```[cite: 5, 6, 7, 8, 9]
