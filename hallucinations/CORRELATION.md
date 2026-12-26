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
- Correlation: -0.305 **
- Linear fit: y = -0.178x + 8.2
- P-value: 0.0011
- N samples: 112

**Model Size (B):**
- Correlation: -0.203 
- Linear fit: y = -0.001x + 3.8
- P-value: 0.1292
- N samples: 57

**Is Open Source:**
- Correlation: 0.143 
- Linear fit: y = 1.092x + 1.5
- P-value: 0.1333
- N samples: 112

**Days Since 2024-01-01:**
- Correlation: -0.129 
- Linear fit: y = -0.005x + 7.3
- P-value: 0.3379
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.057 
- Linear fit: y = -0.607x + 2.5
- P-value: 0.5485
- N samples: 112

------------------------------------------------------------
### Correlations with: category2_factual_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.111 
- Linear fit: y = -1.252x + 7.0
- P-value: 0.2432
- N samples: 112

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
- Correlation: -0.043 
- Linear fit: y = -0.037x + 7.8
- P-value: 0.6524
- N samples: 112

**Is Reasoning Model:**
- Correlation: 0.027 
- Linear fit: y = 0.419x + 6.1
- P-value: 0.7786
- N samples: 112

------------------------------------------------------------
### Correlations with: category3_logical_errors
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.242 *
- Linear fit: y = -0.307x + 28.6
- P-value: 0.0100
- N samples: 112

**Is Open Source:**
- Correlation: -0.213 *
- Linear fit: y = -3.539x + 19.4
- P-value: 0.0243
- N samples: 112

**Days Since 2024-01-01:**
- Correlation: -0.211 
- Linear fit: y = -0.015x + 33.6
- P-value: 0.1152
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.117 
- Linear fit: y = -2.686x + 20.1
- P-value: 0.2210
- N samples: 112

**Model Size (B):**
- Correlation: -0.011 
- Linear fit: y = -0.000x + 20.6
- P-value: 0.9350
- N samples: 57

------------------------------------------------------------
### Correlations with: category4_technical_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.148 
- Linear fit: y = -0.923x + 2.4
- P-value: 0.1197
- N samples: 112

**Model Size (B):**
- Correlation: 0.109 
- Linear fit: y = 0.000x + 2.1
- P-value: 0.4215
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.079 
- Linear fit: y = 0.683x + 1.4
- P-value: 0.4080
- N samples: 112

**Days Since 2024-01-01:**
- Correlation: 0.063 
- Linear fit: y = 0.002x + 1.1
- P-value: 0.6402
- N samples: 57

**Benchmark Score:**
- Correlation: 0.023 
- Linear fit: y = 0.011x + 1.6
- P-value: 0.8130
- N samples: 112

================================================================================
## INDIVIDUAL HALLUCINATION TYPE CORRELATIONS
================================================================================

------------------------------------------------------------
### Correlations with: total_hallucinations
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.202 *
- Linear fit: y = -0.516x + 46.4
- P-value: 0.0325
- N samples: 112

**Days Since 2024-01-01:**
- Correlation: -0.139 
- Linear fit: y = -0.021x + 51.2
- P-value: 0.3022
- N samples: 57

**Is Open Source:**
- Correlation: -0.137 
- Linear fit: y = -4.599x + 30.4
- P-value: 0.1494
- N samples: 112

**Model Size (B):**
- Correlation: -0.066 
- Linear fit: y = -0.001x + 34.3
- P-value: 0.6271
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.044 
- Linear fit: y = -2.065x + 30.1
- P-value: 0.6418
- N samples: 112

------------------------------------------------------------
### Correlations with: category1_input_misalignment
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.305 **
- Linear fit: y = -0.178x + 8.2
- P-value: 0.0011
- N samples: 112

**Model Size (B):**
- Correlation: -0.203 
- Linear fit: y = -0.001x + 3.8
- P-value: 0.1292
- N samples: 57

**Is Open Source:**
- Correlation: 0.143 
- Linear fit: y = 1.092x + 1.5
- P-value: 0.1333
- N samples: 112

**Days Since 2024-01-01:**
- Correlation: -0.129 
- Linear fit: y = -0.005x + 7.3
- P-value: 0.3379
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.057 
- Linear fit: y = -0.607x + 2.5
- P-value: 0.5485
- N samples: 112

