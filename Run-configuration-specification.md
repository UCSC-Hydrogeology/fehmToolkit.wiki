# Overview
All of the configuration used by `fehmtk` for a model run is kept as a single [YAML file](https://yaml.org/spec/1.2.2/#chapter-2-language-overview) (usually `config.yaml`), within the run directory.

## Keys
The configuration file has a number of top level keys, each responsible for configuring a different aspect of the toolkit's behavior.

Summary of top level keys:
| Key | Required? | Scope |
| --- | --- | --- |
| `files_config` | required | global |
| `rock_properties_config` | required | `rock_properties` command |
| `command_defaults` | optional | global |
| `heat_flux_config` | optional | `heat_flux` command |
| `flow_config` | optional | `flow` command |
| `hydrostat_config` | optional | `hydrostat` command |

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
## Files config (required)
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

## Command defaults (optional)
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

## Rock properties config (required)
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

### Generic property models
These models can be used for any property calculation.

See [property_models/generic.py](https://github.com/UCSC-Hydrogeology/fehmToolkit/blob/main/fehmtk/property_models/generic.py) for the most up-to-date list of supported models and their required params.

#### `constant`
```
Property set as a constant value. If the property is Vector valued, it is also isotropic.

    Required params:
    constant  (numeric)
```

### Porosity models
See [property_models/porosity.py](https://github.com/UCSC-Hydrogeology/fehmToolkit/blob/main/fehmtk/property_models/porosity.py) for the most up-to-date list of supported models and their required params.

#### `depth_exponential`
```
Porosity following an exponential function of depth:
    A * e^(B * d)
    where A and B are constants, and d is depth below the seafloor.

    Required params:
    porosity_a  [A]  (numeric)
    porosity_b  [B]  (numeric)
```

#### `depth_power_law_with_maximum`
```
Porosity following a power-law relationship of depth, with a maximum porosity applied:
    A * d^B or A * 50^B, whichever is lower
    where A and B are constants, and d is depth below the seafloor.

    Required params:
    porosity_a  [A]  (numeric)
    porosity_b  [B]  (numeric)
```

### Conductivity models
See [property_models/conductivity.py](https://github.com/UCSC-Hydrogeology/fehmToolkit/blob/main/fehmtk/property_models/conductivity.py) for the most up-to-date list of supported models and their required params.

#### `porosity_weighted`
```
Combined conductivity of water and rock, weighted by porosity:
    W^p * R^(1 - p)
    where W and R are constants: water conductivity and rock conductivity, respectively. Porosity p is calculated
    separately with its own property model.

    Required params:
    water_conductivity  [W]  (numeric)
    rock_conductivity   [R]  (numeric)
```

#### `porosity_weighted_anisotropic`
```
Conductivity set by _porosity_weighted function, with anisotropic scaling applied after.
    [x_scale * value, y_scale * value, z_scale * value]

    Required params:
    water_conductivity   (numeric)
    rock_conductivity    (numeric)
    x_scale   (numeric)
    y_scale   (numeric)
    z_scale   (numeric)
```

#### `constant_anisotropic`
```
Property set as a constant value, with anisotropic scaling applied after.
    [x_scale * value, y_scale * value, z_scale * value]

    Required params:
    value     (numeric)
    x_scale   (numeric)
    y_scale   (numeric)
    z_scale   (numeric)
```

#### `ctr2tcon` (deprecated)
```
Conductivity calculated by inverting a cumulative thermal resistance profile.

    CTR must be defined with a ctr_model (e.g. polynomial function), and is optimised on the basis of the node depths
    provided. For example, depth arrays of [[0, 50, 100], [0, 80]] will optimize the conductivity for two separate
    columns (one with nodes at 0, 50, and 100, one with nodes at 0, 80).

    This function is DEPRECATED, and has been included for backwards compatibility. It is recommended to specify
    conductivity explicitly instead, performing any necessary calculations separately.

    Required params:
    ctr_model           (model)
    node_depth_columns  (list of list of numbers; [[0, 50, 100], [0, 80]])
```

### Permeability models
See [property_models/permeability.py](https://github.com/UCSC-Hydrogeology/fehmToolkit/blob/main/fehmtk/property_models/permeability.py) for the most up-to-date list of supported models and their required params.

#### `void_ratio_exponential`
```
Permeability following an exponential function of void ratio:
    A * e^(B * v)
    where A and B are constants, and v is the void ratio (p / (1 - p)). Porosity p is calculated separately with its
    own property model.

    Required params:
    A  (numeric)
    B  (numeric)
```

#### `void_ratio_exponential_anisotropic`
```
Permeability set by _void_ratio_exponential function, with anisotropic scaling applied after.
    [x_scale * value, y_scale * value, z_scale * value]

    Required params:
    A         (numeric)
    B         (numeric)
    x_scale   (numeric)
    y_scale   (numeric)
    z_scale   (numeric)
```

#### `constant_anisotropic`
```
Property set as a constant value, with anisotropic scaling applied after.
    [x_scale * value, y_scale * value, z_scale * value]

    Required params:
    value     (numeric)
    x_scale   (numeric)
    y_scale   (numeric)
    z_scale   (numeric)
```

### Compressibility models
See [property_models/compressibility.py](https://github.com/UCSC-Hydrogeology/fehmToolkit/blob/main/fehmtk/property_models/compressibility.py) for the most up-to-date list of supported models and their required params.

#### `overburden`
```
Compressibility as a function of depth based on an overburden calculation:
    0.435 * A * (1 - p) / b
    where A is a constant and overburden b is calculated as described below. Porosity p is calculated separately with
    its own property model.

    Overburden b is calculated by summing up a column at a 1 meter interval as:
    G * sum(g * (1 - p) + W * p - W) or B, whichever is higher
    where G, W, and B are constants; G is the acceleration of gravity, W is the density of water, and B is the minimum
    allowed overburden. Grain density g is calculated separately with its own property model.

    Required params:
    a               [A]  (numeric)
    grav            [G]  (numeric)
    rhow            [W]  (numeric)
    min_overburden  [B]  (numeric)
```

## Heat flux config (optional)
Mapping with a single top level key `boundary_configs`, listing each config with a model and relevant zones:
```yaml
heat_flux_config:
  boundary_configs:
  - boundary_model:
      kind: crustal_age
      params:
        boundary_distance_to_ridge_m: 95000.0
        coefficient_MW: 3.67e-07
        crustal_age_dimension: x
        crustal_age_sign: 1
        spread_rate_mm_per_year: 28.57
    outside_zones: ['bottom']
    material_zones: []  # these can also be omitted if empty
```

### Heat flux boundary models
See [boundary_models.py](https://github.com/UCSC-Hydrogeology/fehmToolkit/tree/main/fehmtk/preprocessors/boundary_models.py) for the most up-to-date list of supported models and their required params.

#### `crustal_age`
```
Heat input per square meter as a function of distance to ridge in x:

    C / a^0.5
    Where C is a parameter and a is the crustal age, calculated as:
    (D ± x) / (1000 * R)
    Where R is the spread rate in mm/year, D is the distance between x=0 and the ridge. The sign in (D ± x) is
    determined by the crustal age sign, which denotes whether age increases or decreases with x.

    Required params:
    coefficient_MW                [C]  (numeric)
    boundary_distance_to_ridge_m  [D]  (numeric)
    spread_rate_mm_per_year       [R]  (numeric)
    crustal_age_sign              [±]  (+, -, 1, or -1)
    crustal_age_dimension         [x]  (x, y, or z) [default x]
```

#### `constant_MW_per_m2`

```
Heat input per square meter as a constant value throughout the grid.

    Required params:
    constant  (numeric)
```

## Flow config (optional)
Mapping with a single top level key `boundary_configs`, listing each config with a model and relevant zones:
```yaml
flow_config:
  boundary_configs:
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

### Flow boundary models
See [boundary_models.py](https://github.com/UCSC-Hydrogeology/fehmToolkit/tree/main/fehmtk/preprocessors/boundary_models.py) for the most up-to-date list of supported models and their required params.

#### `open_flow`
```
Fluid flow set to constant pressure, allowing flow in or out to maintain it.

    Fluid input comes in at the specified temperature, output is at the in-place temperature. AIPED value sets the
    impedence to flow, and therefore determines the model's ability to maintain the desired pressure.

    Required params:
    input_fluid_temp_degC       (numeric)
    aiped_to_volume_ratio       (numeric)
```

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
