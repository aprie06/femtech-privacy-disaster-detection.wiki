# Methodology

This page details the technical approach for detecting privacy policy deception in femtech applications.

---

## Overview

The project uses a three-stage approach:

1. **BERT Classification** - Categorize privacy policy sentences
2. **Natural Language Inference (NLI)** - Detect contradictions between claims and practices
3. **Integrated Risk Scoring** - Combine signals into actionable risk scores

---

## Stage 1: BERT Classification

### Model Configuration

| Parameter | Value |
|-----------|-------|
| Base Model | bert-base-uncased |
| Parameters | 110M |
| Learning Rate | 2e-5 |
| Batch Size | 16 |
| Epochs | 3 |
| Max Sequence Length | 128 tokens |

### The Class Imbalance Problem

Initial training achieved only 37.8% accuracy due to severe class imbalance:

| Category | Samples | Percentage |
|----------|---------|------------|
| Data Collection | 563 | 37.1% |
| Data Sharing | 403 | 26.6% |
| Legal Compliance | 20 | 1.3% |

The 9.8x ratio between largest and smallest classes caused the model to predict only the majority class.

### Solution