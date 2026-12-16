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
- Correlation: -0.298 **
- Linear fit: y = -0.175x + 8.1
- P-value: 0.0018
- N samples: 107

**Model Size (B):**
- Correlation: -0.203 
- Linear fit: y = -0.001x + 3.8
- P-value: 0.1292
- N samples: 57

**Is Open Source:**
- Correlation: 0.162 
- Linear fit: y = 1.269x + 1.5
- P-value: 0.0949
- N samples: 107

**Days Since 2024-01-01:**
- Correlation: -0.129 
- Linear fit: y = -0.005x + 7.3
- P-value: 0.3379
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.049 
- Linear fit: y = -0.515x + 2.5
- P-value: 0.6189
- N samples: 107

------------------------------------------------------------
### Correlations with: category2_factual_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.095 
- Linear fit: y = -1.098x + 7.0
- P-value: 0.3282
- N samples: 107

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
- Correlation: -0.038 
- Linear fit: y = -0.033x + 7.7
- P-value: 0.6991
- N samples: 107

**Is Reasoning Model:**
- Correlation: 0.034 
- Linear fit: y = 0.527x + 6.1
- P-value: 0.7296
- N samples: 107

------------------------------------------------------------
### Correlations with: category3_logical_errors
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.235 *
- Linear fit: y = -0.298x + 28.4
- P-value: 0.0148
- N samples: 107

**Days Since 2024-01-01:**
- Correlation: -0.211 
- Linear fit: y = -0.015x + 33.6
- P-value: 0.1152
- N samples: 57

**Is Open Source:**
- Correlation: -0.192 *
- Linear fit: y = -3.252x + 19.4
- P-value: 0.0474
- N samples: 107

**Is Reasoning Model:**
- Correlation: -0.108 
- Linear fit: y = -2.484x + 20.1
- P-value: 0.2664
- N samples: 107

**Model Size (B):**
- Correlation: -0.011 
- Linear fit: y = -0.000x + 20.6
- P-value: 0.9350
- N samples: 57

------------------------------------------------------------
### Correlations with: category4_technical_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.159 
- Linear fit: y = -1.002x + 2.4
- P-value: 0.1009
- N samples: 107

**Model Size (B):**
- Correlation: 0.109 
- Linear fit: y = 0.000x + 2.1
- P-value: 0.4215
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.077 
- Linear fit: y = 0.655x + 1.4
- P-value: 0.4308
- N samples: 107

**Days Since 2024-01-01:**
- Correlation: 0.063 
- Linear fit: y = 0.002x + 1.1
- P-value: 0.6402
- N samples: 57

**Benchmark Score:**
- Correlation: 0.009 
- Linear fit: y = 0.004x + 1.8
- P-value: 0.9305
- N samples: 107

================================================================================
## INDIVIDUAL HALLUCINATION TYPE CORRELATIONS
================================================================================

------------------------------------------------------------
### Correlations with: total_hallucinations
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.197 *
- Linear fit: y = -0.507x + 46.3
- P-value: 0.0416
- N samples: 107

**Days Since 2024-01-01:**
- Correlation: -0.139 
- Linear fit: y = -0.021x + 51.2
- P-value: 0.3022
- N samples: 57

**Is Open Source:**
- Correlation: -0.118 
- Linear fit: y = -4.051x + 30.4
- P-value: 0.2247
- N samples: 107

**Model Size (B):**
- Correlation: -0.066 
- Linear fit: y = -0.001x + 34.3
- P-value: 0.6271
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.036 
- Linear fit: y = -1.684x + 30.1
- P-value: 0.7102
- N samples: 107

------------------------------------------------------------
### Correlations with: category1_input_misalignment
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.298 **
- Linear fit: y = -0.175x + 8.1
- P-value: 0.0018
- N samples: 107

**Model Size (B):**
- Correlation: -0.203 
- Linear fit: y = -0.001x + 3.8
- P-value: 0.1292
- N samples: 57

**Is Open Source:**
- Correlation: 0.162 
- Linear fit: y = 1.269x + 1.5
- P-value: 0.0949
- N samples: 107

**Days Since 2024-01-01:**
- Correlation: -0.129 
- Linear fit: y = -0.005x + 7.3
- P-value: 0.3379
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.049 
- Linear fit: y = -0.515x + 2.5
- P-value: 0.6189
- N samples: 107

