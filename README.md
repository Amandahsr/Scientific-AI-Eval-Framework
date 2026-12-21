# Scientific-AI-Evaluation-Framework

## Overview
This project proposes a framework for training and evaluating AI agents on scientific reasoning tasks using phenotypic imaging and multiomics data. 

The framework decomposes complex scientific applications into foundational scientific competencies and progressively more challenging reinforcement learning environments. Each environment defines the required input data, expected agent outputs, ground-truth annotations and reward functions. 

Drug-induced liver toxicity assessment is used as a case study to demonstrate how foundational scientific skills can be applied to problems in pharmaceutical R&D.

## Training and Evaluation environments
Six tasks are proposed across four environment families. 

Reward functions are designed to assess both the correctness of predicted scientific outputs and their supporting quantitative evidence. More complex environments incorporate conditional partial credit and rubric-based assessment of scientific interpretations.

<p align="center">
  <img width="850" alt="Phenotypic imaging skill tree" src="https://github.com/user-attachments/assets/30a62f93-3e71-4cf1-a11e-5492b1243fd0" />
</p>

## Dataset reliability and scalability
The framework prioritizes publicly available datasets with experimentally validated or expert-annotated reference measurements for foundational scientific tasks. It also considers:
- Ground-truth availability and reliability.
- Programmatic derivation of reference measurements.
- Dataset augmentation and scalability.
- Biological variability and experimental confounders.
- Independent experimental validation for downstream applications.

## Technical report
The full report provides detailed task specifications, proposed dataset sources, reward functions and examples for each environment. Read the full technical report [here](https://github.com/Amandahsr/Scientific-AI-Eval-Framework/blob/main/RL%20environments.pdf).

## License
Copyright © 2026 Amanda Ho.

Original materials authored by Amanda Ho are licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/).

Third-party materials remain subject to their respective licenses.
