# Correlation Analysis Report

================================================================================
## VARIABLE EXPLANATIONS
================================================================================

### HALLUCINATION CATEGORIES:
----------------------------------------
**Category 1 - Input Misalignment:**
- 1a_instruction_override: Model ignores explicit instructions
- 1b_context_omission: Model omits provided context
- 1c_prompt_contradiction: Model contradicts the prompt

**Category 2 - Factual Errors:**
- 2a_concept_fabrication: Model invents concepts/facts
- 2b_spurious_numeric: Model generates incorrect numbers
- 2c_false_citation: Model creates false references

**Category 3 - Logical Errors:**
- 3a_unsupported_leap: Model makes unsupported logical jumps
- 3b_self_contradiction: Model contradicts itself
- 3c_circular_reasoning: Model uses circular logic

**Category 4 - Technical Errors:**
- 4a_syntax_error: Model produces syntactically incorrect output
- 4b_model_semantics_breach: Model violates semantic rules
- 4c_visual_descr_mismatch: Model misinterprets visual descriptions

### MODEL FEATURES:
----------------------------------------
- **model_size**: Total model parameters in billions (B)
- **is_opensource**: Binary (1=open source, 0=proprietary)
- **is_reasoning**: Binary (1=reasoning model, 0=standard model)
- **benchmark_score**: Performance score from PM-LLM benchmark
- **days_since_2024**: Days since Jan 1, 2024 (model age indicator)

================================================================================
## CORRELATION ANALYSIS: Hallucinations vs Model Features
================================================================================

================================================================================
## CATEGORY-LEVEL CORRELATIONS (Summed Categories)
================================================================================

------------------------------------------------------------
### Correlations with: category1_input_misalignment
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.303 **
- Linear fit: y = -0.177x + 8.2
- P-value: 0.0013
- N samples: 110

**Model Size (B):**
- Correlation: -0.203 
- Linear fit: y = -0.001x + 3.8
- P-value: 0.1292
- N samples: 57

**Is Open Source:**
- Correlation: 0.155 
- Linear fit: y = 1.199x + 1.5
- P-value: 0.1053
- N samples: 110

**Days Since 2024-01-01:**
- Correlation: -0.129 
- Linear fit: y = -0.005x + 7.3
- P-value: 0.3379
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.054 
- Linear fit: y = -0.567x + 2.5
- P-value: 0.5784
- N samples: 110

------------------------------------------------------------
### Correlations with: category2_factual_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.107 
- Linear fit: y = -1.220x + 7.0
- P-value: 0.2648
- N samples: 110

**Model Size (B):**
- Correlation: -0.059 
- Linear fit: y = -0.000x + 7.5
- P-value: 0.6606
- N samples: 57

**Days Since 2024-01-01:**
- Correlation: -0.058 
- Linear fit: y = -0.003x + 9.7
- P-value: 0.6706
- N samples: 57

**Benchmark Score:**
- Correlation: -0.044 
- Linear fit: y = -0.038x + 7.8
- P-value: 0.6498
- N samples: 110

**Is Reasoning Model:**
- Correlation: 0.029 
- Linear fit: y = 0.452x + 6.1
- P-value: 0.7637
- N samples: 110

------------------------------------------------------------
### Correlations with: category3_logical_errors
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.238 *
- Linear fit: y = -0.300x + 28.4
- P-value: 0.0123
- N samples: 110

**Days Since 2024-01-01:**
- Correlation: -0.211 
- Linear fit: y = -0.015x + 33.6
- P-value: 0.1152
- N samples: 57

**Is Open Source:**
- Correlation: -0.198 *
- Linear fit: y = -3.315x + 19.4
- P-value: 0.0377
- N samples: 110

**Is Reasoning Model:**
- Correlation: -0.111 
- Linear fit: y = -2.537x + 20.1
- P-value: 0.2496
- N samples: 110

**Model Size (B):**
- Correlation: -0.011 
- Linear fit: y = -0.000x + 20.6
- P-value: 0.9350
- N samples: 57

------------------------------------------------------------
### Correlations with: category4_technical_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.140 
- Linear fit: y = -0.882x + 2.4
- P-value: 0.1445
- N samples: 110

**Model Size (B):**
- Correlation: 0.109 
- Linear fit: y = 0.000x + 2.1
- P-value: 0.4215
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.083 
- Linear fit: y = 0.717x + 1.4
- P-value: 0.3888
- N samples: 110

**Days Since 2024-01-01:**
- Correlation: 0.063 
- Linear fit: y = 0.002x + 1.1
- P-value: 0.6402
- N samples: 57

