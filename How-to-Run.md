# How to Run

This page provides step-by-step instructions for running the privacy policy deception detection system.

---

## Quick Start: Google Colab Demo

The fastest way to try the system:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aprie06/femtech-privacy-disaster-detection/blob/main/demo/Femtech_Privacy_Demo.ipynb)

1. Click the badge above
2. Run all cells (Runtime > Run all)
3. Wait 2-3 minutes for model to load
4. Try the interactive examples

---

## Local Installation

### Requirements

- Python 3.8 or higher
- 8GB RAM minimum (16GB recommended)
- GPU optional but recommended

### Step 1: Clone Repository
```bash
git clone https://github.com/aprie06/femtech-privacy-disaster-detection.git
cd femtech-privacy-disaster-detection
```

### Step 2: Create Virtual Environment
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
# or
venv\Scripts\activate     # Windows
```

### Step 3: Install Dependencies
```bash
pip install -r src/requirements.txt
```

---

## Running the Models

### BERT Classification

Train the BERT classifier on labeled privacy policy sentences:
```bash
python src/bert_classifier.py \
    --data data/sample_labeled_sentences.csv \
    --output results/bert_output
```

**Outputs:**
- `best_model.pt` - Trained model weights
- `confusion_matrix.png` - Classification visualization
- `training_history.png` - Loss and accuracy curves
- `results_summary.txt` - Performance metrics

### NLI Contradiction Detection

Analyze policy-violation pairs for contradictions:
```bash
python src/nli_detector.py \
    --violations data/violations_policy_pairs.csv \
    --output results/nli_output
```

**Outputs:**
- `nli_results.csv` - Contradiction scores for each pair
- `risk_scores.csv` - Integrated risk rankings by app
- `nli_analysis.png` - Visualization dashboard

---

## Streamlit Web Demo

Run the interactive web interface locally:
```bash
pip install streamlit
streamlit run demo/streamlit_app.py
```

Then open http://localhost:8501 in your browser.

---

## Data Format

### Input: Labeled Sentences

CSV with columns:
- `sentence` - Privacy policy text
- `label` - Category (0-8)
- `app_name` - Source application

### Input: Violation-Policy Pairs

CSV with columns:
- `violation_id` - Unique identifier
- `app_name` - Application name
- `violation_type` - Type of violation
- `policy_sentence` - What the policy claims
- `violation_description` - What actually happened
- `source` - Evidence source
- `year` - Year discovered

---

## Expected Results

After running NLI detection, you should see:
```
NLI CONTRADICTION ANALYSIS SUMMARY
============================================================
Average contradiction score: 0.764
Violations classified as contradictions: 14/15

Severity breakdown:
CRITICAL    11
HIGH         3
MEDIUM       1
LOW          0

Risk scores by app:
Flo            73.5  CRITICAL
Ovia           72.6  CRITICAL
Glow           58.2  HIGH
Apple Health   12.4  LOW
```

---

## Troubleshooting

### Out of Memory Error

Reduce batch size or use CPU:
```python
device = torch.device("cpu")
```

### Model Download Slow

DeBERTa-large is 1.5GB. First run takes 5-10 minutes to download.

### CUDA Not Found

Install PyTorch with CUDA support:
```bash
pip install torch --index-url https://download.pytorch.org/whl/cu118
```

Or run on CPU (slower but works).

---

## Citation

If you use this code, please cite:
```bibtex
@article{prieto2025femtech,
  title={Detecting Privacy Policy Deception in Reproductive Health Applications:
         A Deep Learning Approach to Human-Induced Data Disasters},
  author={Prieto, Alexis},
  journal={ML/Deep Learning Research},
  year={2025}
}
```