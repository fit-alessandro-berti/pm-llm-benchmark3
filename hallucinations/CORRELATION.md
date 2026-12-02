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
- Correlation: -0.284 **
- Linear fit: y = -0.168x + 8.0
- P-value: 0.0040
- N samples: 101

**Model Size (B):**
- Correlation: -0.203 
- Linear fit: y = -0.001x + 3.8
- P-value: 0.1292
- N samples: 57

**Is Open Source:**
- Correlation: 0.139 
- Linear fit: y = 1.106x + 1.7
- P-value: 0.1644
- N samples: 101

**Days Since 2024-01-01:**
- Correlation: -0.129 
- Linear fit: y = -0.005x + 7.3
- P-value: 0.3379
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.021 
- Linear fit: y = -0.213x + 2.3
- P-value: 0.8379
- N samples: 101

------------------------------------------------------------
### Correlations with: category2_factual_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.109 
- Linear fit: y = -1.269x + 7.3
- P-value: 0.2789
- N samples: 101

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

**Is Reasoning Model:**
- Correlation: 0.048 
- Linear fit: y = 0.732x + 6.1
- P-value: 0.6320
- N samples: 101

**Benchmark Score:**
- Correlation: -0.019 
- Linear fit: y = -0.016x + 7.3
- P-value: 0.8541
- N samples: 101

------------------------------------------------------------
### Correlations with: category3_logical_errors
------------------------------------------------------------

**Days Since 2024-01-01:**
- Correlation: -0.211 
- Linear fit: y = -0.015x + 33.6
- P-value: 0.1152
- N samples: 57

**Is Open Source:**
- Correlation: -0.205 *
- Linear fit: y = -3.417x + 20.1
- P-value: 0.0401
- N samples: 101

**Benchmark Score:**
- Correlation: -0.202 *
- Linear fit: y = -0.252x + 27.2
- P-value: 0.0423
- N samples: 101

**Is Reasoning Model:**
- Correlation: -0.060 
- Linear fit: y = -1.310x + 19.6
- P-value: 0.5492
- N samples: 101

**Model Size (B):**
- Correlation: -0.011 
- Linear fit: y = -0.000x + 20.6
- P-value: 0.9350
- N samples: 57

------------------------------------------------------------
### Correlations with: category4_technical_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.186 
- Linear fit: y = -1.187x + 2.6
- P-value: 0.0622
- N samples: 101

**Model Size (B):**
- Correlation: 0.109 
- Linear fit: y = 0.000x + 2.1
- P-value: 0.4215
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.107 
- Linear fit: y = 0.884x + 1.3
- P-value: 0.2890
- N samples: 101

**Days Since 2024-01-01:**
- Correlation: 0.063 
- Linear fit: y = 0.002x + 1.1
- P-value: 0.6402
- N samples: 57

**Benchmark Score:**
- Correlation: 0.032 
- Linear fit: y = 0.015x + 1.5
- P-value: 0.7482
- N samples: 101

================================================================================
## INDIVIDUAL HALLUCINATION TYPE CORRELATIONS
================================================================================

------------------------------------------------------------
### Correlations with: total_hallucinations
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.167 
- Linear fit: y = -0.426x + 44.3
- P-value: 0.0950
- N samples: 101

**Days Since 2024-01-01:**
- Correlation: -0.139 
- Linear fit: y = -0.021x + 51.2
- P-value: 0.3022
- N samples: 57

**Is Open Source:**
- Correlation: -0.139 
- Linear fit: y = -4.745x + 31.7
- P-value: 0.1657
- N samples: 101

**Model Size (B):**
- Correlation: -0.066 
- Linear fit: y = -0.001x + 34.3
- P-value: 0.6271
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.005 
- Linear fit: y = 0.238x + 29.4
- P-value: 0.9577
- N samples: 101

------------------------------------------------------------
### Correlations with: category1_input_misalignment
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.284 **
- Linear fit: y = -0.168x + 8.0
- P-value: 0.0040
- N samples: 101

**Model Size (B):**
- Correlation: -0.203 
- Linear fit: y = -0.001x + 3.8
- P-value: 0.1292
- N samples: 57

**Is Open Source:**
- Correlation: 0.139 
- Linear fit: y = 1.106x + 1.7
- P-value: 0.1644
- N samples: 101

