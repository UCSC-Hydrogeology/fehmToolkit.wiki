### Caveats and disclaimers
**Target audience:**
* This tutorial is part of the on-boarding for members of the UCSC Hydro Group who wish to learn how to run simulations of subseafloor hydrothermal circulation in FEHM (Finite Element Heat and Mass).
* This tutorial may still be valuable to you if this doesn't perfectly describe you; just be aware that this was written with a specific group in mind, and will therefore make reference to lab-specific issues and practices.

**System type**
* The core tools required (LaGriT, FEHM, and `fehmtk`) all support Windows, Mac, and Linux, so this tutorial should be mostly possible on all systems (with some tweaks to commands for Winsows users). Note that GMV is only available for Linux, so visualisation steps will need to be skipped.
* That said, we recommend that you work directly on one of the lab group's Linux workstations (e.g. `noni`, `mundu`, or `morinda`). These already have much of the required software installed and is also where you'll do most of your FEHM simulations for research.

# Overview
This is a step-by-step tutorial describing an entire modeling workflow using LaGriT, FEHM, and `fehmtk`.

It will take you through numerous steps, from grid generation to post-processing, with asides to explain why things are done in a particular way where relevant.

Setting up FEHM and running a simulation comprises five main parts:
1. Software setup
1. Mesh generation
1. Preprocessing
1. Simulation
1. Postprocessing

We'll start with a set of initial files for a simple example involving a 10km x 10km x 4km box, intended to represent a piece of upper ocean crust. Much of the design and decision making that normally go into configuring effective simulations has been done for you, which should help speed things along the first time. By the end, you will have a mesh and completed conductive and coupled simulations, which you can use as a starting point before taking on more complex modeling problems.

# I. Software setup
## Terminal proficiency
To begin, you will need a basic working knowledge of the terminal in Mac/Linux systems.

