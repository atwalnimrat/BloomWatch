[Uploading README.md…]()
# BloomWatch 🌊

**Spatiotemporal deep learning for next-month chlorophyll-a forecasting in the Southern Ocean**

BloomWatch is a collaborative research project that investigates how spatial and temporal deep learning can forecast chlorophyll-a concentration across the Southern Ocean. Using 28 years of monthly satellite and environmental data (January 1998–December 2025), it compares convolutional neural networks (CNNs) and convolutional LSTMs (ConvLSTMs) under recent, seasonal, and combined historical input configurations.

## Motivation

Chlorophyll-a is a proxy for phytoplankton biomass. Phytoplankton underpin marine food webs and play an important role in the carbon cycle. Their distributions are influenced by sea ice, sea-surface temperature, wind and solar radiation.

BloomWatch explores whether these environmental variables and historical observations can support spatially explicit, one-month-ahead forecasts, while accounting for incomplete satellite observations.

## Study design

| Parameter | Details |
|---|---|
| Study region | Southern Ocean, 85°S–50°S, all longitudes |
| Observation period | January 1998–December 2025 |
| Temporal resolution | Monthly (336 observations) |
| Spatial projection | Antarctic Polar Stereographic (EPSG:3031) |
| Grid dimensions | 362 × 362 (131,044 cells) |
| Grid spacing | 25 km |
| Prediction target | Next-month chlorophyll-a concentration |
| Model families | CNN and ConvLSTM |
| Forecast configurations | Recent, seasonal, combined |

## Data sources

| Variable | Abbreviation | Source |
|---|---|---|
| Chlorophyll-a | CHL | Copernicus Marine |
| Sea-ice concentration | SIC | NSIDC |
| Sea-surface temperature | SST | ERA5 |
| East–west wind component | U10 | ERA5 |
| North–south wind component | V10 | ERA5 |
| Surface solar radiation | — | ERA5 |

Natural Earth land data and the SCAR Antarctic coastline dataset are used to construct an ocean mask. Access and reuse of each dataset are subject to its respective provider's terms.

## Research pipeline

```mermaid
flowchart TD
    A[Monthly satellite and environmental data] --> B[Reprojection and common 25 km grid]
    B --> C[Coastline and ocean masking]
    C --> D[Missing-value handling and training-only normalization]
    D --> E[Recent and seasonal input construction]
    E --> F[Chronological train / validation / test split]
    F --> G[CNN models]
    F --> H[ConvLSTM models]
    G --> I[Masked evaluation and spatial visualization]
    H --> I
```

### 1. Data acquisition

`download_data.ipynb` collects monthly chlorophyll-a, sea-ice concentration, temperature, wind and solar radiation data for the study region.

### 2. Spatial harmonization

`common_spatial_grid.ipynb` reprojects all six variables into EPSG:3031 and aligns them on a shared 362 × 362 grid. Memory-mapped NumPy arrays allow large datasets to be accessed without loading the complete arrays into RAM.

### 3. Ocean masking and preprocessing

`coastline_ocean_mask.ipynb` combines Natural Earth and SCAR coastline data, masks non-ocean locations including land and Antarctic land-connected ice features, and assesses observational coverage.

- Missing observations and excluded cells are retained as missing values.
- Chlorophyll-a is transformed using log10 before normalization.
- Normalization statistics are calculated using the 1998–2017 training period only to avoid leakage from validation and test years.
- Separate availability masks distinguish observed values from missing data.

The preprocessing stage outputs aligned monthly arrays, an ocean mask and normalization parameters.

### 4. Forecasting and evaluation

`BloomWatch_Model_Training.ipynb` constructs the forecasting examples, trains the models, evaluates held-out predictions and generates spatial visualizations.

## Model inputs

Each monthly input has **13 channels**:

- Six environmental variable maps.
- Six corresponding data-availability masks.
- One static ocean-location mask.

The model configurations use different temporal contexts:

| Configuration | Historical context |
|---|---|
| Recent | Previous six months |
| Seasonal | Corresponding month one, two and three years earlier |
| Combined | Recent and seasonal histories |

All configurations predict the same target: next-month chlorophyll-a.

## Deep learning models

| Model | Approach |
|---|---|
| CNN | Learns spatial patterns using convolutional filters and combines historical map information. |
| ConvLSTM | Uses convolutional spatial features and recurrent states to model how spatial patterns evolve through time. |

Each model family is evaluated with recent, seasonal and combined inputs, resulting in six experimental configurations.

## Chronological evaluation

| Split | Years | Forecast examples |
|---|---|---:|
| Training | 1998–2017 | 204 |
| Validation | 2018–2020 | 36 |
| Test | 2021–2025 | 60 |

The split preserves temporal order. The test set evaluates forecasts for years not used for model fitting.

Training uses **masked mean squared error (MSE)** so that missing target observations and excluded non-ocean locations do not contribute to the loss.

Evaluation includes:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Coefficient of determination (R²)
- Number of valid evaluated pixels

Predictions are inverse-transformed to the original chlorophyll-a scale for spatial interpretation.

## Research outputs

- Harmonized monthly environmental data and ocean mask.
- Trained CNN and ConvLSTM configurations.
- Model checkpoints and training histories.
- Held-out test metrics.
- Observed, predicted and absolute-error maps for February 2025.
- Mean spatial maps for the 2021–2025 test period.

The model-training notebook contains the evaluation results and figures. Numerical performance values and conclusions about the best configuration should be taken directly from those outputs.

## Notebooks

| Notebook | Purpose |
|---|---|
| `download_data.ipynb` | Acquire raw datasets |
| `common_spatial_grid.ipynb` | Reproject and align variables |
| `coastline_ocean_mask.ipynb` | Build the ocean mask and normalize data |
| `BloomWatch_Model_Training.ipynb` | Train, compare and evaluate models |

## Reproducing the workflow

Run the notebooks in the order listed above.

1. Prepare a Python/Jupyter or Google Colab environment with the dependencies imported by the notebooks.
2. Configure any required dataset access or credentials according to the provider's instructions.
3. Adjust the input/output paths to match your environment. The original notebooks use Colab-style paths such as `/content/...`.
4. Acquire the raw datasets and construct the aligned arrays.
5. Apply masking and preprocessing, then run the model experiments.
6. Review the saved metrics, training histories and prediction maps.

Large environmental datasets and model training may require substantial storage, memory and computation.

## Limitations

- Cloud cover, polar darkness and observational constraints can reduce chlorophyll-a coverage.
- Coastline boundaries and ocean-mask classifications may contain uncertainties.
- Different source datasets have different measurement methods, spatial resolutions and uncertainty characteristics.
- Future climate conditions may differ from patterns in the historical training period.
- Evaluation covers available target observations, not every ocean cell; held-out performance does not guarantee reliable future forecasts.

## Future scope

- Evaluate additional temporal architectures and uncertainty-aware forecasts.
- Compare against persistence and climatological baselines.
- Investigate seasonal and regional differences in forecast errors.
- Explore longer forecasting horizons and additional environmental predictors.

## Contributors

- Akriti Thakur
- Nimrit

BloomWatch is a collaborative project at the intersection of data science, geospatial analysis, deep learning and marine environmental research.