**Benchmark Score:**
- Correlation: 0.026 
- Linear fit: y = 0.012x + 1.6
- P-value: 0.7902
- N samples: 110

================================================================================
## INDIVIDUAL HALLUCINATION TYPE CORRELATIONS
================================================================================

------------------------------------------------------------
### Correlations with: total_hallucinations
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.199 *
- Linear fit: y = -0.507x + 46.3
- P-value: 0.0370
- N samples: 110

**Days Since 2024-01-01:**
- Correlation: -0.139 
- Linear fit: y = -0.021x + 51.2
- P-value: 0.3022
- N samples: 57

**Is Open Source:**
- Correlation: -0.124 
- Linear fit: y = -4.190x + 30.4
- P-value: 0.1963
- N samples: 110

**Model Size (B):**
- Correlation: -0.066 
- Linear fit: y = -0.001x + 34.3
- P-value: 0.6271
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.039 
- Linear fit: y = -1.806x + 30.1
- P-value: 0.6859
- N samples: 110

------------------------------------------------------------
### Correlations with: category1_input_misalignment
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.303 **
- Linear fit: y = -0.177x + 8.2
- P-value: 0.0013
- N samples: 110

**Model Size (B):**
- Correlation: -0.203 
- Linear fit: y = -0.001x + 3.8
- P-value: 0.1292
- N samples: 57

**Is Open Source:**
- Correlation: 0.155 
- Linear fit: y = 1.199x + 1.5
- P-value: 0.1053
- N samples: 110

**Days Since 2024-01-01:**
- Correlation: -0.129 
- Linear fit: y = -0.005x + 7.3
- P-value: 0.3379
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.054 
- Linear fit: y = -0.567x + 2.5
- P-value: 0.5784
- N samples: 110

------------------------------------------------------------
### Correlations with: category2_factual_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.107 
- Linear fit: y = -1.220x + 7.0
- P-value: 0.2648
- N samples: 110

**Model Size (B):**
- Correlation: -0.059 
- Linear fit: y = -0.000x + 7.5
- P-value: 0.6606
- N samples: 57

**Days Since 2024-01-01:**
- Correlation: -0.058 
- Linear fit: y = -0.003x + 9.7
- P-value: 0.6706
- N samples: 57

**Benchmark Score:**
- Correlation: -0.044 
- Linear fit: y = -0.038x + 7.8
- P-value: 0.6498
- N samples: 110

**Is Reasoning Model:**
- Correlation: 0.029 
- Linear fit: y = 0.452x + 6.1
- P-value: 0.7637
- N samples: 110

------------------------------------------------------------
### Correlations with: category3_logical_errors
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.238 *
- Linear fit: y = -0.300x + 28.4
- P-value: 0.0123
- N samples: 110

**Days Since 2024-01-01:**
- Correlation: -0.211 
- Linear fit: y = -0.015x + 33.6
- P-value: 0.1152
- N samples: 57

**Is Open Source:**
- Correlation: -0.198 *
- Linear fit: y = -3.315x + 19.4
- P-value: 0.0377
- N samples: 110

**Is Reasoning Model:**
- Correlation: -0.111 
- Linear fit: y = -2.537x + 20.1
- P-value: 0.2496
- N samples: 110

**Model Size (B):**
- Correlation: -0.011 
- Linear fit: y = -0.000x + 20.6
- P-value: 0.9350
- N samples: 57

------------------------------------------------------------
### Correlations with: category4_technical_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.140 
- Linear fit: y = -0.882x + 2.4
- P-value: 0.1445
- N samples: 110

**Model Size (B):**
- Correlation: 0.109 
- Linear fit: y = 0.000x + 2.1
- P-value: 0.4215
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.083 
- Linear fit: y = 0.717x + 1.4
- P-value: 0.3888
- N samples: 110

**Days Since 2024-01-01:**
- Correlation: 0.063 
- Linear fit: y = 0.002x + 1.1
- P-value: 0.6402
- N samples: 57

**Benchmark Score:**
- Correlation: 0.026 
- Linear fit: y = 0.012x + 1.6
- P-value: 0.7902
- N samples: 110

------------------------------------------------------------
### Correlations with: 1a_instruction_override
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.227 *
- Linear fit: y = -0.039x + 1.8
- P-value: 0.0170
- N samples: 110

**Model Size (B):**
- Correlation: -0.185 
- Linear fit: y = -0.000x + 0.9
- P-value: 0.1684
- N samples: 57

**Days Since 2024-01-01:**
- Correlation: -0.128 
- Linear fit: y = -0.001x + 1.9
- P-value: 0.3415
- N samples: 57