------------------------------------------------------------
### Correlations with: category2_factual_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.095 
- Linear fit: y = -1.098x + 7.0
- P-value: 0.3282
- N samples: 107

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
- Correlation: -0.038 
- Linear fit: y = -0.033x + 7.7
- P-value: 0.6991
- N samples: 107

**Is Reasoning Model:**
- Correlation: 0.034 
- Linear fit: y = 0.527x + 6.1
- P-value: 0.7296
- N samples: 107

------------------------------------------------------------
### Correlations with: category3_logical_errors
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.235 *
- Linear fit: y = -0.298x + 28.4
- P-value: 0.0148
- N samples: 107

**Days Since 2024-01-01:**
- Correlation: -0.211 
- Linear fit: y = -0.015x + 33.6
- P-value: 0.1152
- N samples: 57

**Is Open Source:**
- Correlation: -0.192 *
- Linear fit: y = -3.252x + 19.4
- P-value: 0.0474
- N samples: 107

**Is Reasoning Model:**
- Correlation: -0.108 
- Linear fit: y = -2.484x + 20.1
- P-value: 0.2664
- N samples: 107

**Model Size (B):**
- Correlation: -0.011 
- Linear fit: y = -0.000x + 20.6
- P-value: 0.9350
- N samples: 57

------------------------------------------------------------
### Correlations with: category4_technical_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.159 
- Linear fit: y = -1.002x + 2.4
- P-value: 0.1009
- N samples: 107

**Model Size (B):**
- Correlation: 0.109 
- Linear fit: y = 0.000x + 2.1
- P-value: 0.4215
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.077 
- Linear fit: y = 0.655x + 1.4
- P-value: 0.4308
- N samples: 107

**Days Since 2024-01-01:**
- Correlation: 0.063 
- Linear fit: y = 0.002x + 1.1
- P-value: 0.6402
- N samples: 57

**Benchmark Score:**
- Correlation: 0.009 
- Linear fit: y = 0.004x + 1.8
- P-value: 0.9305
- N samples: 107

------------------------------------------------------------
### Correlations with: 1a_instruction_override
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.221 *
- Linear fit: y = -0.039x + 1.8
- P-value: 0.0220
- N samples: 107

**Model Size (B):**
- Correlation: -0.185 
- Linear fit: y = -0.000x + 0.9
- P-value: 0.1684
- N samples: 57

**Is Open Source:**
- Correlation: 0.130 
- Linear fit: y = 0.303x + 0.3
- P-value: 0.1828
- N samples: 107

**Days Since 2024-01-01:**
- Correlation: -0.128 
- Linear fit: y = -0.001x + 1.9
- P-value: 0.3415
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.071 
- Linear fit: y = -0.225x + 0.6
- P-value: 0.4661
- N samples: 107

------------------------------------------------------------
### Correlations with: 1b_context_omission
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.223 *
- Linear fit: y = -0.082x + 4.0
- P-value: 0.0211
- N samples: 107

**Is Open Source:**
- Correlation: 0.158 
- Linear fit: y = 0.778x + 0.8
- P-value: 0.1033
- N samples: 107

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
- Correlation: 0.022 
- Linear fit: y = 0.144x + 1.0
- P-value: 0.8244
- N samples: 107

------------------------------------------------------------
### Correlations with: 1c_prompt_contradiction
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.242 *
- Linear fit: y = -0.054x + 2.3
- P-value: 0.0119
- N samples: 107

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
- Correlation: -0.108 
- Linear fit: y = -0.435x + 0.8
- P-value: 0.2671
- N samples: 107

**Is Open Source:**
- Correlation: 0.063 
- Linear fit: y = 0.188x + 0.4
- P-value: 0.5161
- N samples: 107

------------------------------------------------------------
### Correlations with: 2a_concept_fabrication
------------------------------------------------------------

**Model Size (B):**
- Correlation: -0.094 
- Linear fit: y = -0.000x + 1.3
- P-value: 0.4845
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.057 
- Linear fit: y = 0.256x + 1.0
- P-value: 0.5575
- N samples: 107

**Benchmark Score:**
- Correlation: 0.039 
- Linear fit: y = 0.010x + 0.9
- P-value: 0.6888
- N samples: 107

**Is Open Source:**
- Correlation: 0.024 
- Linear fit: y = 0.081x + 1.2
- P-value: 0.8024
- N samples: 107

**Days Since 2024-01-01:**
- Correlation: 0.001 
- Linear fit: y = 0.000x + 1.2
- P-value: 0.9964
- N samples: 57

