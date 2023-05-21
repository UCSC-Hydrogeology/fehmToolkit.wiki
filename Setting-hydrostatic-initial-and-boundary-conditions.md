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

**Note:** replace `code` with the location where you store cloned repositories.

1. Run LaGriT to create the mesh:

    ```zsh
    cd ~/work/mesh
    lagritl < box.lgi
    ```

1. Make a link to the water properties lookup file:

    ```zsh
    ln -s ~/code/fehmToolkit/tutorial_files/nist120-1800.out ~/work/nist120-1800.out
    ```

# 1. Cold hydrostatic runs

We start by making a new run directory from our mesh using `fehmtk`. After, we will create configuration for a cold hydrostatic run and start FEHM.

## Create a cold run directory

1. Activate `fehmtk`:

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
    * These values are for the tutorial grid, but the format can be a guide even when using your own.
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
1. Run `rock_properties`:

    ```zsh
    fehmtk rock_properties ~/work/cold/config.yaml
    ```

### Configure FEHM input
Now we need to set up the FEHM input file specifically for a cold hydrostatic run.
* **Cold:** We start by setting the same temperature everywhere, with constant temperature boundaries at the top and bottom to ensure the entire domain stays at the same low temperature.
* **Hydrostatic:** We leave all boundaries closed to fluid flow and fix a single node to a known pressure. Setting a low fixed permeability everywhere allows the rest of the domain to then equilibrate to hydrostatic pressures around the fixed node.

1. Open `~/work/cold/cold.dat` in your text editor.
    * This is the file we will modify.
1. Open `~/code/fehmToolkit/tutorial_files/hydrostat/cold.dat` in your text editor to use as a reference.
    * These values are for the tutorial grid, but the format can be a guide even when using your own.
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

1. Replace the `ctrl` and `time` macros with appropriate values for a coupled run with limited fluid flow.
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
1. Save the file.

## Run FEHM
1. With the configuration set, run FEHM as normal:

    ```zsh
    cd ~/work/cold
    gofehml3
    ```

1. Monitor the run and check the outputs when it completes successfully.
1. Use `fehmtk` or separate tools to check that the output is as expected (constant temperature, hydrostatic pressures).

## (Optional) Additional cold hydrostatic runs
Results from the previous are sufficient as a basis for the warm hydrostat runs. This section is useful if you want to use the cold hydrostat as a point of comparison for research runs.

We selected a fairly moderate permeability for the previous run in order to ensure a fast equilibration to hydrostatic conditions. It is possible that this could allow some fluid flow to remain, so we can perform additional runs with lower values to be confident that we have achieved hydrostatic conditions. We should also check at this point to ensure that our rock properties are set according to research needs.

1. Create a new run, based on the previous:

    ```zsh
    cd ~/work
    fehmtk run_from_run cold/config.yaml cold_restart_1 --run_root cold_restart_1
    ```

1. Open `cold_restart_1/config.yaml` in your text editor.
    1. Modify the rock properties (other than permeability) according to research needs. This ensures that results for e.g. sediment are comparable to research runs.
    1. Save the file.
1. Rerun `rock_properties` to capture the changes we made:

    ```zsh
    fehmtk rock_properties ~/work/cold_restart_1/config.yaml
    ```

1. Open `cold_restart_1/cold_restart_1.dat` in your text editor.
    1. Modify the `perm` macro with a ~100x lower permeabilty, e.g. $10^{-17}$.
    1. Save the file.
1. Run `FEHM`, monitor until complete:

    ```zsh
    cd ~/work/cold_restart_1
    gofehml3
    ```

1. Compare the output against the prevous run with `fehmtk` or other tools.
1. Repeat, lower permeability until the results are stable enough for your purposes.

# 2. Warm hydrostatic runs

We will use our cold hydrostatic run as a basis for the warm hydrostat. This provides a starting point that is already close to the warm hydrostat we want, and it provides appropriate cold hydrostatic pressures that we will hold fixed for the top boundary condition.

This run makes two significant deviations from the previous. Together, these modifications allow the temperatures to approach thermal equilibrium, and shift the reference point for pressure to that of the cold seafloor.