**Is Open Source:**
- Correlation: 0.122 
- Linear fit: y = 0.282x + 0.3
- P-value: 0.2027
- N samples: 110

**Is Reasoning Model:**
- Correlation: -0.076 
- Linear fit: y = -0.238x + 0.6
- P-value: 0.4328
- N samples: 110

------------------------------------------------------------
### Correlations with: 1b_context_omission
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.227 *
- Linear fit: y = -0.083x + 4.0
- P-value: 0.0173
- N samples: 110

**Is Open Source:**
- Correlation: 0.154 
- Linear fit: y = 0.747x + 0.8
- P-value: 0.1082
- N samples: 110

**Model Size (B):**
- Correlation: -0.119 
- Linear fit: y = -0.000x + 1.9
- P-value: 0.3798
- N samples: 57

**Days Since 2024-01-01:**
- Correlation: -0.067 
- Linear fit: y = -0.002x + 3.1
- P-value: 0.6189
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.018 
- Linear fit: y = 0.118x + 1.0
- P-value: 0.8537
- N samples: 110

------------------------------------------------------------
### Correlations with: 1c_prompt_contradiction
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.247 **
- Linear fit: y = -0.054x + 2.3
- P-value: 0.0094
- N samples: 110

**Model Size (B):**
- Correlation: -0.193 
- Linear fit: y = -0.000x + 1.0
- P-value: 0.1506
- N samples: 57

**Days Since 2024-01-01:**
- Correlation: -0.128 
- Linear fit: y = -0.002x + 2.3
- P-value: 0.3438
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.112 
- Linear fit: y = -0.447x + 0.8
- P-value: 0.2462
- N samples: 110

**Is Open Source:**
- Correlation: 0.058 
- Linear fit: y = 0.171x + 0.4
- P-value: 0.5445
- N samples: 110

------------------------------------------------------------
### Correlations with: 2a_concept_fabrication
------------------------------------------------------------

**Model Size (B):**
- Correlation: -0.094 
- Linear fit: y = -0.000x + 1.3
- P-value: 0.4845
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.053 
- Linear fit: y = 0.237x + 1.0
- P-value: 0.5819
- N samples: 110

**Benchmark Score:**
- Correlation: 0.031 
- Linear fit: y = 0.008x + 0.9
- P-value: 0.7491
- N samples: 110

**Is Open Source:**
- Correlation: 0.016 
- Linear fit: y = 0.052x + 1.2
- P-value: 0.8688
- N samples: 110

**Days Since 2024-01-01:**
- Correlation: 0.001 
- Linear fit: y = 0.000x + 1.2
- P-value: 0.9964
- N samples: 57

------------------------------------------------------------
### Correlations with: 2b_spurious_numeric
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.088 
- Linear fit: y = -0.069x + 7.3
- P-value: 0.3621
- N samples: 110

**Is Open Source:**
- Correlation: -0.087 
- Linear fit: y = -0.904x + 5.3
- P-value: 0.3642
- N samples: 110

**Days Since 2024-01-01:**
- Correlation: -0.081 
- Linear fit: y = -0.004x + 8.7
- P-value: 0.5498
- N samples: 57

**Model Size (B):**
- Correlation: -0.079 
- Linear fit: y = -0.000x + 5.8
- P-value: 0.5604
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.006 
- Linear fit: y = -0.092x + 4.9
- P-value: 0.9466
- N samples: 110

------------------------------------------------------------
### Correlations with: 2c_false_citation
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.258 **
- Linear fit: y = -0.368x + 0.6
- P-value: 0.0066
- N samples: 110

**Model Size (B):**
- Correlation: 0.249 
- Linear fit: y = 0.000x + 0.3
- P-value: 0.0617
- N samples: 57

**Benchmark Score:**
- Correlation: 0.217 *
- Linear fit: y = 0.023x + -0.4
- P-value: 0.0227
- N samples: 110

**Is Reasoning Model:**
- Correlation: 0.157 
- Linear fit: y = 0.307x + 0.2
- P-value: 0.1013
- N samples: 110

**Days Since 2024-01-01:**
- Correlation: 0.131 
- Linear fit: y = 0.001x + -0.2
- P-value: 0.3322
- N samples: 57

------------------------------------------------------------
### Correlations with: 3a_unsupported_leap
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.235 *
- Linear fit: y = -0.253x + 22.9
- P-value: 0.0134
- N samples: 110

**Days Since 2024-01-01:**
- Correlation: -0.176 
- Linear fit: y = -0.011x + 25.5
- P-value: 0.1905
- N samples: 57

