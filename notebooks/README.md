# LSPD – practical notebooks (Google Colab)

One Jupyter notebook per week of the course *Land Surface Processes and Development*.
Each notebook has a short introduction linked to the lecture, ready-to-run code, and
**✏️ Task** cells for students. They run top to bottom in Google Colab without changes;
the first code cell installs what Colab is missing (`landlab`, `rasterio`).

Click a badge to open the notebook in Colab, then *File → Save a copy in Drive*.

| Week | Topic | Notebook |
|---|---|---|
| W0 | Quick start with Python: Colab, variables, loops, functions, NumPy, plots, error messages | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MichalBrezny/LSPD-lectures/blob/main/notebooks/W00_python_intro.ipynb) |
| W1 | Landscapes as open systems: box models, response time, magnitude–frequency, Shields | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MichalBrezny/LSPD-lectures/blob/main/notebooks/W01_landscape_systems.ipynb) |
| W2 | DEM analysis: slope, curvature, hypsometry, D8/D∞ flow routing, TWI | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MichalBrezny/LSPD-lectures/blob/main/notebooks/W02_DEM_terrain_hydrology.ipynb) |
| W3 | River networks: Strahler order, Horton ratios, drainage density, long profiles, slope–area | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MichalBrezny/LSPD-lectures/blob/main/notebooks/W03_river_networks_profiles.ipynb) |
| W4 | Tectonic geomorphology: basin hypsometry, asymmetry factor, local relief, fault-scarp dating | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MichalBrezny/LSPD-lectures/blob/main/notebooks/W04_tectonic_geomorphology.ipynb) |
| W5 | χ analysis: synthetic steady state and transient, choosing m/n, k_sn map of a real DEM | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MichalBrezny/LSPD-lectures/blob/main/notebooks/W05_chi_analysis.ipynb) |
| W6 | Stream power incision model in 1D: steady state, knickpoint celerity, estimating K | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MichalBrezny/LSPD-lectures/blob/main/notebooks/W06_stream_power_model.ipynb) |
| W7 | Landlab SPIM: spin-up, slope–area and χ checks, doubled uplift, parameter experiments | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MichalBrezny/LSPD-lectures/blob/main/notebooks/W07_landlab_SPIM.ipynb) |
| W8 | Hillslopes: linear/non-linear diffusion, channel–hillslope coupling, infinite-slope FoS | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MichalBrezny/LSPD-lectures/blob/main/notebooks/W08_hillslopes_landslides.ipynb) |
| W9 | Transience: base-level fall and sediment pulse, Glen's flow law, U-shaped valleys, paraglacial exhaustion | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MichalBrezny/LSPD-lectures/blob/main/notebooks/W09_transience_glacial.ipynb) |
| W10 | Data–model integration: OAT sensitivity, Monte Carlo, equifinality, ¹⁰Be constraint | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MichalBrezny/LSPD-lectures/blob/main/notebooks/W10_data_model_uncertainty.ipynb) |
| W11 | Applications: landslide susceptibility and spatial CV, reservoir trap efficiency, humans vs. glaciers | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MichalBrezny/LSPD-lectures/blob/main/notebooks/W11_applied_geomorphology.ipynb) |
| W12 | Project template (full DEM workflow + figure export) and course synthesis | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MichalBrezny/LSPD-lectures/blob/main/notebooks/W12_project_synthesis.ipynb) |

## Data

Real topography comes from the **Copernicus GLO-30 DEM** (© DLR e.V. 2010–2014 and © Airbus
Defence and Space GmbH 2014–2018, provided under COPERNICUS by the European Union and ESA),
read directly from the public AWS Open Data bucket – no account needed. The default study area
is the Moravskoslezské Beskydy (Lysá hora); change `BBOX` to use another region.
If the download fails, set `USE_SYNTHETIC = True` and a synthetic Landlab landscape is used instead.

The landslide inventory in W11 is **synthetic** (generated from a known model) so that the
validation methods can be tested against a known truth.

## Badges and the repository

The Colab badges open the notebooks from the `main` branch of
`github.com/MichalBrezny/LSPD-lectures`, so they work once this folder is pushed there.
