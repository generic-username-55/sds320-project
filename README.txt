HEAD
Project for the course SDS320, Spatial Data Analytics at UZH

Title: "Land cover classification of the Jamuna River in Bangladesh"

Description: The goal of the project was to examine wether a semantic segmentation machine learning model from GeoAI library can reproduce the Google Dynamic world land cover maps using Sentinel-2 data as an input.

Data sources: 
- Google Dynamic World: Brown, C. F., Brumby, S. P., Guzder-Williams, B., Birch, T., Hyde, S. B., Mazzariello, J., Czerwinski, W., Pasquarella, V. J., Haertel, R., Ilyushchenko, S., Schwehr, K., Weisse, M., Stolle, F., Hanson, C., Guinan, O., Moore, R., & Tait, A. M. (2022). Dynamic world, near real-time global 10 m land use land cover mapping. Sci. Data, 9 (1), 251.
-> accessed through Google Earth Engine Python API (account needed)

- Senintel-2: Copernicus. (2020 - 2026). Senitnel-2 data.
-> accessed through Planetary Computer (no account needed)


Requirements: Python 3.14 and the packages listed in the environment.yml

Execution Order: If the environment requirements are met, the folder structure is the same as on GitHub and the raw data is saved in the corresponding folder, the "main.ipynb" that is located in the "notebooks" folder can be run directly.

Author: Kilian Feller