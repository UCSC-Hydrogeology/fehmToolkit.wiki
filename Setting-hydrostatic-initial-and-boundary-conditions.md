Description of problem, why we need it, what results are used for (models + post-processing). Why not a single tool? Link to [Why deprecate initial_pressure and ipres utilities?](wiki/Why-deprecate-initial_pressure-and-ipres-utilities%3F)

# Overview of procedure
Bullet point overview, high level describing each run while omitting details like specific commands.

The general approach recommended going forward is to use FEHM to do a lot of the calculation work in deriving hydrostatic pressures for subseafloor simulations, both within domains and at the seafloor. Doing this correctly requires these careful steps, once the simulation domain is complete, and will benefit from a few utilities to aid in creation of input files for FEHM.

TODO: make below more concise
* Run 1 (cold hydrostat; coupled):
    * T constant for top and bottom zones (enforced with hflx macro)
    * P constant at a single node (enforced with pres macro)
        * May use utility to set for all nodes at the modal z value in top zone that are also at same elevation (need to test if useful)
    * Permeability set uniform everywhere, chose moderate value (e.g., 10-15 m2, use rock_properties to set this)
* Run 2 (warm hydrostat; coupled):
    * P and T constant at top only (enforced with flow and hflx macros)
    * Normal heat input at bottom (use heat_in to set this)
    * Permeability set uniform everywhere, choose moderate value (e.g., 10-15 m2, same as previous)
    * Use CH as initial condition, but to do this, need to manually create an IAP file BEFORE running mkfehmdir. This will lock the seafloor pressure as desired.
* Run 3+ (research runs; coupled):
    * P and T constant at top only (enforced with flow and hflx macros)
    * Normal heat input at bottom (same as previous)
    * Permeability set according to research needs (rerun rock_properties)
    * Each new run (including first) uses reset_zones to set top pressures to those in .ini

# First run
Run a fully-coupled, cold simulation, with temperatures held constant and identical at top (seafloor) and bottom of the domain. By doing this, and adding no heat at the base, we end up with a simulation domain that has the same temperature throughout, and FEHM calculates pressures accordingly. 
- The initial simulation, starting from "scratch" (with no initial conditions from another simulation), should be run with an intermediate permeability assigned to all nodes throughout the domain (assume 10-15 m2). For this initial simulation, user specifies a value of pressure at a single node at the seafloor boundary, and other pressures are bootstrapped by FEHM based on this value. Call this a "CH" simulation (cold hydrostatic). [NB: We could fix pressure at multiple seafloor nodes, might help to speed completion of this and later hydrostatic simulations. This could be facilitated with a new utility, discussed later.]
- Run a restart simulation using results from the initial CH simulation, but with a lower permeability, reduced by 100x (10-17 m2). This might be sufficient to have generated a true CH pressure field, including at the seafloor, but good to repeat with permeability lower by 100x again (10-19 m2) to be sure. Also need to be sure that correct properties are used throughout, so we get the right thermal gradient through sediment etc. 
- For the above, good to compare both T and P fields between CH simulations, to verify conditions are stable and as expected - there can be a small amount of internal T drift, at least at first, but eventually everything should stabilize.
- FYI, I ran a test to compare run time with two CH approaches: fix seafloor and base temperatures versus fix all temperatures in entire grid. For some reason, the former runs faster by about 3x, not sure why. So, setting seafloor and base temperatures to the same, low value seems to be the best approach. 

# Second run
Use the initial CH simulation, with permeability 10-15 m2, as an initial condition to run a warm hydrostatic (WH) simulation. This requires removing the constant-T lower boundary and applying an appropriate amount of heat input at the base. Moderate permeability is needed to allow excess pressures created by adding heat at the base to escape, but will result in sluggish convection, so not hydrostatic (yet). We also fix seafloor pressures to be those from the (stable) CH simulation, using the flow macro to keep these constant in the new WH simulation.
- Restart WH simulation with lower permeability throughout, 10-17 m2. This should get close to a truly hydrostatic case. Confirm this with one more restart, with permeability everywhere of 10-19 m2. [NB: A utility to compare P and/or T conditions between simulations will help with verifying that we have achieved the desired, stable, WH conditions.]
- Phil had previously suggested that we could go straight to the WH simulation from scratch, without running CH first. The problem with this is that even with careful application of pres and flow macros, we can end up with seafloor pressures from the WH case that are not right because they tend to drift a bit. It is better to start with CH, then use that simulation to fix seafloor pressures for the WH case and going forward to all other simulations. 

# Third run
Using intermediate or final WH simulation for initial condition, start a series of simulations in which permeabilities are assigned correctly. Sediment properties vary with depth, basement units are assigned according to goals. 
- In general, best to  not change permeabilities in the basement aquifer by more than 100x between simulations. So, if WH simulation used for initial conditions had 10-17 m2 throughout, could use real sediment properties, assign some basement rocks to be 10-15 m2, get to dynamic equilibrium. Then restart again from last result, ramping up basement permeability as needed to 10-13 m2. From there, probably best to change to ≥10-12 m2, etc by 10x with each restart. 

	Most parts to the workflow above can be accomplished with existing Matlab tools, particularly mkfehmdir, with one key exception: instead of running ipres, take the output from the CH simulation, copy fin file --> iap file, then edit new iap file so that it has correct format (block of saturation, block of pressure, nothing else). This needs to be done after the CH simulation is complete, and before running mkfehmdir to create the initial WH simulation, because mkfehmdir takes the seafloor pressures from the iap file and applies these values to the seafloor when it creates an ini file. Thus we need to create an iap file outside of ipres to make this work. We need to carry over the seafloor pressure from CH because subsequent WH (or fully coupled and flowing) simulations may suffer from a bit of seafloor pressure drift - using the seafloor pressure from CH going forward helps to assure that the CH condition is maintained as desired. 

