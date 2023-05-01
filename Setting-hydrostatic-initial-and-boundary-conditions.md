This document details how to generate hydrostatic conditions for a domain. It makes use of FEHM throughout, to ensure pressures and temperatures align with the model's other outputs.

We prefer using FEHM for this task rather than streamlining the process into a single tool. For the reasoning on this, please see: [Why deprecate initial_pressure and ipres utilities?](wiki/Why-deprecate-initial_pressure-and-ipres-utilities%3F)

# Overview of procedure
We will set up a sequence of coupled runs in FEHM, each with carefully chosen properties and macros aimed at establishing stable hydrostatic conditions within the domain. Each step consists of one or more runs, all of which are coupled, and builds on the output of the previous steps. This how-to provides example files that you can try yourself, or you can use your own model domain.

The following is a high-level overview of the procedure:

1. **Create a cold hydrostat**
    1. Initialise temperature and pressure to uniform values throughout.
    1. Hold pressure constant at a single node, allowing fluid to enter or escape.
    1. Run FEHM until the domain equlibrates to hydrostatic pressures relative to the fixed node.
    1. Perform additional runs with lower permeability as needed to suppress any spurious flow.
1. **Create a warm hydrostat**
    1. Make a new run based on the output from the cold hydrostat run, with the same configuration.
    1. Add basal heat flow as you would in a research run.
    1. Run FEHM until the domain settles around the new thermal conditions.
    1. Perform additional runs with lower permeability as needed to suppress convection.
1. **Create research runs**
    1. Make a new run based on the output from the warm hydrostat run, with the same configuration.
    1. Set boundary conditions according to research needs.
        * Typically, this means holding pressure and temperature at the seafloor only.
    1. Set permeability according to research needs.
        * Note: high permeability zones may need additional runs with intermediate values to "ease into" the change.

# Mesh setup
First we need a grid. If you have your own already, you can skip this section, otherwise the following steps will get you set up with the tutorial grid.

1. Create a working directory and copy the LaGriT input from `fehmToolkit`:

    ```zsh
    mkdir ~/work
    mkdir ~/work/mesh
    cp ~/code/fehmToolkit/tutorial_files/box.lgi ~/work/mesh/box.lgi
    ```

1. Run LaGriT to create the mesh:

    ```zsh
    cd ~/work/mesh
    lagritl < box.lgi
    ```

1. Make a link to the water properties lookup file:

    ```zsh
    ln -s ~/code/fehmToolkit/tutorial_files/nist120-1800.out ~/work/nist120-1800.out
    ```

# Cold hydrostatic runs
We start by making a new run directory from our mesh using `fehmtk`. After, we will create configuration for a cold hydrostatic run and start FEHM.

## Create a cold run directory

1. Activate `fehmtk`.

    ```zsh
    cd ~/work
    conda activate fehmtk
    ```

1. Create a new run, appending top and bottom zones:

    ```zsh
    fehmtk run_from_mesh mesh cold nist120-1800.out --run_root cold --append_zones top bottom
    ```

## Configure the cold run

### Assign rock properties
We need to modify the generated `config.yaml` file to assign rock properties. Our goal is to set most rock properties according to research needs, but we will override the permeabilty with a single low value everywhere. We will also omit any flow or heat flux configuration for this run.

1. Open `~/work/cold/config.yaml` in your text editor.
    * This is the file we will modify.
1. Open `~/code/fehmToolkit/tutorial_files/hydrostat/config_cold.yaml` in your text editor to use as a reference.
    * The values here are for the tutorial grid, but the format can be a guide even when using your own.
1. Remove the `OPTIONAL` top-level configs and their nested values.
    * This includes `heat_flux_config`, `flow_config`, and others.
    * We only want to keep `rock_properties_config`, `files_config`, and their nested values.
1. Remove the `OPTIONAL` entries in the `files_config`.
    * This should be `flow`, `heat_flux`, and `initial_conditions`.
    * None of these apply to this run.
1. Delete the `REQUIRED__` prefix from all remaining keys.
    * Tip: find and replace in your text editor may help here.
