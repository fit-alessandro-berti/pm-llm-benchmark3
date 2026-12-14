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
- Correlation: -0.295 **
- Linear fit: y = -0.173x + 8.1
- P-value: 0.0022
- N samples: 106

**Model Size (B):**
- Correlation: -0.203 
- Linear fit: y = -0.001x + 3.8
- P-value: 0.1292
- N samples: 57

**Is Open Source:**
- Correlation: 0.169 
- Linear fit: y = 1.330x + 1.5
- P-value: 0.0828
- N samples: 106

**Days Since 2024-01-01:**
- Correlation: -0.129 
- Linear fit: y = -0.005x + 7.3
- P-value: 0.3379
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.047 
- Linear fit: y = -0.493x + 2.5
- P-value: 0.6354
- N samples: 106

------------------------------------------------------------
### Correlations with: category2_factual_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.097 
- Linear fit: y = -1.122x + 7.0
- P-value: 0.3232
- N samples: 106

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
- Correlation: -0.039 
- Linear fit: y = -0.033x + 7.7
- P-value: 0.6944
- N samples: 106

**Is Reasoning Model:**
- Correlation: 0.034 
- Linear fit: y = 0.523x + 6.1
- P-value: 0.7330
- N samples: 106

------------------------------------------------------------
### Correlations with: category3_logical_errors
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.228 *
- Linear fit: y = -0.289x + 28.1
- P-value: 0.0188
- N samples: 106

**Days Since 2024-01-01:**
- Correlation: -0.211 
- Linear fit: y = -0.015x + 33.6
- P-value: 0.1152
- N samples: 57

**Is Open Source:**
- Correlation: -0.183 
- Linear fit: y = -3.093x + 19.4
- P-value: 0.0610
- N samples: 106

**Is Reasoning Model:**
- Correlation: -0.105 
- Linear fit: y = -2.387x + 20.1
- P-value: 0.2857
- N samples: 106

**Model Size (B):**
- Correlation: -0.011 
- Linear fit: y = -0.000x + 20.6
- P-value: 0.9350
- N samples: 57

------------------------------------------------------------
### Correlations with: category4_technical_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.154 
- Linear fit: y = -0.971x + 2.4
- P-value: 0.1153
- N samples: 106

**Model Size (B):**
- Correlation: 0.109 
- Linear fit: y = 0.000x + 2.1
- P-value: 0.4215
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.080 
- Linear fit: y = 0.678x + 1.4
- P-value: 0.4164
- N samples: 106

**Days Since 2024-01-01:**
- Correlation: 0.063 
- Linear fit: y = 0.002x + 1.1
- P-value: 0.6402
- N samples: 57

**Benchmark Score:**
- Correlation: 0.014 
- Linear fit: y = 0.007x + 1.8
- P-value: 0.8869
- N samples: 106

================================================================================
## INDIVIDUAL HALLUCINATION TYPE CORRELATIONS
================================================================================

------------------------------------------------------------
### Correlations with: total_hallucinations
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.192 *
- Linear fit: y = -0.494x + 46.0
- P-value: 0.0483
- N samples: 106

**Days Since 2024-01-01:**
- Correlation: -0.139 
- Linear fit: y = -0.021x + 51.2
- P-value: 0.3022
- N samples: 57

**Is Open Source:**
- Correlation: -0.111 
- Linear fit: y = -3.820x + 30.4
- P-value: 0.2565
- N samples: 106

**Model Size (B):**
- Correlation: -0.066 
- Linear fit: y = -0.001x + 34.3
- P-value: 0.6271
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.033 
- Linear fit: y = -1.545x + 30.1
- P-value: 0.7341
- N samples: 106

------------------------------------------------------------
### Correlations with: category1_input_misalignment
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.295 **
- Linear fit: y = -0.173x + 8.1
- P-value: 0.0022
- N samples: 106

**Model Size (B):**
- Correlation: -0.203 
- Linear fit: y = -0.001x + 3.8
- P-value: 0.1292
- N samples: 57

**Is Open Source:**
- Correlation: 0.169 
- Linear fit: y = 1.330x + 1.5
- P-value: 0.0828
- N samples: 106

