---
title: Homework 4 -- Ukrainian Mathematical Problem Solving with MamayLM
author: Kalmuk Yaropolk
course: Artificial Intelligence · UCU
date: 2026-12-13
---

# Ukrainian Mathematical Problem Solving with Small Language Models

## 1. Introduction

The goal of this project was to evaluate small language models on Ukrainian Grade 5 mathematical word problems. The task focused on understanding problem statements, performing mathematical calculations, and producing answers in the required numerical format.

The main model used in the experiments was **MamayLM-Gemma-3-4B-IT**. The project investigated whether different prompting strategies could improve the model's mathematical reasoning and answer accuracy.

## 2. Dataset and Preparation
The dataset contained:

- Training set: 1,526 examples with 8 columns.
- Test set: 3,561 examples with 4 columns.
- 29 distinct mathematical skills.

The training data included problem statements, expected answers, explanations, hints, and typical errors.

For evaluation, the training dataset was divided into:

- Training portion: 1,220 examples (80%).
- Validation portion: 306 examples (20%).

A stratified split with `random_state=42` was used to preserve the distribution of mathematical skills across both subsets. The same validation split was used for all MamayLM prompting experiments to ensure a fair comparison.

## 3. Experimental Setup

MamayLM-Gemma-3-4B-IT was loaded using Hugging Face Transformers with 4-bit NF4 quantization and FP32 computation.

The experiments were conducted in Google Colab using a GPU environment.

The main evaluation metric was **accuracy**, calculated as:

\[
Accuracy = \frac{\text{Number of correct predictions}}{\text{Total predictions}} \times 100\%
\]

Predicted answers were extracted from model responses and normalized before comparison with the expected answers. Normalization handled decimal separators and equivalent fraction representations.

## 4. Prompting Strategies

Three prompting strategies were evaluated.

### 4.1 Zero-shot prompting

The model received a mathematical problem and was asked to solve it independently, provide a short explanation, and state the final numerical answer.

No examples were provided in the prompt.

### 4.2 Answer-first prompting

The model was instructed to determine the final answer before providing its explanation. It was also asked to check its calculations and put the answer in the first line.

The purpose was to make answer extraction easier and reduce the possibility of incomplete responses.

### 4.3 Chain-of-Thought with Verification

The model was instructed to follow a structured process:

1. Identify exactly what the problem asks.
2. Perform the required calculations.
3. Verify the result using another calculation.
4. Provide the final answer.

This strategy encouraged the model to check its reasoning before producing the answer.

## 5. Results and Analysis

The following table presents the validation results for MamayLM.

| Strategy | Correct | Total | Accuracy |
|---|---:|---:|---:|
| Zero-shot | 205 | 306 | 66.99% |
| Answer-first | 204 | 306 | 66.67% |
| CoT with verification | 251 | 306 | **82.03%** |

The best result was achieved using Chain-of-Thought prompting with verification. It improved accuracy by approximately 15 percentage points compared with zero-shot prompting.

Answer-first prompting did not improve performance. Although it made final answers easier to extract, the model sometimes produced an incorrect answer in the first line even when its subsequent explanation contained the correct calculation.

### 5.1 Performance by Mathematical Skill

The CoT with verification strategy achieved strong results in several categories, including:

- Geometry and volume calculations (G-VOL): 100%.
- Motion problems (MOTION): 100%.
- Equations involving addition and subtraction (EQ-ADD-SUB): 100%.
- Time and length conversions (U-TIME, U-LEN): 100%.

The weakest categories were:

| Skill | Accuracy |
|---|---:|
| N-DIVTEST | 0.00% |
| N-LCM | 22.22% |
| N-GCD | 40.00% |
| N-ROUND | 58.33% |

These results suggest that the model had particular difficulty with divisibility, least common multiples, greatest common divisors, and rounding.

The results should be interpreted with caution because some skills had relatively few validation examples.

### 5.2 Main Observations

The experiments demonstrated that prompting strategy significantly affected model performance.

Simply asking the model to solve a problem was less effective than providing a structured procedure that included verification.

However, verification did not eliminate all errors. The model could still misunderstand what quantity was requested or make arithmetic mistakes.

## 6. Final Kaggle Submission

For the final test predictions, MamayLM was used with a shorter answer-oriented prompt that instructed the model to solve the problem, verify the calculation, and return the final numerical answer.

Predictions were generated in batches of eight to reduce inference overhead. Progress was periodically saved to Google Drive to allow recovery if the runtime disconnected.

The final submission contained 3,561 predictions, corresponding to all test examples. Missing answers were retried using the same model.

The resulting CSV file contained the required `id` and `answer` columns.

**Kaggle public score:** [INSERT SCORE AFTER KAGGLE EVALUATION]

## 7. Limitations

Several limitations should be considered:

- Only one model was fully evaluated using the three prompting strategies described above.
- The validation set contained 306 examples, so per-skill results may be unstable for categories with few examples.
- The model sometimes produced incorrect numerical answers despite providing plausible explanations.
- The final test prompt was shorter than the best-performing validation CoT prompt, so its performance cannot be assumed to match the 82.03% validation accuracy.
- LoRA fine-tuning was not completed as part of the experiments documented in this report.

## 8. Conclusion

The project showed that prompt design can have a substantial effect on the mathematical problem-solving performance of small language models.

MamayLM achieved its best validation accuracy of **82.03%** using Chain-of-Thought prompting with verification. This was significantly better than both zero-shot and answer-first prompting.

The experiments also revealed specific weaknesses in number theory tasks, particularly divisibility, LCM, and GCD problems.

Future work could investigate LoRA fine-tuning, compare additional permitted models, and develop more effective strategies for the mathematical skills where the model performed poorly.

## 9. Reproducibility

The experiments were performed using:

- Python
- Google Colab
- PyTorch
- Hugging Face Transformers
- BitsAndBytes
- Scikit-learn
- Pandas

The validation split used `random_state=42`.

The project notebook and experiment results are available in the accompanying public GitHub repository.

Model: [INSA