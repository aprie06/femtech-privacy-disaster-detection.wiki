# Results

This page presents the full findings from the privacy policy deception detection analysis.

---

## Model Performance Summary

| Stage | Method | Metric | Result |
|-------|--------|--------|--------|
| 1 | Initial BERT | Classification | 37.8% |
| 2 | Weighted BERT | Classification | 59.5% |
| 3 | BERT on Violations | Detection | 22.2% |
| 4 | Hybrid (BERT + Rules) | Detection | 52.0% |
| 5 | **NLI (DeBERTa)** | **Contradiction** | **76.4%** |

---

## NLI Contradiction Results

### Average Scores by Application

| App | Contradiction Score | Severity |
|-----|--------------------:|----------|
| Flo | 0.838 | CRITICAL |
| Ovia | 0.823 | CRITICAL |
| Glow | 0.765 | CRITICAL |
| Maya | 0.680 | HIGH |
| MIA Fem | 0.650 | HIGH |
| Clue | 0.600 | HIGH |
| Period Tracker | 0.460 | MEDIUM |
| Apple Health | 0.080 | LOW |

### Severity Distribution

| Severity | Count | Percentage |
|----------|------:|------------|
| CRITICAL | 11 | 73.3% |
| HIGH | 3 | 20.0% |
| MEDIUM | 1 | 6.7% |
| LOW | 0 | 0.0% |

**93.3% of documented violations were detected as HIGH or CRITICAL severity.**

---

## Integrated Risk Scores

| App | Risk Score | Level | Regulatory Action |
|-----|----------:|-------|-------------------|
| Flo | 73.5 | CRITICAL | FTC Settlement + $59.5M Class Action |
| Ovia | 72.6 | CRITICAL | Washington Post Investigation |
| Glow | 58.2 | HIGH | $250K California AG Fine |
| Maya | 45.1 | MEDIUM | Facebook SDK Removal |
| MIA Fem | 42.8 | MEDIUM | Privacy International Report |
| Clue | 38.4 | MEDIUM | Data Broker Discovery |
| Period Tracker | 28.6 | LOW | Minor concerns |
| Apple Health | 12.4 | LOW | None (Control) |

### Regulatory Alignment: 100%

Every application rated CRITICAL or HIGH faced regulatory enforcement action. The LOW-rated control (Apple Health) has no enforcement history.

---

## Key Findings

### Finding 1: Classification vs Detection Gap

BERT achieved 59.5% classification accuracy but only 22.2% violation detection rate. This 37.3 percentage point gap demonstrates that traditional NLP classification is insufficient for detecting deception.

### Finding 2: NLI Effectiveness

Zero-shot NLI achieved 76.4% average contradiction scores without any domain-specific fine-tuning. This suggests strong transfer learning capabilities for privacy policy analysis.

### Finding 3: Control Validation

Apple Health (control) scored 0.08 contradiction and 0.68 entailment, correctly identifying it as having consistent policy-practice alignment.

### Finding 4: Violation Type Patterns

Highest contradiction scores by violation type:

| Violation Type | Avg Score |
|---------------|----------:|
| Employer Sharing | 0.87 |
| Facebook Data Sharing | 0.84 |
| SDK Tracking | 0.79 |
| Security Failures | 0.77 |
| Data Broker Leakage | 0.62 |

---

## Documented Violations Analyzed

### Flo Health (5 violations)

1. **Facebook Analytics Sharing** - Shared pregnancy/period data 2016-2019
2. **SDK Tracking** - AppsFlyer, Flurry embedded without disclosure
3. **Data Retention** - User notes retained indefinitely
4. **Pre-checked Consent** - Default opt-in for data sharing
5. **Third Party Exposure** - Data exposed to 8+ parties

**Enforcement:** FTC Settlement 2021, $59.5M Class Action 2025

### Ovia (3 violations)

1. **Employer Sharing** - Health data shared via wellness programs
2. **Insurance Sharing** - Pregnancy status shared with insurers
3. **Ad Tracking** - 11 data points collected for advertising

**Enforcement:** Washington Post Investigation 2019, Consumer Reports 2020

### Glow (2 violations)

1. **Security Vulnerability** - Data accessible via email address
2. **Partner Access** - Unauthorized partner account access

**Enforcement:** $250,000 California AG Fine 2020