------------------------------------------------------------
### Correlations with: category2_factual_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.111 
- Linear fit: y = -1.252x + 7.0
- P-value: 0.2432
- N samples: 112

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
- Correlation: -0.043 
- Linear fit: y = -0.037x + 7.8
- P-value: 0.6524
- N samples: 112

**Is Reasoning Model:**
- Correlation: 0.027 
- Linear fit: y = 0.419x + 6.1
- P-value: 0.7786
- N samples: 112

------------------------------------------------------------
### Correlations with: category3_logical_errors
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.242 *
- Linear fit: y = -0.307x + 28.6
- P-value: 0.0100
- N samples: 112

**Is Open Source:**
- Correlation: -0.213 *
- Linear fit: y = -3.539x + 19.4
- P-value: 0.0243
- N samples: 112

**Days Since 2024-01-01:**
- Correlation: -0.211 
- Linear fit: y = -0.015x + 33.6
- P-value: 0.1152
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.117 
- Linear fit: y = -2.686x + 20.1
- P-value: 0.2210
- N samples: 112

**Model Size (B):**
- Correlation: -0.011 
- Linear fit: y = -0.000x + 20.6
- P-value: 0.9350
- N samples: 57

------------------------------------------------------------
### Correlations with: category4_technical_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.148 
- Linear fit: y = -0.923x + 2.4
- P-value: 0.1197
- N samples: 112

**Model Size (B):**
- Correlation: 0.109 
- Linear fit: y = 0.000x + 2.1
- P-value: 0.4215
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.079 
- Linear fit: y = 0.683x + 1.4
- P-value: 0.4080
- N samples: 112

**Days Since 2024-01-01:**
- Correlation: 0.063 
- Linear fit: y = 0.002x + 1.1
- P-value: 0.6402
- N samples: 57

**Benchmark Score:**
- Correlation: 0.023 
- Linear fit: y = 0.011x + 1.6
- P-value: 0.8130
- N samples: 112

------------------------------------------------------------
### Correlations with: 1a_instruction_override
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.229 *
- Linear fit: y = -0.040x + 1.8
- P-value: 0.0150
- N samples: 112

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
- Correlation: 0.113 
- Linear fit: y = 0.257x + 0.3
- P-value: 0.2354
- N samples: 112

**Is Reasoning Model:**
- Correlation: -0.078 
- Linear fit: y = -0.247x + 0.6
- P-value: 0.4119
- N samples: 112

------------------------------------------------------------
### Correlations with: 1b_context_omission
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.229 *
- Linear fit: y = -0.083x + 4.0
- P-value: 0.0154
- N samples: 112

**Is Open Source:**
- Correlation: 0.143 
- Linear fit: y = 0.686x + 0.8
- P-value: 0.1331
- N samples: 112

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
- Correlation: 0.014 
- Linear fit: y = 0.095x + 1.0
- P-value: 0.8815
- N samples: 112

------------------------------------------------------------
### Correlations with: 1c_prompt_contradiction
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.248 **
- Linear fit: y = -0.055x + 2.3
- P-value: 0.0084
- N samples: 112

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
- Correlation: -0.114 
- Linear fit: y = -0.455x + 0.8
- P-value: 0.2332
- N samples: 112

**Is Open Source:**
- Correlation: 0.052 
- Linear fit: y = 0.149x + 0.4
- P-value: 0.5895
- N samples: 112

------------------------------------------------------------
### Correlations with: 2a_concept_fabrication
------------------------------------------------------------

**Model Size (B):**
- Correlation: -0.094 
- Linear fit: y = -0.000x + 1.3
- P-value: 0.4845
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.050 
- Linear fit: y = 0.221x + 1.0
- P-value: 0.6039
- N samples: 112

**Benchmark Score:**
- Correlation: 0.025 
- Linear fit: y = 0.006x + 1.0
- P-value: 0.7926
- N samples: 112

**Is Open Source:**
- Correlation: 0.007 
- Linear fit: y = 0.023x + 1.2
- P-value: 0.9415
- N samples: 112

**Days Since 2024-01-01:**
- Correlation: 0.001 
- Linear fit: y = 0.000x + 1.2
- P-value: 0.9964
- N samples: 57

------------------------------------------------------------
### Correlations with: 2b_spurious_numeric
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.089 
- Linear fit: y = -0.918x + 5.3
- P-value: 0.3484
- N samples: 112