**Is Open Source:**
- Correlation: -0.174 
- Linear fit: y = -2.478x + 15.1
- P-value: 0.0696
- N samples: 110

**Is Reasoning Model:**
- Correlation: -0.081 
- Linear fit: y = -1.595x + 15.4
- P-value: 0.3976
- N samples: 110

**Model Size (B):**
- Correlation: -0.004 
- Linear fit: y = -0.000x + 16.2
- P-value: 0.9788
- N samples: 57

------------------------------------------------------------
### Correlations with: 3b_self_contradiction
------------------------------------------------------------

**Days Since 2024-01-01:**
- Correlation: -0.227 
- Linear fit: y = -0.004x + 8.0
- P-value: 0.0900
- N samples: 57

**Is Open Source:**
- Correlation: -0.193 *
- Linear fit: y = -0.878x + 4.3
- P-value: 0.0431
- N samples: 110

**Is Reasoning Model:**
- Correlation: -0.155 
- Linear fit: y = -0.964x + 4.7
- P-value: 0.1068
- N samples: 110

**Benchmark Score:**
- Correlation: -0.134 
- Linear fit: y = -0.046x + 5.5
- P-value: 0.1633
- N samples: 110

**Model Size (B):**
- Correlation: -0.026 
- Linear fit: y = -0.000x + 4.3
- P-value: 0.8462
- N samples: 57

------------------------------------------------------------
### Correlations with: 3c_circular_reasoning
------------------------------------------------------------

**Is Open Source:**
- Correlation: 0.155 
- Linear fit: y = 0.042x + 0.0
- P-value: 0.1067
- N samples: 110

**Days Since 2024-01-01:**
- Correlation: -0.084 
- Linear fit: y = -0.000x + 0.1
- P-value: 0.5337
- N samples: 57

**Model Size (B):**
- Correlation: -0.068 
- Linear fit: y = -0.000x + 0.0
- P-value: 0.6137
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.058 
- Linear fit: y = 0.022x + -0.0
- P-value: 0.5460
- N samples: 110

**Benchmark Score:**
- Correlation: -0.029 
- Linear fit: y = -0.001x + 0.0
- P-value: 0.7675
- N samples: 110

------------------------------------------------------------
### Correlations with: 4a_syntax_error
------------------------------------------------------------

**Is Reasoning Model:**
- Correlation: 0.098 
- Linear fit: y = 0.474x + 0.1
- P-value: 0.3096
- N samples: 110

**Is Open Source:**
- Correlation: -0.072 
- Linear fit: y = -0.254x + 0.6
- P-value: 0.4552
- N samples: 110

**Model Size (B):**
- Correlation: 0.065 
- Linear fit: y = 0.000x + 0.5
- P-value: 0.6318
- N samples: 57

**Days Since 2024-01-01:**
- Correlation: 0.045 
- Linear fit: y = 0.001x + 0.1
- P-value: 0.7393
- N samples: 57

**Benchmark Score:**
- Correlation: 0.026 
- Linear fit: y = 0.007x + 0.3
- P-value: 0.7853
- N samples: 110

------------------------------------------------------------
### Correlations with: 4b_model_semantics_breach
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.140 
- Linear fit: y = -0.589x + 1.7
- P-value: 0.1444
- N samples: 110

**Model Size (B):**
- Correlation: 0.116 
- Linear fit: y = 0.000x + 1.5
- P-value: 0.3908
- N samples: 57

**Days Since 2024-01-01:**
- Correlation: 0.068 
- Linear fit: y = 0.001x + 0.6
- P-value: 0.6164
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.053 
- Linear fit: y = 0.307x + 1.2
- P-value: 0.5806
- N samples: 110

**Benchmark Score:**
- Correlation: 0.032 
- Linear fit: y = 0.010x + 1.1
- P-value: 0.7386
- N samples: 110

------------------------------------------------------------
### Correlations with: 4c_visual_descr_mismatch
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.106 
- Linear fit: y = -0.005x + 0.2
- P-value: 0.2683
- N samples: 110

**Is Reasoning Model:**
- Correlation: -0.075 
- Linear fit: y = -0.064x + 0.1
- P-value: 0.4389
- N samples: 110

**Model Size (B):**
- Correlation: -0.069 
- Linear fit: y = -0.000x + 0.1
- P-value: 0.6113
- N samples: 57

**Days Since 2024-01-01:**
- Correlation: -0.066 
- Linear fit: y = -0.000x + 0.3
- P-value: 0.6241
- N samples: 57

**Is Open Source:**
- Correlation: -0.062 
- Linear fit: y = -0.039x + 0.1
- P-value: 0.5172
- N samples: 110

