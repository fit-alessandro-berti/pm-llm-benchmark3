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
- Correlation: -0.291 **
- Linear fit: y = -0.172x + 8.0
- P-value: 0.0026
- N samples: 105

**Model Size (B):**
- Correlation: -0.203 
- Linear fit: y = -0.001x + 3.8
- P-value: 0.1292
- N samples: 57

**Is Open Source:**
- Correlation: 0.166 
- Linear fit: y = 1.306x + 1.5
- P-value: 0.0911
- N samples: 105

**Days Since 2024-01-01:**
- Correlation: -0.129 
- Linear fit: y = -0.005x + 7.3
- P-value: 0.3379
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.044 
- Linear fit: y = -0.471x + 2.5
- P-value: 0.6524
- N samples: 105

------------------------------------------------------------
### Correlations with: category2_factual_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.101 
- Linear fit: y = -1.172x + 7.1
- P-value: 0.3054
- N samples: 105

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
- Correlation: 0.035 
- Linear fit: y = 0.553x + 6.1
- P-value: 0.7196
- N samples: 105

**Benchmark Score:**
- Correlation: -0.034 
- Linear fit: y = -0.029x + 7.6
- P-value: 0.7332
- N samples: 105

------------------------------------------------------------
### Correlations with: category3_logical_errors
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.220 *
- Linear fit: y = -0.280x + 27.9
- P-value: 0.0239
- N samples: 105

**Days Since 2024-01-01:**
- Correlation: -0.211 
- Linear fit: y = -0.015x + 33.6
- P-value: 0.1152
- N samples: 57

**Is Open Source:**
- Correlation: -0.191 
- Linear fit: y = -3.233x + 19.6
- P-value: 0.0511
- N samples: 105

**Is Reasoning Model:**
- Correlation: -0.102 
- Linear fit: y = -2.311x + 20.1
- P-value: 0.3026
- N samples: 105

**Model Size (B):**
- Correlation: -0.011 
- Linear fit: y = -0.000x + 20.6
- P-value: 0.9350
- N samples: 57

------------------------------------------------------------
### Correlations with: category4_technical_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.160 
- Linear fit: y = -1.011x + 2.4
- P-value: 0.1032
- N samples: 105

**Model Size (B):**
- Correlation: 0.109 
- Linear fit: y = 0.000x + 2.1
- P-value: 0.4215
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.083 
- Linear fit: y = 0.702x + 1.4
- P-value: 0.4020
- N samples: 105

**Days Since 2024-01-01:**
- Correlation: 0.063 
- Linear fit: y = 0.002x + 1.1
- P-value: 0.6402
- N samples: 57

**Benchmark Score:**
- Correlation: 0.022 
- Linear fit: y = 0.010x + 1.6
- P-value: 0.8268
- N samples: 105

================================================================================
## INDIVIDUAL HALLUCINATION TYPE CORRELATIONS
================================================================================

------------------------------------------------------------
### Correlations with: total_hallucinations
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.185 
- Linear fit: y = -0.476x + 45.4
- P-value: 0.0594
- N samples: 105

**Days Since 2024-01-01:**
- Correlation: -0.139 
- Linear fit: y = -0.021x + 51.2
- P-value: 0.3022
- N samples: 57

**Is Open Source:**
- Correlation: -0.119 
- Linear fit: y = -4.078x + 30.7
- P-value: 0.2280
- N samples: 105

**Model Size (B):**
- Correlation: -0.066 
- Linear fit: y = -0.001x + 34.3
- P-value: 0.6271
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.030 
- Linear fit: y = -1.390x + 30.1
- P-value: 0.7604
- N samples: 105

------------------------------------------------------------
### Correlations with: category1_input_misalignment
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.291 **
- Linear fit: y = -0.172x + 8.0
- P-value: 0.0026
- N samples: 105

**Model Size (B):**
- Correlation: -0.203 
- Linear fit: y = -0.001x + 3.8
- P-value: 0.1292
- N samples: 57

**Is Open Source:**
- Correlation: 0.166 
- Linear fit: y = 1.306x + 1.5
- P-value: 0.0911
- N samples: 105

**Days Since 2024-01-01:**
- Correlation: -0.129 
- Linear fit: y = -0.005x + 7.3
- P-value: 0.3379
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.044 
- Linear fit: y = -0.471x + 2.5
- P-value: 0.6524
- N samples: 105

