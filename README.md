# Project Overview

This project implements a machine learning system that predicts code usage patterns from software documentation text.
It explores both baseline (Bag-of-Words) and advanced (BERT-based) NLP models to classify documentation and generate probable code usage examples.

The goal is to bridge the gap between natural language and source code, enabling smarter developer tools such as code recommendation, documentation assistants, and context-based code completion.

# Objectives

Transform API and function documentation into code-relevant insights.

Build models that understand documentation semantics.

Evaluate both classical ML and transformer-based deep learning approaches.

# Dataset

Source: CodocBench
 (Python API documentation dataset)

Structure:
Input: API or function descriptions (documentation text)
Output: Code usage categories or generated code snippets

Categories include:

1. Data Processing
2. Machine Learning / Modeling
3. Web & API Requests
4. File Operations
5. Visualization

# Models
## 1. Baseline Model

Technique: Bag-of-Words + Logistic Regression

Purpose: Establish a reference accuracy for documentation classification.

## 2. Advanced Model

Technique: Fine-tuned BERT-based Transformer

Purpose: Capture deeper contextual meaning in documentation for better predictions.

# Evaluation Metrics:

1. Accuracy for classification tasks
2. BLEU Score for code generation performance
3. Removal of HTML tags, code blocks, URLs, and special symbols
4. Normalization of whitespace and text casing
5. Category extraction from file paths and function names
6. Stratified split (Train 70%, Validation 15%, Test 15%)
