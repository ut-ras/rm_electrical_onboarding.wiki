## Repo Structure
A "commit" is simply a snapshot of a project at a certain time. If I add symbols to a schematic or components to a layout, those will be reflected as changes to the project files. I can then save those changes into a commit.

Think of branches as literally "branching" off of a particular commit of a project to add their own changes for features, fixes, etc.

- `main` is a blank template for you branch off of for your own onboarding project. You'll all have the same start, but do your own implementations, hence why you should branch off of main.
- `Morris_Lin` is my implementation of the onboarding project. Feel free to reference it, but try your best to figure things out on your own

You will create your own branch using the format `firstName_lastName` as your submission of the onboarding project.

You can see the branches for this repo here:
![branch screenshot](https://github.com/user-attachments/assets/3509ef06-a471-4219-866d-320edbfb8693)

## Cloning and Branching
1. [Read these 7 steps](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository?platform=windows&tool=webui#cloning-a-repository) and clone the repo using `git clone --recursive https://github.com/ut-ras/rm_electrical_onboarding.git` This will give you a copy of the repo to work on locally.
    - `Ctrl + V` won't work to paste, instead right click to do it
2. Create a branch for your project. By default, cloning a repo puts you into the `main` branch. Since you're already in the `main` branch, create a branch off of `main` with something like `git branch Morris-Lin`, filling in your first and last name. This branch will serve as your submission for onboarding.

## File structure
<img width="540" height="306" alt="image" src="https://github.com/user-attachments/assets/3acd0c0f-2cda-4d3b-be05-26ab4c35d069" />

- `.kicad_sch` files are the schematic files. These will define how you want your PCB to function.
- `.kicad_pcb` files are the PCB layout files. These contain your physical design of the PCB.
- `.kicad_pro` files are the project file. ***Always*** open KiCAD projects using this file, otherwise KiCAD cannot pair schematic and PCB files together!

## Context
For a quick overview of the design process, see [these slides](https://docs.google.com/presentation/d/1-Ia8v5md-MzGnrWI_42ITpRAjh6hs1jIOr2Is40xTJk/edit?usp=sharing) from the earlier year.

## Next Steps
See the [Characterization](https://github.com/ut-ras/rm_electrical_onboarding/wiki/Characterization) page