================================================================================
## SUMMARY STATISTICS
================================================================================

### Strongest Correlations (|r| > 0.3):
----------------------------------------
**category1_input_misalignment vs Benchmark Score:**
  r = -0.303, y = -0.177x + 8.2


================================================================================
## Legend:
- \* p < 0.05
- \*\* p < 0.01
- \*\*\* p < 0.001
================================================================================

================================================================================
## INTER-CATEGORY CORRELATIONS
================================================================================

How different hallucination categories correlate with each other:
(Shows if models prone to one type also tend to have others)
------------------------------------------------------------

### CATEGORY-LEVEL CORRELATIONS
----------------------------------------

**Category 1: Input Misalignment**
  vs **Category 2: Factual Errors:**
- Correlation: 0.403 ***
- Linear fit: y = 0.594x + 5.3

**Category 1: Input Misalignment**
  vs **Category 3: Logical Errors:**
- Correlation: 0.464 ***
- Linear fit: y = 1.004x + 16.0

**Category 1: Input Misalignment**
  vs **Category 4: Technical Errors:**
- Correlation: 0.400 ***
- Linear fit: y = 0.327x + 1.4

**Category 2: Factual Errors**
  vs **Category 3: Logical Errors:**
- Correlation: 0.481 ***
- Linear fit: y = 0.707x + 13.4

**Category 2: Factual Errors**
  vs **Category 4: Technical Errors:**
- Correlation: 0.576 ***
- Linear fit: y = 0.319x + -0.1

**Category 3: Logical Errors**
  vs **Category 4: Technical Errors:**
- Correlation: 0.540 ***
- Linear fit: y = 0.204x + -1.6

### TOP 20 STRONGEST INTER-HALLUCINATION CORRELATIONS
----------------------------------------

**Category 3: Logical Errors vs 3a: Unsupported Leap:**
  r = 0.969 ***, y = 0.828x + -0.8

**Category 2: Factual Errors vs 2b: Spurious Numeric:**
  r = 0.955 ***, y = 0.869x + -0.8

**Category 1: Input Misalignment vs 1b: Context Omission:**
  r = 0.845 ***, y = 0.531x + 0.0

**Category 4: Technical Errors vs 4b: Model Semantics Breach:**
  r = 0.830 ***, y = 0.554x + 0.3

**Category 4: Technical Errors vs 4a: Syntax Error:**
  r = 0.724 ***, y = 0.406x + -0.3

**Category 1: Input Misalignment vs 1a: Instruction Override:**
  r = 0.721 ***, y = 0.215x + 0.0

**Category 1: Input Misalignment vs 1c: Prompt Contradiction:**
  r = 0.672 ***, y = 0.254x + -0.1

**Category 3: Logical Errors vs 3b: Self Contradiction:**
  r = 0.625 ***, y = 0.170x + 0.8

**Category 2: Factual Errors vs 4b: Model Semantics Breach:**
  r = 0.579 ***, y = 0.214x + 0.0

**Category 2: Factual Errors vs Category 4: Technical Errors:**
  r = 0.576 ***, y = 0.319x + -0.1

**Category 3: Logical Errors vs 4b: Model Semantics Breach:**
  r = 0.565 ***, y = 0.142x + -1.1

**Category 4: Technical Errors vs 2b: Spurious Numeric:**
  r = 0.564 ***, y = 0.927x + 3.0

**Category 2: Factual Errors vs 4c: Visual Descr Mismatch:**
  r = 0.559 ***, y = 0.031x + -0.1

**2b: Spurious Numeric vs 4b: Model Semantics Breach:**
  r = 0.558 ***, y = 0.227x + 0.3

**3a: Unsupported Leap vs 4b: Model Semantics Breach:**
  r = 0.546 ***, y = 0.161x + -0.8

**Category 3: Logical Errors vs Category 4: Technical Errors:**
  r = 0.540 ***, y = 0.204x + -1.6

**2b: Spurious Numeric vs 4c: Visual Descr Mismatch:**
  r = 0.526 ***, y = 0.032x + -0.1

**Category 4: Technical Errors vs 3a: Unsupported Leap:**
  r = 0.504 ***, y = 1.142x + 11.8

**Category 2: Factual Errors vs Category 3: Logical Errors:**
  r = 0.481 ***, y = 0.707x + 13.4

**Category 1: Input Misalignment vs 3a: Unsupported Leap:**
  r = 0.476 ***, y = 0.879x + 12.3

### NOTABLE NEGATIVE CORRELATIONS (Trade-offs)
----------------------------------------

No significant negative correlations found between hallucination types.

================================================================================
## END OF ANALYSIS
================================================================================