1. We add basal heat flow to the model and remove the fixed temperature boundary condition at the bottom of the domain.
2. We add a fixed pressure boundary at the top and remove the fixed pressure constraint at the single node we had used to generate the cold hydrostat.

## Create a warm run directory

1. Activate `fehmtk`:

    ```zsh
    cd ~/work
    conda activate fehmtk
    ```

1. Create a new run, based on the cold hydrostatic runs:

    ```zsh
    fehmtk run_from_run cold/config.yaml warm --run_root warm
    ```

    * **Note:** if you ran additional cold hydrostatic runs for stability, use one of these as a base instead.

## Configure heat and fluid flow

We will modify the run configuration to add the basal heat flow and add an open flow boundary at the top of the domain.

### Basal heat flow

1. Open `~/work/warm/config.yaml` in your text editor.
1. Fill in the `heat_flux_config` with appropriate values.
    * See the [Run configuration specification](https://github.com/UCSC-Hydrogeology/fehmToolkit/wiki/run-configuration-specification#heat-flux-config-optional) for supported property configs and syntax.
    * If using the tutorial grid, copy the following config:

        ```yaml
        heat_flux_config:
          boundary_configs:
          - boundary_model:
              kind: crustal_age
              params:
                crustal_age_sign: 1
                crustal_age_dimension: x
                spread_rate_mm_per_year: 28.57
                coefficient_MW: 0.367E-6
                boundary_distance_to_ridge_m: 60000
            outside_zones: ['bottom']
        ```

1. Add a heat flux file to the `files_config` section:

    ```yaml
    heat_flux: warm.hflx
    ```

1. Refer to `~/code/fehmToolkit/tutorial_files/hydrostat/config_warm.yaml` if anything is unclear.
1. Save `config.yaml` once everything is set correctly.
1. Run `heat_flux`:

    ```zsh
    fehmtk heat_flux ~/work/warm/config.yaml
    ```

    * This will warn that the generate file is not referenced in `warm.dat`, this is okay as we'll add it in a [subsequent section](#set-boundary-conditions-in-fehm-input).

### Open fluid flow seafloor boundary

1. Open `~/work/warm/config.yaml` in your text editor.
1. Fill in the `flow_config` with appropriate values.
    * See the [Run configuration specification](https://github.com/UCSC-Hydrogeology/fehmToolkit/wiki/run-configuration-specification#flow-config-optional) for supported property configs and syntax.
    * If using the tutorial grid, copy the following config:

        ```yaml
        flow_config:
          boundary_configs:
          - boundary_model:
              kind: open_flow
              params:
                aiped_to_volume_ratio: 1.0e-08
                input_fluid_temp_degC: 2
            outside_zones: [top]
        ```

1. Add a flow file to the `files_config` section:

    ```yaml
    flow: warm.flow
    ```

1. Refer to `~/code/fehmToolkit/tutorial_files/hydrostat/config_warm.yaml` if anything is unclear.
1. Save `config.yaml` once everything is set correctly.
1. Run `flow`:

    ```zsh
    fehmtk flow ~/work/warm/config.yaml
    ```
    * This will warn that the generate file is not referenced in `warm.dat`, this is okay as we'll add it in a [subsequent section](#set-boundary-conditions-in-fehm-input).

## Set boundary conditions in FEHM input
Now that we have the new boundary condition files, we need to set them in the FEHM input file. We will also need to remove the previous boundary conditions.

1. Open `~/work/warm/warm.dat` in your text editor.
1. Remove the `pres` macro and its values.
    * This is a restart run based on the previous, so we don't need to set the initial conditions here.
1. Set permeability to $10^{-15}$, if it isn't already.
1. In the `hflx` macro, remove the line referring to the bottom boundary.
    * For the tutorial grid, the line to remove looks like this:

        ```
        -5 0 0 2.0 1.e6
        ```
    * _Keep_ the line referring to the top boundary, we still need this.

1. Add a second instance of the `hflx` macro for the file we generated from our config:
    
    ```
    hflx
    file
    warm.hflx
    ```

1. Remove the existing `flow` macro and its values.
    * This previously held the pressure constant at a single node.

1. Add a new `flow` macro statement for the file we generated from our config:

    ```
    flow
    file
    warm.flow
    ```

1. Update the comment at the top of the file to one that describes the run.
1. Refer to `~/code/fehmToolkit/tutorial_files/hydrostat/warm.dat` if anything is unclear.
1. Save the file.

## Run FEHM
1. With the configuration set, run FEHM as normal:

    ```zsh
    cd ~/work/warm
    gofehml3
    ```

1. Monitor the run and check the outputs when it completes successfully.
1. Use `fehmtk` or separate tools to check that the output is as expected (constant temperature, hydrostatic pressures).

## (Optional) Additional warm hydrostatic runs
Results from the previous are sufficient as a basis for further research runs, but the initial conditions may reflect some fluid flow and therefore are not a true ambient hydrostat. This section is useful if you want a true ambient hydrostat, either as a point of comparison for research runs or because you want initial conditions with zero fluid flow.

We selected a fairly moderate permeability for the previous run in order to ensure a fast equilibration to hydrostatic conditions. This likely allows some fluid flow to remain, particularly when in domains with substantial input heat. We can perform additional runs with lower values to eliminate any remaining flow. We should also check at this point to ensure that our rock properties are set according to research needs.

1. Create a new run, based on the previous:

    ```zsh
    cd ~/work
    fehmtk run_from_run warm/config.yaml warm_restart_1 --run_root warm_restart_1 --reset_zones top
    ```

    * Note the use of `--reset zones`, see the discussion on this under [Research runs](#3-research-runs)

1. Open `warm_restart_1/warm_restart_1.dat` in your text editor.
    1. Modify the `perm` macro with a ~100x lower permeabilty, e.g. $10^{-17}$.
    1. Save the file.
1. Run `FEHM`, monitor until complete:

    ```zsh
    cd ~/work/warm_restart_1
    gofehml3
    ```

1. Compare the output against the prevous run with `fehmtk` or other tools.
1. Repeat, lower permeability until the results are stable enough for your purposes.
    * Running at $10^{-17}\ m^2$ should already be close to a truly hydrostatic case.
    * A second run at $10^{-19}\ m^2$ is useful in confirming that not much has changed.

# 3. Research runs

To create research runs, we only need to create a new run and set its rock properties according to research needs.

1. Create a new run, based on one of the previous ones (could be a warm restart or a cold hydrostat instead):

    ```zsh
    fehmtk run_from_run ~/work/warm/config.yaml my_research_run --run_root my_research_run --reset_zones top
    ```

    > **Using --reset_zones top**
    >
    > This time when we created our new run, we used an argument that we didn't use previously. This is very important, and will be used for all restart runs going forward (including research runs). This replaces the pressure values for the specified zones (`top` in this case) with values from the source run's _initial_ conditions, rather than its final output. This ensures that the pressures we determined during our cold hydrostatic runs cannot drift over time during each run. By doing this in each model from here forward, we ensure that the cold hydrostatic boundary is maintained and consistent throughout all of our runs.

    * If you use a cold hydrostat, remove `--restart zones top`, since you will want to use their results as your boundary conditions.
        * You may also need to modify the FEHM input file, see the section on creating a warm hydrostatic run from guidance on this.

1. Open `my_research_run/config.yaml` in your text editor and set the permeability according to research needs.

    > **Avoiding rapid permeability changes**
    >
    > In general, it is best to not change permeabilities in the basement aquifer by more than 100x between simulations. So the previous run used $10^{-17}\ m^2$, and our research goal is $10^{-13}\ m^2$, we should start with a run at $10^{-15}\ m^2$, get to dynamic equilibrium, and use it as a basis for our research run at $10^{-13}\ m^2$. If you need even higher values (i.e. $≥10^{-12}\ m^2$), smaller steps of ~10x are recommended.

1. If we changed anything in the previous step, rerun `rock_properties`:

    ```zsh
    fehmtk rock_properties ~/work/my_research_run/config.yaml
    ```

1. Open `my_research_run/my_research_run.dat` in your text editor.
1. Remove the `perm` macro and its values.
1. Add a new `perm` macro statement for the file we generated from our config:

    ```
    perm
    file
    my_research_run.perm
    ```

1. Save the file.

1. Run `FEHM`, monitor until complete:

    ```zsh
    cd ~/work/my_research_run
    gofehml3
    ```
