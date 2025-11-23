# AI Ethics & Fairness Audit: COMPAS Recidivism

### Project Overview
This repository evaluates the fairness of the COMPAS Recidivism algorithm as part of the PLP Academy AI Ethics assignment. It evaluates theoretical understanding of AI bias, analyzes real-world case studies (Amazon, Policing), and performs a technical audit using IBM's AI Fairness 360 toolkit.

### Repository Structure
*   **`notebooks/`**: Contains the Python code analyzing the COMPAS dataset for racial bias.
*   **`reports/`**: PDF submissions for theoretical questions, case studies, and the audit summary.
*   **`bonus/`**: A proposed policy framework for Ethical AI in Healthcare.

### Key Findings (Part 3 Audit)
Our technical audit revealed significant disparities in the COMPAS algorithm:
*   **Disparate Impact:** African-American defendants are flagged as high-risk at a much higher rate than Caucasian defendants.
*   **False Positives:** The False Positive Rate for African-Americans (~45%) is nearly double that of Caucasians (~23%).

### How to Run the Code
1. Clone this repository.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt