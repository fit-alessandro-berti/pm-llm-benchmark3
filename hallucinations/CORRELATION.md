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
- Correlation: -0.308 ***
- Linear fit: y = -0.179x + 8.2
- P-value: 0.0009
- N samples: 113

**Model Size (B):**
- Correlation: -0.203 
- Linear fit: y = -0.001x + 3.8
- P-value: 0.1292
- N samples: 57

**Is Open Source:**
- Correlation: 0.146 
- Linear fit: y = 1.116x + 1.4
- P-value: 0.1225
- N samples: 113

**Days Since 2024-01-01:**
- Correlation: -0.129 
- Linear fit: y = -0.005x + 7.3
- P-value: 0.3379
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.045 
- Linear fit: y = -0.470x + 2.3
- P-value: 0.6332
- N samples: 113

------------------------------------------------------------
### Correlations with: category2_factual_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.106 
- Linear fit: y = -1.188x + 7.0
- P-value: 0.2652
- N samples: 113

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
- Correlation: -0.048 
- Linear fit: y = -0.041x + 7.9
- P-value: 0.6164
- N samples: 113

**Is Reasoning Model:**
- Correlation: 0.039 
- Linear fit: y = 0.592x + 5.9
- P-value: 0.6831
- N samples: 113

------------------------------------------------------------
### Correlations with: category3_logical_errors
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.249 **
- Linear fit: y = -0.315x + 28.8
- P-value: 0.0079
- N samples: 113

**Days Since 2024-01-01:**
- Correlation: -0.211 
- Linear fit: y = -0.015x + 33.6
- P-value: 0.1152
- N samples: 57

**Is Open Source:**
- Correlation: -0.203 *
- Linear fit: y = -3.374x + 19.3
- P-value: 0.0315
- N samples: 113

**Is Reasoning Model:**
- Correlation: -0.091 
- Linear fit: y = -2.068x + 19.5
- P-value: 0.3352
- N samples: 113

**Model Size (B):**
- Correlation: -0.011 
- Linear fit: y = -0.000x + 20.6
- P-value: 0.9350
- N samples: 57

------------------------------------------------------------
### Correlations with: category4_technical_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.142 
- Linear fit: y = -0.885x + 2.4
- P-value: 0.1335
- N samples: 113

**Model Size (B):**
- Correlation: 0.109 
- Linear fit: y = 0.000x + 2.1
- P-value: 0.4215
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.090 
- Linear fit: y = 0.761x + 1.3
- P-value: 0.3431
- N samples: 113

**Days Since 2024-01-01:**
- Correlation: 0.063 
- Linear fit: y = 0.002x + 1.1
- P-value: 0.6402
- N samples: 57

**Benchmark Score:**
- Correlation: 0.017 
- Linear fit: y = 0.008x + 1.7
- P-value: 0.8541
- N samples: 113

================================================================================
## INDIVIDUAL HALLUCINATION TYPE CORRELATIONS
================================================================================

------------------------------------------------------------
### Correlations with: total_hallucinations
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.208 *
- Linear fit: y = -0.532x + 46.8
- P-value: 0.0268
- N samples: 113

**Days Since 2024-01-01:**
- Correlation: -0.139 
- Linear fit: y = -0.021x + 51.2
- P-value: 0.3022
- N samples: 57

**Is Open Source:**
- Correlation: -0.128 
- Linear fit: y = -4.307x + 30.1
- P-value: 0.1756
- N samples: 113

**Model Size (B):**
- Correlation: -0.066 
- Linear fit: y = -0.001x + 34.3
- P-value: 0.6271
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.023 
- Linear fit: y = -1.058x + 29.1
- P-value: 0.8070
- N samples: 113

------------------------------------------------------------
### Correlations with: category1_input_misalignment
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.308 ***
- Linear fit: y = -0.179x + 8.2
- P-value: 0.0009
- N samples: 113

**Model Size (B):**
- Correlation: -0.203 
- Linear fit: y = -0.001x + 3.8
- P-value: 0.1292
- N samples: 57

**Is Open Source:**
- Correlation: 0.146 
- Linear fit: y = 1.116x + 1.4
- P-value: 0.1225
- N samples: 113

**Days Since 2024-01-01:**
- Correlation: -0.129 
- Linear fit: y = -0.005x + 7.3
- P-value: 0.3379
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.045 
- Linear fit: y = -0.470x + 2.3
- P-value: 0.6332
- N samples: 113

