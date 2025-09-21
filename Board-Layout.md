# Footprint Assignment
In the schematic, you placed "symbols", which represent the different components you chose to place. These abstract away the physical details and retain only the pins and their names/functionality. However, when moving onto layout, you will need the components "footprint", which details the conductive pads, drill holes, etc. that specify how the component sits on the PCB and all the mechanical requirements to mount that component. Sometimes if you search for specific components, they will have their footprints already assigned with the symbols, but many basic symbols like capacitors, resistors, etc. won't have preassigned footprints.

In the schematic editor hit the <img width="58" height="51" alt="image" src="https://github.com/user-attachments/assets/0776a443-95a7-4403-821a-93602e8e7c43" /> icon to open the footprint assignment dialog. You can also edit footprint assignments for specific symbols by opening their properties dialogs.

<img width="993" height="528" alt="image" src="https://github.com/user-attachments/assets/8d3a6c7a-2f13-4072-b6e5-23c28915e3d9" />

The above shows the dialog and what the assignments should be. Your reference numbers **will be different** than mine, so you should match the footprints by looking at the component values. I've provided most of the footprints here for you, but as practice you'll find your own footprint for the inductor by searching on a electronics vendor's website.

# Looking for a Component
We use the vendor [mouser](https://www.mouser.com/) to source all of our components, since they're based in Dallas and can ship quickly to us. Your task here is to find a specific component that matches our needs, and that component is the 170uH inductor. On the website, hit Inductors, Chokes & Coils, then filter the inductors by value, you'll want 170uH inductors.


# Next Steps
See [Fabrication Output & Submission](https://github.com/ut-ras/rm_electrical_onboarding/wiki/Fabrication-Output-&-Submission)