**Days Since 2024-01-01:**
- Correlation: -0.129 
- Linear fit: y = -0.005x + 7.3
- P-value: 0.3379
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.021 
- Linear fit: y = -0.213x + 2.3
- P-value: 0.8379
- N samples: 101

------------------------------------------------------------
### Correlations with: category2_factual_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.109 
- Linear fit: y = -1.269x + 7.3
- P-value: 0.2789
- N samples: 101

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

**Is Reasoning Model:**
- Correlation: 0.048 
- Linear fit: y = 0.732x + 6.1
- P-value: 0.6320
- N samples: 101

**Benchmark Score:**
- Correlation: -0.019 
- Linear fit: y = -0.016x + 7.3
- P-value: 0.8541
- N samples: 101

------------------------------------------------------------
### Correlations with: category3_logical_errors
------------------------------------------------------------

**Days Since 2024-01-01:**
- Correlation: -0.211 
- Linear fit: y = -0.015x + 33.6
- P-value: 0.1152
- N samples: 57

**Is Open Source:**
- Correlation: -0.205 *
- Linear fit: y = -3.417x + 20.1
- P-value: 0.0401
- N samples: 101

**Benchmark Score:**
- Correlation: -0.202 *
- Linear fit: y = -0.252x + 27.2
- P-value: 0.0423
- N samples: 101

**Is Reasoning Model:**
- Correlation: -0.060 
- Linear fit: y = -1.310x + 19.6
- P-value: 0.5492
- N samples: 101

**Model Size (B):**
- Correlation: -0.011 
- Linear fit: y = -0.000x + 20.6
- P-value: 0.9350
- N samples: 57

------------------------------------------------------------
### Correlations with: category4_technical_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.186 
- Linear fit: y = -1.187x + 2.6
- P-value: 0.0622
- N samples: 101

**Model Size (B):**
- Correlation: 0.109 
- Linear fit: y = 0.000x + 2.1
- P-value: 0.4215
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.107 
- Linear fit: y = 0.884x + 1.3
- P-value: 0.2890
- N samples: 101

**Days Since 2024-01-01:**
- Correlation: 0.063 
- Linear fit: y = 0.002x + 1.1
- P-value: 0.6402
- N samples: 57

**Benchmark Score:**
- Correlation: 0.032 
- Linear fit: y = 0.015x + 1.5
- P-value: 0.7482
- N samples: 101

------------------------------------------------------------
### Correlations with: 1a_instruction_override
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.210 *
- Linear fit: y = -0.037x + 1.8
- P-value: 0.0353
- N samples: 101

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
- Correlation: 0.112 
- Linear fit: y = 0.267x + 0.4
- P-value: 0.2633
- N samples: 101

**Is Reasoning Model:**
- Correlation: -0.050 
- Linear fit: y = -0.153x + 0.6
- P-value: 0.6223
- N samples: 101

------------------------------------------------------------
### Correlations with: 1b_context_omission
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.209 *
- Linear fit: y = -0.078x + 3.9
- P-value: 0.0361
- N samples: 101

**Is Open Source:**
- Correlation: 0.139 
- Linear fit: y = 0.692x + 0.9
- P-value: 0.1669
- N samples: 101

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
- Correlation: 0.046 
- Linear fit: y = 0.297x + 0.9
- P-value: 0.6507
- N samples: 101

------------------------------------------------------------
### Correlations with: 1c_prompt_contradiction
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.235 *
- Linear fit: y = -0.053x + 2.3
- P-value: 0.0182
- N samples: 101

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
- Correlation: -0.090 
- Linear fit: y = -0.356x + 0.8
- P-value: 0.3683
- N samples: 101

**Is Open Source:**
- Correlation: 0.049 
- Linear fit: y = 0.147x + 0.4
- P-value: 0.6293
- N samples: 101

------------------------------------------------------------
### Correlations with: 2a_concept_fabrication
------------------------------------------------------------

**Model Size (B):**
- Correlation: -0.094 
- Linear fit: y = -0.000x + 1.3
- P-value: 0.4845
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.064 
- Linear fit: y = 0.277x + 1.0
- P-value: 0.5252
- N samples: 101

**Benchmark Score:**
- Correlation: 0.055 
- Linear fit: y = 0.014x + 0.8
- P-value: 0.5822
- N samples: 101

**Is Open Source:**
- Correlation: -0.018 
- Linear fit: y = -0.059x + 1.3
- P-value: 0.8607
- N samples: 101

