### Caveats and disclaimers
**Target audience:**
* This tutorial is part of the on-boarding for members of the UCSC Hydro Group who wish to learn how to run simulations of subseafloor hydrothermal circulation in FEHM (Finite Element Heat and Mass).
* This tutorial may still be valuable to you if this doesn't perfectly describe you; just be aware that this was written with a specific group in mind, and will therefore make reference to lab-specific issues and practices.

**System type**
* The core tools required (LaGriT, FEHM, and `fehmtk`) all support Windows, Mac, and Linux, so this tutorial should be mostly possible on all systems (with some tweaks to commands for Windows users). Note that GMV is only available for Linux, so visualisation steps will need to be skipped.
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
* If you want more, there are a number of "zines" that give a great friendly introduction to these topics:
    * [Really Friendly Command Line Intro](https://hellowebbooks.com/learn-command-line/) by Hello Web Books (free)
    * [Bite Size Zines](https://wizardzines.com/) by Julia Evans ($$)

## Text editor
Next you will need a proper text editor.

* **Important:** Word processors like Word and OpenOffice are NOT acceptable solutions.
* Whatever you choose must be suitable for technical work, as the exact placement of whitespace and punctuation are important for working with FEHM and in programming more generally.
* [Emacs](https://www.gnu.org/software/emacs/) is a good option, as it is commonly used by the lab group and included on the Linux workstations.
    * Alternatives for Linux systems include [nano](https://www.nano-editor.org/) and [Vim](https://www.vim.org/), though the latter is particularly unintuitive if you haven't used it before.
* Modern options for use outside the lab workstations include [SublimeText](https://www.sublimetext.com/) or [VS Code](https://code.visualstudio.com/).

## Core software
You will need current versions of FEHM, LaGrit, GMV, and the `gofehml3` shell script in your system PATH.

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
Now we should understand some basics about your system shell. We'll need this to add the `~/bin` to your system PATH, so we can easily access the software we just copied over.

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

## Python setup
### Install and configure Anaconda
To start, we need install install a system for managing virual environments. The option we'll use in this tutorial is [Anaconda](https://www.anaconda.com/).

1. If you are on the UCSC Linux network you do not need to install this yourself, simply run the following to set it up:

    ```zsh
    module load anaconda3
    ````

    * If installing elsewhere, simply [download Anaconda](https://www.anaconda.com/products/distribution#Downloads) from the website like any other software.

1. Initialize `conda`, replacing `MY_SHELL` with the name of your shell (i.e. `bash`, `zsh`, etc.):

    ```zsh
    conda init MY_SHELL
    ```

    * We worked out the name of your shell previously, in the [System shell](#system-shell) section.

1. Close all terminal windows and reopen for the changes to take effect.

Your prompt should now start with `(base)`, which means that you are currently using your `base` Python environment.

In general, it is best to avoid installing any packages into `base`, so you always have something clean to fall back to in case other environments get into a bad state. Instead, create additional environments for each project or use case you have, and install software in those; we'll do this soon.

### Install `fehmtk`
We'll download the most recent version of `fehmtk` from GitHub and set it up as a Git repository on our local system. We'll do this via the [`git clone` command](https://git-scm.com/docs/git-clone). Git comes pre-installed on most systems, so we should be able to jump right in:

1. Make a new directory to store your copy of code from Github (I'm choosing `code`, but you can choose whatever you like):

    ```zsh
    mkdir ~/code
    ```

1. Clone `fehmtk`:

    ```zsh
    cd ~/code
    git clone git@github.com:UCSC-Hydrogeology/fehmToolkit.git
    ```

    * This puts your copy of the code into the current directory, so the `cd` beforehand is important.
    * (Optional) If you need to set up access to make changes to the main version of `fehmtk`, see the [how-to guide](wiki/Getting-set-up-with-Git-and-GitHub#setting-up-access-to-make-changes) on this. This may also help if you run into errors when running the clone command.

1. Create a new virtual environment with Conda:

    ```zsh
    conda create -n fehmtk python=3.9
    ```

1. Activate your new virtual environment:

    ```zsh
    conda activate fehmtk
    ```

1. Change directory into the cloned `fehmtk` repository, and install it into your virtual environment:

    ```zsh
    cd ~/code/fehmToolkit
    pip install -e ".[all]"
    ```

1. Test this has all worked by trying to access the `fehmtk` help menu:

    ```zsh
    fehmtk -h
    ```

1. Note that, for future sessions, you'll have to activate your environment with `conda activate fehmtk` before using the toolkit.

That's all! You now have a working installation of Python, Anaconda, and `fehmtk`.

## MATLAB setup
Before `fehmtk` was developed, most of the processing for FEHM simulations was done in MATLAB. If you need access to these legacy scripts, have a look at the group's [MATLAB Setup Instructions](https://docs.google.com/document/d/1tRGImqU_o8rga1P2xFAAhMv0u1QDgZdscgpCHB6_Kjw/edit?usp=sharing).

## Commands and usage
**Table 1.** Software commands and usage
| Command | Software | Purpose |
| ------- | -------- | ------- |
| lagritl | LaGriT | Mesh generation |
| gofehml3 | FEHM | Simulation |
| gmvl | GMV | Mesh generation, Preprocessing, Postprocessing |
| fehmtk | FEHM Toolkit | Preprocessing, Postprocessing |
| conda | Anaconda | Python environment and package management |
| git | Git | Downloading `fehmtk`, version control |
| matlab | MATLAB | Legacy toolkit |

# II. Mesh generation
To run an FEHM simulation, you will first need to construct a **mesh** (or "grid").
* A mesh consists of **nodes** and **elements**.
* Nodes are points in your model domain where properties are assigned and are where heat and fluid flow, temperature, pressure, etc. are calculated by the model.
* Elements form the connections between nodes, and define how fluid and heat can flow in the simulation.
    * In 2D, typical elements are **triangles** (connecting 3 nodes).
    * In 3D, typical elements are **tetrahedra** (or “tets”; connecting 4 nodes).
* You may also see references to **cells** while working with FEHM. These are node-centered regions that each node effectively represents.
    * The borders of each cell are defined halfway between one node its connected neighbors, along edges defined by elements.
* See [FEHM's User Manual](https://lanl.github.io/FEHM/) and its references for more information on finite volume representations and voronoi cells.

## Setting up a working directory
To start, you’ll need to set up a working directory for your FEHM simulations, a working directory for this tutorial, and a mesh directory. 

1. Create directories for the tutorial

    ```zsh
    mkdir ~/tutwork
    mkdir ~/tutwork/mesh
    ```

1. Copy the tutorials' LaGriT input file into your working directory

    ```zsh
    cd ~/tutwork/mesh
    cp ~/code/fehmToolkit/tutorial_files/box.lgi .
    ```

    * Note the `.` at the end of the second line, this means “here”.
    * This command is saying to copy this file (`box.lgi`) to the current working directory, which is the `mesh` directory.

1. Open your copy of the file in your text editor (e.g. by typing: `emacs box.lgi`).
    * Do not edit this file for the moment, we’ll just take a look at what a LaGriT input file entails.

## Anatomy of LaGriT input (`.lgi`) files
It is highly recommended to open up the [LaGriT manual](http://lagrit.lanl.gov/manual.shtml) and use it to look up commands as you go through this section. This is a valuable reference and definitely worth bookmarking as well. The point of looking up commands as you go is to help demystify LaGriT, better understand what each command does, and start learning how you might modify things for your own purpose in the future.

At the top of `box.lgi`, you'll find a short comment block describing the mesh, followed by blocks of commands.
* This is a good structure to follow; these files are hard to read so any organization goes a long way!
* Note that empty lines are commented with `*`, this is required and LaGriT will fail without them.
    * This behaves exactly the same as if you typed each line of the file into LaGriT manually.
* Because of the above, empty lines must be commented with `*`.
    * **Important:** LaGriT will fail if empty lines are not commented.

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
It is important to remember during mesh generation that only information that FEHM ultimately receives is in terms of nodes, elements, and cells. Since the cell associated with each node extends to the halfway point between it and the next node, boundaries between distinct parts of the model domain (sediment and the aquifer, for instance) are effectively drawn halfway between bordering nodes – not at the exact location of the interface between mregions. For example, if you have two nodes at heights of 10m and 20m, placing the border between sediment (top) and aquifer (bottom) mregions at 12m, 15m, or 19m all have identical results: the node at 20m will be a sediment node and the node at 10m will be an aquifer node, with the effective interface between their two cells being at 15m.

### Cleanup
The last section handles the material assignments as well as connecting and saving the mesh.

* The first two commands remove any points within 2.0 meters of each other
    * This cleans up duplicates created where two pointsets overlap
* `setpts` is an important command that tells LaGriT to set material types for each node based on the mregion it is in.
* `connect / noadd` connects the grid (defining tetrahedra) based on the node geometry
    * This will *not* add additional nodes to improve the aspect ratio of tets in the grid.
* `resetpts / itp` searches the mesh and flags interior and exterior nodes
    * This will be crucial for setting boundary conditions as well as some pre- and post-processing.
* Finally, the two `dump` commands save files for use by FEHM and for GMV.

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
Now that you know what goes into a LaGriT input file, it’s time to feed the input file into LaGriT:

```zsh
cd ~/tutwork/mesh
lagritl < box.lgi
```

This will generate a number of files and dump a lot of information into your terminal. There shouldn’t be any errors, but it is good practice to look through this output anyway to check for obvious errors. If you prefer to review this in your text editor, the same output that hit your terminal is also saved as a text file called `outx3dgen` in the same folder.

It is also good practice to also check for the line: `*****Zero Negative Coefficients ******`. This refers to the connectivity of the mesh, which should generally not contain negative coefficients. If you see something else here you should reevaluate your grid, clean up your transitions from low resolution to high, and try to fix places where tetrahedra look strange. This is not an exact science, but negative coefficients in your mesh can lead to numerical problems later and should not be ignored.

With LaGriT finished, we can use the GMV output (`box.gmv`) to view the mesh. Later, when we’re ready to move on to pre-processing, we’ll use the majority of the remaining files that were written to set up our FEHM simulations.

## Whirlwind tour of GMV
This will walk you through some of the basic functionality of GMV. For a more complete description, see the [GMV manual](http://www.gmv-barracuda.com/doc.color.pdf).

A couple of important notes about GMV:
* GMV works best with a three-button mouse, as all three are used to navigate around the mesh (zoom, pan, spin).
    * If you're working with a Mac trackpad, you can enable a third button click in the system settings.
* GMV has a slightly different nomenclature to LaGriT and FEHM.
    * When GMV says “cells” it is referring to LaGriT’s tetrahedral elements.
    * When it says “polygons” it is referring to LaGriT’s node-centered cells.
    * To avoid confusion, we generally stick to LaGriT and FEHM’s definitions for nodes, elements, and cells for most communication.

### Getting a basic view
The following opens up GMV, and gives you a view of the outside of your grid with material colors assigned by nodes. The following should give you the tools you need to explore grids and do basic troubleshooting.

1. Open GMV

    ```zsh
    cd ~/tutwork/mesh
    gmvl &
    ```

    * `&` runs the process in the background, which allows us to continue using the terminal while GMV runs.
1. Once GMV loads, use the mouse to select `box.gmv`
1. Take a moment to learn the (unintuitive) controls
    1. Use left mouse to rotate
    1. Use right mouse to zoom
    1. Use middle mouse to pan
1. Open the `Cells` panel and check `Edges`
1. Open the `Color By` panel and check `Node Field`
    1. Close the `Color By` panel
1. Click `Apply` in the Cells panel
1. Experiment with turning off `Faces` to see inside the tetrahedral mesh, but this can get very cluttered in 3D so probably best to leave off for now.

### Nodes and Query Data
Now experiment with turning on node information:
1. Click on `Display` -> `Nodes` in the top menubar.
1. In the Nodes panel, check `Nodes` and `Apply`.
    1. Try turning on node numbers by checking `Numbers` in the Nodes panel.
        1. Switch them back off if you find this too cluttered.
1. Click on `Ctrl-2` -> `Point Size` in the menubar.
    1. Increase the size of the nodes a bit

We can also get information for specific nodes on the screen:
1. Click `Calculate` -> `Query Data`
    1. Check `Get Node Data From Screen`
1. While this is enabled, click on a few nodes to get detailed information about each.
    1. Note it also shows the distance between the last two clicked nodes.
    1. Keep in mind that nodes must be turned on for this to work.

### Cutting away the grid
Cut away part of the mesh to see what is going on inside:
1. Click `Ctrl-3` -> `Subset` -> `Nodes, Cells, Tracers`
    1. Inside this panel, use sliders or type to set the minimum and maximum area to display.

# III. Preprocessing
Setting up an FEHM simulation requires the following preprocessing steps to be completed first:
* Specify initial conditions
* Specify boundary conditions
* Assign rock properties
* Configure FEHM input

We generally refer to two different types of simulations when we work in FEHM: **conductive** and **coupled**. Conductive simulations are simpler, so we'll start there, but it's good to highlight some of the differences here:
* Conductive simulations
    * Solve equations for heat transport only
    * Ignores fluid flow entirely
    * Runs much faster than coupled simulations
    * Useful as an initial test of a new mesh
    * Provides a baseline to which later simulations can be compared
    * Results are insensitive to initial conditions
        * Allows us to do simple things (e.g. assign 2°C everywhere)
* Coupled simulations
    * Solve linked heat- and fluid-flow equations simultaneously
    * Good representations of seafloor flow problems that include both heat and fluid flow
    * Runs much slower than conductive simulations
    * Determining initial conditions can be tricky

## Fluid properties
For any FEHM simulations to work, we need to specify the fluid properties over the pressure and temperature ranges relevant to our problem. Since the subseafloor environment is something of a special case, we need to use a lookup table with the right property ranges, derived from NIST property tables. Other lookup tables can be generated for different property ranges, but the group uses a general one that works for most applications.

Since this is a sizable file, each user typically only keeps one copy of this and creates links to it for each new simulation. For now, copy the lookup table to your FEHM directory:

```zsh
cp ~/code/fehmToolkit/tutorial_files/nist120-1800.out ~/tutwork
```

## Making a run directory
1. Start by moving to one folder above our `mesh` directory and ensuring our `fehmtk` environment is active:

    ```zsh
    cd ~/tutwork
    conda activate fehmtk
    ```

1. Have a look at which commands are available under `fehmtk`:

    ```zsh
    fehmtk --help
    ```

1. Look at the `help` for the `run_from_mesh` command:

    ```zsh
    fehmtk run_from_mesh --help
    ```

    * We want to create a new run directory for a conductive run called `cond`, based on the grid we built in `mesh`
    * Try to work out how we might do that from the help, then move to the next step

1. Call `run_from_mesh`:

    ```zsh
    fehmtk run_from_mesh mesh cond nist120-1800.out --run_root cond --append_zones top bottom
    ```

This command creates the new directory and copies a number of files from our mesh directory that are necessary to the operation of FEHM. Along the way, these files are renamed to have the same root specified (i.e. `cond.stor`). It also creates a link to the water properties file, and generates a template run configuration file (`config.yaml`, more on this soon).

Have a look at the log printed to the terminal, and familiarize yourself with the specific actions the command took. Note that two zones (`top` and `bottom`) were added to the material zones file; this is a result of the `--append_zones` option we passed, we typically do this because these zones are often useful when we set boundary conditions.

Next, look at the `fehmtk` [command reference](wiki/Command-reference). This is essentially just a stale copy of the information found in `fehmtk --help`, but it can be useful to see everything all at once.

Lastly, note the `Suggested next steps:` section, we'll be working through each of these shortly.

## Using `config.yaml`
One of the files created is `cond/config.yaml`. This is the main file for controling how `fehmtk` operates for this specific run. It is here that we'll specify details like rock properties and boundary conditions. You will usually need to fill out most of this yourself before continuing, but for now let's just have a quick look before copying over a prefilled file:

1. Open `config.yaml` in your text editor (e.g. `emacs cond/config.yaml`).
    1. Look at the `files_config` section.
        * This is how `fehmtk` knows where each of the key files are.
        * Some of these don't yet exist; `fehmtk` will use these filenames when it writes them.
    1. Notice the various entries starting with `TYPE__`.
        * Each needs to be replaced with real values of the relevant data type to be valid.
    1. Notice the `REQUIRED__` and `OPTIONAL__` markers.
        * These let the user know which entries are required, but the CAPS__ pieces must all be removed before using the config. Optional blocks can be removed entirely.
1. Now copy over the prefilled version to continue the tutorial:

    ```zsh
    cp ~/code/fehmToolkit/tutorial_files/config_cond.yaml ~/tutwork/cond/config.yaml
    ```

1. Open the new file.
    1. Look through some of the new configuration.
        * Take a few minutes trying to work out what each section is doing.
        * The [`fehmtk` readme](https://github.com/UCSC-Hydrogeology/fehmToolkit#configuration) provides details on this file's specification.
1. Close the file without making changes.

## File types
**Table 2.** FEHM and related file types
| Name/Extension | Created by | Description |
| ------- | -------- | ------- |
| .area | LaGriT | List of external nodes and cross-sectional areas in xyz |
| _sca_node.avs | FEHM | Scalar output at all nodes, saved infrequently throughout simulation as well as at the beginning and end |
| _vec_node.avs | FEHM | Vector output at all nodes, saved infrequently throughout simulation as well as at the beginning and end |
| .chk | FEHM | Confirmation of data and files read at FEHM start |
| .cond | fehmtk&nbsp;rock_properties | Thermal conductivity by node in xyz |
| config.yaml | *user* | fehmtk configuration file, specifies how preprocessors operate |
| .dat | *user* | Main FEHM control file. Used to specify files to read, boundary conditions, output type and frequency, and runtime parameters |
| .err | FEHM | Save of FEHM console output during runtime |
| .fehm(n) | LaGriT | List of node numbers and coordinates, followed by element numbers and constituent nodes in each |
| .files | fehmtk&nbsp;run_from_mesh | List of filenames to be used by FEHM |
| .fin | FEHM | Temperature, saturation, and pressure output for all nodes, updated whenever .avs output is saved and at end |
| .flow | fehmtk&nbsp;flow | Flow file for use with FLOW macro, setting depth-dependent hydrostatic boundary condition at mesh top |
| .gmv | LaGriT | Visualization file for use with GMV or Paraview |
| .hflx | fehmtk&nbsp;heat_flux | Heatflux file for use with HFLX macro, setting heatflow input at mesh bottom |
| .hist | FEHM | Output at every timestep for nodes specified in .dat file |
| .iap | fehmtk&nbsp;hydrostat | Initial ambient pressure file, list of hydrostatic pressure by node based on ambient thermal conditions |
| .ini | fehmtk&nbsp;run_from_run | Temperature, saturation, and pressure initial conditions for all nodes. Format is identical to .fin file |
| .lgi | *user* | LaGriT input control file, specifies mesh generation |
| .out | FEHM | Summary output for FEHM simulation behavior |
| .perm | fehmtk&nbsp;rock_properties | Permeability by node in xyz |
| .ppor | fehmtk&nbsp;rock_properties | Compressibility by node (scalar) |
| .rock | fehmtk&nbsp;rock_properties | Grain density, specific heat, and porosity by node |
| .stor | LaGriT | Node volume and mesh connectivity data for all nodes |
| .wpi | fehmtk&nbsp;run_from_mesh | Water properties input file, typically a link to NIST table |
| _material.zone | LaGriT | List of material zones and all constituent nodes; includes materials and any additional specified zones (faults, conduits, etc.) |
| _outside.zone | LaGriT | List of zones describing external surfaces of the mesh, and all constituent nodes |

## Boundary conditions
In FEHM, the default boundary condition is closed to heat and fluid flow. That is, if you do nothing at all, the boundaries of the model domain will not allow any heat or fluid to pass into or out of the model. This is exactly how we want to set up the side boundaries of our box, so that part is done already! Since we’re starting with a conductive (heat-flow only) simulation, the only two boundary conditions left to set are heat flow on the top and bottom of the domain. Boundary conditions are always defined in the FEHM input (or `.dat`) file, though in more complex cases we refer to a separate file for the details.

### Dirichlet (constant value) top boundary
We'll start with a simple **Dirichlet** (constant value) boundary condition: 2°C across the entire top boundary. Since this is relatively straightforward, we can prescribe the boundary condition directly in FEHM’s input (`.dat`) file. We'll set this boundary later (see [Configure FEHM input](#configure-fehm-input)), but for now let's just try to understand how we would set a heat flux boundary condition:

```
hflx
-4 0 0 2.0 1.e6
0
```

The first line starts the “hflx macro”, which continues until it is ended with a 0. Between these, can make any number of assignments to nodes or zones. In this case, a single line is enough, which specifies that Zone 4 is to be set to 2.0°C. Zone numbers were determined earlier during our work with LaGrit, by the order that we defined `mregions` (sediment, aquifer, then basement). Zones 4 and 5 were added later when we ran `fehmtk run_from_mesh`. Zones can overlap, each node can be a member of more than one zone, and all of this information is managed in the `cond_material.zone` file.

### Neumann (constant rate) bottom boundary
The bottom of the model domain will follow a **Neumann** (constant rate) boundary condition, but we’ll need to specify the rate of heat input individually for each node.

We have a command (`fehmtk heat_flux`) which assigns heat input to the bottom boundary as a function of node coordinates. This command uses configuration specified in the `config.yaml` file under `heat_flux_config`; we reviewed this file in general earlier but it's worth opening it up again and having a look at this part specifically (e.g. `emacs ~/tutwork/cond/config.yaml`). In this case, the `heat_flux_model` used is for `crustal_age`, which assumes a lithospheric cooling curve to determine heat input as a function of x (one of the horizontal dimensions in our mesh). Heat flux models are defined [here](https://github.com/UCSC-Hydrogeology/fehmToolkit/blob/main/fehmtk/preprocessors/boundary_models.py) with documentation in-line.

Once you're happy with the configuration, run the command:
```zsh
fehmtk heat_flux ~/tutwork/cond/config.yaml
```

This will generate a `.hflx` file for FEHM to use, including a node-by-node prescription of heat input in megawatts. We still need to reference this file in the main FEHM input file for it to be used, but we'll come back to this later.

## Rock properties
Next, we assign rock properties to nodes in our mesh through use of the `fehmtk rock_properties` command. This will use configuration found in the `config.yaml` file under `rock_properties_config` to generate `.cond`, `.perm`, `.ppor`, and `.rock` files (see [Table 2](#file-types) for details).

Open up the file and take a moment to look through this section again before continuing (e.g. `emacs ~/tutwork/cond/config.yaml &`). Rock property models are defined [here](https://github.com/UCSC-Hydrogeology/fehmToolkit/tree/main/fehmtk/property_models) with documentation in-line.

Once you're happy with the configuration, run the command:
```zsh
fehmtk rock_properties ~/tutwork/cond/config.yaml
```

## Configure FEHM input
The main file used to specify how our FEHM simulation will proceed is the FEHM input (or `.dat`) file. A simple template was generated earlier when we created our conductive run directory, open it up now to have a look (e.g. `emacs ~/tutwork/cond/cond.dat &`). In this file you can see an overall description, followed by a number of named commands known as **macros** or **control statements**. Each of these are used to specify the behaviour of different aspects of the simulation. The file names here have been populated to match the file references found in `config.yaml`.

Note that many of the macros currently contain comments; it is up to the user to replace these with real configuration and add any additional macros required to define your simulation. For this tutorial, we'll copy over a prefilled version instead:

```zsh
cp ~/code/fehmToolkit/tutorial_files/cond.dat ~/tutwork/cond/
```

### Anatomy of FEHM input (`.dat`) files
Open the new `.dat` file in a text editor (e.g. `emacs ~/tutwork/cond/cond.dat &`) so we can go over some of the macros found there. Note that macros can be called more than once, with cumulative effect (as is done with `node` and `hflx`).

At this point, it’s probably a good idea to familiarize yourself with [FEHM's User Manual](https://lanl.github.io/FEHM/). Once there, click through to `Macros`, then `cont`, and you’ll find a verbose description of the syntax and usage for the first macro we'll encounter. As we proceed, you should take a moment to look up each macro as they come up.

#### Control statement `cont`
The `cont` macro creates AVS-formatted “contour files”, which are saves of the simulation state for all nodes at infrequent intervals. At a minimum, you should specify temperature, pressure, and velocity, though a number of other useful outputs are available as well. Since these files can be quite large, it is best to aim for at most 10-20 of these to be saved during the entire simulation (unless you are planning to build an animation). The save interval is specified at the top, and is currently set to save every 10,000 time steps (the maximum allowed for this simulation), and to create an additional save after 10 million years of simulation time – ensuring that we’ll get 10 contour outputs over the duration of this simulation, plus one for the initial state.

#### Control statements `sol` and `node`
Next is the `sol` statement, which specifies the type of solution required and designates this example as a conductive simulation. Beyond this is the “node” control statement, which specifies which nodes will be monitored at every time step (temperature and pressures for these will be recorded in the `.out` and `.hist` files). You can locate relevant node numbers visually in GMV or by exploring the grid with `fehmtk` in [interactive mode](#interactive-analysis).

#### Control statements `time` and `ctrl`
The `time` macro specifies the duration of the simulation (100 million years in this case), the initial timestep (typically quite small, to ensure stability) and the maximum number of time-steps allowed. After this is the `ctrl` macro, which specifies the parameters for and type of solver, the number of dimensions, and the direction of gravity. This macro also sets the maximum timestep and how rapidly timesteps are allowed to grow; make a note that these reside counterintuitively within `ctrl` rather than `time. Thankfully, most of the parameters in this file are fairly well-calibrated for our use, so many simulation only require altering the two options related to timesteps.

#### Initial and boundary conditions (`init`, `hflx`, etc.)
The initial conditions are set with the `init` statement, in this case specifying uniform 2°C temperatures and 25 MPa everywhere in the domain. After this are a number of control statements that specify the material properties throughout the mesh: `perm`, `rock`, `cond`, and `ppor`. Note that these refer to files that we created earlier with `fehmtk rock_properties`. Note that the lines in this file are what actually set these properties, though the details for each is referenced from a separate file.

The next statement, `hflx`, sets the heat-flow boundary conditions for the simulation. We use two separate calls of the same control statement, once to set the top boundary condition and once to set the bottom. The first case is simple enough to write directly in the control file, and matches what was discussed earlier in [Boundary conditions](#boundary-conditions). The second boundary condition is more complex, so it references the file we generated earlier in a similar way to that used for rock properties.

#### Wrapping up
Lastly, the FEHM control file must always end with `stop`, followed by a blank line. This final line is important, and omitting it can cause FEHM to fail to run or throw a segmentation fault. This is a pretty striking example of a more general truth: FEHM and LaGriT are quite fickle about format. When you start doing your own work in these programs, I highly recommend that you test any edits you make to these template files frequently. If you make small changes and check them each time, you will be much more likely to identify what is causing the problem.

# IV. Simulation
## Running your first simulation
With all of the preprocessing done, and the FEHM input file set up correctly, running the simulation is fairly straightforward:

```zsh
cd ~/tutwork/cond
gofehml3
```

The `gofehml3` command refers to a shell script that we copied to your `~/bin` directory during [Software setup](#software-setup), which allows FEHM to run in the background. The most important part of this is that it means that you can log out or sign off (if accessing the Linux network remotely) and FEHM will continue to run.

### Monitoring processes with `top`
To check if your run is still running, use the `top` command:

```zsh
top
```

This opens up an auto-updating view of processes that are running on the current machine. One of them should say `fehm` and have your user name associated with it. Note the `PID` next to it; this is a unique process ID for referencing this particular FEHM run. It is a good idea to keep a running log of each run you start, including at the very least the PID, the run directory, and the machine it is running on. This will become crucial later on when you run many simulations at a time. If for any reason you need to stop a process, simply type `kill PID` in the terminal; but let’s let this run finish. To get out of `top`, simply hit `ctrl-c`. The whole simulation will likely take only about a minute, so don’t be concerned if the process stops on its own.

### Monitoring FEHM output
The first way to monitor your run as it goes is to open up the output file that FEHM creates in the run directory (`cond.out` in this case). This is a summary of the run that will update every 10 timesteps by default (set by the `time` macro), and includes basic info on simulation time and each of the nodes we specified to monitor via the `node` macro. A similar file, `fehmn.err`, is largely a more verbose version of the same thing, but can be useful when something goes wrong. Have a look at each of these files now.

Another useful file is the history file (`cond.hist` in this case), which contains a running log of time as well as pressure and temperature for each of the monitored nodes at every timestep. The format of this file makes it somewhat difficult to parse by eye, but you can use `fehmtk history` to generate plots of the data:

```zsh
fehmtk history ~/tutwork/cond/config.yaml
```

Wait until the simulation finishes before proceeding. You can check this through the history file, or by looking for the very clear banner that FEHM places at the end of the `.out` and `.err` files including an end date and time – when this appears you know you’re done. The key outputs from a finished run are the restart (or `.fin`) file, and the contour output (or `.avs`) files; see [Table 2](#file-types) for details.

## Running additional simulations
We often want to start additional runs based on the results of previous ones. This can be done as a way to simply continue the previous simulation, or to experiment with other rock properties or boundary conditions with the benefit of a previously established dynamic steady-state. These are often called "restart" simulations, regardless of whether any changes are made to the run configuration.

### Setting up a restart simulation
We will be setting up a restart based on our previous output, and will be converting the conductive solution into initial conditions coupled simulation to treat both heat and fluid flow.

It is important to note that the conductive simulation did not use pressure at all. So, while the output files (`.fin`, `.avs`) include pressure information, you should remember that these numbers are not meaningful. Instead, we should use a hydrostatic pressure state that is consistent with the temperature values we just determined. Arriving at these hydrostatic conditions is usually a multi-step process (described here **TODO(dustin):** link HOWTO), but for this tutorial we will copy over a prefilled initial state instead.

1. Create a new directory from a previous run:

    ```zsh
    cd ~/tutwork
    fehmtk run_from_run cond/config.yaml p15 --run_root p15 --reset_zones top
    ```

1. Copy over the prefilled initial state (tutorial only)

    ```zsh
    cp ~/code/fehmToolkit/tutorial_files/p15.ini ~/tutwork/p15/p15.ini
    ```

After the conductive run, we typically choose more descriptive folder names; in this case “p15” to indicate a permeability of $10^{-15} m^2$ in the aquifer layer. Note that this command also brings copies of existing rock property and boundary condition files (.rock, .perm, .hflx, etc.), so we only need to regenerate those if we want something to change.

Finally, note the `--reset_zones top` in the first command. This resets the pressure values in the specified outside zones to whatever they were in the previous run's .ini file. This is important where boundary conditions are being held, as it prevents their pressure values from slowly drifting between runs.

#### Fluid flow boundary conditions
Since this is a coupled model, we need to set the fluid flow boundary conditions. For this example, we'll do this for the top of the model domain, leaving the others implicitly as no-flow boundaries. We do this by using `fehmtk flow`, which sets the initial pressure of specific nodes according to the configuration. This is especially convenient when we have sloped surfaces on the top boundary, which may require different pressures, but also works for simpler cases.

1. Open the configuration file for the new run (e.g. `emacs ~/tutwork/p15/config.yaml`)
1. Add a flow file under `files_config`:

    ```yaml
      flow: p15.flow
    ```

1. Add the following block to the end of config:

    ```yaml
    flow_config:
      boundary_configs:
      - boundary_model:
          kind: 'open_flow'
          params:
            input_fluid_temp_degC: 2
            aiped_to_volume_ratio: 1.0e-08
        outside_zones: ['top']
    ```

    * This sets all nodes on the top of the mesh to a constant pressure (Diriclet) boundary condition.
    * The parameteters control the temperature and rate of fluid injection used to maintain the pressure.
1. Save the file
1. Generate the flow file to enforce our boundary condition:

    ```zsh
    fehmtk flow ~/tutwork/p15/config.yaml
    ```

#### FEHM input changes
We need to make a number of changes to the FEHM input file in order to convert it to a coupled run. There a quite a few, but it's worth going through the exercise of altering this file yourself. Follow along by looking up each macro in [FEHM's User Manual](https://lanl.github.io/FEHM/), this will help to better understand the changes you are making.

1. Open the FEHM input file for the new run (e.g. `emacs ~/tutwork/p15/p15.dat`)
1. Update the `sol` (solution) macro to read:

    ```
    sol
    1    -1
    ```

    * This is the main switch to enable a coupled solution
1. Add a call to the `eos` (equation of state) macro, after `ctrl` and before `stop`:

    ```
    eos
    5  0  0
    21.  50.  997.   0.0   -0.45  0.23   0.0  4.2e-03  5.5e-04  0. 0.
    0.1  20.  1.29   0.     0.    2.5   0.     0.1     2.e-4   0. 0.
    ```

    * The first number (`5`) tells FEHM to use the NIST lookup table for water properties.
    * The rest are not used when using a lookup table, but we tend to fill them in with sensible values anyway.
    * This could actually be added anywhere in the file, we're only being specific here to avoid confusion.
1. Remove the call to the `init` macro completely.
    * FEHM will default to using the initial conditions specified in `config.yaml` and `fehmn.files`, which we set up earlier as `p15.ini`.
1. Add a call to the `flow` macro, after the `ppor` macro and before the first `hflx`:

    ```
    flow
    file
    p15.flow
    ```

    * This sets the constant pressure top boundary condition that we configured earlier.
    * This could actually be added anywhere in the file, we're only being specific here to avoid confusion.
1. Reduce the total simulation time in the `time` macro:
    * This is the second number on the first line:
        * `365e8` -> `365e5`
    * Shorter simulation times are typical of coupled runs, which take significantly longer in real-time to run.
1. Alter the timing details in the `ctrl` macro:
    * Reduce the timestep multiplier (second number on the fifth line):
        * `2.0` -> `1.1`
    * Reduce the maximum time step size (last number on the fifth line):
        * `365e5` -> `200000`
1. Reduce the interval between contour output (`.avs`) in the `cont` macro:
    * This is the last number on the first line:
        * `365e7` -> `365e4`
1. If you are unsure about any of these changes, check what you have against the [prefilled template](https://github.com/UCSC-Hydrogeology/fehmToolkit/blob/main/tutorial_files/p15.dat).
1. Save the file

That's it! The run is now fully configured and set to perform a coupled simulation.

### Running our coupled restart simulation
Once the setup is complete, initiating the simulation is exactly the same as it was for our previous run:

Note: this command is currently failing, with a `cannot normalize, stopping` error. **TODO(dustin):** work this out and fix tutorial to avoid this error.

```zsh
    cd ~/tutwork/p15
    gofehml3
```

You can track the simulation as described above ([Monitoring processes with `top`](#monitoring-processes-with-top), [Monitoring FEHM output](#monitoring-fehm-output)). This is a relatively simple setup, and should run to completion in 5-10 minutes.

# V. Post-processing
## Summarizing a simulation with `fehmtk`
The `summary` and `compare` commands both produce CSVs with detailed output on your grid and model's final state variables. The history command produces plots of the model's properties over time, and can be particularly useful in diagnosing a model while it is still running. Have a look at the [Command reference](wiki/command-reference) for more details on how to run each of these. These commands also support interactive analysis via the `--interact` flag, as described below.

## Interactive analysis
Some commands, post-processors in particular, support interactive analysis via the `--interact` flag. If this is set, the command will drop into an [IPython](https://ipython.org/) session before exiting, giving you direct access to the data available to that command.

IPython provides you with all of the normal Python functionality, plus [additional commands called "magics"](https://ipython.readthedocs.io/en/stable/interactive/magics.html) that are useful for interactive analysis, such as `%whos` for listing variables or `%ls`/`%pwd` for quick filesystem interactions. These can be invoked with the `%` symbol or without, as long as the command names don't clash with existing variable names.

Much of the important data will be in the form of [Pandas DataFrames](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html), which powerful containers for tabular data. These allow you to slice, interrogate, group, read/write, and otherwise use your data. There is something of a learning curve, but Pandas has some excellent getting-started [tutorials](https://pandas.pydata.org/pandas-docs/stable/getting_started/intro_tutorials/index.html) that you can use to get going with your run data.

You may also come across `fehmtk` specific FEHM objects, which are containers for FEHM data like the `Grid`, `Node`, or `Zone`. Each of these has properties and attributes you can access (e.g. `node.x` or `zone.number`), as well as methods you can use like functions (e.g. `grid.get_nodes_in_outside_zone('top')`). Have a look at the [code on GitHub](https://github.com/UCSC-Hydrogeology/fehmToolkit/tree/main/fehmtk/fehm_objects) to find out what is available on each.

## 3D visualization
Simulation output, whether rock properties or temperature/pressure fields, are best visualised in dedicated tools for this purpose. GMV and ParaView are two such tools, both of which are accessible in the lab. We used GMV earlier during grid building, but can also read in properly formatted simulation output for display. ParaView is a more powerful tool, including better control, a nicer display, and functionality for things like partial transparency and movies. Unfortunately, preparing a simulation for display in ParaView is somewhat more time-consuming, and the program itself has a significant learning-curve. Speak with a senior member of the lab to get an idea on how to get started with 3D visualization.