1. Fill in the `rock_properties_config` with appropriate values.
    * See the [Run configuration specification](https://github.com/UCSC-Hydrogeology/fehmToolkit/wiki/run-configuration-specification#rock-properties-config-required) for supported property configs and syntax.
    * If using the tutorial grid, you can copy the entire `rock_properties_config` directly from the `config_cold.yaml` reference file.
    * Note that we will override the permeability in the FEHM input file, so what we set here is somewhat arbitrary.
1. Save `config.yaml` once everything is set correctly.
1. Run `rock_properties`

    ```zsh
    fehmtk rock_properties ~/work/cold/config.yaml
    ```

### Configure FEHM input
Now we need to set up the FEHM input file specifically for a cold hydrostatic run. This entails leaving all boundaries closed to heat and fluid flow, setting the same temperature and permeabilty everywhere, and fixing a single node to a known pressure. The rest of the domain will then equilibrate to hydrostatic pressures around the one we have chosen.

1. Open `~/work/cold/cold.dat` in your text editor.
    * This is the file we will modify.
1. Open `~/code/fehmToolkit/tutorial_files/hydrostat/cold.dat` in your text editor to use as a reference.
    * The values here are for the tutorial grid, but the format can be a guide even when using your own.
1. Replace the `init` macro with `pres`:

    ```
    pres
    1 0 0 50.0 2.0 1
    0
    ```

    * This initialises the entire domain to the same starting pressure and temperature ($50\ MPa$ and $2{\degree}C$ in the example, respectively).

1. Add a `hflx` macro to apply constant temperature boundaries at the top and bottom:

    ```
    hflx
    -4 0 0 2.0 1.e6
    -5 0 0 2.0 1.e6
    0
    ```

    * This example sets constant temperature boundaries in zone 4 and 5.
    * Ensure the zone numbers refer to the top and bottom zones appended to the in the `_material.zone` file.
    * Ensure the fluid temperature matches that set in the initial conditions.

1. Add a `flow` macro to set a single node to a predetermined pressure:

    ```
    flow
    221 221 1 26.0 -2.00000 0.25
    0
    ```

    * The example above sets node 221 to $26 MPa$ at $2{\degree}C$.
    * Take care with the pressure you select here.
        * The pressure should be selected according to research needs.
        * Ensure that the value will not result in hydrostatic pressures above or below it to go out of bounds of your lookup table.
    * Ensure the fluid temperature matches that set in the initial conditions.
    * Note that you may need to adjust the final parameter (0.25 here) if your grid spacing is significantly different the tutorial grid.

1. Set `sol` for a coupled run:

    ```
    sol
    1 -1
    ```

1. Replace the `ctrl` and `time` macros with appropriate values for a coupled run with slow fluid flow.
    * The reference file contains sensible default values.
1. Add an equation of state macro to use the water properties lookup file:

    ```
    eos
    5  0  0
    21.  50.  997.   0.0   -0.45  0.23   0.0  4.2e-03  5.5e-04  0. 0.
    0.1  20.  1.29   0.     0.    2.5   0.     0.1     2.e-4   0. 0.
    ```

1. _Replace_ the existing `perm` macro with one setting a constant value.

    ```
    perm
    1 0 0 1.0e-15 1.0e-15 1.0e-15
    0
    ```

    * By replacing the reference to `cold.perm`, FEHM will ignore the values there entirely, using this constant value instead.

1. Replace the comment at the top of the file with one that describes the run.

### Run FEHM


***
TODO: review below, include necessary context in steps above or create new discussion

TODO: write instructions for running FEHM

TODO: copy file to mundu and test on box grid.


    * $T$ constant for top and bottom zones (enforced with `hflx` macro)
    * $P$ constant at a single node (enforced with `pres` macro)
        * TODO: consider a utility to set for all nodes at the modal z value in top zone
    * Permeability set to a moderate value everywhere (e.g. $10^{-15} m^2$) with `rock_properties` utility

Run a fully-coupled, cold simulation, with temperatures held constant and identical at top (seafloor) and bottom of the domain. By doing this, and adding no heat at the base, we end up with a simulation domain that has the same temperature throughout, and FEHM calculates pressures accordingly. 
- The initial simulation, starting from "scratch" (with no initial conditions from another simulation), should be run with an intermediate permeability assigned to all nodes throughout the domain (assume 10-15 m2). For this initial simulation, user specifies a value of pressure at a single node at the seafloor boundary, and other pressures are bootstrapped by FEHM based on this value. Call this a "CH" simulation (cold hydrostatic). [NB: We could fix pressure at multiple seafloor nodes, might help to speed completion of this and later hydrostatic simulations. This could be facilitated with a new utility, discussed later.]
- Run a restart simulation using results from the initial CH simulation, but with a lower permeability, reduced by 100x (10-17 m2). This might be sufficient to have generated a true CH pressure field, including at the seafloor, but good to repeat with permeability lower by 100x again (10-19 m2) to be sure. Also need to be sure that correct properties are used throughout, so we get the right thermal gradient through sediment etc. 
- For the above, good to compare both T and P fields between CH simulations, to verify conditions are stable and as expected - there can be a small amount of internal T drift, at least at first, but eventually everything should stabilize.
- FYI, I ran a test to compare run time with two CH approaches: fix seafloor and base temperatures versus fix all temperatures in entire grid. For some reason, the former runs faster by about 3x, not sure why. So, setting seafloor and base temperatures to the same, low value seems to be the best approach. 

# Second run
    * Normal heat input at bottom (use heat_in to set this)
    * Permeability set uniform everywhere, choose moderate value (e.g., 10-15 m2, same as previous)
    * Use CH as initial condition, but to do this, need to manually create an IAP file BEFORE running mkfehmdir. This will lock the seafloor pressure as desired.


Use the initial CH simulation, with permeability 10-15 m2, as an initial condition to run a warm hydrostatic (WH) simulation. This requires removing the constant-T lower boundary and applying an appropriate amount of heat input at the base. Moderate permeability is needed to allow excess pressures created by adding heat at the base to escape, but will result in sluggish convection, so not hydrostatic (yet). We also fix seafloor pressures to be those from the (stable) CH simulation, using the flow macro to keep these constant in the new WH simulation.
- Restart WH simulation with lower permeability throughout, 10-17 m2. This should get close to a truly hydrostatic case. Confirm this with one more restart, with permeability everywhere of 10-19 m2. [NB: A utility to compare P and/or T conditions between simulations will help with verifying that we have achieved the desired, stable, WH conditions.]
- Phil had previously suggested that we could go straight to the WH simulation from scratch, without running CH first. The problem with this is that even with careful application of pres and flow macros, we can end up with seafloor pressures from the WH case that are not right because they tend to drift a bit. It is better to start with CH, then use that simulation to fix seafloor pressures for the WH case and going forward to all other simulations. 

# Third run
    * P and T constant at top only (enforced with flow and hflx macros)
    * Normal heat input at bottom (same as previous)
    * Permeability set according to research needs (rerun rock_properties)
    * Each new run (including first) uses reset_zones to set top pressures to those in .ini

Using intermediate or final WH simulation for initial condition, start a series of simulations in which permeabilities are assigned correctly. Sediment properties vary with depth, basement units are assigned according to goals. 
- In general, best to  not change permeabilities in the basement aquifer by more than 100x between simulations. So, if WH simulation used for initial conditions had 10-17 m2 throughout, could use real sediment properties, assign some basement rocks to be 10-15 m2, get to dynamic equilibrium. Then restart again from last result, ramping up basement permeability as needed to 10-13 m2. From there, probably best to change to ≥10-12 m2, etc by 10x with each restart. 

	Most parts to the workflow above can be accomplished with existing Matlab tools, particularly mkfehmdir, with one key exception: instead of running ipres, take the output from the CH simulation, copy fin file --> iap file, then edit new iap file so that it has correct format (block of saturation, block of pressure, nothing else). This needs to be done after the CH simulation is complete, and before running mkfehmdir to create the initial WH simulation, because mkfehmdir takes the seafloor pressures from the iap file and applies these values to the seafloor when it creates an ini file. Thus we need to create an iap file outside of ipres to make this work. We need to carry over the seafloor pressure from CH because subsequent WH (or fully coupled and flowing) simulations may suffer from a bit of seafloor pressure drift - using the seafloor pressure from CH going forward helps to assure that the CH condition is maintained as desired. 

