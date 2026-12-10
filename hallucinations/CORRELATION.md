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
- Correlation: -0.288 **
- Linear fit: y = -0.171x + 8.0
- P-value: 0.0030
- N samples: 104

**Model Size (B):**
- Correlation: -0.203 
- Linear fit: y = -0.001x + 3.8
- P-value: 0.1292
- N samples: 57

**Is Open Source:**
- Correlation: 0.130 
- Linear fit: y = 1.021x + 1.6
- P-value: 0.1880
- N samples: 104

**Days Since 2024-01-01:**
- Correlation: -0.129 
- Linear fit: y = -0.005x + 7.3
- P-value: 0.3379
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.014 
- Linear fit: y = -0.140x + 2.2
- P-value: 0.8892
- N samples: 104

------------------------------------------------------------
### Correlations with: category2_factual_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.109 
- Linear fit: y = -1.256x + 7.2
- P-value: 0.2709
- N samples: 104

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
- Correlation: 0.057 
- Linear fit: y = 0.841x + 5.9
- P-value: 0.5686
- N samples: 104

**Benchmark Score:**
- Correlation: -0.025 
- Linear fit: y = -0.022x + 7.4
- P-value: 0.8026
- N samples: 104

------------------------------------------------------------
### Correlations with: category3_logical_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.216 *
- Linear fit: y = -3.586x + 20.0
- P-value: 0.0279
- N samples: 104

**Days Since 2024-01-01:**
- Correlation: -0.211 
- Linear fit: y = -0.015x + 33.6
- P-value: 0.1152
- N samples: 57

**Benchmark Score:**
- Correlation: -0.208 *
- Linear fit: y = -0.261x + 27.3
- P-value: 0.0344
- N samples: 104

**Is Reasoning Model:**
- Correlation: -0.056 
- Linear fit: y = -1.210x + 19.3
- P-value: 0.5695
- N samples: 104

**Model Size (B):**
- Correlation: -0.011 
- Linear fit: y = -0.000x + 20.6
- P-value: 0.9350
- N samples: 57

------------------------------------------------------------
### Correlations with: category4_technical_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.190 
- Linear fit: y = -1.196x + 2.6
- P-value: 0.0533
- N samples: 104

**Model Size (B):**
- Correlation: 0.109 
- Linear fit: y = 0.000x + 2.1
- P-value: 0.4215
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.106 
- Linear fit: y = 0.861x + 1.3
- P-value: 0.2842
- N samples: 104

**Days Since 2024-01-01:**
- Correlation: 0.063 
- Linear fit: y = 0.002x + 1.1
- P-value: 0.6402
- N samples: 57

**Benchmark Score:**
- Correlation: 0.028 
- Linear fit: y = 0.013x + 1.6
- P-value: 0.7797
- N samples: 104

================================================================================
## INDIVIDUAL HALLUCINATION TYPE CORRELATIONS
================================================================================

------------------------------------------------------------
### Correlations with: total_hallucinations
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.174 
- Linear fit: y = -0.445x + 44.6
- P-value: 0.0781
- N samples: 104

**Is Open Source:**
- Correlation: -0.147 
- Linear fit: y = -5.000x + 31.5
- P-value: 0.1354
- N samples: 104

**Days Since 2024-01-01:**
- Correlation: -0.139 
- Linear fit: y = -0.021x + 51.2
- P-value: 0.3022
- N samples: 57

**Model Size (B):**
- Correlation: -0.066 
- Linear fit: y = -0.001x + 34.3
- P-value: 0.6271
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.011 
- Linear fit: y = 0.493x + 28.8
- P-value: 0.9097
- N samples: 104

------------------------------------------------------------
### Correlations with: category1_input_misalignment
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.288 **
- Linear fit: y = -0.171x + 8.0
- P-value: 0.0030
- N samples: 104

**Model Size (B):**
- Correlation: -0.203 
- Linear fit: y = -0.001x + 3.8
- P-value: 0.1292
- N samples: 57

**Is Open Source:**
- Correlation: 0.130 
- Linear fit: y = 1.021x + 1.6
- P-value: 0.1880
- N samples: 104

**Days Since 2024-01-01:**
- Correlation: -0.129 
- Linear fit: y = -0.005x + 7.3
- P-value: 0.3379
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.014 
- Linear fit: y = -0.140x + 2.2
- P-value: 0.8892
- N samples: 104

