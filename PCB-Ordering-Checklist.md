# PCB Ordering Checklist

## Preparation

- Open a form to submit a new issue to GH
- Set title as _Order batch #x of yyyy Rev z_, where _x_ is the batch number, _yyyy_ is the PCB part name and _z_ is the revision number of _yyyy_.
- Associate the issue with project [Orders](https://github.com/apoloval/artemisa/projects/7)
- Associate the issue with the project the PCB belongs to. 
- Indicate the number of copies in the issue description. 
- Submit the issue. 

## Release

Just for first batch of the same revision. Skip this when ordering an already released revision.

### Plotting

- Ensure working on `master` branch
- Open the project in KICAD Pcbnew. 
- Perform design rules check, ensuring there is no issue. 
- Ensure the copyright note indicates the right revision number
- Plot the PCB, generating the following in `gerber/` output directory:
  - The drill files, including
    - Drill file
    - Map file
  - F.Cu layer
  - B.Cu layer
  - F.Paste layer
  - B.Paste layer
  - F.SilkS layer
  - B.SilkS layer
  - F.Mask layer
  - B.Mask layer
  - Edge.Cuts layer
- Rename the `gerber/` output dir to `<pcb name>_rev<rev number>`. Use the following PCB names:
  - For Artemisa Mk.I, `artemisa-mk1`
  - For PS2 Keyboard Adapter, `keyboard-ps2` 
  - For GFX9918, `gfx9918`
- Generate a ZIP file with the renamed dir named `<pcb name>_rev<rev number>.zip` in another directory out from the Git repository
- Remove `<pcb name>_rev<rev number>` directory
- If there are changes in the Git repo, commit and push them to `master` branch indicating _Update plot preferences_ in the commit title.

### Releasing

- Open a [form to draft a new release](https://github.com/apoloval/artemisa/releases/new). 
- Select `<pcb name>-rev<rev number>` as tag
- Select the appropriate release title and message
- Attach the ZIP file generated above
- Submit the form
- Edit the PCB copyright note in the PCB to set the next revision number in the label and save.
- Commit and push the changes to `master` with the message _Bump <part name> to rev<rev number>_

### Ordering

- Download the release artifact from [the releases page]. 
- Open Kicad and take measures of the PCB size
- Go to kikipcb.com and submit the order
- Once completed, move the issue to the _Ordered_ column in [Orders](https://github.com/apoloval/artemisa/projects/7) dashboard. 

