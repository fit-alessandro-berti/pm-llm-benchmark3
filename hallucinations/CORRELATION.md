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
- Correlation: -0.279 **
- Linear fit: y = -0.165x + 7.9
- P-value: 0.0049
- N samples: 100

**Model Size (B):**
- Correlation: -0.203 
- Linear fit: y = -0.001x + 3.8
- P-value: 0.1292
- N samples: 57

**Is Open Source:**
- Correlation: 0.146 
- Linear fit: y = 1.168x + 1.7
- P-value: 0.1459
- N samples: 100

**Days Since 2024-01-01:**
- Correlation: -0.129 
- Linear fit: y = -0.005x + 7.3
- P-value: 0.3379
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.029 
- Linear fit: y = -0.298x + 2.4
- P-value: 0.7712
- N samples: 100

------------------------------------------------------------
### Correlations with: category2_factual_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.114 
- Linear fit: y = -1.335x + 7.3
- P-value: 0.2594
- N samples: 100

**Is Reasoning Model:**
- Correlation: 0.066 
- Linear fit: y = 0.982x + 5.9
- P-value: 0.5141
- N samples: 100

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
- Correlation: -0.024 
- Linear fit: y = -0.021x + 7.4
- P-value: 0.8155
- N samples: 100

------------------------------------------------------------
### Correlations with: category3_logical_errors
------------------------------------------------------------

**Days Since 2024-01-01:**
- Correlation: -0.211 
- Linear fit: y = -0.015x + 33.6
- P-value: 0.1152
- N samples: 57

**Is Open Source:**
- Correlation: -0.203 *
- Linear fit: y = -3.402x + 20.1
- P-value: 0.0432
- N samples: 100

**Benchmark Score:**
- Correlation: -0.201 *
- Linear fit: y = -0.250x + 27.2
- P-value: 0.0454
- N samples: 100

**Is Reasoning Model:**
- Correlation: -0.056 
- Linear fit: y = -1.193x + 19.5
- P-value: 0.5797
- N samples: 100

**Model Size (B):**
- Correlation: -0.011 
- Linear fit: y = -0.000x + 20.6
- P-value: 0.9350
- N samples: 57

------------------------------------------------------------
### Correlations with: category4_technical_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.184 
- Linear fit: y = -1.178x + 2.6
- P-value: 0.0672
- N samples: 100

**Is Reasoning Model:**
- Correlation: 0.115 
- Linear fit: y = 0.931x + 1.3
- P-value: 0.2564
- N samples: 100

**Model Size (B):**
- Correlation: 0.109 
- Linear fit: y = 0.000x + 2.1
- P-value: 0.4215
- N samples: 57

**Days Since 2024-01-01:**
- Correlation: 0.063 
- Linear fit: y = 0.002x + 1.1
- P-value: 0.6402
- N samples: 57

**Benchmark Score:**
- Correlation: 0.034 
- Linear fit: y = 0.016x + 1.5
- P-value: 0.7374
- N samples: 100

================================================================================
## INDIVIDUAL HALLUCINATION TYPE CORRELATIONS
================================================================================

------------------------------------------------------------
### Correlations with: total_hallucinations
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.166 
- Linear fit: y = -0.424x + 44.2
- P-value: 0.0981
- N samples: 100

**Days Since 2024-01-01:**
- Correlation: -0.139 
- Linear fit: y = -0.021x + 51.2
- P-value: 0.3022
- N samples: 57

**Is Open Source:**
- Correlation: -0.138 
- Linear fit: y = -4.723x + 31.7
- P-value: 0.1724
- N samples: 100

**Model Size (B):**
- Correlation: -0.066 
- Linear fit: y = -0.001x + 34.3
- P-value: 0.6271
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.013 
- Linear fit: y = 0.571x + 29.2
- P-value: 0.8971
- N samples: 100

------------------------------------------------------------
### Correlations with: category1_input_misalignment
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.279 **
- Linear fit: y = -0.165x + 7.9
- P-value: 0.0049
- N samples: 100

**Model Size (B):**
- Correlation: -0.203 
- Linear fit: y = -0.001x + 3.8
- P-value: 0.1292
- N samples: 57

**Is Open Source:**
- Correlation: 0.146 
- Linear fit: y = 1.168x + 1.7
- P-value: 0.1459
- N samples: 100

**Days Since 2024-01-01:**
- Correlation: -0.129 
- Linear fit: y = -0.005x + 7.3
- P-value: 0.3379
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.029 
- Linear fit: y = -0.298x + 2.4
- P-value: 0.7712
- N samples: 100

