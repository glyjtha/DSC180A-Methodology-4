---
layout: page
title: Methodology Assignment 4 — Task 2
---

# DSC180A — Methodology 4 (Task 2)

**Name & Email**  
Juntong Ye — juy037@ucsd.edu

**Section & Mentor**  
Section: B20· Mentor: Kyle Shannon

---

**What is the most interesting topic covered in your domain this quarter?**  
The most interesting topic was integrating multimorbidity (combinations of chronic conditions) into sepsis risk stratification on MIMIC-III. Going beyond short-term vitals to include comorbidity structure surfaced real-world challenges—label noise, temporal leakage, calibration drift, and subgroup gaps—while opening doors to more clinically useful and interpretable models.

**Describe a potential investigation you would like to pursue for your Quarter 2 Project.**  
I want to make a product for spesis.

**What is a potential change you’d make to the approach taken in your current Quarter 1 Project?**  
I would harden the temporal design: separate observation, prediction, and outcome windows to eliminate leakage, and add a small label-error audit for edge cases. I’d also elevate calibration and decision-curve analysis to first-class results and script the full preprocessing/feature pipeline with versioning and lightweight CI for reproducibility.

**What other techniques would you be interested in using in your project?**  
K-means and LCA