# resume-parsing-screening-pipeline

> An end-to-end resume parsing and candidate screening pipeline that extracts skills, experience, education, and certifications from raw resume text, scores candidates across multiple weighted dimensions, and outputs fit recommendations to support data-driven hiring decisions.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Output Schema](#output-schema)
- [Scoring Methodology](#scoring-methodology)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

This pipeline automates the first-pass screening of job applicants by parsing raw resume text and computing a structured fitness score across multiple hiring dimensions. It eliminates manual effort in the initial review stage and produces consistent, auditable candidate rankings.

The pipeline accepts raw resume text as input and outputs a CSV with extracted attributes, individual dimension scores, a weighted final score, and a recommendation label per candidate.

---

## Features

- **Resume Parsing** — Extracts key attributes from unstructured resume text including skills, years of experience, education level, and certifications.
- **Keyword Matching** — Counts and scores how many job-relevant keywords appear in each resume.
- **Semantic Similarity Scoring** — Computes a similarity score between the resume and a target job description.
- **Multi-Dimensional Scoring** — Evaluates candidates across experience, education, and certification axes independently.
- **Final Score Aggregation** — Combines individual scores into a single weighted final score.
- **Recommendation Output** — Labels each candidate as `High Fit`, `Medium Fit`, or `Low Fit` based on score thresholds.
- **CSV Output** — Results are exported in a structured, analysis-ready CSV format.

---

## Output Schema

The pipeline produces a CSV file with the following columns:

| Column | Type | Description |
|---|---|---|
| `candidate_id` | int | Unique identifier for each candidate |
| `resume_text` | str | Raw input resume text |
| `skills_extracted` | str | Comma-separated list of extracted skills |
| `experience_extracted` | int | Years of experience parsed from resume |
| `education_extracted` | str | Highest education level identified |
| `certifications_extracted` | int | Number of certifications detected |
| `keyword_match_count` | int | Count of matched job-relevant keywords |
| `keyword_score` | float | Normalized keyword match score |
| `similarity_score` | float | Semantic similarity to job description |
| `experience_score` | float | Score based on years of experience |
| `education_score` | float | Score based on education level |
| `certification_score` | float | Score based on certifications held |
| `final_score` | float | Weighted aggregate of all dimension scores |
| `recommendation` | str | Fit label: `High Fit`, `Medium Fit`, or `Low Fit` |

---

## Scoring Methodology

Each candidate is evaluated across five dimensions that are combined into a final score:

```
final_score = w1 * keyword_score
            + w2 * similarity_score
            + w3 * experience_score
            + w4 * education_score
            + w5 * certification_score
```

Recommendation thresholds (default):

| Label | Score Range |
|---|---|
| High Fit | ≥ 0.75 |
| Medium Fit | 0.50 – 0.74 |
| Low Fit | < 0.50 |

Weights and thresholds are configurable via the project configuration file.

---

## Getting Started

### Prerequisites

- Python 3.8+
- pip

### Installation

```bash
git clone https://github.com/your-org/resume-parsing-screening-pipeline.git
cd resume-parsing-screening-pipeline
pip install -r requirements.txt
```

---

## Usage

### Run the pipeline

```bash
python main.py --input data/resumes.csv --job-description data/jd.txt --output results/output.csv
```

### CLI Arguments

| Argument | Required | Description |
|---|---|---|
| `--input` | Yes | Path to input CSV containing resume texts |
| `--job-description` | Yes | Path to the target job description text file |
| `--output` | No | Output path for results CSV (default: `output.csv`) |
| `--threshold-high` | No | Score threshold for High Fit (default: 0.75) |
| `--threshold-medium` | No | Score threshold for Medium Fit (default: 0.50) |

### Example

```bash
python main.py \
  --input data/candidates.csv \
  --job-description data/senior_engineer_jd.txt \
  --output results/screening_output.csv \
  --threshold-high 0.70 \
  --threshold-medium 0.45
```

---

## Project Structure

```
resume-parsing-screening-pipeline/
├── data/
│   ├── resumes.csv                  # Input resume data
│   └── jd.txt                       # Target job description
├── results/
│   └── resume_parsing_screening_output.csv   # Sample output
├── src/
│   ├── parser.py                    # Resume text parsing logic
│   ├── scorer.py                    # Scoring and aggregation
│   ├── recommender.py               # Fit label assignment
│   └── utils.py                     # Helper functions
├── main.py                          # Pipeline entry point
├── config.yaml                      # Weights and threshold configuration
├── requirements.txt
└── README.md
```

---

## Contributing

Contributions are welcome. Please open an issue to discuss proposed changes before submitting a pull request.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a pull request

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