------------------------------------------------------------
### Correlations with: category2_factual_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.114 
- Linear fit: y = -1.335x + 7.3
- P-value: 0.2594
- N samples: 100

**Is Reasoning Model:**
- Correlation: 0.066 
- Linear fit: y = 0.982x + 5.9
- P-value: 0.5141
- N samples: 100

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
- Correlation: -0.024 
- Linear fit: y = -0.021x + 7.4
- P-value: 0.8155
- N samples: 100

------------------------------------------------------------
### Correlations with: category3_logical_errors
------------------------------------------------------------

**Days Since 2024-01-01:**
- Correlation: -0.211 
- Linear fit: y = -0.015x + 33.6
- P-value: 0.1152
- N samples: 57

**Is Open Source:**
- Correlation: -0.203 *
- Linear fit: y = -3.402x + 20.1
- P-value: 0.0432
- N samples: 100

**Benchmark Score:**
- Correlation: -0.201 *
- Linear fit: y = -0.250x + 27.2
- P-value: 0.0454
- N samples: 100

**Is Reasoning Model:**
- Correlation: -0.056 
- Linear fit: y = -1.193x + 19.5
- P-value: 0.5797
- N samples: 100

**Model Size (B):**
- Correlation: -0.011 
- Linear fit: y = -0.000x + 20.6
- P-value: 0.9350
- N samples: 57

------------------------------------------------------------
### Correlations with: category4_technical_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.184 
- Linear fit: y = -1.178x + 2.6
- P-value: 0.0672
- N samples: 100

**Is Reasoning Model:**
- Correlation: 0.115 
- Linear fit: y = 0.931x + 1.3
- P-value: 0.2564
- N samples: 100

**Model Size (B):**
- Correlation: 0.109 
- Linear fit: y = 0.000x + 2.1
- P-value: 0.4215
- N samples: 57

**Days Since 2024-01-01:**
- Correlation: 0.063 
- Linear fit: y = 0.002x + 1.1
- P-value: 0.6402
- N samples: 57

**Benchmark Score:**
- Correlation: 0.034 
- Linear fit: y = 0.016x + 1.5
- P-value: 0.7374
- N samples: 100

------------------------------------------------------------
### Correlations with: 1a_instruction_override
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.208 *
- Linear fit: y = -0.037x + 1.8
- P-value: 0.0377
- N samples: 100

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
- Correlation: 0.118 
- Linear fit: y = 0.281x + 0.4
- P-value: 0.2437
- N samples: 100

**Is Reasoning Model:**
- Correlation: -0.036 
- Linear fit: y = -0.110x + 0.6
- P-value: 0.7201
- N samples: 100

------------------------------------------------------------
### Correlations with: 1b_context_omission
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.204 *
- Linear fit: y = -0.076x + 3.8
- P-value: 0.0421
- N samples: 100

**Is Open Source:**
- Correlation: 0.145 
- Linear fit: y = 0.727x + 0.9
- P-value: 0.1505
- N samples: 100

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
- Correlation: 0.029 
- Linear fit: y = 0.182x + 1.1
- P-value: 0.7778
- N samples: 100

------------------------------------------------------------
### Correlations with: 1c_prompt_contradiction
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.232 *
- Linear fit: y = -0.052x + 2.3
- P-value: 0.0204
- N samples: 100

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
- Correlation: -0.096 
- Linear fit: y = -0.370x + 0.8
- P-value: 0.3428
- N samples: 100

**Is Open Source:**
- Correlation: 0.052 
- Linear fit: y = 0.160x + 0.4
- P-value: 0.6041
- N samples: 100

------------------------------------------------------------
### Correlations with: 2a_concept_fabrication
------------------------------------------------------------

**Model Size (B):**
- Correlation: -0.094 
- Linear fit: y = -0.000x + 1.3
- P-value: 0.4845
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.067 
- Linear fit: y = 0.284x + 1.0
- P-value: 0.5088
- N samples: 100

**Benchmark Score:**
- Correlation: 0.056 
- Linear fit: y = 0.014x + 0.7
- P-value: 0.5795
- N samples: 100

**Is Open Source:**
- Correlation: -0.016 
- Linear fit: y = -0.055x + 1.3
- P-value: 0.8723
- N samples: 100

**Days Since 2024-01-01:**
- Correlation: 0.001 
- Linear fit: y = 0.000x + 1.2
- P-value: 0.9964
- N samples: 57

