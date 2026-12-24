# Learning CAD
In general, the best way to learn a CAD software is to play around with it. Any time you think something might be tedious/don't know how to do something, Google it or ask me (or whoever the current electrical lead is), there's almost definitely a way to do it. (Mayyyybe ask AI if no one knows, but I wouldn't recommend it; I've seen AI be wrong remarkably often on these electrical-related things, especially in matters that require judgement calls and tradeoffs.) The [Kicad Documentation](https://docs.kicad.org/) has nearly every detail on using KiCAD and its many features, **always** be referencing it even past onboarding. 

Look through [part 2 of the KiCAD Tutorial](https://docs.kicad.org/8.0/en/getting_started_in_kicad/getting_started_in_kicad.html#tutorial_part_2_schematic) and follow along to get a sense for the schematic editor. The circuit created there isn't the onboarding project, so I'd recommend either removing everything when you're done or creating a separate KiCAD project outside of your onboarding repo.

# Circuit Design
In this onboarding project, you will be creating a 24V-to-48V boost converter, which takes a 24V input and raises it to 48V by using high-speed switching to charge an inductor's magnetic field and then release that stored energy into a higher voltage output. 

Generally PCB circuits use lots of integrated circuits (ICs), which are entire circuits (analog, digital, or even both) implemented onto tiny silicon dies and packaged for use on PCBs. This onboarding project's boost converter doesn't use a prepackaged boost converter IC, but it makes use of some other ICs for sensing and control. 

<img width="936" height="473" alt="Screenshot 2026-12-22 183659" src="https://github.com/user-attachments/assets/c83b1509-7784-4c25-80c6-dbe1e41c22c9" />
You will be filling in 3 parts of the schematic. <br>
1. <b>Boost Power Stage</b> - Uses rapid switching with the inductor and capacitors to step 24V up to 48V. Grab the parts from the box on the left and make the appropriate connections. <br>
2. <b>Gate Driver</b> - Boosts the microcontroller's control signals enough to drive the MOSFETs cleanly without lingering in a lossy transition. Use the parts on the left. <br>
3. <b>C2000 Pins & ADC LPF</b> - Handles control and filters out high-frequency noise before signals reach the ADC inputs. Look at the links for the datasheets to make the proper connections. 
<br>

Don't forget to add the test points in the proper places!<br>

# Conventions
- Height on page should trend with voltage
- Power symbols should always point up
- Ground symbols should always point down
- Current in drafted circuits should mostly travel down and to the right
- Data signals should travel left to right
- Divide schematic into blocks using shapes, label functions of blocks

# Tips
### Hotkeys
You can see all available hotkeys by hitting Preferences > Preferences > Hotkeys at the top of the schematic editor window. The most common ones I use in the schematic editor are as follows:
- `A`: Add a component
- `W`: Route a wire
- `L`: Add a label (labels with the same name function as wired connection)
- `P`: Add a power symbol (similar to label, used to indicate voltages)
- `T`: Write text
- `E`: Edit component fields (values, reference number, etc.)
- `Shift + Drag/click`: Select objects
- `Ctrl + Drag/click`: Deselect objects
- `M`: Move selected object(s)
- `G`: Drag selected object(s) with connections
- `R`: Rotate object(s)
- `X`/`Y`: Flip object(s) horizontally/vertically
- `~`/`` ` `` key: Highlight all connections with wire/pin hovered over by mouse
- Rectangle/Circle/Line on bottom of right toolbar: Draw shapes/lines

# Running ERC
Hit the Electrical Rules Checker icon <img width="58" height="51" alt="image" src="https://github.com/user-attachments/assets/a3c70f56-7c98-4a75-8cab-69c1d111f6b3" /> on the top toolbar to check for issues with your schematic. This can help you catch issues with your schematic drawing before they become problems in your PCB layout later, which can prevent big issues.

<img width="974" height="568" alt="image" src="https://github.com/user-attachments/assets/9fafea2e-0840-4972-a87c-5698b5dce6d9" />

Generally, errors like "Input Power pin not drive by any Output Power pins" can be ignored, but if you're unsure about one please message the electrical onboarding thread!

# Next Steps
See [Board Layout](https://github.com/ut-ras/rm_electrical_onboarding/wiki/Board-Layout)