------------------------------------------------------------
### Correlations with: category2_factual_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.106 
- Linear fit: y = -1.188x + 7.0
- P-value: 0.2652
- N samples: 113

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
- Correlation: -0.048 
- Linear fit: y = -0.041x + 7.9
- P-value: 0.6164
- N samples: 113

**Is Reasoning Model:**
- Correlation: 0.039 
- Linear fit: y = 0.592x + 5.9
- P-value: 0.6831
- N samples: 113

------------------------------------------------------------
### Correlations with: category3_logical_errors
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.249 **
- Linear fit: y = -0.315x + 28.8
- P-value: 0.0079
- N samples: 113

**Days Since 2024-01-01:**
- Correlation: -0.211 
- Linear fit: y = -0.015x + 33.6
- P-value: 0.1152
- N samples: 57

**Is Open Source:**
- Correlation: -0.203 *
- Linear fit: y = -3.374x + 19.3
- P-value: 0.0315
- N samples: 113

**Is Reasoning Model:**
- Correlation: -0.091 
- Linear fit: y = -2.068x + 19.5
- P-value: 0.3352
- N samples: 113

**Model Size (B):**
- Correlation: -0.011 
- Linear fit: y = -0.000x + 20.6
- P-value: 0.9350
- N samples: 57

------------------------------------------------------------
### Correlations with: category4_technical_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.142 
- Linear fit: y = -0.885x + 2.4
- P-value: 0.1335
- N samples: 113

**Model Size (B):**
- Correlation: 0.109 
- Linear fit: y = 0.000x + 2.1
- P-value: 0.4215
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.090 
- Linear fit: y = 0.761x + 1.3
- P-value: 0.3431
- N samples: 113

**Days Since 2024-01-01:**
- Correlation: 0.063 
- Linear fit: y = 0.002x + 1.1
- P-value: 0.6402
- N samples: 57

**Benchmark Score:**
- Correlation: 0.017 
- Linear fit: y = 0.008x + 1.7
- P-value: 0.8541
- N samples: 113

------------------------------------------------------------
### Correlations with: 1a_instruction_override
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.231 *
- Linear fit: y = -0.040x + 1.8
- P-value: 0.0137
- N samples: 113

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
- Correlation: 0.116 
- Linear fit: y = 0.263x + 0.3
- P-value: 0.2227
- N samples: 113

**Is Reasoning Model:**
- Correlation: -0.068 
- Linear fit: y = -0.211x + 0.6
- P-value: 0.4710
- N samples: 113

------------------------------------------------------------
### Correlations with: 1b_context_omission
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.231 *
- Linear fit: y = -0.084x + 4.0
- P-value: 0.0138
- N samples: 113

**Is Open Source:**
- Correlation: 0.146 
- Linear fit: y = 0.698x + 0.8
- P-value: 0.1235
- N samples: 113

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
- Correlation: 0.023 
- Linear fit: y = 0.150x + 0.9
- P-value: 0.8079
- N samples: 113

------------------------------------------------------------
### Correlations with: 1c_prompt_contradiction
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.249 **
- Linear fit: y = -0.055x + 2.3
- P-value: 0.0077
- N samples: 113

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
- Correlation: -0.105 
- Linear fit: y = -0.409x + 0.8
- P-value: 0.2702
- N samples: 113

**Is Open Source:**
- Correlation: 0.054 
- Linear fit: y = 0.155x + 0.4
- P-value: 0.5719
- N samples: 113

------------------------------------------------------------
### Correlations with: 2a_concept_fabrication
------------------------------------------------------------

**Model Size (B):**
- Correlation: -0.094 
- Linear fit: y = -0.000x + 1.3
- P-value: 0.4845
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.063 
- Linear fit: y = 0.277x + 0.9
- P-value: 0.5050
- N samples: 113

**Benchmark Score:**
- Correlation: 0.019 
- Linear fit: y = 0.005x + 1.0
- P-value: 0.8400
- N samples: 113

**Is Open Source:**
- Correlation: 0.013 
- Linear fit: y = 0.041x + 1.2
- P-value: 0.8927
- N samples: 113

**Days Since 2024-01-01:**
- Correlation: 0.001 
- Linear fit: y = 0.000x + 1.2
- P-value: 0.9964
- N samples: 57