------------------------------------------------------------
### Correlations with: category2_factual_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.101 
- Linear fit: y = -1.172x + 7.1
- P-value: 0.3054
- N samples: 105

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
- Correlation: 0.035 
- Linear fit: y = 0.553x + 6.1
- P-value: 0.7196
- N samples: 105

**Benchmark Score:**
- Correlation: -0.034 
- Linear fit: y = -0.029x + 7.6
- P-value: 0.7332
- N samples: 105

------------------------------------------------------------
### Correlations with: category3_logical_errors
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.220 *
- Linear fit: y = -0.280x + 27.9
- P-value: 0.0239
- N samples: 105

**Days Since 2024-01-01:**
- Correlation: -0.211 
- Linear fit: y = -0.015x + 33.6
- P-value: 0.1152
- N samples: 57

**Is Open Source:**
- Correlation: -0.191 
- Linear fit: y = -3.233x + 19.6
- P-value: 0.0511
- N samples: 105

**Is Reasoning Model:**
- Correlation: -0.102 
- Linear fit: y = -2.311x + 20.1
- P-value: 0.3026
- N samples: 105

**Model Size (B):**
- Correlation: -0.011 
- Linear fit: y = -0.000x + 20.6
- P-value: 0.9350
- N samples: 57

------------------------------------------------------------
### Correlations with: category4_technical_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.160 
- Linear fit: y = -1.011x + 2.4
- P-value: 0.1032
- N samples: 105

**Model Size (B):**
- Correlation: 0.109 
- Linear fit: y = 0.000x + 2.1
- P-value: 0.4215
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.083 
- Linear fit: y = 0.702x + 1.4
- P-value: 0.4020
- N samples: 105

**Days Since 2024-01-01:**
- Correlation: 0.063 
- Linear fit: y = 0.002x + 1.1
- P-value: 0.6402
- N samples: 57

**Benchmark Score:**
- Correlation: 0.022 
- Linear fit: y = 0.010x + 1.6
- P-value: 0.8268
- N samples: 105

------------------------------------------------------------
### Correlations with: 1a_instruction_override
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.216 *
- Linear fit: y = -0.038x + 1.8
- P-value: 0.0269
- N samples: 105

**Model Size (B):**
- Correlation: -0.185 
- Linear fit: y = -0.000x + 0.9
- P-value: 0.1684
- N samples: 57

**Is Open Source:**
- Correlation: 0.132 
- Linear fit: y = 0.311x + 0.3
- P-value: 0.1784
- N samples: 105

**Days Since 2024-01-01:**
- Correlation: -0.128 
- Linear fit: y = -0.001x + 1.9
- P-value: 0.3415
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.068 
- Linear fit: y = -0.215x + 0.6
- P-value: 0.4897
- N samples: 105

------------------------------------------------------------
### Correlations with: 1b_context_omission
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.216 *
- Linear fit: y = -0.080x + 3.9
- P-value: 0.0268
- N samples: 105

**Is Open Source:**
- Correlation: 0.162 
- Linear fit: y = 0.800x + 0.8
- P-value: 0.0998
- N samples: 105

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
- Correlation: 0.026 
- Linear fit: y = 0.170x + 1.0
- P-value: 0.7953
- N samples: 105

------------------------------------------------------------
### Correlations with: 1c_prompt_contradiction
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.239 *
- Linear fit: y = -0.054x + 2.3
- P-value: 0.0141
- N samples: 105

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
- Correlation: -0.106 
- Linear fit: y = -0.426x + 0.8
- P-value: 0.2821
- N samples: 105

**Is Open Source:**
- Correlation: 0.065 
- Linear fit: y = 0.194x + 0.4
- P-value: 0.5101
- N samples: 105

------------------------------------------------------------
### Correlations with: 2a_concept_fabrication
------------------------------------------------------------

**Model Size (B):**
- Correlation: -0.094 
- Linear fit: y = -0.000x + 1.3
- P-value: 0.4845
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.061 
- Linear fit: y = 0.273x + 1.0
- P-value: 0.5348
- N samples: 105

**Benchmark Score:**
- Correlation: 0.048 
- Linear fit: y = 0.012x + 0.8
- P-value: 0.6283
- N samples: 105

**Is Open Source:**
- Correlation: 0.032 
- Linear fit: y = 0.106x + 1.2
- P-value: 0.7471
- N samples: 105

