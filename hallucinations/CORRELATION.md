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
- Correlation: -0.300 **
- Linear fit: y = -0.176x + 8.1
- P-value: 0.0015
- N samples: 109

**Model Size (B):**
- Correlation: -0.203 
- Linear fit: y = -0.001x + 3.8
- P-value: 0.1292
- N samples: 57

**Is Open Source:**
- Correlation: 0.152 
- Linear fit: y = 1.175x + 1.5
- P-value: 0.1151
- N samples: 109

**Days Since 2024-01-01:**
- Correlation: -0.129 
- Linear fit: y = -0.005x + 7.3
- P-value: 0.3379
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.052 
- Linear fit: y = -0.547x + 2.5
- P-value: 0.5940
- N samples: 109

------------------------------------------------------------
### Correlations with: category2_factual_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.107 
- Linear fit: y = -1.220x + 7.0
- P-value: 0.2685
- N samples: 109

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
- Correlation: -0.045 
- Linear fit: y = -0.039x + 7.8
- P-value: 0.6444
- N samples: 109

**Is Reasoning Model:**
- Correlation: 0.029 
- Linear fit: y = 0.448x + 6.1
- P-value: 0.7674
- N samples: 109

------------------------------------------------------------
### Correlations with: category3_logical_errors
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.240 *
- Linear fit: y = -0.304x + 28.5
- P-value: 0.0120
- N samples: 109

**Days Since 2024-01-01:**
- Correlation: -0.211 
- Linear fit: y = -0.015x + 33.6
- P-value: 0.1152
- N samples: 57

**Is Open Source:**
- Correlation: -0.198 *
- Linear fit: y = -3.322x + 19.4
- P-value: 0.0388
- N samples: 109

**Is Reasoning Model:**
- Correlation: -0.111 
- Linear fit: y = -2.552x + 20.1
- P-value: 0.2493
- N samples: 109

**Model Size (B):**
- Correlation: -0.011 
- Linear fit: y = -0.000x + 20.6
- P-value: 0.9350
- N samples: 57

------------------------------------------------------------
### Correlations with: category4_technical_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.138 
- Linear fit: y = -0.873x + 2.4
- P-value: 0.1522
- N samples: 109

**Model Size (B):**
- Correlation: 0.109 
- Linear fit: y = 0.000x + 2.1
- P-value: 0.4215
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.082 
- Linear fit: y = 0.708x + 1.4
- P-value: 0.3975
- N samples: 109

**Days Since 2024-01-01:**
- Correlation: 0.063 
- Linear fit: y = 0.002x + 1.1
- P-value: 0.6402
- N samples: 57

**Benchmark Score:**
- Correlation: 0.023 
- Linear fit: y = 0.011x + 1.6
- P-value: 0.8117
- N samples: 109

================================================================================
## INDIVIDUAL HALLUCINATION TYPE CORRELATIONS
================================================================================

------------------------------------------------------------
### Correlations with: total_hallucinations
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.200 *
- Linear fit: y = -0.512x + 46.4
- P-value: 0.0369
- N samples: 109

**Days Since 2024-01-01:**
- Correlation: -0.139 
- Linear fit: y = -0.021x + 51.2
- P-value: 0.3022
- N samples: 57

**Is Open Source:**
- Correlation: -0.124 
- Linear fit: y = -4.213x + 30.4
- P-value: 0.1975
- N samples: 109

**Model Size (B):**
- Correlation: -0.066 
- Linear fit: y = -0.001x + 34.3
- P-value: 0.6271
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.039 
- Linear fit: y = -1.813x + 30.1
- P-value: 0.6863
- N samples: 109

------------------------------------------------------------
### Correlations with: category1_input_misalignment
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.300 **
- Linear fit: y = -0.176x + 8.1
- P-value: 0.0015
- N samples: 109

**Model Size (B):**
- Correlation: -0.203 
- Linear fit: y = -0.001x + 3.8
- P-value: 0.1292
- N samples: 57

**Is Open Source:**
- Correlation: 0.152 
- Linear fit: y = 1.175x + 1.5
- P-value: 0.1151
- N samples: 109

**Days Since 2024-01-01:**
- Correlation: -0.129 
- Linear fit: y = -0.005x + 7.3
- P-value: 0.3379
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.052 
- Linear fit: y = -0.547x + 2.5
- P-value: 0.5940
- N samples: 109

------------------------------------------------------------
### Correlations with: category2_factual_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.107 
- Linear fit: y = -1.220x + 7.0
- P-value: 0.2685
- N samples: 109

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
- Correlation: -0.045 
- Linear fit: y = -0.039x + 7.8
- P-value: 0.6444
- N samples: 109

**Is Reasoning Model:**
- Correlation: 0.029 
- Linear fit: y = 0.448x + 6.1
- P-value: 0.7674
- N samples: 109

------------------------------------------------------------
### Correlations with: category3_logical_errors
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.240 *
- Linear fit: y = -0.304x + 28.5
- P-value: 0.0120
- N samples: 109