**Benchmark Score:**
- Correlation: -0.084 
- Linear fit: y = -0.066x + 7.1
- P-value: 0.3769
- N samples: 112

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
- Correlation: -0.008 
- Linear fit: y = -0.110x + 4.9
- P-value: 0.9357
- N samples: 112

------------------------------------------------------------
### Correlations with: 2c_false_citation
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.252 **
- Linear fit: y = -0.357x + 0.6
- P-value: 0.0074
- N samples: 112

**Model Size (B):**
- Correlation: 0.249 
- Linear fit: y = 0.000x + 0.3
- P-value: 0.0617
- N samples: 57

**Benchmark Score:**
- Correlation: 0.212 *
- Linear fit: y = 0.023x + -0.4
- P-value: 0.0252
- N samples: 112

**Is Reasoning Model:**
- Correlation: 0.157 
- Linear fit: y = 0.308x + 0.2
- P-value: 0.0988
- N samples: 112

**Days Since 2024-01-01:**
- Correlation: 0.131 
- Linear fit: y = 0.001x + -0.2
- P-value: 0.3322
- N samples: 57

------------------------------------------------------------
### Correlations with: 3a_unsupported_leap
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.240 *
- Linear fit: y = -0.259x + 23.0
- P-value: 0.0109
- N samples: 112

**Is Open Source:**
- Correlation: -0.189 *
- Linear fit: y = -2.685x + 15.1
- P-value: 0.0461
- N samples: 112

**Days Since 2024-01-01:**
- Correlation: -0.176 
- Linear fit: y = -0.011x + 25.5
- P-value: 0.1905
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.088 
- Linear fit: y = -1.728x + 15.4
- P-value: 0.3578
- N samples: 112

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
- Correlation: -0.199 *
- Linear fit: y = -0.894x + 4.3
- P-value: 0.0357
- N samples: 112

**Is Reasoning Model:**
- Correlation: -0.157 
- Linear fit: y = -0.980x + 4.7
- P-value: 0.0980
- N samples: 112

**Benchmark Score:**
- Correlation: -0.137 
- Linear fit: y = -0.047x + 5.5
- P-value: 0.1510
- N samples: 112

**Model Size (B):**
- Correlation: -0.026 
- Linear fit: y = -0.000x + 4.3
- P-value: 0.8462
- N samples: 57

------------------------------------------------------------
### Correlations with: 3c_circular_reasoning
------------------------------------------------------------

**Is Open Source:**
- Correlation: 0.150 
- Linear fit: y = 0.040x + -0.0
- P-value: 0.1141
- N samples: 112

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
- Correlation: 0.057 
- Linear fit: y = 0.021x + -0.0
- P-value: 0.5503
- N samples: 112

**Benchmark Score:**
- Correlation: -0.029 
- Linear fit: y = -0.001x + 0.0
- P-value: 0.7653
- N samples: 112

------------------------------------------------------------
### Correlations with: 4a_syntax_error
------------------------------------------------------------

**Is Reasoning Model:**
- Correlation: 0.095 
- Linear fit: y = 0.461x + 0.1
- P-value: 0.3176
- N samples: 112

**Is Open Source:**
- Correlation: -0.077 
- Linear fit: y = -0.269x + 0.6
- P-value: 0.4198
- N samples: 112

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
- Correlation: 0.024 
- Linear fit: y = 0.006x + 0.3
- P-value: 0.8045
- N samples: 112

------------------------------------------------------------
### Correlations with: 4b_model_semantics_breach
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.147 
- Linear fit: y = -0.614x + 1.7
- P-value: 0.1216
- N samples: 112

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
- Correlation: 0.050 
- Linear fit: y = 0.287x + 1.2
- P-value: 0.6033
- N samples: 112

**Benchmark Score:**
- Correlation: 0.030 
- Linear fit: y = 0.010x + 1.1
- P-value: 0.7536
- N samples: 112

------------------------------------------------------------
### Correlations with: 4c_visual_descr_mismatch
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.108 
- Linear fit: y = -0.005x + 0.2
- P-value: 0.2579
- N samples: 112

