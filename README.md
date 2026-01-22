# Spatial Interpolation Project

This project implements and compares different spatial interpolation techniques (Inverse Distance Weighting and Ordinary Kriging) for environmental sensor data.

## Project Structure

The project is organized following standard Python conventions:

- `data/`: Contains the input datasets (CSV files) and generated LaTeX tables.
- `images/`: Stores generated plots and visualizations.
- `notebooks/`: Jupyter notebooks for exploratory data analysis and statistical testing.
- `scripts/`: Executable Python scripts for generating comparisons and descriptive statistics.
- `src/spatial_interpolation/`: Core package containing the implementation of interpolation algorithms.
  - `idw.py`: Inverse Distance Weighting (IDW) implementation.
  - `kriging.py`: Ordinary Kriging implementation.

## Installation

This project uses `uv` for dependency management. To install the required dependencies, run:

```bash
uv sync
```

## Usage

### Scripts
You can run the scripts from the root directory:

```bash
python scripts/descriptive_statistics.py
python scripts/boxplots.py
python scripts/rmse_comparison_holdout.py
python scripts/rmse_comparison_kfold.py
```

### Notebooks
The main analysis can be found in `notebooks/statistical_analysis.ipynb`.

## Algorithms

### Inverse Distance Weighting (IDW)
A deterministic interpolation method where the values at unsampled points are calculated with a weighted average of the values available at the known points.

### Ordinary Kriging
A geostatistical interpolation method that considers both the distance and the degree of variation between known data points when estimating values in unknown areas.