------------------------------------------------------------
### Correlations with: 2b_spurious_numeric
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.084 
- Linear fit: y = -0.066x + 7.2
- P-value: 0.3884
- N samples: 107

**Days Since 2024-01-01:**
- Correlation: -0.081 
- Linear fit: y = -0.004x + 8.7
- P-value: 0.5498
- N samples: 57

**Is Open Source:**
- Correlation: -0.079 
- Linear fit: y = -0.828x + 5.3
- P-value: 0.4189
- N samples: 107

**Model Size (B):**
- Correlation: -0.079 
- Linear fit: y = -0.000x + 5.8
- P-value: 0.5604
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.003 
- Linear fit: y = -0.041x + 4.9
- P-value: 0.9763
- N samples: 107

------------------------------------------------------------
### Correlations with: 2c_false_citation
------------------------------------------------------------

**Model Size (B):**
- Correlation: 0.249 
- Linear fit: y = 0.000x + 0.3
- P-value: 0.0617
- N samples: 57

**Is Open Source:**
- Correlation: -0.244 *
- Linear fit: y = -0.351x + 0.6
- P-value: 0.0114
- N samples: 107

**Benchmark Score:**
- Correlation: 0.222 *
- Linear fit: y = 0.024x + -0.4
- P-value: 0.0219
- N samples: 107

**Is Reasoning Model:**
- Correlation: 0.160 
- Linear fit: y = 0.312x + 0.2
- P-value: 0.0992
- N samples: 107

**Days Since 2024-01-01:**
- Correlation: 0.131 
- Linear fit: y = 0.001x + -0.2
- P-value: 0.3322
- N samples: 57

------------------------------------------------------------
### Correlations with: 3a_unsupported_leap
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.233 *
- Linear fit: y = -0.253x + 22.9
- P-value: 0.0156
- N samples: 107

**Days Since 2024-01-01:**
- Correlation: -0.176 
- Linear fit: y = -0.011x + 25.5
- P-value: 0.1905
- N samples: 57

**Is Open Source:**
- Correlation: -0.166 
- Linear fit: y = -2.392x + 15.1
- P-value: 0.0882
- N samples: 107

**Is Reasoning Model:**
- Correlation: -0.080 
- Linear fit: y = -1.556x + 15.4
- P-value: 0.4152
- N samples: 107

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
- Correlation: -0.196 *
- Linear fit: y = -0.904x + 4.3
- P-value: 0.0429
- N samples: 107

**Is Reasoning Model:**
- Correlation: -0.152 
- Linear fit: y = -0.950x + 4.7
- P-value: 0.1174
- N samples: 107

**Benchmark Score:**
- Correlation: -0.130 
- Linear fit: y = -0.045x + 5.5
- P-value: 0.1806
- N samples: 107

**Model Size (B):**
- Correlation: -0.026 
- Linear fit: y = -0.000x + 4.3
- P-value: 0.8462
- N samples: 57

------------------------------------------------------------
### Correlations with: 3c_circular_reasoning
------------------------------------------------------------

**Is Open Source:**
- Correlation: 0.159 
- Linear fit: y = 0.043x + 0.0
- P-value: 0.1020
- N samples: 107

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
- Correlation: 0.060 
- Linear fit: y = 0.022x + 0.0
- P-value: 0.5394
- N samples: 107

**Benchmark Score:**
- Correlation: -0.026 
- Linear fit: y = -0.001x + 0.0
- P-value: 0.7917
- N samples: 107

------------------------------------------------------------
### Correlations with: 4a_syntax_error
------------------------------------------------------------

**Is Reasoning Model:**
- Correlation: 0.097 
- Linear fit: y = 0.471x + 0.1
- P-value: 0.3183
- N samples: 107

**Is Open Source:**
- Correlation: -0.082 
- Linear fit: y = -0.292x + 0.6
- P-value: 0.4034
- N samples: 107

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
- Correlation: 0.023 
- Linear fit: y = 0.006x + 0.3
- P-value: 0.8115
- N samples: 107

------------------------------------------------------------
### Correlations with: 4b_model_semantics_breach
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.161 
- Linear fit: y = -0.672x + 1.7
- P-value: 0.0969
- N samples: 107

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
- Correlation: 0.044 
- Linear fit: y = 0.246x + 1.2
- P-value: 0.6560
- N samples: 107

**Benchmark Score:**
- Correlation: 0.009 
- Linear fit: y = 0.003x + 1.3
- P-value: 0.9304
- N samples: 107

