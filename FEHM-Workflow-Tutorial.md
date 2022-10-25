# FEHM Workflow with `fehmtk`
**Note on target audience:**
* This tutorial is part of the on-boarding for members of the UCSC Hydro Group who wish to learn how to run simulations of subseafloor hydrothermal circulation in FEHM (Finite Element Heat and Mass).
* This tutorial may still be valuable to you if this doesn't perfectly describe you; just be aware that this was written with a specific group in mind, and will therefore make reference to lab-specific issues and practices.

## Overview
This is a step-by-step tutorial describing an entire modeling workflow using `LaGriT`, `FEHM`, and `fehmtk`.

It will take you through numerous steps, from grid generation to post-processing, with asides to explain why things are done in a particular way where relevant. The core tools required (`LaGriT`, `FEHM`, and `fehmtk`) all support Windows, Mac, and Linux, so this tutorial should be system agnostic. That said, we recommend that you work directly on one of the lab group's Linux workstations (e.g. `noni`, `mundu`, or `morinda`). These already have much of the required software installed and is also where you'll do most of your FEHM simulations for research.

Setting up FEHM and running a simulation comprises five main parts:
1. software setup
1. mesh generation
1. preprocessing
1. simulation
1. postprocessing

We'll start with a set of initial files for a simple example involving a 10km x 10km x 4km box, intended to represent a piece of upper ocean crust. Much of the design and decision making that normally go into configuring effective simulations has been done for you, which should help speed things along the first time. By the end, you will have a mesh and completed conductive and coupled simulations, which you can use as a starting point before taking on more complex modeling problems.