**Days Since 2024-01-01:**
- Correlation: 0.001 
- Linear fit: y = 0.000x + 1.2
- P-value: 0.9964
- N samples: 57

------------------------------------------------------------
### Correlations with: 2b_spurious_numeric
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.087 
- Linear fit: y = -0.922x + 5.3
- P-value: 0.3762
- N samples: 105

**Benchmark Score:**
- Correlation: -0.084 
- Linear fit: y = -0.067x + 7.2
- P-value: 0.3915
- N samples: 105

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
- Correlation: -0.003 
- Linear fit: y = -0.043x + 4.9
- P-value: 0.9753
- N samples: 105

------------------------------------------------------------
### Correlations with: 2c_false_citation
------------------------------------------------------------

**Model Size (B):**
- Correlation: 0.249 
- Linear fit: y = 0.000x + 0.3
- P-value: 0.0617
- N samples: 57

**Is Open Source:**
- Correlation: -0.245 *
- Linear fit: y = -0.356x + 0.6
- P-value: 0.0116
- N samples: 105

**Benchmark Score:**
- Correlation: 0.237 *
- Linear fit: y = 0.026x + -0.4
- P-value: 0.0147
- N samples: 105

**Is Reasoning Model:**
- Correlation: 0.166 
- Linear fit: y = 0.324x + 0.2
- P-value: 0.0901
- N samples: 105

**Days Since 2024-01-01:**
- Correlation: 0.131 
- Linear fit: y = 0.001x + -0.2
- P-value: 0.3322
- N samples: 57

------------------------------------------------------------
### Correlations with: 3a_unsupported_leap
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.217 *
- Linear fit: y = -0.235x + 22.4
- P-value: 0.0264
- N samples: 105

**Days Since 2024-01-01:**
- Correlation: -0.176 
- Linear fit: y = -0.011x + 25.5
- P-value: 0.1905
- N samples: 57

**Is Open Source:**
- Correlation: -0.165 
- Linear fit: y = -2.378x + 15.3
- P-value: 0.0929
- N samples: 105

**Is Reasoning Model:**
- Correlation: -0.072 
- Linear fit: y = -1.389x + 15.4
- P-value: 0.4674
- N samples: 105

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
- Correlation: -0.194 *
- Linear fit: y = -0.900x + 4.3
- P-value: 0.0479
- N samples: 105

**Is Reasoning Model:**
- Correlation: -0.151 
- Linear fit: y = -0.945x + 4.7
- P-value: 0.1237
- N samples: 105

**Benchmark Score:**
- Correlation: -0.129 
- Linear fit: y = -0.045x + 5.5
- P-value: 0.1897
- N samples: 105

**Model Size (B):**
- Correlation: -0.026 
- Linear fit: y = -0.000x + 4.3
- P-value: 0.8462
- N samples: 57

------------------------------------------------------------
### Correlations with: 3c_circular_reasoning
------------------------------------------------------------

**Is Open Source:**
- Correlation: 0.161 
- Linear fit: y = 0.044x + -0.0
- P-value: 0.1011
- N samples: 105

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
- Correlation: 0.061 
- Linear fit: y = 0.023x + 0.0
- P-value: 0.5348
- N samples: 105

**Benchmark Score:**
- Correlation: -0.023 
- Linear fit: y = -0.000x + 0.0
- P-value: 0.8135
- N samples: 105

------------------------------------------------------------
### Correlations with: 4a_syntax_error
------------------------------------------------------------

**Is Reasoning Model:**
- Correlation: 0.100 
- Linear fit: y = 0.485x + 0.1
- P-value: 0.3098
- N samples: 105

**Is Open Source:**
- Correlation: -0.082 
- Linear fit: y = -0.294x + 0.6
- P-value: 0.4075
- N samples: 105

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
- Correlation: 0.030 
- Linear fit: y = 0.008x + 0.2
- P-value: 0.7647
- N samples: 105

------------------------------------------------------------
### Correlations with: 4b_model_semantics_breach
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.162 
- Linear fit: y = -0.678x + 1.7
- P-value: 0.0992
- N samples: 105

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
- Correlation: 0.049 
- Linear fit: y = 0.278x + 1.2
- P-value: 0.6167
- N samples: 105

**Benchmark Score:**
- Correlation: 0.022 
- Linear fit: y = 0.007x + 1.2
- P-value: 0.8202
- N samples: 105