------------------------------------------------------------
### Correlations with: 4c_visual_descr_mismatch
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.103 
- Linear fit: y = -0.005x + 0.2
- P-value: 0.2909
- N samples: 107

**Is Reasoning Model:**
- Correlation: -0.072 
- Linear fit: y = -0.062x + 0.1
- P-value: 0.4592
- N samples: 107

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
- Correlation: -0.061 
- Linear fit: y = -0.038x + 0.1
- P-value: 0.5345
- N samples: 107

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
- Correlation: 0.402 ***
- Linear fit: y = 0.591x + 5.4

**Category 1: Input Misalignment**
  vs **Category 3: Logical Errors:**
- Correlation: 0.465 ***
- Linear fit: y = 1.006x + 16.0

**Category 1: Input Misalignment**
  vs **Category 4: Technical Errors:**
- Correlation: 0.414 ***
- Linear fit: y = 0.332x + 1.3

**Category 2: Factual Errors**
  vs **Category 3: Logical Errors:**
- Correlation: 0.480 ***
- Linear fit: y = 0.707x + 13.4

**Category 2: Factual Errors**
  vs **Category 4: Technical Errors:**
- Correlation: 0.594 ***
- Linear fit: y = 0.325x + -0.2

**Category 3: Logical Errors**
  vs **Category 4: Technical Errors:**
- Correlation: 0.564 ***
- Linear fit: y = 0.209x + -1.8

### TOP 20 STRONGEST INTER-HALLUCINATION CORRELATIONS
----------------------------------------

**Category 3: Logical Errors vs 3a: Unsupported Leap:**
  r = 0.969 ***, y = 0.827x + -0.8

**Category 2: Factual Errors vs 2b: Spurious Numeric:**
  r = 0.955 ***, y = 0.870x + -0.8

**Category 1: Input Misalignment vs 1b: Context Omission:**
  r = 0.845 ***, y = 0.531x + 0.0

**Category 4: Technical Errors vs 4b: Model Semantics Breach:**
  r = 0.824 ***, y = 0.546x + 0.3

**Category 4: Technical Errors vs 4a: Syntax Error:**
  r = 0.725 ***, y = 0.412x + -0.3

**Category 1: Input Misalignment vs 1a: Instruction Override:**
  r = 0.720 ***, y = 0.215x + 0.0

**Category 1: Input Misalignment vs 1c: Prompt Contradiction:**
  r = 0.671 ***, y = 0.254x + -0.1

**Category 3: Logical Errors vs 3b: Self Contradiction:**
  r = 0.628 ***, y = 0.171x + 0.8

**Category 2: Factual Errors vs 4b: Model Semantics Breach:**
  r = 0.604 ***, y = 0.219x + -0.1

**Category 3: Logical Errors vs 4b: Model Semantics Breach:**
  r = 0.595 ***, y = 0.147x + -1.3

**Category 2: Factual Errors vs Category 4: Technical Errors:**
  r = 0.594 ***, y = 0.325x + -0.2

**3a: Unsupported Leap vs 4b: Model Semantics Breach:**
  r = 0.578 ***, y = 0.167x + -1.0

**Category 4: Technical Errors vs 2b: Spurious Numeric:**
  r = 0.577 ***, y = 0.962x + 3.0

**2b: Spurious Numeric vs 4b: Model Semantics Breach:**
  r = 0.576 ***, y = 0.229x + 0.3

**Category 3: Logical Errors vs Category 4: Technical Errors:**
  r = 0.564 ***, y = 0.209x + -1.8

**Category 2: Factual Errors vs 4c: Visual Descr Mismatch:**
  r = 0.560 ***, y = 0.031x + -0.1

**Category 4: Technical Errors vs 3a: Unsupported Leap:**
  r = 0.530 ***, y = 1.218x + 11.7

**2b: Spurious Numeric vs 4c: Visual Descr Mismatch:**
  r = 0.526 ***, y = 0.032x + -0.1

**Category 2: Factual Errors vs Category 3: Logical Errors:**
  r = 0.480 ***, y = 0.707x + 13.4

**1b: Context Omission vs 3a: Unsupported Leap:**
  r = 0.478 ***, y = 1.405x + 12.5

### NOTABLE NEGATIVE CORRELATIONS (Trade-offs)
----------------------------------------

No significant negative correlations found between hallucination types.

================================================================================
## END OF ANALYSIS
================================================================================
