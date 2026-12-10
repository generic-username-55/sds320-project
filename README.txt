HEAD
Project for the course SDS320, Spatial Data Analytics at UZH

Title: "Land cover classification of the Jamuna River in Bangladesh"

Description: The goal of the project was to examine wether a semantic segmentation machine learning model from GeoAI library can reproduce the Google Dynamic world land cover maps using Sentinel-2 data as an input.

Data sources: 
- Google Dynamic World: Brown, C. F., Brumby, S. P., Guzder-Williams, B., Birch, T., Hyde, S. B., Mazzariello, J., Czerwinski, W., Pasquarella, V. J., Haertel, R., Ilyushchenko, S., Schwehr, K., Weisse, M., Stolle, F., Hanson, C., Guinan, O., Moore, R., & Tait, A. M. (2022). Dynamic world, near real-time global 10 m land use land cover mapping. Sci. Data, 9 (1), 251.
-> accessed through Google Earth Engine Python API (account needed)

- Senintel-2: Copernicus. (2020 - 2026). Senitnel-2 data.
-> accessed through Planetary Computer (no account needed)


Requirements: Python 3.14 and the packages listed in the environment.yaml

Execution Order: If the environment requirements are met and the access to Google Eath Engine is provided, the Jupyter Notebooks in the folder "notebooks" can be run in order of the numbers at the start of the file names. 
After running the notebook 02_data_preprocessing.ipynb and before running 03_data_tiling.ipynb, the preprocessed S2 and landcover maps need to be manually copied into the folders \data\training\untiled (years 2020 - 2024), \data\validation (year 2025) and \data\test (year 2026) into their according subfolders.
The file 04_training.ipynb takes a long time to run and can be skipped, because the models are saved in the folder models.

Author: Kilian Feller