------------------------------------------------------------
### Correlations with: 2b_spurious_numeric
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.087 
- Linear fit: y = -0.068x + 7.2
- P-value: 0.3608
- N samples: 113

**Is Open Source:**
- Correlation: -0.086 
- Linear fit: y = -0.882x + 5.2
- P-value: 0.3640
- N samples: 113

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
- Correlation: -0.000 
- Linear fit: y = -0.002x + 4.8
- P-value: 0.9989
- N samples: 113

------------------------------------------------------------
### Correlations with: 2c_false_citation
------------------------------------------------------------

**Model Size (B):**
- Correlation: 0.249 
- Linear fit: y = 0.000x + 0.3
- P-value: 0.0617
- N samples: 57

**Is Open Source:**
- Correlation: -0.246 **
- Linear fit: y = -0.347x + 0.6
- P-value: 0.0087
- N samples: 113

**Benchmark Score:**
- Correlation: 0.206 *
- Linear fit: y = 0.022x + -0.3
- P-value: 0.0289
- N samples: 113

**Is Reasoning Model:**
- Correlation: 0.165 
- Linear fit: y = 0.318x + 0.2
- P-value: 0.0799
- N samples: 113

**Days Since 2024-01-01:**
- Correlation: 0.131 
- Linear fit: y = 0.001x + -0.2
- P-value: 0.3322
- N samples: 57

------------------------------------------------------------
### Correlations with: 3a_unsupported_leap
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.247 **
- Linear fit: y = -0.268x + 23.3
- P-value: 0.0083
- N samples: 113

**Is Open Source:**
- Correlation: -0.177 
- Linear fit: y = -2.524x + 15.0
- P-value: 0.0608
- N samples: 113

**Days Since 2024-01-01:**
- Correlation: -0.176 
- Linear fit: y = -0.011x + 25.5
- P-value: 0.1905
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.059 
- Linear fit: y = -1.149x + 14.8
- P-value: 0.5323
- N samples: 113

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
- Correlation: -0.198 *
- Linear fit: y = -0.890x + 4.3
- P-value: 0.0351
- N samples: 113

**Is Reasoning Model:**
- Correlation: -0.155 
- Linear fit: y = -0.940x + 4.7
- P-value: 0.1022
- N samples: 113

**Benchmark Score:**
- Correlation: -0.136 
- Linear fit: y = -0.046x + 5.5
- P-value: 0.1519
- N samples: 113

**Model Size (B):**
- Correlation: -0.026 
- Linear fit: y = -0.000x + 4.3
- P-value: 0.8462
- N samples: 57

------------------------------------------------------------
### Correlations with: 3c_circular_reasoning
------------------------------------------------------------

**Is Open Source:**
- Correlation: 0.151 
- Linear fit: y = 0.040x + -0.0
- P-value: 0.1112
- N samples: 113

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
- Linear fit: y = 0.021x + 0.0
- P-value: 0.5387
- N samples: 113

**Benchmark Score:**
- Correlation: -0.029 
- Linear fit: y = -0.001x + 0.0
- P-value: 0.7566
- N samples: 113

------------------------------------------------------------
### Correlations with: 4a_syntax_error
------------------------------------------------------------

**Is Reasoning Model:**
- Correlation: 0.099 
- Linear fit: y = 0.468x + 0.1
- P-value: 0.2971
- N samples: 113

**Is Open Source:**
- Correlation: -0.074 
- Linear fit: y = -0.259x + 0.6
- P-value: 0.4337
- N samples: 113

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
- Correlation: 0.021 
- Linear fit: y = 0.006x + 0.3
- P-value: 0.8229
- N samples: 113

------------------------------------------------------------
### Correlations with: 4b_model_semantics_breach
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.141 
- Linear fit: y = -0.587x + 1.7
- P-value: 0.1366
- N samples: 113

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
- Correlation: 0.062 
- Linear fit: y = 0.352x + 1.1
- P-value: 0.5122
- N samples: 113

**Benchmark Score:**
- Correlation: 0.025 
- Linear fit: y = 0.008x + 1.1
- P-value: 0.7967
- N samples: 113

------------------------------------------------------------
### Correlations with: 4c_visual_descr_mismatch
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.109 
- Linear fit: y = -0.005x + 0.2
- P-value: 0.2505
- N samples: 113

