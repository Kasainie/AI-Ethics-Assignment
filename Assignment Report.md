AI Ethics: Designing Responsible and Fair AI Systems 🌍⚖️

 Date: October 26, 2023

📖 Overview

This repository contains our group submission for the "Designing Responsible and Fair AI Systems" assignment. It includes a theoretical analysis of algorithmic bias, case study reviews, a policy proposal for healthcare AI, and a technical audit of the COMPAS recidivism dataset using IBM's AI Fairness 360 toolkit.

📂 Repository Structure

README.md: This file, containing the full assignment report and documentation.

bias_audit_compas.py: Python script performing the fairness audit on the COMPAS dataset.

ai_ethics_report.pdf: (Optional) PDF export of the written report.

🚀 Setup & Usage

To run the fairness audit script (bias_audit_compas.py), follow these steps:

Prerequisites

Python 3.8 or higher

pip package manager

Installation

Clone the repository:

git clone [https://github.com/Kasainie/ai-ethics-assignment.git]
cd ai-ethics-assignment


Install dependencies:

pip install numpy pandas matplotlib aif360


Note: You may need to manually download the COMPAS dataset as instructed by the aif360 library prompts.

Run the audit:

python bias_audit_compas.py


📝 Assignment Report

Part 1: Theoretical Understanding (30%)

1. Short Answer Questions

Q1: Define algorithmic bias and provide two examples of how it manifests in AI systems.

Definition: Algorithmic bias refers to systematic and repeatable errors in a computer system that create unfair outcomes, such as privileging one arbitrary group of users over others. It often arises from unrepresentative training data or flawed model design.

Examples:

Historical Bias: An AI trained on historical hiring data may learn to downgrade resumes from women if the industry was historically male-dominated.

Representation Bias: A computer vision system trained primarily on light-skinned faces may fail to accurately recognize darker-skinned faces.

Q2: Explain the difference between transparency and explainability in AI.

Transparency: Openness regarding the system's design, data sources, and logic ("How was this built?").

Explainability (XAI): describing the internal reasoning behind a specific output in human-understandable terms ("Why did the model make this decision?").

Importance: Transparency ensures process integrity for auditors, while explainability fosters trust for end-users.

Q3: How does GDPR impact AI development in the EU?

Article 22: Restricts solely automated decision-making with legal effects.

Right to Explanation: Users have a right to know the logic behind automated decisions.

Data Minimization: Discourages hoarding massive datasets, requiring data collection to be purposeful and limited.

2. Ethical Principles Matching

A) Justice: Fair distribution of AI benefits and risks.

B) Non-maleficence: Ensuring AI does not harm individuals or society.

C) Autonomy: Respecting users’ right to control their data and decisions.

D) Sustainability: Designing AI to be environmentally friendly.

Part 2: Case Study Analysis (40%)

Case 1: Biased Hiring Tool (Amazon)

Source of Bias: Historical/Data Bias. The model was trained on 10 years of resumes from a male-dominated industry, learning to penalize terms associated with women (e.g., "women's chess club").

Proposed Fixes:

Data Re-weighting: Resample data to ensure equal representation.

Feature Blindness: Remove gender-specific keywords and proxies.

Adversarial Training: Use an adversary network to penalize the model if it can predict gender.

Metrics: Demographic Parity and Equal Opportunity Difference.

Case 2: Facial Recognition in Policing

Ethical Risks: Wrongful arrests due to high false-positive rates for minorities; violation of privacy via "panopticon" surveillance; feedback loops leading to over-policing.

Recommended Policies:

Human-in-the-Loop: Matches are leads, not probable cause.

Mandatory Auditing: Strict accuracy thresholds across demographics before deployment.

Ban on Mass Surveillance: Limit use to post-event investigations of serious crimes.

Part 3: Practical Audit Summary (25%)

Dataset: COMPAS Recidivism Dataset

Tool: AI Fairness 360 (IBM)

Findings:
Our analysis revealed significant racial disparities:

Disparate Impact: African American defendants are flagged as "High Risk" at a significantly higher rate than Caucasian defendants.

False Positive Rate: African American defendants are misclassified as high-risk (when they do not re-offend) at nearly double the rate of White defendants (45% vs 23%).

False Negative Rate: White defendants who did re-offend were more likely to be labeled low-risk.

Remediation:
We recommend applying Calibrated Equalized Odds post-processing to adjust output scores, ensuring error rates are balanced across racial groups.

Part 4: Ethical Reflection (5%)

Project: AI-Powered Student Essay Grader

Reflection:
The primary risk is bias against non-standard English dialects (e.g., AAVE). A model trained on standard academic papers might unfairly penalize diverse linguistic backgrounds.

Strategy: Diversify training data to include valid dialects; ensure the tool explains why a grade was given (Autonomy); and implement a human appeal process (Justice).

Bonus Task: Healthcare AI Policy (10%)

Guideline for Ethical AI Use in Clinical Diagnostics

Patient Consent & Autonomy:

Mandatory informed consent for AI usage.

Clear opt-out mechanisms for human-only review.

Strict anonymization of data used for retraining.

Bias Mitigation:

Representative Sampling: Models must be trained on diverse datasets (age, sex, race) or be prohibited from general rollout.

Sub-group Testing: Mandatory audits for performance disparities (e.g., skin cancer detection on different skin tones).

Transparency:

Model Cards: Accessible documentation of limitations and metrics.

Physician Override: AI is a support tool; physicians retain liability and decision-making authority.