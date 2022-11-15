**Note:** This documentation is derived from the command help, and may be outdated.

For the most recent documentation, access the command help directly:
* `fehmtk -h`
* `fehmtk COMMAND_NAME -h`

# Commands overview
```
                        FEHM toolkit commands
    run_from_mesh       Create a new run directory from a LaGriT mesh
    run_from_run        Create a run directory from a previous run
    rock_properties     Generate rock properties from configuration
    heat_flux           Generate heat flux boundaries based on run configuration
    flow                Generate flow boundary conditions based on run configuration
    history             Summary plots of run history file
    summary             Summarize run's final output as CSV
    compare             Compare two run's final outputs as CSV
    append_zones        Append zones from one zone file to another, overwriting the target
    hydrostat           Calculate hydrostatic pressures from thermal state
    legacy_config       Create config.yaml from legacy configuration files (e.g. .hfi/.rpi/.ipi)
```

# run_from_mesh
```
usage: fehmtk run_from_mesh [-h] [--append_zones [APPEND_ZONES ...]] [--run_root RUN_ROOT]
                            [--grid_file GRID_FILE] [--storage_file STORAGE_FILE]
                            [--material_zone_file MATERIAL_ZONE_FILE]
                            [--outside_zone_file OUTSIDE_ZONE_FILE] [--area_file AREA_FILE]
                            mesh_directory target_directory water_properties_file

Create a run directory by copying files from a LaGriT mesh directory. Also generates template
configuration and FEHM input files, to be edited manually by the user.

positional arguments:
  mesh_directory        Mesh directory containing source files generated with LaGriT in `dump /
                        fehm` style
  target_directory      Destination run directory to be created
  water_properties_file
                        NIST lookup table (.out/.wpi) containing water properties; will be
                        static-linked rather than copied

optional arguments:
  -h, --help            show this help message and exit
  --append_zones [APPEND_ZONES ...]
                        Space-separated list of zone names or numbers for outside zones to
                        append to the material zone file; used to enable specifying outside
                        zones as boundary conditions in FEHM
  --run_root RUN_ROOT   Common root used to name run files (e.g. `my_run.dat`) with alternative
                        file extensions assigned to disambiguate files
  --grid_file GRID_FILE
                        Main grid (.fehm[n]) file; will be inferred from file names if not
                        provided
  --storage_file STORAGE_FILE
                        FEHM storage coefficients (.stor) file; will be inferred from file
                        names if not provided
  --material_zone_file MATERIAL_ZONE_FILE
                        Material (_material.zone) file; will be inferred from file names if not
                        provided
  --outside_zone_file OUTSIDE_ZONE_FILE
                        Boundary (_outside.zone) file; will be inferred from file names if not
                        provided
  --area_file AREA_FILE
                        Boundary area (.area) file; will be inferred from file names if not
                        provided
```

# run_from_run
```
usage: fehmtk run_from_run [-h] [--run_root RUN_ROOT]
                           [--reset_zones RESET_ZONES [RESET_ZONES ...] | --pressure_file
                           PRESSURE_FILE]
                           config_file target_directory

Create a run directory by copying files from an existing run. The final conditions file is
copied as initial conditions, with model time reset to 0.

positional arguments:
  config_file           Run configuration (config.yaml) file
  target_directory      Destination run directory to be created

optional arguments:
  -h, --help            show this help message and exit
  --run_root RUN_ROOT   Common root used to name run files (e.g. `my_run.dat`) with alternative
                        file extensions assigned to disambiguate files; names updated in copied
                        FEHM input file
  --reset_zones RESET_ZONES [RESET_ZONES ...]
                        Space-separated list of zone names or numbers referring to OUTSIDE
                        zones; pressures set to initial_conditions for nodes in specified zones
                        (MUTUALLY EXCLUSIVE with `--pressure_file`)
  --pressure_file PRESSURE_FILE
                        Pressure (.iap/.icp) file; pressure set to those in file for all nodes
                        (MUTUALLY EXCLUSIVE with `--reset_zones`)
```