**Days Since 2024-01-01:**
- Correlation: 0.001 
- Linear fit: y = 0.000x + 1.2
- P-value: 0.9964
- N samples: 57

------------------------------------------------------------
### Correlations with: 2b_spurious_numeric
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.084 
- Linear fit: y = -0.893x + 5.4
- P-value: 0.4033
- N samples: 101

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
- Correlation: -0.071 
- Linear fit: y = -0.056x + 7.0
- P-value: 0.4818
- N samples: 101

**Is Reasoning Model:**
- Correlation: 0.008 
- Linear fit: y = 0.104x + 4.9
- P-value: 0.9406
- N samples: 101

------------------------------------------------------------
### Correlations with: 2c_false_citation
------------------------------------------------------------

**Model Size (B):**
- Correlation: 0.249 
- Linear fit: y = 0.000x + 0.3
- P-value: 0.0617
- N samples: 57

**Benchmark Score:**
- Correlation: 0.241 *
- Linear fit: y = 0.026x + -0.4
- P-value: 0.0150
- N samples: 101

**Is Open Source:**
- Correlation: -0.218 *
- Linear fit: y = -0.317x + 0.6
- P-value: 0.0284
- N samples: 101

**Is Reasoning Model:**
- Correlation: 0.186 
- Linear fit: y = 0.351x + 0.2
- P-value: 0.0632
- N samples: 101

**Days Since 2024-01-01:**
- Correlation: 0.131 
- Linear fit: y = 0.001x + -0.2
- P-value: 0.3322
- N samples: 57

------------------------------------------------------------
### Correlations with: 3a_unsupported_leap
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.201 *
- Linear fit: y = -0.214x + 21.9
- P-value: 0.0439
- N samples: 101

**Is Open Source:**
- Correlation: -0.187 
- Linear fit: y = -2.666x + 15.7
- P-value: 0.0616
- N samples: 101

**Days Since 2024-01-01:**
- Correlation: -0.176 
- Linear fit: y = -0.011x + 25.5
- P-value: 0.1905
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.033 
- Linear fit: y = -0.614x + 15.0
- P-value: 0.7427
- N samples: 101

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
- Correlation: -0.173 
- Linear fit: y = -0.795x + 4.4
- P-value: 0.0828
- N samples: 101

**Is Reasoning Model:**
- Correlation: -0.121 
- Linear fit: y = -0.720x + 4.6
- P-value: 0.2294
- N samples: 101

**Benchmark Score:**
- Correlation: -0.110 
- Linear fit: y = -0.038x + 5.3
- P-value: 0.2727
- N samples: 101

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
- Linear fit: y = 0.043x + 0.0
- P-value: 0.1207
- N samples: 101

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
- Correlation: 0.066 
- Linear fit: y = 0.024x + 0.0
- P-value: 0.5108
- N samples: 101

**Benchmark Score:**
- Correlation: -0.021 
- Linear fit: y = -0.000x + 0.0
- P-value: 0.8387
- N samples: 101

------------------------------------------------------------
### Correlations with: 4a_syntax_error
------------------------------------------------------------

**Is Reasoning Model:**
- Correlation: 0.111 
- Linear fit: y = 0.527x + 0.1
- P-value: 0.2684
- N samples: 101

**Is Open Source:**
- Correlation: -0.099 
- Linear fit: y = -0.361x + 0.7
- P-value: 0.3243
- N samples: 101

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
- Correlation: 0.036 
- Linear fit: y = 0.010x + 0.2
- P-value: 0.7199
- N samples: 101

------------------------------------------------------------
### Correlations with: 4b_model_semantics_breach
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.184 
- Linear fit: y = -0.778x + 1.8
- P-value: 0.0651
- N samples: 101

**Model Size (B):**
- Correlation: 0.116 
- Linear fit: y = 0.000x + 1.5
- P-value: 0.3908
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.074 
- Linear fit: y = 0.407x + 1.1
- P-value: 0.4619
- N samples: 101

**Days Since 2024-01-01:**
- Correlation: 0.068 
- Linear fit: y = 0.001x + 0.6
- P-value: 0.6164
- N samples: 57

**Benchmark Score:**
- Correlation: 0.032 
- Linear fit: y = 0.010x + 1.1
- P-value: 0.7478
- N samples: 101

