# FuzzyDesk

**Human-centred fuzzy decision support for IT incident prioritization**

🔗 **Live app:** [live app](https://human-centred-fuzzy-decision-support-for-it-incident.streamlit.app/)](https://fuzzydesk.streamlit.app)

Designed by Elise Høimyr, credit to Sampson Twene for the initial app skeleton and its contents. The fuzzy model was developed all together with **Sara Fagella**, **Sampson Twene** and **Alec Imhof**. 

---

## What is a fuzzy model?

Most rules are all-or-nothing: an incident is either "urgent" or it isn't. A **fuzzy model** allows in-between answers, so an incident can be *somewhat* urgent and *fairly* severe at the same time. It combines these partial answers with simple, readable rules ("if severity is high and many users are affected, importance is high") and turns the result into one score. This is close to how an experienced support technician reasons, and every decision can be traced back to the rules.

## How FuzzyDesk scores an incident

You describe the incident with four inputs:

- **Severity** (0–10): how badly the service is affected, from *negligible* to *moderate* to *severe*.
- **Service criticality** (0–10): how important the affected service is to the business, from *low* to *high*.
- **Affected users** (0–100 %): how many users are hit, from *a few* to *some* to *many*.
- **Urgency** (0–10): how quickly it needs to be fixed, from *low* to *high*.

The model then works in two steps:

1. **Importance.** Severity, criticality and affected users are combined into one importance level (*low*, *medium* or *high*).
2. **Priority.** Importance and urgency are combined into the final result.

**Output:** a **priority score from 0 to 10** and a label: **Low**, **Medium**, **High** or **Critical**. Higher scores are handled first.

**Special case:** if the main service is completely blocked, the model skips the calculation and gives the incident the maximum score of 10 (Critical).

## What's in the app

- **Sign in** as a **Client** or a **Developer** (or create an account).
- **New incident** (clients and developers): describe an incident, get its recommended priority, then submit it.
- **My incidents** (clients): your reported incidents and their priorities.
- **Incident board** (developers): all incidents ranked by priority score. You can filter, search, change status (Open / In progress / Resolved), delete and export to CSV. **Samples** loads 20 test incidents.
- **About**:
  - **How it works:** the model and its workflow.
  - **Fuzzy model:** the membership functions and rules.
  - **Model evaluation:** compare the models on the evaluation datasets.
  - **Model development:** how the final model was chosen.
- Light and dark theme that follows your system setting, and a layout that works on phones.

## Why it's useful

- **Consistent:** the same incident always gets the same priority, whoever triages it.
- **Explainable:** every score comes from readable rules, not a black box.
- **Fast:** clients get an immediate priority estimate, and developers see the most important work at the top of the board.

*Limitation:* the model was evaluated on 41 synthetic incidents (85–86 % agreement with reference priorities). It has not been validated on real-world incidents, so it supports human judgement rather than replacing it.

## Run it locally

You need **Python 3.11 or newer** (check with `python3 --version`).

**macOS / Linux**

```bash
git clone https://github.com/elisehoi/FuzzyDesk.git
cd FuzzyDesk
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

**Windows (PowerShell)**

```powershell
git clone https://github.com/elisehoi/FuzzyDesk.git
cd FuzzyDesk
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
streamlit run app.py
```

The app opens at http://localhost:8501. Without any configuration it runs in demo mode: sign in with `client` / `client-demo` or `developer` / `developer-demo`.