------------------------------------------------------------
### Correlations with: category2_factual_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.109 
- Linear fit: y = -1.256x + 7.2
- P-value: 0.2709
- N samples: 104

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
- Correlation: 0.057 
- Linear fit: y = 0.841x + 5.9
- P-value: 0.5686
- N samples: 104

**Benchmark Score:**
- Correlation: -0.025 
- Linear fit: y = -0.022x + 7.4
- P-value: 0.8026
- N samples: 104

------------------------------------------------------------
### Correlations with: category3_logical_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.216 *
- Linear fit: y = -3.586x + 20.0
- P-value: 0.0279
- N samples: 104

**Days Since 2024-01-01:**
- Correlation: -0.211 
- Linear fit: y = -0.015x + 33.6
- P-value: 0.1152
- N samples: 57

**Benchmark Score:**
- Correlation: -0.208 *
- Linear fit: y = -0.261x + 27.3
- P-value: 0.0344
- N samples: 104

**Is Reasoning Model:**
- Correlation: -0.056 
- Linear fit: y = -1.210x + 19.3
- P-value: 0.5695
- N samples: 104

**Model Size (B):**
- Correlation: -0.011 
- Linear fit: y = -0.000x + 20.6
- P-value: 0.9350
- N samples: 57

------------------------------------------------------------
### Correlations with: category4_technical_errors
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.190 
- Linear fit: y = -1.196x + 2.6
- P-value: 0.0533
- N samples: 104

**Model Size (B):**
- Correlation: 0.109 
- Linear fit: y = 0.000x + 2.1
- P-value: 0.4215
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.106 
- Linear fit: y = 0.861x + 1.3
- P-value: 0.2842
- N samples: 104

**Days Since 2024-01-01:**
- Correlation: 0.063 
- Linear fit: y = 0.002x + 1.1
- P-value: 0.6402
- N samples: 57

**Benchmark Score:**
- Correlation: 0.028 
- Linear fit: y = 0.013x + 1.6
- P-value: 0.7797
- N samples: 104

------------------------------------------------------------
### Correlations with: 1a_instruction_override
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.213 *
- Linear fit: y = -0.038x + 1.8
- P-value: 0.0297
- N samples: 104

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
- Correlation: 0.105 
- Linear fit: y = 0.247x + 0.4
- P-value: 0.2868
- N samples: 104

**Is Reasoning Model:**
- Correlation: -0.044 
- Linear fit: y = -0.132x + 0.6
- P-value: 0.6601
- N samples: 104

------------------------------------------------------------
### Correlations with: 1b_context_omission
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.213 *
- Linear fit: y = -0.079x + 3.9
- P-value: 0.0299
- N samples: 104

**Is Open Source:**
- Correlation: 0.130 
- Linear fit: y = 0.643x + 0.9
- P-value: 0.1875
- N samples: 104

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
- Correlation: 0.050 
- Linear fit: y = 0.317x + 0.9
- P-value: 0.6157
- N samples: 104

------------------------------------------------------------
### Correlations with: 1c_prompt_contradiction
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.237 *
- Linear fit: y = -0.054x + 2.3
- P-value: 0.0153
- N samples: 104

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
- Correlation: -0.084 
- Linear fit: y = -0.325x + 0.7
- P-value: 0.3938
- N samples: 104

**Is Open Source:**
- Correlation: 0.044 
- Linear fit: y = 0.131x + 0.4
- P-value: 0.6581
- N samples: 104

------------------------------------------------------------
### Correlations with: 2a_concept_fabrication
------------------------------------------------------------

**Model Size (B):**
- Correlation: -0.094 
- Linear fit: y = -0.000x + 1.3
- P-value: 0.4845
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.069 
- Linear fit: y = 0.294x + 1.0
- P-value: 0.4855
- N samples: 104

**Benchmark Score:**
- Correlation: 0.055 
- Linear fit: y = 0.014x + 0.8
- P-value: 0.5780
- N samples: 104

**Is Open Source:**
- Correlation: -0.006 
- Linear fit: y = -0.021x + 1.2
- P-value: 0.9492
- N samples: 104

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
- Linear fit: y = -0.917x + 5.4
- P-value: 0.3781
- N samples: 104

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
- Correlation: -0.076 
- Linear fit: y = -0.061x + 7.0
- P-value: 0.4408
- N samples: 104

