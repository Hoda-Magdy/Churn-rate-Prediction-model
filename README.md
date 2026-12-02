# Churn-rate prediction

Scripts for a client-and-order table. They build a smaller client file, label accounts that never had an executed order, fit one classifier, and separately fit a straight line to a fixed yearly churn table.

No accuracy number is stored in this repository. The classifier prints a report when you run it.

## Data

| File | Role |
|---|---|
| `clients_data_competition.csv` | Client rows, including account id, company name, and birth date |
| `orders_data_competition.csv` | Order rows, including account id, order time, and execution status |
| `enhanced_hsb_clients.csv` | Output of `main.py`: HSB clients plus age and latest order |

`orders_data_competition.csv` is about 96 MB. Keep the CSVs here only if the source competition allows them to be republished.

## What each script does

`main.py` uses the Python standard library only. It keeps clients whose company name contains `hsb`, then adds:

- latest order id and date
- age today
- age on the date of the latest order

It writes `enhanced_hsb_clients.csv`.

`machine model.py` loads that file and the full orders file. An account is labeled `0` if any of its orders has execution status `Executed`, and `1` otherwise. The source comment marks this label as a placeholder. The script also adds `Executed Orders Count` from that same status, so the count and the label describe one fact. A high score on this split would not mean the model can predict a future cancellation.

The script then imputes numeric fields, one-hot encodes text fields, fits `HistGradientBoostingClassifier` on an 80/20 split (`random_state=42`), and prints `classification_report`. It does not write the report to a file.

`regressmodel.py` does not read the CSVs. It fits `LinearRegression` to a year-and-rate table written in the file (1998–2023) and prints a rate for 2024 and 2025.

## Run

```bash
python -m venv .venv
```

On Windows:

```bash
.venv\Scripts\activate
pip install pandas scikit-learn numpy
python main.py
python "machine model.py"
python regressmodel.py
```

On macOS or Linux, activate with `source .venv/bin/activate` and use the same three commands.

## Layout

- `main.py` — filter HSB clients and add age and latest order
- `machine model.py` — placeholder churn label and gradient-boosting classifier
- `regressmodel.py` — line fit on the fixed yearly table