------------------------------------------------------------
### Correlations with: 4c_visual_descr_mismatch
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.096 
- Linear fit: y = -0.005x + 0.2
- P-value: 0.3378
- N samples: 101

**Is Open Source:**
- Correlation: -0.073 
- Linear fit: y = -0.047x + 0.1
- P-value: 0.4669
- N samples: 101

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
- Correlation: -0.060 
- Linear fit: y = -0.051x + 0.1
- P-value: 0.5489
- N samples: 101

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
- Correlation: 0.394 ***
- Linear fit: y = 0.580x + 5.5

**Category 1: Input Misalignment**
  vs **Category 3: Logical Errors:**
- Correlation: 0.453 ***
- Linear fit: y = 0.952x + 16.5

**Category 1: Input Misalignment**
  vs **Category 4: Technical Errors:**
- Correlation: 0.404 ***
- Linear fit: y = 0.325x + 1.4

**Category 2: Factual Errors**
  vs **Category 3: Logical Errors:**
- Correlation: 0.472 ***
- Linear fit: y = 0.675x + 14.0

**Category 2: Factual Errors**
  vs **Category 4: Technical Errors:**
- Correlation: 0.591 ***
- Linear fit: y = 0.323x + -0.1

**Category 3: Logical Errors**
  vs **Category 4: Technical Errors:**
- Correlation: 0.554 ***
- Linear fit: y = 0.212x + -1.9

### TOP 20 STRONGEST INTER-HALLUCINATION CORRELATIONS
----------------------------------------

**Category 3: Logical Errors vs 3a: Unsupported Leap:**
  r = 0.969 ***, y = 0.829x + -0.9

**Category 2: Factual Errors vs 2b: Spurious Numeric:**
  r = 0.955 ***, y = 0.869x + -0.8

**Category 1: Input Misalignment vs 1b: Context Omission:**
  r = 0.843 ***, y = 0.531x + 0.0

**Category 4: Technical Errors vs 4b: Model Semantics Breach:**
  r = 0.820 ***, y = 0.544x + 0.3

**Category 4: Technical Errors vs 4a: Syntax Error:**
  r = 0.724 ***, y = 0.414x + -0.3

**Category 1: Input Misalignment vs 1a: Instruction Override:**
  r = 0.717 ***, y = 0.214x + 0.0

**Category 1: Input Misalignment vs 1c: Prompt Contradiction:**
  r = 0.669 ***, y = 0.255x + -0.1

**Category 3: Logical Errors vs 3b: Self Contradiction:**
  r = 0.618 ***, y = 0.170x + 0.9

**Category 2: Factual Errors vs 4b: Model Semantics Breach:**
  r = 0.602 ***, y = 0.218x + -0.0

**Category 2: Factual Errors vs Category 4: Technical Errors:**
  r = 0.591 ***, y = 0.323x + -0.1

**Category 3: Logical Errors vs 4b: Model Semantics Breach:**
  r = 0.588 ***, y = 0.149x + -1.3

**Category 4: Technical Errors vs 2b: Spurious Numeric:**
  r = 0.575 ***, y = 0.959x + 3.1

**2b: Spurious Numeric vs 4b: Model Semantics Breach:**
  r = 0.575 ***, y = 0.229x + 0.3

**3a: Unsupported Leap vs 4b: Model Semantics Breach:**
  r = 0.569 ***, y = 0.168x + -1.0

**Category 2: Factual Errors vs 4c: Visual Descr Mismatch:**
  r = 0.560 ***, y = 0.031x + -0.1

**Category 3: Logical Errors vs Category 4: Technical Errors:**
  r = 0.554 ***, y = 0.212x + -1.9

**2b: Spurious Numeric vs 4c: Visual Descr Mismatch:**
  r = 0.527 ***, y = 0.032x + -0.1

**Category 4: Technical Errors vs 3a: Unsupported Leap:**
  r = 0.520 ***, y = 1.164x + 12.1

**Category 2: Factual Errors vs Category 3: Logical Errors:**
  r = 0.472 ***, y = 0.675x + 14.0

**1b: Context Omission vs 3a: Unsupported Leap:**
  r = 0.471 ***, y = 1.347x + 12.9

### NOTABLE NEGATIVE CORRELATIONS (Trade-offs)
----------------------------------------

No significant negative correlations found between hallucination types.

================================================================================
## END OF ANALYSIS
================================================================================
