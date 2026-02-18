# LLM-Based Child Speech Text Evaluation

This repository implements a text evaluation pipeline that processes child speech data and evaluates it using a large language model (LLM).

---

## Overview

The project focuses on analyzing short, natural-language utterances commonly found in child speech. It uses an LLM-based approach to evaluate input text and generate structured outputs based on predefined criteria.

The workflow separates training and test inputs and supports repeatable evaluation through a Python interface.

---

## Project Structure

```text
.
├── evaluating_input.ipynb                 # Notebook for running and analyzing evaluations
├── gpt.py                                 # LLM interface and prompt handling logic
├── input_childSpeech_trainingSet.txt      # Training input text samples
├── input_childSpeech_testSet.txt          # Test input text samples
└── README.md
