# Repo Structure
A "commit" is simply a snapshot of a project at a certain time. If I add symbols to a schematic or components to a layout, those will be reflected as changes to the project files. I can then save those changes of the schematic, project, or pcb files into a commit.

Think of branches as literally "branching" off of a particular commit of a project to add their own changes for features, fixes, etc.

- `main` is a blank template for you to branch off of for your own onboarding project. You and your fellow new members will all have the same start, but each of you will do your own implementations, hence why you should branch off of main.
- The `Buck-Reference` branch can serve as a good reference for seeing how things are hooked up. Do note that this branch, true to the name, is configured to serve as a buck converter and not a boost converter, so don't copypaste it!
- You will create your own branch using the format `firstName_lastName` as your submission of the onboarding project.

You can see the branches for this repo here:
![branch screenshot](https://github.com/user-attachments/assets/3509ef06-a471-4219-866d-320edbfb8693)

# Cloning and Branching
1. Find a directory where you'd like to keep this project. I keep my KiCAD projects directly in my user directory, but keep it anywhere you like for organization. [Read these 7 steps](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository?platform=windows&tool=webui#cloning-a-repository) and clone the repo using `git clone --recursive https://github.com/ut-ras/rm_electrical_onboarding.git` This will create another folder `rm_electrical_onboarding`, a copy of the repo to work on locally.
    - `Ctrl + V` won't work to paste, instead right click to do it through the context menu (or use Shift+Insert if that keybind actually works).
2. Create a branch for your project. By default, cloning a repo puts you into the `main` branch. Since you're already in the `main` branch, create a branch off of `main` with something like `git checkout -b Egan_Wang`, except with your first and last name instead of mine. This branch will serve as your submission for onboarding.
3. It can help to have the repo locally multiple times. Do step 1 again, in a different directory. Then in this second repo use `git switch Buck-Reference` to see my implementation of the project. You can open this project and your own project at the same time to cross reference.

> `git switch` is used to swap between existing branches.\
> `git branch` is used to branch off of whatever the current branch is. You can see it next to your empty terminal line, something like `(main)` or `Buck-Reference`.

# File structure
<img width="540" height="306" alt="image" src="https://github.com/user-attachments/assets/3acd0c0f-2cda-4d3b-be05-26ab4c35d069" />

- `.kicad_sch` files are the schematic files. These will define how you want your PCB to function.
- `.kicad_pcb` files are the PCB layout files. These contain your physical design of the PCB.
- `.kicad_pro` files are the project file. <u>**Always**</u> open KiCAD projects using this file, otherwise KiCAD cannot pair schematic and PCB files together!

# KiCad Plugins
There are two plugins for KiCad that we use. Open KiCad and hit "Plugin and Content Manager" on the project viewer.

<img width="732" height="469" alt="image" src="https://github.com/user-attachments/assets/995d8445-7f1d-41af-b9da-725396019e9f" />

### Ibom
On the KiCad official repository, get the "Interactive Html Bom", which is useful for fabrication.

### JLCPCB tools
This plugin contains a whole bunch of tools for exporting to JLCPCB. Install it following the directions [here](https://github.com/Bouni/kicad-jlcpcb-tools?tab=readme-ov-file#installation-).

# Context
For a quick overview of the design process, see [these slides](https://docs.google.com/presentation/d/1-Ia8v5md-MzGnrWI_42ITpRAjh6hs1jIOr2Is40xTJk/edit?usp=sharing) from the earlier year.

# Next Steps
See the [Specifications](https://github.com/ut-ras/rm_electrical_onboarding/wiki/Specifications) page