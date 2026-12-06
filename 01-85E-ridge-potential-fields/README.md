# 85°E Ridge: gravity and magnetic signature beneath the Bengal Fan

The 85°E Ridge is an aseismic ridge in the Bay of Bengal, buried along much of its length by Bengal Fan sediments. This example traces it with public gravity, magnetic and bathymetry grids, using a standard potential-field workflow.

## What the notebook does

1. Loads free-air gravity, magnetic anomaly and bathymetry for 80–92°E, 2°S–20°N
2. Projects the grids to Mercator coordinates for processing
3. Computes the Bouguer anomaly with a prism-based terrain correction (not a flat slab)
4. Optionally removes the effect of the sediment layer using GlobSed
5. Separates regional and residual gravity with a 300 km Gaussian filter
6. Computes the tilt angle of the residual gravity and the total gradient amplitude of the magnetic field
7. Maps all products and plots two profiles across the ridge
8. Checks the result at each step

## Method notes

- **Terrain correction:** forward modelled with rectangular prisms (Harmonica). Offshore, the water column is replaced by crust (density contrast 1030 − 2670 kg/m³). The prisms extend 2° beyond the study area to avoid edge errors.
- **Magnetics near the equator:** reduction to the pole is unstable at low magnetic latitudes, so the total gradient amplitude is used instead. The magnetic grid is upward-continued by 2 km before derivatives to suppress noise.
- **Edge effects:** grids are padded before every FFT-based step and the padding is removed afterwards.
- **Limitations:** densities are constant; the optional sediment correction uses a single sediment density, although real sediments compact with depth. The regional–residual cut-off (300 km) is a choice, and the notebook suggests testing 200 and 400 km.

## Data

| Grid | Source | Reference |
|---|---|---|
| Free-air gravity | IGPP satellite altimetry v33, via GMT remote data | Sandwell et al. (2019), *Advances in Space Research* |
| Magnetic anomaly | EMAG2 v3, via GMT remote data | Meyer et al. (2017) |
| Bathymetry | SRTM15+, via GMT remote data | Tozer et al. (2019), *Earth and Space Science* |
| Sediment thickness (optional) | GlobSed, NOAA NCEI | Straume et al. (2019), *G-Cubed* |

## Software

Harmonica, Verde (Fatiando a Terra) · PyGMT · xarray · xrft · pyproj · matplotlib

## How to run

```bash
conda env create -f environment.yml
conda activate geo-portfolio
jupyter lab 85E_ridge_potential_fields.ipynb
```

The first run downloads the grids (a few tens of MB) to `~/.gmt/server`. The terrain correction takes a few minutes.

## Outputs

- `85E_ridge_maps.png`: six-panel map
- `85E_ridge_profiles.png`: profiles A (13°N) and B (8°N)
- `85E_ridge_products.nc`: all processed grids (not stored in this repository)

## Author

Saif Ali Khan · [ORCID 0009-0000-7779-3625](https://orcid.org/0009-0000-7779-3625)