**Days Since 2024-01-01:**
- Correlation: -0.211 
- Linear fit: y = -0.015x + 33.6
- P-value: 0.1152
- N samples: 57

**Is Open Source:**
- Correlation: -0.198 *
- Linear fit: y = -3.322x + 19.4
- P-value: 0.0388
- N samples: 109

**Is Reasoning Model:**
- Correlation: -0.111 
- Linear fit: y = -2.552x + 20.1
- P-value: 0.2493
- N samples: 109

**Model Size (B):**
- Correlation: -0.011 
- Linear fit: y = -0.000x + 20.6
- P-value: 0.9350
- N samples: 57

------------------------------------------------------------
### Correlations with: category4_technical_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.138 
- Linear fit: y = -0.873x + 2.4
- P-value: 0.1522
- N samples: 109

**Model Size (B):**
- Correlation: 0.109 
- Linear fit: y = 0.000x + 2.1
- P-value: 0.4215
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.082 
- Linear fit: y = 0.708x + 1.4
- P-value: 0.3975
- N samples: 109

**Days Since 2024-01-01:**
- Correlation: 0.063 
- Linear fit: y = 0.002x + 1.1
- P-value: 0.6402
- N samples: 57

**Benchmark Score:**
- Correlation: 0.023 
- Linear fit: y = 0.011x + 1.6
- P-value: 0.8117
- N samples: 109

------------------------------------------------------------
### Correlations with: 1a_instruction_override
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.225 *
- Linear fit: y = -0.039x + 1.8
- P-value: 0.0187
- N samples: 109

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
- Correlation: 0.120 
- Linear fit: y = 0.276x + 0.3
- P-value: 0.2148
- N samples: 109

**Is Reasoning Model:**
- Correlation: -0.074 
- Linear fit: y = -0.234x + 0.6
- P-value: 0.4436
- N samples: 109

------------------------------------------------------------
### Correlations with: 1b_context_omission
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.224 *
- Linear fit: y = -0.082x + 4.0
- P-value: 0.0193
- N samples: 109

**Is Open Source:**
- Correlation: 0.151 
- Linear fit: y = 0.734x + 0.8
- P-value: 0.1171
- N samples: 109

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
- Correlation: 0.020 
- Linear fit: y = 0.130x + 1.0
- P-value: 0.8396
- N samples: 109

------------------------------------------------------------
### Correlations with: 1c_prompt_contradiction
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.245 *
- Linear fit: y = -0.054x + 2.3
- P-value: 0.0102
- N samples: 109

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
- Correlation: -0.110 
- Linear fit: y = -0.443x + 0.8
- P-value: 0.2529
- N samples: 109

**Is Open Source:**
- Correlation: 0.056 
- Linear fit: y = 0.165x + 0.4
- P-value: 0.5620
- N samples: 109

------------------------------------------------------------
### Correlations with: 2a_concept_fabrication
------------------------------------------------------------

**Model Size (B):**
- Correlation: -0.094 
- Linear fit: y = -0.000x + 1.3
- P-value: 0.4845
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.054 
- Linear fit: y = 0.239x + 1.0
- P-value: 0.5799
- N samples: 109

**Benchmark Score:**
- Correlation: 0.032 
- Linear fit: y = 0.008x + 0.9
- P-value: 0.7409
- N samples: 109

**Is Open Source:**
- Correlation: 0.015 
- Linear fit: y = 0.049x + 1.2
- P-value: 0.8771
- N samples: 109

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
- P-value: 0.3612
- N samples: 109

**Is Open Source:**
- Correlation: -0.087 
- Linear fit: y = -0.908x + 5.3
- P-value: 0.3659
- N samples: 109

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
- Correlation: -0.007 
- Linear fit: y = -0.093x + 4.9
- P-value: 0.9459
- N samples: 109

------------------------------------------------------------
### Correlations with: 2c_false_citation
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.253 **
- Linear fit: y = -0.361x + 0.6
- P-value: 0.0080
- N samples: 109

**Model Size (B):**
- Correlation: 0.249 
- Linear fit: y = 0.000x + 0.3
- P-value: 0.0617
- N samples: 57

**Benchmark Score:**
- Correlation: 0.212 *
- Linear fit: y = 0.023x + -0.4
- P-value: 0.0270
- N samples: 109

**Is Reasoning Model:**
- Correlation: 0.155 
- Linear fit: y = 0.302x + 0.2
- P-value: 0.1087
- N samples: 109

**Days Since 2024-01-01:**
- Correlation: 0.131 
- Linear fit: y = 0.001x + -0.2
- P-value: 0.3322
- N samples: 57

------------------------------------------------------------
### Correlations with: 3a_unsupported_leap
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.239 *
- Linear fit: y = -0.258x + 23.0
- P-value: 0.0125
- N samples: 109

**Days Since 2024-01-01:**
- Correlation: -0.176 
- Linear fit: y = -0.011x + 25.5
- P-value: 0.1905
- N samples: 57

**Is Open Source:**
- Correlation: -0.172 
- Linear fit: y = -2.464x + 15.1
- P-value: 0.0734
- N samples: 109