**Is Reasoning Model:**
- Correlation: 0.015 
- Linear fit: y = 0.199x + 4.8
- P-value: 0.8825
- N samples: 104

------------------------------------------------------------
### Correlations with: 2c_false_citation
------------------------------------------------------------

**Model Size (B):**
- Correlation: 0.249 
- Linear fit: y = 0.000x + 0.3
- P-value: 0.0617
- N samples: 57

**Benchmark Score:**
- Correlation: 0.232 *
- Linear fit: y = 0.025x + -0.4
- P-value: 0.0178
- N samples: 104

**Is Open Source:**
- Correlation: -0.221 *
- Linear fit: y = -0.318x + 0.6
- P-value: 0.0241
- N samples: 104

**Is Reasoning Model:**
- Correlation: 0.187 
- Linear fit: y = 0.348x + 0.2
- P-value: 0.0570
- N samples: 104

**Days Since 2024-01-01:**
- Correlation: 0.131 
- Linear fit: y = 0.001x + -0.2
- P-value: 0.3322
- N samples: 57

------------------------------------------------------------
### Correlations with: 3a_unsupported_leap
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.204 *
- Linear fit: y = -0.218x + 21.9
- P-value: 0.0380
- N samples: 104

**Is Open Source:**
- Correlation: -0.197 *
- Linear fit: y = -2.786x + 15.7
- P-value: 0.0451
- N samples: 104

**Days Since 2024-01-01:**
- Correlation: -0.176 
- Linear fit: y = -0.011x + 25.5
- P-value: 0.1905
- N samples: 57

**Is Reasoning Model:**
- Correlation: -0.035 
- Linear fit: y = -0.636x + 14.9
- P-value: 0.7255
- N samples: 104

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
- Correlation: -0.182 
- Linear fit: y = -0.842x + 4.3
- P-value: 0.0642
- N samples: 104

**Benchmark Score:**
- Correlation: -0.122 
- Linear fit: y = -0.043x + 5.4
- P-value: 0.2166
- N samples: 104

**Is Reasoning Model:**
- Correlation: -0.100 
- Linear fit: y = -0.598x + 4.4
- P-value: 0.3117
- N samples: 104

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
- Linear fit: y = 0.042x + 0.0
- P-value: 0.1254
- N samples: 104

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
- P-value: 0.5043
- N samples: 104

**Benchmark Score:**
- Correlation: -0.022 
- Linear fit: y = -0.000x + 0.0
- P-value: 0.8238
- N samples: 104

------------------------------------------------------------
### Correlations with: 4a_syntax_error
------------------------------------------------------------

**Is Reasoning Model:**
- Correlation: 0.112 
- Linear fit: y = 0.518x + 0.1
- P-value: 0.2587
- N samples: 104

**Is Open Source:**
- Correlation: -0.101 
- Linear fit: y = -0.363x + 0.7
- P-value: 0.3076
- N samples: 104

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
- Correlation: 0.032 
- Linear fit: y = 0.009x + 0.2
- P-value: 0.7436
- N samples: 104

------------------------------------------------------------
### Correlations with: 4b_model_semantics_breach
------------------------------------------------------------

**Is Open Source:**
- Correlation: -0.188 
- Linear fit: y = -0.786x + 1.8
- P-value: 0.0554
- N samples: 104

**Model Size (B):**
- Correlation: 0.116 
- Linear fit: y = 0.000x + 1.5
- P-value: 0.3908
- N samples: 57

**Is Reasoning Model:**
- Correlation: 0.072 
- Linear fit: y = 0.389x + 1.1
- P-value: 0.4659
- N samples: 104

**Days Since 2024-01-01:**
- Correlation: 0.068 
- Linear fit: y = 0.001x + 0.6
- P-value: 0.6164
- N samples: 57

**Benchmark Score:**
- Correlation: 0.029 
- Linear fit: y = 0.009x + 1.1
- P-value: 0.7702
- N samples: 104

------------------------------------------------------------
### Correlations with: 4c_visual_descr_mismatch
------------------------------------------------------------

