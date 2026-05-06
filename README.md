# DBSCAN Cluster Analysis

This repository contains a DBSCAN clustering assignment implemented from scratch in Python.

## Project Overview

- `Assignment4/Assignment 4.ipynb` contains the full Jupyter Notebook for the assignment.
- The notebook implements DBSCAN from scratch using only Python built-ins, `numpy`, and `matplotlib`.
- It includes clustering visualization and a custom silhouette score evaluator.
- The project uses three provided datasets:
  - `Assignment4/moons.csv`
  - `Assignment4/circles.csv`
  - `Assignment4/aniso.csv`

## Features

- DBSCAN implementation without external clustering libraries
- Automatic parameter tuning using provided epsilon and min_points sets
- Visualization of clusters with different colors and noise points in black
- Silhouette score calculation from scratch to evaluate clustering quality
- Silhouette plot with `k` on the x-axis and scores on the y-axis

## Running the Notebook

1. Open `Assignment4/Assignment 4.ipynb` in Jupyter Notebook or JupyterLab.
2. Make sure the working directory is the repository root or `Assignment4` folder.
3. Set `dataset_name` to one of the available datasets:
   - `moons.csv`
   - `circles.csv`
   - `aniso.csv`
4. Run all cells in order.

## Notes

- The notebook is designed to process only one dataset at a time.
- The code is intentionally written to meet assignment requirements and avoid using external clustering libraries.

## Author

- `darshan844` (GitHub)
