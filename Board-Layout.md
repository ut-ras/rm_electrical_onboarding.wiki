# Footprint Assignment
In the schematic, you placed "symbols", which represent the different components you chose to place. These abstract away the physical details and retain only the pins and their names/functionality. However, when moving onto layout, you will need the components "footprint", which details the conductive pads, drill holes, etc. that specify how the component sits on the PCB and all the mechanical requirements to mount that component. Sometimes if you search for specific components, they will have their footprints already assigned with the symbols, but many basic symbols like capacitors, resistors, etc. won't have preassigned footprints.

In the schematic editor hit the <img width="58" height="51" alt="image" src="https://github.com/user-attachments/assets/0776a443-95a7-4403-821a-93602e8e7c43" /> icon to open the footprint assignment dialog. You can also edit footprint assignments for specific symbols by opening their properties dialogs.

<img width="993" height="528" alt="image" src="https://github.com/user-attachments/assets/8d3a6c7a-2f13-4072-b6e5-23c28915e3d9" />

The above shows the dialog and what the assignments should be. Your reference numbers **will be different** than mine, so you should match the footprints by looking at the component values. I've provided most of the footprints here for you, but as practice you'll find and import the footprint files yourself.

# Looking for a Component
First, in order to find freely available CAD files for components, you'll need an account for [componentsearchengine.com](https://componentsearchengine.com/), make an account now.

We use the vendor [mouser](https://www.mouser.com/) to source all of our components, since they're based in Dallas and can ship quickly to us. You will find an inductor that matches our requirements, which will just be the inductance value for this project. On Mouser, hit Inductors, Chokes & Coils, then filter the inductors by value. For the purposes of onboarding, I won't require you to find an inductor that is exactly 170uH, any inductor in the 160 to 180 uH range should be fine. In other projects, however, there may be more specifications and tighter specifications for components.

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


# Next Steps
See [Fabrication Output & Submission](https://github.com/ut-ras/rm_electrical_onboarding/wiki/Fabrication-Output-&-Submission)