* [The Linux command line for beginners](https://ubuntu.com/tutorials/command-line-for-beginners#1-overview) is highly recommended if you aren't already proficient.
    * Despite the name this can be done on either Mac or Linux.
* Other good tutorials are common, you can search the web for something like "command line for beginners" and pick your favorite.
    * Anything that covers the following should be just fine:
        * Basic navigation (`cd`, `ls`, `~`, `..`, `.`)
        * File manipulation (`mv`, `cp`, `mkdir`, `rm`)
        * Other common commands (e.g. `man`, `cat`, `less`, `scp`)
* There are also some simple overviews on the HydroSci workspace under fehmTutorial/documentation. **TODO(dustin)** check relevancy of these, consider moving some into Git so we can link to them here.

## Text editor
Next you will need a proper text editor.

* **Important:** Word processors like Word and OpenOffice are NOT acceptable solutions.
* Whatever you choose must be suitable for technical work, as the exact placement of whitespace and punctuation are important for working with FEHM and in programming more generally.
* [Emacs](https://www.gnu.org/software/emacs/) is a good option, as it is commonly used by the lab group and included on the Linux workstations.
    * Alternatives for Linux systems include [nano](https://www.nano-editor.org/) and [Vim](https://www.vim.org/), though the latter is particularly unintuitive if you haven't used it before.
* Modern options for use outside the lab workstations include [SublimeText](https://www.sublimetext.com/) or [VS Code](https://code.visualstudio.com/).

## Core software
You will need current versions of FEHM, LaGrit, GMV, and the “gofehml3” shell script in your system PATH.

1. Check with senior members of the lab to ensure that our versions of FEHM and LaGrit are up to date.
    * With you getting started, now is a great time to consider an upgrade.
    * Current versions are on the hydrosci workspace at `/proj/hydrosci_ws/FEHM_ws/fehmTutorial/software/`.
    * Newest versions can be found on the [FEHM release page](https://github.com/lanl/FEHM/releases) and the [LaGriT release page](https://github.com/lanl/LaGriT/releases).
1. Copy the (hopefully up to date) software to your home directory:

    ```zsh
    mkdir ~/bin
    scp –r /proj/hydrosci_ws/FEHM_ws/fehmTutorial/software/* ~/bin
    ```

1. Add this folder to your PATH, the process for doing so is described in the section below.

## System shell
Now we should understand some basics about your system shell. We'll need this to add the `~/bin` to your system PATH.

The "system shell" is a basic programming language for interacting with your computer via a terminal. There are many shells, and they have changed over the years. Most are compatible with both Mac and Linux.

1. Find out which shell you are using:

    ```zsh
    echo $SHELL
    ```

    * The response should be something like `/bin/zsh`, which would mean you are running `zsh`.
        * Common shells include (from newest to oldest): `zsh`, `bash`, `tcsh`, `csh`.
            * If yours isn't in this list, you should probably understand what you're using and why - might be time to ask for help or update this tutorial!
    * Each shell has it's own configuration file, which runs a list of commands when you open a new terminal.
        * These reside in your home directory (`~`) with a filename based on the shell:
            * i.e. `~/.zshrc`, `~/.bashrc`, `~/.tcshrc`, `~/.cshrc`
1. Open your the configuration file for your shell in your text editor.
    1. If it doesn't exist, create a new one instead.
1. Add one of the following lines to your configuration file, depending on the type of shell you have:
    * For `zsh` or `bash`:

        ```zsh
        export PATH=~/bin:$PATH
        ```

    * For `tcsh` or `csh`:

        ```csh
        setenv PATH ~/bin:$PATH
        ```

1. Save the file.
1. Close and reopen all terminals to force the changes to take effect.
1. Try one of the commands (e.g. `lagritl` or `gmvl`) to test it all works.
    1. **Note:** don't run this test from `~/bin`, since that works regardless of your PATH setup!

***
**TODO(dustin):** Check the .cshrc file to ensure it's still relevant. Update description below as needed.

Alternatively, specifically if you don’t know what a .cshrc file is, simply copy over the template to your home directory, which includes this line and a number of others you might find useful:

```csh
cp /proj/hydrosci_ws/FEHM_ws/fehmTutorial/templates/.cshrc ~
```

This template .cshrc file also allows you to use MATLAB on the Linux network. If you are not using the template, simply add “addpackage matlab” to your own .cshrc file instead. Once you have all this set up, close and reopen all terminals so that the changes can take effect.
***

## Commands and usage
**TODO(dustin):** review Table 1, probably want to add python, conda, etc.

Table 1 summarizes the commands you can type into terminal, the software they refer to, and which part of the process they’re used for:
| Command | Software | Purpose |
| ------- | -------- | ------- |
| matlab | MATLAB | Preprocessing, Postprocessing |
| lagritl | LaGriT | Mesh generation |
| gmvl | GMV | Mesh generation, Preprocessing, Postprocessing |
| gofehml3 | FEHM | Simulation |

# II. Mesh generation
To run an FEHM simulation, you will first need to construct a **mesh** (or "grid").
* A mesh consists of **nodes** and **elements**.
* Nodes are points in your model domain where properties are assigned and are where heat and fluid flow, temperature, pressure, etc. are calculated by the model.
* Elements form the connections between nodes, and define how fluid and heat can flow in the simulation.
    * In 2D, typical elements are **triangles** (connecting 3 nodes).
    * In 3D, typical elements are **tetrahedra** (or “tets”; connecting 4 nodes).
* You may also see references to **cells** while working with FEHM. These are node-centered regions that each node effectively represents.
    * The borders of each cell are defined halfway between one node its connected neighbors, along edges defined by elements.
* See [FEHM documentation](https://lanl.github.io/FEHM/) and its references for more information on finite volume representations and voronoi cells.

## Setting up a working directory
To start, you’ll need to set up a working directory for your FEHM simulations, a working directory for this tutorial, and a mesh directory. 

1. Create directories for the tutorial

    ```zsh
    mkdir ~/FEHM
    mkdir ~/FEHM/tutWork
    mkdir ~/FEHM/tutWork/mesh
    ```

1. Copy the tutorials' LaGriT input file into your working directory

    ```zsh
    cd ~/FEHM/tutWork/mesh
    cp /proj/hydrosci_ws/FEHM_ws/fehmTutorial/templates/box.lgi .
    ```

    * Note the “.” at the end of the second line, this means “here”.
    * This command is saying to copy this file (box.lgi) to the current working directory, which is the `mesh` directory.

1. Open your copy of the file in your text editor (e.g. by typing: `emacs box.lgi`).
    * Do not edit this file for the moment, we’ll just take a look at what a LaGriT input file entails.

## Anatomy of .lgi files
At the top “box.lgi”, you'll find a short comment block describing the mesh, followed by blocks of commands.
* This is a good structure to follow; these files are hard to read so any organization goes a long way!
* Note that empty lines are commented with `*`, this is required and LaGriT will fail without them.
    * This behaves exactly the same as if you typed each line of the file into LaGriT manually.
* Because of the above, empty lines must be commented with `*`.
    * **Important:** LaGriT will fail if empty lines are not commented.

It is highly recommended to open up the [LaGriT manual](http://lagrit.lanl.gov/manual.shtml) and use it to look up commands as you go through this section. This is a valuable reference and definitely worth bookmarking as well. The point of looking up commands as you go is to help demystify LaGriT, better understand what each command does, and start learning how you might modify things for your own purpose in the future.

### Mesh
The first commands create and select a **mesh object**, which is a variable that stores all of the future work that we will do on this particular mesh (including nodes, elements, etc):

```
* ----
* MESH
* ----
cmo / create / 10km_mesh
cmo / select / 10km_mesh
cmo / setatt / 10km_mesh / ipolydat / no
```

### Definitions

* This is a series of variable declarations that we will use later.
* Most of these define the heights of various layers in the mesh.
* These numbers could be hard-coded into the later commands, but keeping these consistent is difficult.
    * It is generally much better to define all numbers you might use in one place.
    * If you later change your mind, or repurpose this mesh for another use, you’ll have a much easier time making changes.

```
* -----------
* DEFINITIONS
* -----------
define / xmin / 0.
define / xmax / 10000.
define / ymin / 0.
define / ymax / 10000.
*
define / sf / 4000.
define / sbi / 3550.
define / aq_base / 2950.
*
define / sed_mid / 3800.
define / sed_bot / 3575.
define / aq0-300_top / 3525.
define / aq0-300_bot / 3325.
define / aq300-600_top / 3175.
define / aq300-600_bot / 3025.
define / base_top / 2875.
define / base_mid1 / 2100.
define / base_mid2 / 1400.
define / base_bot / 0.
```

### Pointsets
* **Pointsets** are groups of points that we place at explicitly defined locations.
* These will eventually become nodes, and can be created directly in groups defined by simple geometries (boxes, spheres, cones, etc.). * Complex shapes, like our box with higher resolution within the aquifer region, can be built from multiple pointsets.
* Note the use of `&` to break up long commands into multiple lines.
    * LaGriT fails when single lines exceed 79 characters, so these are necessary to stay well below this limit.

```
* ---------
* POINTSETS
* ---------
* Sediment main
createpts / xyz / 21 21 2 / &
           xmin ymin sf / &
           xmax ymax sed_mid / 1 1 1
*
* Sediment bottom
createpts / xyz / 41 41 1 / &
           xmin ymin sed_bot / &
           xmax ymax sed_bot / 1 1 1
*
* Aquifer 0-300m
createpts / xyz / 41 41 5 / &
           xmin ymin aq0-300_top / &
           xmax ymax aq0-300_bot / 1 1 1
*
* Aquifer 300-600m
createpts / xyz / 41 41 2 / &
           xmin ymin aq300-600_top / &
           xmax ymax aq300-600_bot / 1 1 1
*
* Basement top
createpts / xyz / 21 21 1 / &
           xmin ymin base_top / &
           xmax ymax base_top / 1 1 1
*
* Basement mid1
createpts / xyz / 11 11 1 / &
           xmin ymin base_mid1 / &
           xmax ymax base_mid1 / 1 1 1
*
* Basement mid2
createpts / xyz / 6 6 1 / &
           xmin ymin base_mid2 / &
           xmax ymax base_mid2 / 1 1 1
*
* Basement bottom
createpts / xyz / 6 6 1 / &
           xmin ymin base_bot / &
           xmax ymax base_bot / 1 1 1
```

### Surfaces and Regions
* **Surfaces** are two-dimensional features (planes in this example), which we define to subdivide the model domain into separate **regions**.
* **Regions** are usually three-dimensional features that define some volume of space.
    * These are often defined as being inside, outside, or between surfaces.
    * In our example we create regions for the sediment, aquifer, and underlying non-aquifer basement rocks.
* Regions can coexist and overlap without issue; it is possible for a single point to exist within two or more regions at the same time.
* Note that, while pointsets will eventually become nodes for FEHM, surfaces and regions are purely geometric constructions in LaGriT that are not explicitly represented in FEHM.

```
* --------
* SURFACES
* --------
surface / s_sf / intrface / plane / &
    0., 0., sf / 100., 0., sf / 100., 100., sf /
surface / s_sbi / intrface / plane / &
    0., 0., sbi / 100., 0., sbi / 100., 100., sbi /
surface / s_aq_base / intrface / plane / &
    0., 0., aq_base / 100., 0., aq_base / 100., 100., aq_base /
*
*
* -------
* REGIONS
* -------
region / r_sed / gt s_sbi and le s_sf
region / r_aq / lt s_sbi and gt s_aq_base
region / r_base / lt s_aq_base
```

### Material regions

* Material regions (or **mregions**) determine which material type is assigned to the nodes within.
    * Material type is later used to assign physical properties to nodes (rock properties, permeability, thermal conductivity, etc.).
    * Because of this, mregion definitions significantly impact our simulations and should therefore be defined carefully.
* Unlike regions, mregions cannot overlap (though they can share a common border)
    * Overlapping mregions will cause LaGriT to fail.
* While LaGriT does allow for nodes to be placed on the interface between mregions, this can create problems in FEHM and generally results in a headache.
    * Until you are working well beyond this tutorial, you should avoid placing nodes on interfaces between mregions.

```
* ---------
* M-REGIONS
* ---------
* SEDIMENT
mregion / m_sed / r_sed
mregion / m_aq / r_aq
mregion / m_base / r_base
```

#### Materials in FEHM
It is important to remember during mesh generation that only information that FEHM ultimately receives is in terms of nodes, elements, and cells. Since the cell associated with each node extends to the halfway point between it and the next node, boundaries between distinct parts of the model domain (sediment and the aquifer, for instance) are effectively drawn halfway between bordering nodes – not at the exact location of the interface between mregions. For example, if you have two nodes at heights of 10 m and 20 m, placing the border between sediment (top) and aquifer (bottom) mregions at 12 m, 15 m , or 19 m all have identical results: the node at 20 m will be a sediment node and the node at 10 m will be an aquifer node, with the effective interface between their two cells being at 15 m.

### Cleanup
The last section handles the material assignments as well as connecting and saving the mesh.

* The first two commands remove any points within 2.0 meters of each other
    * This cleans up duplicates created where two pointsets overlap
* `setpts` is an important command that tells LaGriT to set material types for each node based on the mregion it is in.
* `connect / noadd` connects the grid (defining tetrahedra) based on the node geometry
    * This will *not* add additional nodes to improve the aspect ratio of tets in the grid.
* `resetpts / itp` searches the mesh and flags interior and exterior nodes
    * This will be crucial for setting boundary conditions as well as some pre- and post-processing.
* Finally, the two “dump” commands save files for use by FEHM and for GMV.

```
* -------
* CLEANUP
* -------
filter / 1 0 0 / 2.0
rmpoint/compress
setpts
*
connect / noadd
settets
resetpts / itp
*
dump / gmv / box.gmv / 10km_mesh
dump / fehm / box / 10km_mesh / ascii
*
finish
```

## Running LaGriT
Now that you know what goes into a LaGriT input file, it’s time to run it. In a terminal, while in the same folder as the .lgi file, feed the input file into LaGriT by typing:

```zsh
lagritl < box.lgi
```

This will generate a number of files and spit out a lot of information into your terminal screen. If you haven’t edited the file, there shouldn’t be any errors, but it is good practice to look through this output anyway to check for obvious errors. If you prefer to review this in your text editor, the same output that hit your terminal is also saved as a text file called “outx3dgen” in the same folder. Other than checking for obvious errors, I also typically check for a line near the end that says something like: *****Zero Negative Coefficients ******. This refers to the connectivity of the mesh, and should generally not contain negative coefficients; if you see something else here you should reevaluate your grid, clean up your transitions from low resolution to high, and try to fix places where tetrahedra look strange. This is not an exact science, but negative coefficients in your mesh can lead to numerical problems later and should not be ignored.

With LaGriT finished, we can use the GMV output (box.gmv) to view the mesh. Later, when we’re ready to move on to pre-processing, we’ll use the majority of the remaining files that were written to set up our FEHM simulations.

## Whirlwind tour of GMV
There is a GMV manual in the “documentation” folder, but will walk you through some of its basic functionality. Note that GMV works best with a three-button mouse - with only two or one button, you can't implement much of the re-rendering functionality (zoom, pan, spin images). While in the terminal, and ideally in the same directory as the .gmv file, type:

```zsh
gmvl &
```

The “&” is important here because it allows us to continue using the terminal while working in GMV. Once GMV loads, you can use the mouse to select box.gmv, which should load in a few seconds. Once the mesh loads, you can use the left, right, and middle mouse buttons to rotate, zoom, and pan. You should take some time to get used to this, as it is very unlikely that this control scheme will be intuitive to you. 

The first thing you should do in GMV is to check “Edges” in the Cells panel, then click “Color By” and click “Node Field”. Close the Color By panel and click “Apply” in the Cells panel. This gives you a view of the outside of your grid with material colors assigned by nodes. You can also experiment with turning off “Faces” to see just the tetrahedral mesh, but this can get very cluttered in 3D. I should also mention that GMV has a slightly different nomenclature to LaGriT and FEHM – namely that when GMV says “cells” it is referring to LaGriT’s tetrahedral elements, and when it says “polygons” it is referring to LaGriT’s node-centered cells. This can be confusing, so we generally stick to LaGriT and FEHM’s definitions for nodes, elements, and cells for most of our communication.

To display nodes, click on “Display -> Nodes” in the top menubar. In the Nodes panel, check “Nodes” and “Apply”.  You can also turn on node numbers by checking “Numbers” in the Nodes panel. The nodes are quite small by default, but can be sized-up by going to “Ctrl-2 -> Point Size” in the menubar. Next, you can get nodal information through “Calculate -> Query Data”, and checking “Get Node Data From Screen”. While this is enabled, you cannot rotate, zoom, or pan, but you can use your mouse to get detailed information about each of the nodes you click on – including the distance between the last two clicked nodes. Note that nodes must be turned on for this to work, even if they are left at the small default point size.

Lastly, it is often useful to cut away part of the mesh to see what it going on inside. This can be done with “Ctrl-3 -> Subset -> Nodes, Cells, Tracers”.  With this panel, you can type in (or use sliders) to set the minimum and maximum area to display. There are a number of other useful commands (see the GMV manual for these, or experiment on your own), but these few should get you started.
