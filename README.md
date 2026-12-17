# Predicting Community-Reported Earthquake Shaking

This university project was completed for the Year 3 Computer Science Machine Learning course at the French University in Armenia (UFAR). It estimates the highest community-reported shaking for each earthquake.

The project supervisors are **Varazdat Avetisyan** and **Varujan Baghdasaryan**.

## Open the project

[Open the executed notebook in Google Colab](https://colab.research.google.com/drive/1F0EItTTBtL4JUitwnIc6uGEr9Cwayss2) or [view the Jupyter notebook on GitHub](UFAR_Earthquake_Colab.ipynb).

**For the defense, open the Colab notebook and select Model Selection and Final Results in the sidebar.** The plots and tables are already saved. No files need to be uploaded to view them.

## Data and results

The project uses earthquake records from USGS, settlement data from the European Commission's GHSL, and soil data from ISRIC SoilGrids. Playwright captured the records loaded by the interactive websites. The main study includes 9,571 earthquakes with valid shaking intensity and at least five public reports.

| Task | Magnitude only | Selected model |
| --- | ---: | ---: |
| Classification ROC-AUC | 0.828 | 0.860 with Random Forest |
| Classification F1 | 0.613 | 0.640 with Random Forest |
| Regression mean absolute error | 0.756 CDI points | 0.659 CDI points with Ridge |

The models were chosen on earlier validation data and compared on the same 422 later earthquakes. Previous project versions examined those later events. The shaking models use earthquake measurements as inputs. The reported intensity provides the target, and the reporting appendix studies which events are likely to receive enough reports.

## Rerun if needed

**Google Colab.** Open the notebook with the Google account that has access to the project files. Click **Run all** and approve the Drive connection if prompted. The setup uses the project ZIP already saved in the owner's My Drive.

**Local Jupyter.** Download and extract the [single project bundle from Google Drive](https://drive.google.com/file/d/16fyWKXyGzTTGAEVDZkASiDFp3NbIBwxk/view?usp=sharing). Put the current GitHub notebook alongside the extracted `requirements.txt` and `data` folder. From that folder, install the dependencies with `python -m pip install -r requirements.txt` and open the notebook. The bundle contains the datasets, browser evidence, technical report, presentation and Joblib models.