------------------------------------------------------------
### Correlations with: 4c_visual_descr_mismatch
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.100 
- Linear fit: y = -0.005x + 0.2
- P-value: 0.3103
- N samples: 105

**Is Reasoning Model:**
- Correlation: -0.071 
- Linear fit: y = -0.061x + 0.1
- P-value: 0.4733
- N samples: 105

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
- Linear fit: y = -0.039x + 0.1
- P-value: 0.5381
- N samples: 105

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
- Correlation: 0.401 ***
- Linear fit: y = 0.591x + 5.4

**Category 1: Input Misalignment**
  vs **Category 3: Logical Errors:**
- Correlation: 0.460 ***
- Linear fit: y = 0.990x + 16.1

**Category 1: Input Misalignment**
  vs **Category 4: Technical Errors:**
- Correlation: 0.410 ***
- Linear fit: y = 0.329x + 1.3

**Category 2: Factual Errors**
  vs **Category 3: Logical Errors:**
- Correlation: 0.482 ***
- Linear fit: y = 0.704x + 13.5

**Category 2: Factual Errors**
  vs **Category 4: Technical Errors:**
- Correlation: 0.595 ***
- Linear fit: y = 0.324x + -0.1

**Category 3: Logical Errors**
  vs **Category 4: Technical Errors:**
- Correlation: 0.559 ***
- Linear fit: y = 0.209x + -1.8

### TOP 20 STRONGEST INTER-HALLUCINATION CORRELATIONS
----------------------------------------

**Category 3: Logical Errors vs 3a: Unsupported Leap:**
  r = 0.969 ***, y = 0.825x + -0.8

**Category 2: Factual Errors vs 2b: Spurious Numeric:**
  r = 0.955 ***, y = 0.870x + -0.8

**Category 1: Input Misalignment vs 1b: Context Omission:**
  r = 0.844 ***, y = 0.531x + 0.0

**Category 4: Technical Errors vs 4b: Model Semantics Breach:**
  r = 0.822 ***, y = 0.545x + 0.3

**Category 4: Technical Errors vs 4a: Syntax Error:**
  r = 0.725 ***, y = 0.413x + -0.3

**Category 1: Input Misalignment vs 1a: Instruction Override:**
  r = 0.719 ***, y = 0.215x + 0.0

**Category 1: Input Misalignment vs 1c: Prompt Contradiction:**
  r = 0.670 ***, y = 0.255x + -0.1

**Category 3: Logical Errors vs 3b: Self Contradiction:**
  r = 0.630 ***, y = 0.173x + 0.8

**Category 2: Factual Errors vs 4b: Model Semantics Breach:**
  r = 0.604 ***, y = 0.218x + -0.0

**Category 2: Factual Errors vs Category 4: Technical Errors:**
  r = 0.595 ***, y = 0.324x + -0.1

**Category 3: Logical Errors vs 4b: Model Semantics Breach:**
  r = 0.591 ***, y = 0.146x + -1.2

**Category 4: Technical Errors vs 2b: Spurious Numeric:**
  r = 0.580 ***, y = 0.970x + 3.0

**2b: Spurious Numeric vs 4b: Model Semantics Breach:**
  r = 0.580 ***, y = 0.230x + 0.3

**3a: Unsupported Leap vs 4b: Model Semantics Breach:**
  r = 0.573 ***, y = 0.166x + -1.0

**Category 2: Factual Errors vs 4c: Visual Descr Mismatch:**
  r = 0.560 ***, y = 0.031x + -0.1

**Category 3: Logical Errors vs Category 4: Technical Errors:**
  r = 0.559 ***, y = 0.209x + -1.8

**2b: Spurious Numeric vs 4c: Visual Descr Mismatch:**
  r = 0.527 ***, y = 0.032x + -0.1

**Category 4: Technical Errors vs 3a: Unsupported Leap:**
  r = 0.525 ***, y = 1.197x + 11.9

**Category 2: Factual Errors vs Category 3: Logical Errors:**
  r = 0.482 ***, y = 0.704x + 13.5

**1b: Context Omission vs 3a: Unsupported Leap:**
  r = 0.475 ***, y = 1.383x + 12.7

### NOTABLE NEGATIVE CORRELATIONS (Trade-offs)
----------------------------------------

No significant negative correlations found between hallucination types.

================================================================================
## END OF ANALYSIS
================================================================================
