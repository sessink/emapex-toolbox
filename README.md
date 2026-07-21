# EM-APEX Processing Toolbox

Processing pipeline for EM-APEX profiling float data.

EM-APEX floats measure motionally-induced voltages, not velocity directly. This
toolbox carries raw signals through the full chain: calibration, velocity
inversion from the electromagnetic signal, quality control, and gridding onto
uniform depth levels — the reproducible pipeline between a recovered float and
a usable profile of velocity, temperature, and salinity.

## Status

Scaffold repository — code is being consolidated from per-project scripts into
a reusable package.

## Planned scope

- Raw EM voltage ingestion and calibration
- Velocity inversion and reference-velocity handling
- CTD processing (temperature, salinity, density)
- Quality control flags and despiking
- Gridding and export to netCDF / xarray

## Layout

```
src/         # package code
notebooks/   # processing examples
figures/     # diagnostic plots
```

## Related

- [epsilon_from_emapex](https://github.com/sessink/epsilon_from_emapex) — turbulence from microstructure
- [energy-fluxes](https://github.com/sessink/energy-fluxes) — wave energy flux estimation
