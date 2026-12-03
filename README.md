# Traffic Accident Severity Prediction

This project uses historical road accident records from France to explore a simple question: given the details of a crash, would the model classify it as **severe** or **not severe**? In the training data, a crash is labeled severe if at least one person died or was hospitalized. Crashes involving only minor injuries or no injuries are labeled not severe.

The repository contains a browser-based Streamlit demo, a saved random forest model, and two notebooks that show how the data was prepared and the model was trained. The demo classifies a crash scenario you enter. It does not forecast when or where a crash will happen.

> **Known issue with the demo:** The form sends 11 numbers to the model, but several fields differ from the ones used in training. For example, the form sends lighting where the model expects the urban-area indicator. The app may display a label anyway because the input has the right length. Treat that label as a demonstration of the interface until the form and the model use the same fields in the same order.

## Set up and run on Windows

Install [Git for Windows](https://git-scm.com/download/win) and [64-bit Python 3.10](https://www.python.org/downloads/release/python-31011/). Then open PowerShell and run:

```powershell
git clone https://github.com/panda54566/-TrafficAccidentSeverity-prediction.git traffic-accident-severity
cd traffic-accident-severity
py -3.10 -m venv .venv
.\.venv\Scripts\python.exe -m pip install "numpy==1.26.4" "scipy==1.11.4" "scikit-learn==1.0.2" "streamlit==1.41.1"
.\.venv\Scripts\python.exe -m streamlit run streamlitt.py
```

The virtual environment (`.venv`) keeps this project's packages separate from other projects. The saved model was created with scikit-learn **1.0.2**, which is why the install command pins that version. The app uses the included `model.pkl` directly, so you can launch it without extracting the data or training a new model.

Open the **Local URL** printed in PowerShell, usually [http://localhost:8501](http://localhost:8501). To explore the form, enter an hour from **0 to 23** (for example, **17** for 5 p.m.) and use the numbered choices printed above each field. The label updates as you change inputs. Press **Ctrl+C** in PowerShell to stop the app. To start it again, open PowerShell in the project folder and run the last command.

## Explore the data and notebooks

| File | What it does |
| --- | --- |
| `streamlitt.py` | Opens the form, loads the saved model, and displays its classification. The filename has two t’s at the end. |
| `model.pkl` | Stores the trained random forest classifier, which combines predictions from several decision trees. |
| `Data.zip` | Contains `Data.csv`, the prepared accident dataset used by the modeling notebook. |
| `Feature_Selection.ipynb` | Shows how the original crash, road, vehicle, person, and holiday data were combined, cleaned, and labeled. It needs the original CSV files, which are not included. |
| `Predicting_Traffic_Accident_Severity.ipynb` | Explores the prepared data, compares models, evaluates a random forest, and saves it to `model.pkl`. |

To explore the modeling notebook locally, extract `Data.zip` in the project folder. In PowerShell you can use `Expand-Archive -LiteralPath Data.zip -DestinationPath .`. Open the notebook in Jupyter or VS Code, select a Python environment with NumPy, pandas, Matplotlib, seaborn, and scikit-learn installed, then skip the Google Colab drive-mount cell and change the CSV path to `Data.csv`. The feature preparation notebook also uses Google Drive paths and requires the separate original CSV files.

## Troubleshooting

- **PowerShell can’t find Python 3.10.** Use `py -0p` to see what is installed. Install 64-bit Python 3.10 if it’s missing.
- **The app can’t find `model.pkl`.** Run the launch command from the folder that contains both `streamlitt.py` and `model.pkl`.
- **The saved model fails to load after a package upgrade.** Use the project’s virtual environment and reinstall the pinned versions above.
