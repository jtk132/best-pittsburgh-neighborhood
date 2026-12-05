# best-pittsburgh-neighborhood

**Overview:** This repository contains our CMPINF 0011 final project, a data-driven argument (using public WPRDC data) for which Pittsburgh neighborhood is the "best," which we define as the most livable: the safest, the greenest, and the one with the most playgrounds.

## Team

**Team name:** Steel City Selector
**Canvas group number:** 26

| Member | Email | Submetric | Notebook |
|---|---|---|---|
| Justin Kuhn | jtk132@pitt.edu | Safety (fewest arrests) | [`arrests_safety.ipynb`](arrests_safety.ipynb) |
| Weidi Li | wel264@pitt.edu | Greenery (most trees) | [`trees_greenery.ipynb`](trees_greenery.ipynb) |
| Antoine Fayad | anf382@pitt.edu | Recreation (most playgrounds) | [`recreational_data.ipynb`](recreational_data.ipynb) |

**Group notebook (combined metric and final answer):** [`final_report.ipynb`](final_report.ipynb)

**Result:** Squirrel Hill South is the best neighborhood according to our combined livability score.

## Datasets

All data comes from the [Western Pennsylvania Regional Data Center (WPRDC)](https://data.wprdc.org/).

- **[Pittsburgh Police Arrest Data](https://data.wprdc.org/dataset/arrest-data):** one row per arrest made by Pittsburgh police, including the neighborhood where the incident happened. Covers 2016 through November 2023, when the dataset stopped updating. Used for the safety submetric.
- **[City of Pittsburgh Trees](https://data.wprdc.org/dataset/city-trees):** one row per tree maintained by the City, including its species, size, condition, address, and neighborhood. Has not updated since 2020. Used for the greenery submetric.
- **[City of Pittsburgh Playgrounds](https://data.wprdc.org/dataset/playgrounds):** one row per City playground, including its name, park, street, and neighborhood. Has not updated since 2021. Used for the recreation submetric.
- **[Pittsburgh Neighborhoods](https://data.wprdc.org/dataset/neighborhoods2):** the shapefile of Pittsburgh's 90 official neighborhoods (in the `Neighborhoods` folder, from the Skills Lab 9 Data Visualization lab). Used to match neighborhood names across datasets and to draw the maps.

## Files

- `arrests_safety.ipynb`, `trees_greenery.ipynb`, `recreational_data.ipynb`: each member's individual analysis. Each one saves a score file.
- `safety_scores.csv`, `greenery_scores.csv`, `recreation_scores.csv`: each neighborhood's 0-to-1 score for one submetric.
- `final_report.ipynb`: combines the three scores into one livability score and names the best neighborhood.
- `Neighborhoods/`: the Pittsburgh neighborhoods shapefile.