**Is Reasoning Model:**
- Correlation: -0.083 
- Linear fit: y = -1.618x + 15.4
- P-value: 0.3930
- N samples: 109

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
- Correlation: -0.197 *
- Linear fit: y = -0.899x + 4.3
- P-value: 0.0397
- N samples: 109

**Is Reasoning Model:**
- Correlation: -0.153 
- Linear fit: y = -0.956x + 4.7
- P-value: 0.1115
- N samples: 109

**Benchmark Score:**
- Correlation: -0.131 
- Linear fit: y = -0.045x + 5.5
- P-value: 0.1743
- N samples: 109

**Model Size (B):**
- Correlation: -0.026 
- Linear fit: y = -0.000x + 4.3
- P-value: 0.8462
- N samples: 57

------------------------------------------------------------
### Correlations with: 3c_circular_reasoning
------------------------------------------------------------

**Is Open Source:**
- Correlation: 0.154 
- Linear fit: y = 0.042x + -0.0
- P-value: 0.1096
- N samples: 109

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
- Correlation: 0.059 
- Linear fit: y = 0.022x + 0.0
- P-value: 0.5438
- N samples: 109

**Benchmark Score:**
- Correlation: -0.027 
- Linear fit: y = -0.001x + 0.0
- P-value: 0.7769
- N samples: 109

------------------------------------------------------------
### Correlations with: 4a_syntax_error
------------------------------------------------------------

**Is Reasoning Model:**
- Correlation: 0.099 
- Linear fit: y = 0.480x + 0.1
- P-value: 0.3055
- N samples: 109

**Is Open Source:**
- Correlation: -0.075 
- Linear fit: y = -0.264x + 0.6
- P-value: 0.4407
- N samples: 109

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
- Correlation: 0.029 
- Linear fit: y = 0.008x + 0.3
- P-value: 0.7653
- N samples: 109

------------------------------------------------------------
### Correlations with: 4b_model_semantics_breach
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.135 
- Linear fit: y = -0.568x + 1.7
- P-value: 0.1621
- N samples: 109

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
- Linear fit: y = 0.291x + 1.2
- P-value: 0.6022
- N samples: 109

**Benchmark Score:**
- Correlation: 0.026 
- Linear fit: y = 0.008x + 1.1
- P-value: 0.7889
- N samples: 109

------------------------------------------------------------
### Correlations with: 4c_visual_descr_mismatch
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.105 
- Linear fit: y = -0.005x + 0.2
- P-value: 0.2765
- N samples: 109

**Is Reasoning Model:**
- Correlation: -0.074 
- Linear fit: y = -0.063x + 0.1
- P-value: 0.4456
- N samples: 109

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
- Linear fit: y = -0.040x + 0.1
- P-value: 0.5065
- N samples: 109

================================================================================
## SUMMARY STATISTICS
================================================================================

### Strongest Correlations (|r| > 0.3):
----------------------------------------
**category1_input_misalignment vs Benchmark Score:**
  r = -0.300, y = -0.176x + 8.1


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
- Linear fit: y = 0.596x + 5.3

**Category 1: Input Misalignment**
  vs **Category 3: Logical Errors:**
- Correlation: 0.465 ***
- Linear fit: y = 1.007x + 15.9

**Category 1: Input Misalignment**
  vs **Category 4: Technical Errors:**
- Correlation: 0.403 ***
- Linear fit: y = 0.329x + 1.3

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
  r = 0.830 ***, y = 0.553x + 0.3

**Category 4: Technical Errors vs 4a: Syntax Error:**
  r = 0.726 ***, y = 0.407x + -0.3

**Category 1: Input Misalignment vs 1a: Instruction Override:**
  r = 0.720 ***, y = 0.215x + 0.0

**Category 1: Input Misalignment vs 1c: Prompt Contradiction:**
  r = 0.672 ***, y = 0.255x + -0.1

**Category 3: Logical Errors vs 3b: Self Contradiction:**
  r = 0.626 ***, y = 0.170x + 0.8

**Category 2: Factual Errors vs 4b: Model Semantics Breach:**
  r = 0.580 ***, y = 0.214x + 0.0

**Category 2: Factual Errors vs Category 4: Technical Errors:**
  r = 0.576 ***, y = 0.319x + -0.1

**Category 3: Logical Errors vs 4b: Model Semantics Breach:**
  r = 0.566 ***, y = 0.142x + -1.1

**Category 4: Technical Errors vs 2b: Spurious Numeric:**
  r = 0.564 ***, y = 0.927x + 3.0

**Category 2: Factual Errors vs 4c: Visual Descr Mismatch:**
  r = 0.560 ***, y = 0.031x + -0.1

**2b: Spurious Numeric vs 4b: Model Semantics Breach:**
  r = 0.559 ***, y = 0.227x + 0.3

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
  r = 0.478 ***, y = 0.884x + 12.3

### NOTABLE NEGATIVE CORRELATIONS (Trade-offs)
----------------------------------------

No significant negative correlations found between hallucination types.

================================================================================
## END OF ANALYSIS
================================================================================
