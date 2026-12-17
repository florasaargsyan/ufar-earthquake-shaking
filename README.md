# Predicting Community-Reported Earthquake Shaking

UFAR Year 3 Computer Science machine learning project. The project estimates an earthquake's maximum reported Community Decimal Intensity (CDI). The classifier predicts whether CDI reaches level IV. The regressor predicts the numeric CDI.

[Open the executed Jupyter notebook](UFAR_Earthquake_Colab.ipynb) · [Open the notebook in Google Colab](https://colab.research.google.com/drive/1F0EItTTBtL4JUitwnIc6uGEr9Cwayss2)

## Data and method

Playwright captured data loaded by the interactive USGS, GHSL and SoilGrids websites. USGS supplies the earthquake catalog and reported shaking labels. GHSL and SoilGrids provide settlement and soil information matched by location. The clean shaking dataset contains 9,571 earthquakes with valid intensity and at least five reports.

The models use earthquake measurements as predictors. Community-reported intensity is the outcome, and the report count determines study eligibility. Model selection uses earlier chronological validation folds. A separate appendix studies which earthquakes are likely to receive enough reports.

## Results

| Task | Magnitude-only baseline | Selected model |
| --- | ---: | ---: |
| Classification ROC-AUC | 0.828 | 0.860 with Random Forest |
| Classification F1 | 0.613 | 0.640 with Random Forest |
| Regression MAE in CDI points | 0.756 | 0.659 with Ridge |

These results use the same 422 later earthquakes. The benchmark was examined in earlier project versions. All 139 code cells ran in Google Colab, including the Joblib checks that reproduced the benchmark predictions. Because the study requires at least five community reports, it describes well-reported events. The model estimates event-level reported shaking, and some catalog measurements may have been revised after detection.

## Run the notebook

### Google Colab

Open the Colab link using the Google account that owns or has access to the notebook and project ZIP. Run **Google Colab Setup** first, approve Drive access, then choose **Runtime → Run all**. The setup reads the original ZIP from My Drive.

### Local Jupyter

1. Download or clone this repository.
2. Download the 10 `project-files-*.zip` archives and **extract all of them into the repository root**, alongside the notebook. The archives contain complementary files and their folders are meant to merge. This supplies the datasets, browser evidence, collector scripts, figures, technical report, presentation, and saved models.
3. From that folder, install the packages with `python -m pip install -r requirements.txt`. Open the notebook in Jupyter and run all cells. The Colab-only setup is skipped locally.

The notebook reproduces the analysis from captured data. It does not need to scrape live sites during normal execution.