**Is Reasoning Model:**
- Correlation: -0.076 
- Linear fit: y = -0.065x + 0.1
- P-value: 0.4260
- N samples: 112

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
- Correlation: -0.066 
- Linear fit: y = -0.041x + 0.1
- P-value: 0.4907
- N samples: 112

================================================================================
## SUMMARY STATISTICS
================================================================================

### Strongest Correlations (|r| > 0.3):
----------------------------------------
**category1_input_misalignment vs Benchmark Score:**
  r = -0.305, y = -0.178x + 8.2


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
- Correlation: 0.404 ***
- Linear fit: y = 0.595x + 5.3

**Category 1: Input Misalignment**
  vs **Category 3: Logical Errors:**
- Correlation: 0.468 ***
- Linear fit: y = 1.017x + 15.9

**Category 1: Input Misalignment**
  vs **Category 4: Technical Errors:**
- Correlation: 0.403 ***
- Linear fit: y = 0.329x + 1.3

**Category 2: Factual Errors**
  vs **Category 3: Logical Errors:**
- Correlation: 0.482 ***
- Linear fit: y = 0.711x + 13.2

**Category 2: Factual Errors**
  vs **Category 4: Technical Errors:**
- Correlation: 0.577 ***
- Linear fit: y = 0.320x + -0.1

**Category 3: Logical Errors**
  vs **Category 4: Technical Errors:**
- Correlation: 0.543 ***
- Linear fit: y = 0.204x + -1.6

### TOP 20 STRONGEST INTER-HALLUCINATION CORRELATIONS
----------------------------------------

**Category 3: Logical Errors vs 3a: Unsupported Leap:**
  r = 0.970 ***, y = 0.829x + -0.8

**Category 2: Factual Errors vs 2b: Spurious Numeric:**
  r = 0.954 ***, y = 0.870x + -0.8

**Category 1: Input Misalignment vs 1b: Context Omission:**
  r = 0.846 ***, y = 0.531x + 0.0

**Category 4: Technical Errors vs 4b: Model Semantics Breach:**
  r = 0.830 ***, y = 0.555x + 0.3

**Category 4: Technical Errors vs 4a: Syntax Error:**
  r = 0.724 ***, y = 0.405x + -0.3

**Category 1: Input Misalignment vs 1a: Instruction Override:**
  r = 0.722 ***, y = 0.215x + 0.0

**Category 1: Input Misalignment vs 1c: Prompt Contradiction:**
  r = 0.673 ***, y = 0.254x + -0.1

**Category 3: Logical Errors vs 3b: Self Contradiction:**
  r = 0.626 ***, y = 0.169x + 0.9

**Category 2: Factual Errors vs 4b: Model Semantics Breach:**
  r = 0.581 ***, y = 0.215x + 0.0

**Category 2: Factual Errors vs Category 4: Technical Errors:**
  r = 0.577 ***, y = 0.320x + -0.1

**Category 3: Logical Errors vs 4b: Model Semantics Breach:**
  r = 0.567 ***, y = 0.142x + -1.1

**Category 4: Technical Errors vs 2b: Spurious Numeric:**
  r = 0.564 ***, y = 0.928x + 3.0

**Category 2: Factual Errors vs 4c: Visual Descr Mismatch:**
  r = 0.559 ***, y = 0.031x + -0.1

**2b: Spurious Numeric vs 4b: Model Semantics Breach:**
  r = 0.559 ***, y = 0.227x + 0.3

**3a: Unsupported Leap vs 4b: Model Semantics Breach:**
  r = 0.548 ***, y = 0.161x + -0.8

**Category 3: Logical Errors vs Category 4: Technical Errors:**
  r = 0.543 ***, y = 0.204x + -1.6

**2b: Spurious Numeric vs 4c: Visual Descr Mismatch:**
  r = 0.525 ***, y = 0.032x + -0.1

**Category 4: Technical Errors vs 3a: Unsupported Leap:**
  r = 0.508 ***, y = 1.156x + 11.6

**Category 2: Factual Errors vs Category 3: Logical Errors:**
  r = 0.482 ***, y = 0.711x + 13.2

**Category 1: Input Misalignment vs 3a: Unsupported Leap:**
  r = 0.479 ***, y = 0.891x + 12.2

### NOTABLE NEGATIVE CORRELATIONS (Trade-offs)
----------------------------------------

No significant negative correlations found between hallucination types.

================================================================================
## END OF ANALYSIS
================================================================================
