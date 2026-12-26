# Deploying ML Models with Flask

Trains a random forest on ten questionnaire responses and serves it through a REST API.

## Files
| Notebook | What it does |
|---|---|
| `ML_Model_Flask_Api.ipynb` | Trains the model, saves `model.sav`, starts the API on port 8000 |
| `Flask_Api_Call.ipynb` | Calls the API from Python |
| `Flask Rest API & Curl Command.ipynb` | Examples of GET and POST endpoints and `curl` |

## Data (not included)
`response.csv`: columns 2 to 11 are the features and column 12 is the target.

## Setup
The training notebook imports `sklearn.cross_validation`, so it needs **scikit-learn below 0.20** (or change the import to `sklearn.model_selection`).
```bash
pip install flask pandas numpy requests jupyter "scikit-learn<0.20"
```

## Usage
1. Change the hard-coded working directory in `ML_Model_Flask_Api.ipynb`.
2. Run all its cells. The last one keeps the server running.
3. From another terminal (bash syntax):
```bash
curl -X POST http://localhost:8000/api/make_predict \
  -H "Content-Type: application/json" \
  -d '{"ques_1_response":0,"ques_2_response":1,"ques_3_response":1,"ques_4_response":0,"ques_5_response":1,"ques_6_response":0,"ques_7_response":0,"ques_8_response":1,"ques_9_response":1,"ques_10_response":1}'
```
Example response, assuming integer class labels (`predictions` is a JSON-encoded string):
```json
{"predictions": "[{\"0\":1}]"}
```

## Limitations
Demo only: no input validation or authentication. Load pickle files only from sources you trust.
