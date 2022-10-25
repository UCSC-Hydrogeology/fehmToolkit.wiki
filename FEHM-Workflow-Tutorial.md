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
1. software setup
1. mesh generation
1. preprocessing
1. simulation
1. postprocessing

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

## System shell
Now we should understand some basics about your system shell.

* The "system shell" is a basic programming language for interacting with your computer via a terminal.
* There are many shells, and they have changed over the years. Most are compatible with both Mac and Linux.
* You should know which shell you are using, you can find out by running:

    ```zsh
    echo $SHELL
    ```

* The response should be something like `/bin/zsh`, which would mean you are running `zsh`
    * Common shells include (from newest to oldest): `zsh`, `bash`, `tcsh`, `csh`
* Each shell has it's own configuration file, which runs a list of commands when you open a new terminal
    * These reside in your home directory (`~`) with a filename based on the shell:
        * i.e. `~/.zshrc`, `~/.bashrc`, `~/.tcshrc`, `~/.cshrc`
    * We will need to modify yours later, so make note of which pertains to you