**Is Reasoning Model:**
- Correlation: -0.070 
- Linear fit: y = -0.058x + 0.1
- P-value: 0.4614
- N samples: 113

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
- Correlation: -0.064 
- Linear fit: y = -0.039x + 0.1
- P-value: 0.5011
- N samples: 113

================================================================================
## SUMMARY STATISTICS
================================================================================

### Strongest Correlations (|r| > 0.3):
----------------------------------------
**category1_input_misalignment vs Benchmark Score:**
  r = -0.308, y = -0.179x + 8.2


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
- Correlation: 0.406 ***
- Linear fit: y = 0.598x + 5.3

**Category 1: Input Misalignment**
  vs **Category 3: Logical Errors:**
- Correlation: 0.470 ***
- Linear fit: y = 1.025x + 15.8

**Category 1: Input Misalignment**
  vs **Category 4: Technical Errors:**
- Correlation: 0.405 ***
- Linear fit: y = 0.330x + 1.3

**Category 2: Factual Errors**
  vs **Category 3: Logical Errors:**
- Correlation: 0.484 ***
- Linear fit: y = 0.717x + 13.1

**Category 2: Factual Errors**
  vs **Category 4: Technical Errors:**
- Correlation: 0.579 ***
- Linear fit: y = 0.321x + -0.1

**Category 3: Logical Errors**
  vs **Category 4: Technical Errors:**
- Correlation: 0.545 ***
- Linear fit: y = 0.204x + -1.6

### TOP 20 STRONGEST INTER-HALLUCINATION CORRELATIONS
----------------------------------------

**Category 3: Logical Errors vs 3a: Unsupported Leap:**
  r = 0.970 ***, y = 0.831x + -0.9

**Category 2: Factual Errors vs 2b: Spurious Numeric:**
  r = 0.954 ***, y = 0.868x + -0.8

**Category 1: Input Misalignment vs 1b: Context Omission:**
  r = 0.846 ***, y = 0.531x + 0.0

**Category 4: Technical Errors vs 4b: Model Semantics Breach:**
  r = 0.831 ***, y = 0.555x + 0.3

**Category 4: Technical Errors vs 4a: Syntax Error:**
  r = 0.725 ***, y = 0.405x + -0.3

**Category 1: Input Misalignment vs 1a: Instruction Override:**
  r = 0.722 ***, y = 0.215x + 0.0

**Category 1: Input Misalignment vs 1c: Prompt Contradiction:**
  r = 0.673 ***, y = 0.254x + -0.1

**Category 3: Logical Errors vs 3b: Self Contradiction:**
  r = 0.622 ***, y = 0.167x + 0.9

**Category 2: Factual Errors vs 4b: Model Semantics Breach:**
  r = 0.582 ***, y = 0.216x + 0.0

**Category 2: Factual Errors vs Category 4: Technical Errors:**
  r = 0.579 ***, y = 0.321x + -0.1

**Category 3: Logical Errors vs 4b: Model Semantics Breach:**
  r = 0.570 ***, y = 0.142x + -1.1

**Category 4: Technical Errors vs 2b: Spurious Numeric:**
  r = 0.565 ***, y = 0.928x + 3.0

**2b: Spurious Numeric vs 4b: Model Semantics Breach:**
  r = 0.560 ***, y = 0.228x + 0.3

**Category 2: Factual Errors vs 4c: Visual Descr Mismatch:**
  r = 0.559 ***, y = 0.031x + -0.1

**3a: Unsupported Leap vs 4b: Model Semantics Breach:**
  r = 0.551 ***, y = 0.161x + -0.8

**Category 3: Logical Errors vs Category 4: Technical Errors:**
  r = 0.545 ***, y = 0.204x + -1.6

**2b: Spurious Numeric vs 4c: Visual Descr Mismatch:**
  r = 0.525 ***, y = 0.032x + -0.1

**Category 4: Technical Errors vs 3a: Unsupported Leap:**
  r = 0.510 ***, y = 1.168x + 11.6

**Category 2: Factual Errors vs Category 3: Logical Errors:**
  r = 0.484 ***, y = 0.717x + 13.1

**Category 1: Input Misalignment vs 3a: Unsupported Leap:**
  r = 0.481 ***, y = 0.899x + 12.1

### NOTABLE NEGATIVE CORRELATIONS (Trade-offs)
----------------------------------------

No significant negative correlations found between hallucination types.

================================================================================
## END OF ANALYSIS
================================================================================
