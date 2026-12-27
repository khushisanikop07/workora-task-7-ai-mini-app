# Workora Task 7: AI Mini-App with a Model Report (Pass-or-fail predictor)

A small web app that estimates the chance that a student passes an exam (final score 40 or more) from
five study habits. It is a practice project built on made-up data.

A teacher could try an app like this to practise spotting students who might need extra help before an exam.

## About the model

- Model: logistic regression (scikit-learn), trained on 400 made-up students.
- Inputs: study hours per week, attendance, sleep hours, practice tests taken, previous score.
- Output: the chance of passing, and "likely to pass" or "at risk of failing".
- Test results (80 students the model never saw): accuracy 0.900, recall for fail 0.667 (12 of 18 failing students found).

Full details, weaknesses and fairness concerns: see [model-report.pdf](model-report.pdf).

## Start the app on your own computer

You need Python 3.10 or newer.

```bash
python -m venv .venv
# Windows PowerShell:  .venv\Scripts\Activate.ps1
# Windows cmd.exe:     .venv\Scripts\activate.bat
# macOS or Linux:      source .venv/bin/activate
pip install -r requirements.txt
python train_model.py        # saves model.joblib and model_info.json
streamlit run app.py         # opens the app in your browser
```

Gradio version: `pip install gradio`, then `python app_gradio.py` and open the address it prints.

## Files

| File | What it is |
|---|---|
| app.py | the Streamlit app |
| app_gradio.py | the same app with Gradio |
| train_model.py | trains, tests and saves the model |
| requirements.txt | the Python packages the app needs |
| ml_student_scores_v1.csv | the made-up training data |
| model-report.pdf | the one-page model report |

## Limits

Do not use this app to make decisions about real students. It was trained on made-up data, misses about 1 in 3 failing students in testing, and knows nothing about health, family or exam day.
