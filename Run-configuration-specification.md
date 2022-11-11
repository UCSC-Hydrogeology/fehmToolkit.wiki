TODO(dustin): fix links to code

# Overview
All of the configuration used by `fehmtk` for a model run is kept as a single [YAML file](https://yaml.org/spec/1.2.2/#chapter-2-language-overview) (usually `config.yaml`), within the run directory.

## Keys
The configuration file has a number of top level keys, each responsible for configuring a different aspect of the toolkit's behavior.

Summary of top level keys:
```yaml
# TODO write each, tagged with required/optional and global/command-specific
```

## Models
A common construction throughout the configuration is a `model`, which consists of both `kind` and `params`. This allows the relevant utility to take a different set of parameters depending the type of model you want to use. A simple model might look like this:

```yaml
kind: porosity_weighted
params:
  rock_conductivity: 2.05
  water_conductivity: 0.62
```

Example configs can be found in the repository test fixtures, e.g. [here](https://github.com/UCSC-Hydrogeology/fehmToolkit/tree/main/test/end_to_end/fixtures/outcrop_2d/cond/config.yaml).

# General configuration
## Files config
The `files_config` is shared across utilities, and ensures `fehmtk` has a unified view of files in a given run directory.

Mapping of file kinds to relative paths for each file. Paths are resolved relative to the config file.
```yaml
files_config:
  area: cond.area
  check: cond.chk
  # ...
  water_properties: ../../nist120-1800.out
```
This only shows a few keys, see [files_config.py](https://github.com/UCSC-Hydrogeology/fehmToolkit/tree/main/fehmtk/config/files_config.py) for full list of keys.

## Command defaults
The `command_defaults` configuration allows the user to provide defaults for optional command line arguments. When those arguments are not provided explicitly when invoking a command, these defaults will be used instead.

Note that this only works for optional arguments, and does not affect the command-specific configurations found elsewhere in `config.yaml`.

Mapping with top level key for each desired command. Key/value pairs below that specify optional arguments to override.
```yaml
command_defaults:
  run_from_run:
    reset_zones:
    - top
  history:
    last_fraction: 0.5
```

# Command-specific configuration

TODO(dustin): add additional config docs (flow, etc.)


## Heat flux config
TODO(dustin): update this with boundary models
Mapping with a single top level key `heat_flux_model` with a model as a value.
```yaml
heat_flux_config:
  heat_flux_model:
    kind: constant_MW_per_m2
    params:
      constant: 3.67e-07
```

See [heat_flux_models.py](https://github.com/UCSC-Hydrogeology/fehmToolkit/tree/main/fehmtk/preprocessors/heat_flux_models.py) for a full list of supported models and their required params.

## Boundaries config
Mapping with a single top level key `flow_configs`, with a list of FlowConfigs as a value:
```yaml
boundaries_config:
  flow_configs:
  - boundary_model:
      kind: 'open_flow'
      params:
        input_fluid_temp_degC: 2
        aiped_to_volume_ratio: 1.0e-08
    outside_zones: ['top']
    material_zones: []  # these can also be omitted if empty (done with outside_zones below)
  - boundary_model:
      kind: 'open_flow'
      params:
        input_fluid_temp_degC: 10
        aiped_to_volume_ratio: 1.0e-08
    material_zones: [1, 2]
```

## Rock properties config
Mapping with keys for each property config (`compressibility_config`, `conductivity_config`, `permeability_config`, `porosity_config`, `specific_heat_config`), as well as the `zone_assignment_order`. The assignment order can be important in cases where some nodes are members of more than one zone, and for these nodes later zone assignments will overwrite earlier ones.

Property configs contain a list of mappings, each containing a `property_model` and `zones`. This allows flexible specification of property models to one or more zones at a time, for each property.

```yaml
rock_properties_config:
  compressibility_configs:
  - property_model:
      kind: overburden
      params:
        a: 0.09
        grav: 9.81
        min_overburden: 25.0
        rhow: 1000.0
    zones: [1]
  - property_model:
      kind: constant
      params:
        constant: 6.0e-10
    zones: [2]
  # ...
  specific_heat_configs:
  - property_model:
      kind: constant
      params:
        constant: 800.0
    zones:
    - 1
    - 2
  zone_assignment_order: [1, 2]
```

See [property_models](https://github.com/UCSC-Hydrogeology/fehmToolkit/tree/main/fehmtk/property_models) for a full list of supported models and their required params.

## Pressure config (optional)
**Note:** The `hydrostatic pressure` utility is considered deprecated. It is recommended to use FEHM itself to compute hydrostatic pressures. (TODO: link to a sample workflow for this)

Mapping with required key for `pressure_model`, and optional keys for `interpolation_model` and `sampling_model`. This config is optional, and can be safely omitted if you do not plan to perform hydrostatic pressure calculations.

```yaml
pressure_config:
  pressure_model:  # required
    kind: depth
    params:
      z_interval_m: 5
      reference_z: 4450
      reference_pressure_MPa: 25
      reference_temperature_degC: 2
  interpolation_model:  # optional
    kind: regular_grid
    params:
      x_samples: 50
      y_samples: 50
      z_samples: 20
  sampling_model:  # optional
    kind: explicit_lists
    params:
      explicit_outside_zones: [top]
      explicit_material_zones: []
      explicit_nodes: []
```

The pressure model controls how the hydrostatic pressure calculation is performed, and is the only required model. By default, this calculation will be done explicitly for all nodes in the model, although note that this can be prohibitively expensive for large grids.

* Defining an `interpolation_model` has the explicit calculation performed on a smaller list of targets (e.g. a regular grid), then interpolate these results for node values.
* Defining a `sampling_model` has this explicit calculation performed only on the nodes or zones specified.
  * If enabled without interpolation, only sampled nodes are included in the calculation.
  * If enabled with interpolation, all remaining nodes are interpolated via the given method.