**Benchmark Score:**
- Correlation: -0.098 
- Linear fit: y = -0.005x + 0.2
- P-value: 0.3200
- N samples: 104

**Is Open Source:**
- Correlation: -0.075 
- Linear fit: y = -0.048x + 0.1
- P-value: 0.4516
- N samples: 104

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
- Correlation: -0.056 
- Linear fit: y = -0.046x + 0.1
- P-value: 0.5696
- N samples: 104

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
- Correlation: 0.399 ***
- Linear fit: y = 0.586x + 5.4

**Category 1: Input Misalignment**
  vs **Category 3: Logical Errors:**
- Correlation: 0.459 ***
- Linear fit: y = 0.973x + 16.3

**Category 1: Input Misalignment**
  vs **Category 4: Technical Errors:**
- Correlation: 0.408 ***
- Linear fit: y = 0.327x + 1.3

**Category 2: Factual Errors**
  vs **Category 3: Logical Errors:**
- Correlation: 0.475 ***
- Linear fit: y = 0.685x + 13.8

**Category 2: Factual Errors**
  vs **Category 4: Technical Errors:**
- Correlation: 0.593 ***
- Linear fit: y = 0.324x + -0.1

**Category 3: Logical Errors**
  vs **Category 4: Technical Errors:**
- Correlation: 0.558 ***
- Linear fit: y = 0.211x + -1.9

### TOP 20 STRONGEST INTER-HALLUCINATION CORRELATIONS
----------------------------------------

**Category 3: Logical Errors vs 3a: Unsupported Leap:**
  r = 0.968 ***, y = 0.824x + -0.7

**Category 2: Factual Errors vs 2b: Spurious Numeric:**
  r = 0.955 ***, y = 0.870x + -0.8

**Category 1: Input Misalignment vs 1b: Context Omission:**
  r = 0.844 ***, y = 0.531x + 0.0

**Category 4: Technical Errors vs 4b: Model Semantics Breach:**
  r = 0.821 ***, y = 0.544x + 0.3

**Category 4: Technical Errors vs 4a: Syntax Error:**
  r = 0.725 ***, y = 0.414x + -0.3

**Category 1: Input Misalignment vs 1a: Instruction Override:**
  r = 0.718 ***, y = 0.215x + 0.0

**Category 1: Input Misalignment vs 1c: Prompt Contradiction:**
  r = 0.670 ***, y = 0.255x + -0.1

**Category 3: Logical Errors vs 3b: Self Contradiction:**
  r = 0.628 ***, y = 0.175x + 0.7

**Category 2: Factual Errors vs 4b: Model Semantics Breach:**
  r = 0.602 ***, y = 0.218x + -0.0

**Category 2: Factual Errors vs Category 4: Technical Errors:**
  r = 0.593 ***, y = 0.324x + -0.1

**Category 3: Logical Errors vs 4b: Model Semantics Breach:**
  r = 0.590 ***, y = 0.148x + -1.3

**Category 4: Technical Errors vs 2b: Spurious Numeric:**
  r = 0.578 ***, y = 0.964x + 3.0

**2b: Spurious Numeric vs 4b: Model Semantics Breach:**
  r = 0.577 ***, y = 0.229x + 0.3

**3a: Unsupported Leap vs 4b: Model Semantics Breach:**
  r = 0.572 ***, y = 0.168x + -1.0

**Category 2: Factual Errors vs 4c: Visual Descr Mismatch:**
  r = 0.560 ***, y = 0.031x + -0.1

**Category 3: Logical Errors vs Category 4: Technical Errors:**
  r = 0.558 ***, y = 0.211x + -1.9

**2b: Spurious Numeric vs 4c: Visual Descr Mismatch:**
  r = 0.527 ***, y = 0.032x + -0.1

**Category 4: Technical Errors vs 3a: Unsupported Leap:**
  r = 0.523 ***, y = 1.176x + 12.0

**Category 2: Factual Errors vs Category 3: Logical Errors:**
  r = 0.475 ***, y = 0.685x + 13.8

**1b: Context Omission vs 3a: Unsupported Leap:**
  r = 0.475 ***, y = 1.361x + 12.8

### NOTABLE NEGATIVE CORRELATIONS (Trade-offs)
----------------------------------------

No significant negative correlations found between hallucination types.

================================================================================
## END OF ANALYSIS
================================================================================