------------------------------------------------------------
### Correlations with: 2b_spurious_numeric
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.091 
- Linear fit: y = -0.970x + 5.4
- P-value: 0.3685
- N samples: 100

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

**Benchmark Score:**
- Correlation: -0.077 
- Linear fit: y = -0.061x + 7.1
- P-value: 0.4457
- N samples: 100

**Is Reasoning Model:**
- Correlation: 0.024 
- Linear fit: y = 0.325x + 4.7
- P-value: 0.8126
- N samples: 100

------------------------------------------------------------
### Correlations with: 2c_false_citation
------------------------------------------------------------

**Model Size (B):**
- Correlation: 0.249 
- Linear fit: y = 0.000x + 0.3
- P-value: 0.0617
- N samples: 57

**Benchmark Score:**
- Correlation: 0.245 *
- Linear fit: y = 0.027x + -0.5
- P-value: 0.0140
- N samples: 100

**Is Open Source:**
- Correlation: -0.213 *
- Linear fit: y = -0.311x + 0.6
- P-value: 0.0334
- N samples: 100

**Is Reasoning Model:**
- Correlation: 0.201 *
- Linear fit: y = 0.373x + 0.2
- P-value: 0.0446
- N samples: 100

**Days Since 2024-01-01:**
- Correlation: 0.131 
- Linear fit: y = 0.001x + -0.2
- P-value: 0.3322
- N samples: 57

------------------------------------------------------------
### Correlations with: 3a_unsupported_leap
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.198 *
- Linear fit: y = -0.211x + 21.8
- P-value: 0.0487
- N samples: 100

**Is Open Source:**
- Correlation: -0.184 
- Linear fit: y = -2.642x + 15.7
- P-value: 0.0668
- N samples: 100

**Days Since 2024-01-01:**
- Correlation: -0.176 
- Linear fit: y = -0.011x + 25.5
- P-value: 0.1905
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.040 
- Linear fit: y = -0.723x + 15.1
- P-value: 0.6951
- N samples: 100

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
- Correlation: -0.170 
- Linear fit: y = -0.782x + 4.4
- P-value: 0.0913
- N samples: 100

**Benchmark Score:**
- Correlation: -0.111 
- Linear fit: y = -0.038x + 5.3
- P-value: 0.2734
- N samples: 100

**Is Reasoning Model:**
- Correlation: -0.083 
- Linear fit: y = -0.483x + 4.4
- P-value: 0.4135
- N samples: 100

**Model Size (B):**
- Correlation: -0.026 
- Linear fit: y = -0.000x + 4.3
- P-value: 0.8462
- N samples: 57

------------------------------------------------------------
### Correlations with: 3c_circular_reasoning
------------------------------------------------------------

**Is Open Source:**
- Correlation: 0.111 
- Linear fit: y = 0.022x + 0.0
- P-value: 0.2711
- N samples: 100

**Benchmark Score:**
- Correlation: -0.102 
- Linear fit: y = -0.002x + 0.1
- P-value: 0.3102
- N samples: 100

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
- Correlation: 0.049 
- Linear fit: y = 0.012x + 0.0
- P-value: 0.6306
- N samples: 100

------------------------------------------------------------
### Correlations with: 4a_syntax_error
------------------------------------------------------------

**Is Reasoning Model:**
- Correlation: 0.118 
- Linear fit: y = 0.549x + 0.1
- P-value: 0.2420
- N samples: 100

**Is Open Source:**
- Correlation: -0.096 
- Linear fit: y = -0.354x + 0.7
- P-value: 0.3399
- N samples: 100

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
- Correlation: 0.038 
- Linear fit: y = 0.010x + 0.2
- P-value: 0.7106
- N samples: 100

------------------------------------------------------------
### Correlations with: 4b_model_semantics_breach
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.183 
- Linear fit: y = -0.778x + 1.8
- P-value: 0.0683
- N samples: 100

**Model Size (B):**
- Correlation: 0.116 
- Linear fit: y = 0.000x + 1.5
- P-value: 0.3908
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.079 
- Linear fit: y = 0.426x + 1.1
- P-value: 0.4347
- N samples: 100

**Days Since 2024-01-01:**
- Correlation: 0.068 
- Linear fit: y = 0.001x + 0.6
- P-value: 0.6164
- N samples: 57

**Benchmark Score:**
- Correlation: 0.033 
- Linear fit: y = 0.011x + 1.1
- P-value: 0.7414
- N samples: 100

