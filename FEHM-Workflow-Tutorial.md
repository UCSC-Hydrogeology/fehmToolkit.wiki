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

    1. For `tcsh` or `csh`:

        ```csh
        setenv PATH ~/bin:$PATH
        ```

1. Save the file.
1. Close and reopen all terminals to force the changes to take effect.
1. Try one of the commands (e.g. `lagritl` or `gmvl`) to test it all works.
    1. **Note:** don't run this test while `~/bin` is your current directory, since that would work regardless of your PATH setup!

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