# rock_properties
This command requires configuration to be set in a `config_file`. See the [run configuration specification](https://github.com/UCSC-Hydrogeology/fehmToolkit/wiki/Run-configuration-specification) for details on format and supported options.

```
usage: fehmtk rock_properties [-h] config_file

Generate rock properties files (rock_properties, conductivity, pore_pressure, permeability),
based on configuration under `rock_properties_config` in specified file. These files must be
referenced in FEHM input file to be used. See config documentation for available property
models.

positional arguments:
  config_file  Run configuration (config.yaml) file

optional arguments:
  -h, --help   show this help message and exit
```

# heat_flux
This command requires configuration to be set in a `config_file`. See the [run configuration specification](https://github.com/UCSC-Hydrogeology/fehmToolkit/wiki/Run-configuration-specification) for details on format and supported options.

```
usage: fehmtk heat_flux [-h] [--plot] config_file

Generate heat flux boundary condition file, based on configuration under `heat_flux_config` in
specified file. This file must be referenced in FEHM input file to be used. See config
documentation for available boundary models.

positional arguments:
  config_file  Run configuration (config.yaml) file

optional arguments:
  -h, --help   show this help message and exit
  --plot       Flag to plot 2D heat flux maps for outside zones; only supported when a single
               outside zone is used
```

# flow
This command requires configuration to be set in a `config_file`. See the [run configuration specification](https://github.com/UCSC-Hydrogeology/fehmToolkit/wiki/Run-configuration-specification) for details on format and supported options.

```
usage: fehmtk flow [-h] config_file

Generate fluid flow boundary condition file, based on configuration under `flow_config` in
specified file. This file must be referenced in FEHM input file to be used. See config
documentation for available boundary models.

positional arguments:
  config_file  Run configuration (config.yaml) file

optional arguments:
  -h, --help   show this help message and exit
```

# history
```
usage: fehmtk history [-h] [--last_fraction LAST_FRACTION] [--nodes NODES [NODES ...]]
                      [--fields FIELDS [FIELDS ...]]
                      config_file

Plot a time history of the run's properties at nodes, as recorded in the history file.

positional arguments:
  config_file           Run configuration (config.yaml) file

optional arguments:
  -h, --help            show this help message and exit
  --last_fraction LAST_FRACTION
                        Truncates plots, showing only last fraction of data (e.g., .5 displays
                        the last half, .2 the last fifth) (default: 0.9)
  --nodes NODES [NODES ...]
                        Space-separated list of node numbers, only plot these; defaults to all
                        nodes found in the history file (default: None)
  --fields FIELDS [FIELDS ...]
                        Space-separated list of fields, only plot these; wrap fields with
                        spaces in double-quotes (default: ['temperature(deg C)', 'total
                        pressure(Mpa)'])
  --interact            Flag to open an interactive session with data in memory
```

# summary
```
usage: fehmtk summary [-h] [--nodes NODES [NODES ...]] config_file output_file

Produce a summary of a run's final output, formatted as CSV with details for specified nodes.

positional arguments:
  config_file           Run configuration (config.yaml) file
  output_file           CSV output of properties at nodes to be written

optional arguments:
  -h, --help            show this help message and exit
  --nodes NODES [NODES ...]
                        Space-separated list of node numbers to inspect (default: nodes in
                        "node" macros in FEHM input file)
  --interact            Flag to open an interactive session with data in memory
```

# compare
```
usage: fehmtk compare [-h] [--nodes NODES [NODES ...]]
                      config_file compare_config_file output_file

Produce a comparison of two run's final outputs, formatted as CSV with details for specified
nodes.

positional arguments:
  config_file           Run configuration (config.yaml) file
  compare_config_file   Run configuration file for run to compare
  output_file           CSV output of node and state details to be written

optional arguments:
  -h, --help            show this help message and exit
  --nodes NODES [NODES ...]
                        Space-separated list of node numbers to inspect (default: nodes in
                        "node" macros in FEHM input file)
  --interact            Flag to open an interactive session with data in memory
```

# append_zones
```
usage: fehmtk append_zones [-h] source_file target_file zones [zones ...]

Append zones from one zone file to another, overwriting the target file with the combined data.
This is commonly used to add outside zones to a material zone file, to allow them to be
referenced by FEHM.

positional arguments:
  source_file  Source file for new zones to add
  target_file  Target file that new zones will be added to
  zones        Space-separated list of zone names or numbers to append

optional arguments:
  -h, --help   show this help message and exit
```

# hydrostat
This command requires configuration to be set in a `config_file`. See the [run configuration specification](https://github.com/UCSC-Hydrogeology/fehmToolkit/wiki/Run-configuration-specification) for details on format and supported options.

```
usage: fehmtk hydrostat [-h] config_file output_file

Generate hydrostatic pressures by interpolating and bootstrapping down the water column. This
calculationis based on the temperature state found in the final conditions. Note: this does not
match the hydrostatic calculation done by FEHM, which limits its utility in model configuration
and analysis.

positional arguments:
  config_file  Run configuration (config.yaml) file
  output_file  Pressure output (.iap/.icp) to be written

optional arguments:
  -h, --help   show this help message and exit
```

# legacy_config
```
usage: fehmtk legacy_config [-h] [--hfi_file HFI_FILE] [--rpi_file RPI_FILE]
                            [--ipi_file IPI_FILE] [--material_zone_file MATERIAL_ZONE_FILE]
                            [--outside_zone_file OUTSIDE_ZONE_FILE] [--area_file AREA_FILE]
                            [--rock_properties_file ROCK_PROPERTIES_FILE]
                            [--conductivity_file CONDUCTIVITY_FILE]
                            [--pore_pressure_file PORE_PRESSURE_FILE]
                            [--permeability_file PERMEABILITY_FILE] [--files_file FILES_FILE]
                            [--grid_file GRID_FILE] [--input_file INPUT_FILE]
                            [--output_file OUTPUT_FILE] [--storage_file STORAGE_FILE]
                            [--history_file HISTORY_FILE]
                            [--water_properties_file WATER_PROPERTIES_FILE]
                            [--check_file CHECK_FILE] [--error_file ERROR_FILE]
                            [--final_conditions_file FINAL_CONDITIONS_FILE]
                            [--flow_file FLOW_FILE] [--heat_flux_file HEAT_FLUX_FILE]
                            [--initial_conditions_file INITIAL_CONDITIONS_FILE]
                            directory

Generate a config.yaml file for a legacy directory configured by an outdated version of the
FEHM toolkit. This reads legacy configuration files (i.e. .hfi/.rpi/.ipi) and attempts to infer
configuration from them, raising warnings when assumptions are required and errors if unknown
config blocks are encountered.

positional arguments:
  directory             Directory with legacy configuration files

optional arguments:
  -h, --help            show this help message and exit
  --hfi_file HFI_FILE   Legacy heat flux configuration file
  --rpi_file RPI_FILE   Legacy rock properties configuration file
  --ipi_file IPI_FILE   Legacy pressure configuration file
  --material_zone_file MATERIAL_ZONE_FILE
                        Material_zone file
  --outside_zone_file OUTSIDE_ZONE_FILE
                        Outside_zone file
  --area_file AREA_FILE
                        Area file
  --rock_properties_file ROCK_PROPERTIES_FILE
                        Rock_properties file
  --conductivity_file CONDUCTIVITY_FILE
                        Conductivity file
  --pore_pressure_file PORE_PRESSURE_FILE
                        Pore_pressure file
  --permeability_file PERMEABILITY_FILE
                        Permeability file
  --files_file FILES_FILE
                        Files file
  --grid_file GRID_FILE
                        Grid file
  --input_file INPUT_FILE
                        Input file
  --output_file OUTPUT_FILE
                        Output file
  --storage_file STORAGE_FILE
                        FEHM storage coefficients (.stor) file
  --history_file HISTORY_FILE
                        History file
  --water_properties_file WATER_PROPERTIES_FILE
                        Water_properties file
  --check_file CHECK_FILE
                        Check file
  --error_file ERROR_FILE
                        Error file
  --final_conditions_file FINAL_CONDITIONS_FILE
                        Final_conditions file
  --flow_file FLOW_FILE
                        Flow file
  --heat_flux_file HEAT_FLUX_FILE
                        Heat flux file
  --initial_conditions_file INITIAL_CONDITIONS_FILE
                        Initial_conditions file
```