**Days Since 2024-01-01:**
- Correlation: -0.129 
- Linear fit: y = -0.005x + 7.3
- P-value: 0.3379
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.047 
- Linear fit: y = -0.493x + 2.5
- P-value: 0.6354
- N samples: 106

------------------------------------------------------------
### Correlations with: category2_factual_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.097 
- Linear fit: y = -1.122x + 7.0
- P-value: 0.3232
- N samples: 106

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
- Correlation: -0.039 
- Linear fit: y = -0.033x + 7.7
- P-value: 0.6944
- N samples: 106

**Is Reasoning Model:**
- Correlation: 0.034 
- Linear fit: y = 0.523x + 6.1
- P-value: 0.7330
- N samples: 106

------------------------------------------------------------
### Correlations with: category3_logical_errors
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.228 *
- Linear fit: y = -0.289x + 28.1
- P-value: 0.0188
- N samples: 106

**Days Since 2024-01-01:**
- Correlation: -0.211 
- Linear fit: y = -0.015x + 33.6
- P-value: 0.1152
- N samples: 57

**Is Open Source:**
- Correlation: -0.183 
- Linear fit: y = -3.093x + 19.4
- P-value: 0.0610
- N samples: 106

**Is Reasoning Model:**
- Correlation: -0.105 
- Linear fit: y = -2.387x + 20.1
- P-value: 0.2857
- N samples: 106

**Model Size (B):**
- Correlation: -0.011 
- Linear fit: y = -0.000x + 20.6
- P-value: 0.9350
- N samples: 57

------------------------------------------------------------
### Correlations with: category4_technical_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.154 
- Linear fit: y = -0.971x + 2.4
- P-value: 0.1153
- N samples: 106

**Model Size (B):**
- Correlation: 0.109 
- Linear fit: y = 0.000x + 2.1
- P-value: 0.4215
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.080 
- Linear fit: y = 0.678x + 1.4
- P-value: 0.4164
- N samples: 106

**Days Since 2024-01-01:**
- Correlation: 0.063 
- Linear fit: y = 0.002x + 1.1
- P-value: 0.6402
- N samples: 57

**Benchmark Score:**
- Correlation: 0.014 
- Linear fit: y = 0.007x + 1.8
- P-value: 0.8869
- N samples: 106

------------------------------------------------------------
### Correlations with: 1a_instruction_override
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.219 *
- Linear fit: y = -0.038x + 1.8
- P-value: 0.0242
- N samples: 106

**Model Size (B):**
- Correlation: -0.185 
- Linear fit: y = -0.000x + 0.9
- P-value: 0.1684
- N samples: 57

**Is Open Source:**
- Correlation: 0.135 
- Linear fit: y = 0.317x + 0.3
- P-value: 0.1676
- N samples: 106

**Days Since 2024-01-01:**
- Correlation: -0.128 
- Linear fit: y = -0.001x + 1.9
- P-value: 0.3415
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.070 
- Linear fit: y = -0.220x + 0.6
- P-value: 0.4778
- N samples: 106

------------------------------------------------------------
### Correlations with: 1b_context_omission
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.220 *
- Linear fit: y = -0.081x + 3.9
- P-value: 0.0236
- N samples: 106

**Is Open Source:**
- Correlation: 0.165 
- Linear fit: y = 0.813x + 0.8
- P-value: 0.0918
- N samples: 106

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
- Correlation: 0.024 
- Linear fit: y = 0.157x + 1.0
- P-value: 0.8099
- N samples: 106

------------------------------------------------------------
### Correlations with: 1c_prompt_contradiction
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.241 *
- Linear fit: y = -0.054x + 2.3
- P-value: 0.0129
- N samples: 106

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
- Correlation: -0.107 
- Linear fit: y = -0.430x + 0.8
- P-value: 0.2745
- N samples: 106

**Is Open Source:**
- Correlation: 0.067 
- Linear fit: y = 0.201x + 0.4
- P-value: 0.4930
- N samples: 106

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
- Linear fit: y = 0.270x + 1.0
- P-value: 0.5371
- N samples: 106