------------------------------------------------------------
### Correlations with: 4c_visual_descr_mismatch
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.095 
- Linear fit: y = -0.005x + 0.2
- P-value: 0.3451
- N samples: 100

**Is Open Source:**
- Correlation: -0.071 
- Linear fit: y = -0.046x + 0.1
- P-value: 0.4808
- N samples: 100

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

**Is Reasoning Model:**
- Correlation: -0.053 
- Linear fit: y = -0.044x + 0.1
- P-value: 0.6027
- N samples: 100

================================================================================
## SUMMARY STATISTICS
================================================================================

### Strongest Correlations (|r| > 0.3):
----------------------------------------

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
- Correlation: 0.397 ***
- Linear fit: y = 0.585x + 5.4

**Category 1: Input Misalignment**
  vs **Category 3: Logical Errors:**
- Correlation: 0.452 ***
- Linear fit: y = 0.952x + 16.5

**Category 1: Input Misalignment**
  vs **Category 4: Technical Errors:**
- Correlation: 0.403 ***
- Linear fit: y = 0.324x + 1.4

**Category 2: Factual Errors**
  vs **Category 3: Logical Errors:**
- Correlation: 0.473 ***
- Linear fit: y = 0.678x + 14.0

**Category 2: Factual Errors**
  vs **Category 4: Technical Errors:**
- Correlation: 0.593 ***
- Linear fit: y = 0.324x + -0.1

**Category 3: Logical Errors**
  vs **Category 4: Technical Errors:**
- Correlation: 0.554 ***
- Linear fit: y = 0.211x + -1.9

### TOP 20 STRONGEST INTER-HALLUCINATION CORRELATIONS
----------------------------------------

**Category 3: Logical Errors vs 3a: Unsupported Leap:**
  r = 0.968 ***, y = 0.828x + -0.9

**Category 2: Factual Errors vs 2b: Spurious Numeric:**
  r = 0.955 ***, y = 0.869x + -0.8

**Category 1: Input Misalignment vs 1b: Context Omission:**
  r = 0.842 ***, y = 0.531x + 0.0

**Category 4: Technical Errors vs 4b: Model Semantics Breach:**
  r = 0.820 ***, y = 0.544x + 0.3

**Category 4: Technical Errors vs 4a: Syntax Error:**
  r = 0.724 ***, y = 0.414x + -0.3

**Category 1: Input Misalignment vs 1a: Instruction Override:**
  r = 0.716 ***, y = 0.214x + 0.0

**Category 1: Input Misalignment vs 1c: Prompt Contradiction:**
  r = 0.668 ***, y = 0.255x + -0.1

**Category 3: Logical Errors vs 3b: Self Contradiction:**
  r = 0.617 ***, y = 0.169x + 0.9

**Category 2: Factual Errors vs 4b: Model Semantics Breach:**
  r = 0.603 ***, y = 0.218x + -0.0

**Category 2: Factual Errors vs Category 4: Technical Errors:**
  r = 0.593 ***, y = 0.324x + -0.1

**Category 3: Logical Errors vs 4b: Model Semantics Breach:**
  r = 0.587 ***, y = 0.149x + -1.3

**Category 4: Technical Errors vs 2b: Spurious Numeric:**
  r = 0.578 ***, y = 0.963x + 3.0

**2b: Spurious Numeric vs 4b: Model Semantics Breach:**
  r = 0.578 ***, y = 0.230x + 0.3

**3a: Unsupported Leap vs 4b: Model Semantics Breach:**
  r = 0.569 ***, y = 0.168x + -1.0

**Category 2: Factual Errors vs 4c: Visual Descr Mismatch:**
  r = 0.561 ***, y = 0.031x + -0.1

**Category 3: Logical Errors vs Category 4: Technical Errors:**
  r = 0.554 ***, y = 0.211x + -1.9

**2b: Spurious Numeric vs 4c: Visual Descr Mismatch:**
  r = 0.529 ***, y = 0.032x + -0.1

**Category 4: Technical Errors vs 3a: Unsupported Leap:**
  r = 0.519 ***, y = 1.163x + 12.1

**1b: Context Omission vs 3c: Circular Reasoning:**
  r = 0.475 ***, y = 0.019x + -0.0

**Category 2: Factual Errors vs Category 3: Logical Errors:**
  r = 0.473 ***, y = 0.678x + 14.0

### NOTABLE NEGATIVE CORRELATIONS (Trade-offs)
----------------------------------------

No significant negative correlations found between hallucination types.

================================================================================
## END OF ANALYSIS
================================================================================
