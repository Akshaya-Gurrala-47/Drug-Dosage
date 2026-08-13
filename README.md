# AI-Powered Smart Prescription Analyzer

An AI-powered **Smart Prescription Analyzer** built with **FastAPI** that extracts medicine names from prescription text using fuzzy matching and provides drug information, dosage recommendations, disease relevance, safety notes, and alternative medicines.

> ⚠️ **Disclaimer:** This project is a demonstration/educational tool. It is **not a substitute for professional medical advice, diagnosis, or treatment**. Always consult a qualified healthcare professional before making medication decisions.

## Features

* Extracts medicine names from prescription text.
* Uses **RapidFuzz** for fuzzy medicine-name matching.
* Supports medicine aliases and common brand names.
* Provides adult dosage information.
* Calculates basic child dosage using patient weight.
* Provides disease/condition relevance analysis.
* Displays medication safety notes.
* Suggests alternative medicines from the database.
* Provides a simple responsive web interface.
* Runs using **FastAPI** and **Uvicorn**.
* Can be exposed publicly using **Ngrok**.
* Supports execution in **Google Colab/Jupyter** environments.

## Technologies Used

* **Python**
* **FastAPI** – Backend web framework
* **Uvicorn** – ASGI server
* **RapidFuzz** – Fuzzy medicine-name matching
* **Pyngrok** – Ngrok tunneling
* **Requests**
* **Nest Asyncio** – Asyncio support for notebook environments
* **HTML/CSS** – Frontend interface

## Supported Medicines

The current demo database contains:

* Paracetamol
* Ibuprofen
* Amoxicillin
* Azithromycin
* Loratadine
* Metoprolol

Each medicine contains information such as:

* Aliases
* Adult dosage
* Child dosage
* Weight-based dosage information
* Medical indications
* Safety notes
* Alternative medicines

## How It Works

### 1. User enters prescription information

The user provides:

* Prescription text
* Patient age
* Patient weight
* Primary disease/condition

Example:

```text
Rx: Amoxicillin 500mg, Paracetamol if fever
```

### 2. Medicine extraction

The application splits the prescription text into words and compares each word with the medicine database.

RapidFuzz's `WRatio` algorithm is used to find approximate matches.

For example:

```text
Paracetmol
```

can potentially be matched with:

```text
Paracetamol
```

when the similarity score is above the configured threshold.

### 3. Patient-specific dosage analysis

The application determines whether the patient is an adult or child.

For children, weight-based calculations are performed using:

```text
Dose = Patient Weight × Dose per kg
```

For example, if a medicine uses a range of `10–15 mg/kg` and the patient weighs `20 kg`:

```text
Minimum = 20 × 10 = 200 mg
Maximum = 20 × 15 = 300 mg
```

The application then displays the calculated range.

### 4. Disease relevance

The entered disease/condition is compared with the medicine's stored indications.

For example:

```text
Condition: Fever
Medicine: Paracetamol
```

The application identifies Paracetamol as relevant based on the configured database.

### 5. Results

The application displays:

| Information      | Description                                  |
| ---------------- | -------------------------------------------- |
| Matched Drug     | Medicine identified from prescription        |
| Recommended Dose | Adult or calculated child dosage             |
| Analysis Notes   | Disease relevance and safety information     |
| Alternatives     | Alternative medicines stored in the database |

## Project Workflow

```text
Prescription Text
        ↓
Text Processing
        ↓
Medicine Name Extraction
        ↓
Fuzzy Matching with Drug Database
        ↓
Matched Medicines
        ↓
Patient Information
(Age + Weight + Condition)
        ↓
Dosage Analysis
        ↓
Disease Relevance Check
        ↓
Safety Notes + Alternatives
        ↓
HTML Results Page
```

## Installation

Install the required Python packages:

```bash
pip install fastapi "uvicorn[standard]" pyngrok requests rapidfuzz nest_asyncio
```

## Running the Application

The provided code is designed to run in **Google Colab/Jupyter**.

After running the code:

1. Required libraries are installed.
2. The FastAPI application is created.
3. An Ngrok tunnel is established.
4. Uvicorn starts the FastAPI server.
5. A public URL is displayed.
6. Open the displayed URL in a browser.

The application will show a URL similar to:

```text
https://xxxxxxxx.ngrok-free.app
```

## API Endpoints

### `GET /`

Displays the prescription analyzer form.

### `POST /analyze`

Accepts prescription information and returns the analysis results.

Parameters:

```text
prescription_text
age
weight
disease
```

Example request data:

```text
Prescription Text: Amoxicillin 500mg, Paracetamol
Age: 30
Weight: 65
Disease: Fever
```

## Important Security Note

**Never publish your Ngrok authentication token in GitHub, README files, screenshots, or public notebooks.**

The token included in the code you provided is a secret credential. You should **revoke/rotate that token in your Ngrok account** and replace it with a new token before sharing the project publicly.

A safer approach is to store it in an environment variable:

```python
import os

NGROK_AUTH_TOKEN = os.getenv("NGROK_AUTH_TOKEN")
```

Then configure the environment variable separately rather than hard-coding the token in the source code.

## Limitations

This is a demonstration project and has several limitations:

* The medicine database contains only a limited number of medicines.
* Dosage information is simplified.
* The fuzzy matching approach may produce incorrect matches.
* Disease matching is based on simple keyword comparison.
* Drug interactions are not comprehensively checked.
* Contraindications are not comprehensively validated.
* The system does not replace a doctor or pharmacist.
* Dosage recommendations should not be used directly for patient treatment.

## Future Enhancements

Possible improvements include:

* Add a larger medicine database.
* Implement OCR for handwritten prescriptions.
* Add drug-drug interaction checking.
* Add allergy and contraindication checking.
* Improve disease and medicine validation using NLP/LLMs.
* Add authentication and user management.
* Store analysis history securely.
* Add a proper frontend using React.
* Add database support using PostgreSQL/MySQL.
* Deploy the application using Docker and a cloud platform.
* Add stronger medical safety validation and professional review.

## Author

Developed as an **AI-powered Smart Prescription Analyzer** project demonstrating FastAPI, fuzzy matching, patient-specific analysis, and web application development.

## Disclaimer

This project is intended **only for educational and demonstration purposes**. The information generated by the application should not be considered medical advice. Medication selection and dosage decisions must be made by qualified healthcare professionals.