**Benchmark Score:**
- Correlation: 0.046 
- Linear fit: y = 0.011x + 0.8
- P-value: 0.6409
- N samples: 106

**Is Open Source:**
- Correlation: 0.033 
- Linear fit: y = 0.109x + 1.2
- P-value: 0.7380
- N samples: 106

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
- P-value: 0.3693
- N samples: 106

**Is Open Source:**
- Correlation: -0.084 
- Linear fit: y = -0.885x + 5.3
- P-value: 0.3924
- N samples: 106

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
- Correlation: -0.005 
- Linear fit: y = -0.065x + 4.9
- P-value: 0.9630
- N samples: 106

------------------------------------------------------------
### Correlations with: 2c_false_citation
------------------------------------------------------------

**Model Size (B):**
- Correlation: 0.249 
- Linear fit: y = 0.000x + 0.3
- P-value: 0.0617
- N samples: 57

**Is Open Source:**
- Correlation: -0.239 *
- Linear fit: y = -0.346x + 0.6
- P-value: 0.0136
- N samples: 106

**Benchmark Score:**
- Correlation: 0.228 *
- Linear fit: y = 0.025x + -0.4
- P-value: 0.0187
- N samples: 106

**Is Reasoning Model:**
- Correlation: 0.163 
- Linear fit: y = 0.318x + 0.2
- P-value: 0.0946
- N samples: 106

**Days Since 2024-01-01:**
- Correlation: 0.131 
- Linear fit: y = 0.001x + -0.2
- P-value: 0.3322
- N samples: 57

------------------------------------------------------------
### Correlations with: 3a_unsupported_leap
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.226 *
- Linear fit: y = -0.244x + 22.6
- P-value: 0.0199
- N samples: 106

**Days Since 2024-01-01:**
- Correlation: -0.176 
- Linear fit: y = -0.011x + 25.5
- P-value: 0.1905
- N samples: 57

**Is Open Source:**
- Correlation: -0.155 
- Linear fit: y = -2.242x + 15.1
- P-value: 0.1120
- N samples: 106

**Is Reasoning Model:**
- Correlation: -0.075 
- Linear fit: y = -1.468x + 15.4
- P-value: 0.4420
- N samples: 106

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
- Linear fit: y = -0.895x + 4.3
- P-value: 0.0473
- N samples: 106

**Is Reasoning Model:**
- Correlation: -0.151 
- Linear fit: y = -0.942x + 4.7
- P-value: 0.1226
- N samples: 106

**Benchmark Score:**
- Correlation: -0.128 
- Linear fit: y = -0.044x + 5.4
- P-value: 0.1923
- N samples: 106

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
- P-value: 0.0982
- N samples: 106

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
- Linear fit: y = 0.022x + -0.0
- P-value: 0.5371
- N samples: 106

**Benchmark Score:**
- Correlation: -0.025 
- Linear fit: y = -0.001x + 0.0
- P-value: 0.8012
- N samples: 106

------------------------------------------------------------
### Correlations with: 4a_syntax_error
------------------------------------------------------------

**Is Reasoning Model:**
- Correlation: 0.099 
- Linear fit: y = 0.478x + 0.1
- P-value: 0.3140
- N samples: 106

**Is Open Source:**
- Correlation: -0.079 
- Linear fit: y = -0.284x + 0.6
- P-value: 0.4210
- N samples: 106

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
- P-value: 0.7920
- N samples: 106

------------------------------------------------------------
### Correlations with: 4b_model_semantics_breach
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.155 
- Linear fit: y = -0.650x + 1.7
- P-value: 0.1119
- N samples: 106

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
- Correlation: 0.046 
- Linear fit: y = 0.262x + 1.2
- P-value: 0.6364
- N samples: 106

**Benchmark Score:**
- Correlation: 0.014 
- Linear fit: y = 0.004x + 1.2
- P-value: 0.8840
- N samples: 106

------------------------------------------------------------
### Correlations with: 4c_visual_descr_mismatch
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.102 
- Linear fit: y = -0.005x + 0.2
- P-value: 0.2997
- N samples: 106

**Is Reasoning Model:**
- Correlation: -0.072 
- Linear fit: y = -0.061x + 0.1
- P-value: 0.4662
- N samples: 106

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
- Correlation: -0.059 
- Linear fit: y = -0.038x + 0.1
- P-value: 0.5492
- N samples: 106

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
- Correlation: 0.403 ***
- Linear fit: y = 0.593x + 5.3

**Category 1: Input Misalignment**
  vs **Category 3: Logical Errors:**
- Correlation: 0.462 ***
- Linear fit: y = 0.997x + 16.1

**Category 1: Input Misalignment**
  vs **Category 4: Technical Errors:**
- Correlation: 0.412 ***
- Linear fit: y = 0.331x + 1.3

**Category 2: Factual Errors**
  vs **Category 3: Logical Errors:**
- Correlation: 0.484 ***
- Linear fit: y = 0.708x + 13.5

**Category 2: Factual Errors**
  vs **Category 4: Technical Errors:**
- Correlation: 0.596 ***
- Linear fit: y = 0.325x + -0.1

**Category 3: Logical Errors**
  vs **Category 4: Technical Errors:**
- Correlation: 0.561 ***
- Linear fit: y = 0.209x + -1.8

### TOP 20 STRONGEST INTER-HALLUCINATION CORRELATIONS
----------------------------------------

**Category 3: Logical Errors vs 3a: Unsupported Leap:**
  r = 0.969 ***, y = 0.826x + -0.8

**Category 2: Factual Errors vs 2b: Spurious Numeric:**
  r = 0.955 ***, y = 0.869x + -0.8

**Category 1: Input Misalignment vs 1b: Context Omission:**
  r = 0.844 ***, y = 0.531x + 0.0

**Category 4: Technical Errors vs 4b: Model Semantics Breach:**
  r = 0.823 ***, y = 0.545x + 0.3

**Category 4: Technical Errors vs 4a: Syntax Error:**
  r = 0.725 ***, y = 0.413x + -0.3

**Category 1: Input Misalignment vs 1a: Instruction Override:**
  r = 0.719 ***, y = 0.215x + 0.0

**Category 1: Input Misalignment vs 1c: Prompt Contradiction:**
  r = 0.671 ***, y = 0.255x + -0.1

**Category 3: Logical Errors vs 3b: Self Contradiction:**
  r = 0.628 ***, y = 0.172x + 0.8

**Category 2: Factual Errors vs 4b: Model Semantics Breach:**
  r = 0.605 ***, y = 0.219x + -0.0

**Category 2: Factual Errors vs Category 4: Technical Errors:**
  r = 0.596 ***, y = 0.325x + -0.1

**Category 3: Logical Errors vs 4b: Model Semantics Breach:**
  r = 0.593 ***, y = 0.146x + -1.3

**Category 4: Technical Errors vs 2b: Spurious Numeric:**
  r = 0.581 ***, y = 0.970x + 3.0

**2b: Spurious Numeric vs 4b: Model Semantics Breach:**
  r = 0.580 ***, y = 0.230x + 0.3

**3a: Unsupported Leap vs 4b: Model Semantics Breach:**
  r = 0.575 ***, y = 0.167x + -1.0

**Category 3: Logical Errors vs Category 4: Technical Errors:**
  r = 0.561 ***, y = 0.209x + -1.8

**Category 2: Factual Errors vs 4c: Visual Descr Mismatch:**
  r = 0.560 ***, y = 0.031x + -0.1

**Category 4: Technical Errors vs 3a: Unsupported Leap:**
  r = 0.527 ***, y = 1.207x + 11.8

**2b: Spurious Numeric vs 4c: Visual Descr Mismatch:**
  r = 0.527 ***, y = 0.032x + -0.1

**Category 2: Factual Errors vs Category 3: Logical Errors:**
  r = 0.484 ***, y = 0.708x + 13.5

**1b: Context Omission vs 3a: Unsupported Leap:**
  r = 0.476 ***, y = 1.393x + 12.6

### NOTABLE NEGATIVE CORRELATIONS (Trade-offs)
----------------------------------------

No significant negative correlations found between hallucination types.

================================================================================
## END OF ANALYSIS
================================================================================
