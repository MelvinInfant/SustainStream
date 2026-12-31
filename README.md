# SustainStream

**Resource-Aware Multi-LLM Reasoning for Event Streams with Decision Guarantees**

This project studies how to reduce LLM inference cost by letting a low-cost *proxy* model handle most samples and escalating the rest to a stronger *oracle*, while still meeting a quality target.

## Repository structure

```
SustainStream/
├── Data/                  Experiment results and LLM predictions
│   └── LLM Labeling/      Proxy labelling and confidence extraction
├── Dummy working models/  Interactive HTML simulators
├── PPT/                   Project meeting slides
├── Reference Papers/      PDFs of the cited papers
├── TRFE/                  Total Room For Error experiments
└── README.md
```

## TRFE/
| File | Contents |
|---|---|
| `Experiment_TRFE.xlsx` | TRFE bucket results (midpoint and BARGAIN classification thresholds) and equal-frequency bucketing |
| `Different_error_distribution_test.xlsx` | Tests under different error distributions (linear, U-shaped, inverted-U, sine) |
| `imdb_reviews_sample5k.csv` | IMDb review sample (text and true label) |

## Data/

### Two-threshold, SUPG-IT and BARGAIN experiments
| File | Contents |
|---|---|
| `sample_size_experiment.csv`, `sample_size_experiment (1).csv` | Effect of sample size on the low and high thresholds (the second has repeated runs) |
| `pooled_sampling_experiment.csv` | Thresholds as samples are pooled incrementally |
| `direct_vs_incremental_summary.csv` | Direct versus incremental sampling |
| `25VS50k_experiment.csv` | Threshold runs across sample sizes on 50,000 rows |
| `supg_vs_supgit.csv` | SUPG versus SUPG-IT |
| `recall_two_threshold_results.csv`, `bargain_recall_results.csv` | Repeated runs of the two thresholds, with final precision and recall |

### Precision behaviour and cascade simulations
| File | Contents |
|---|---|
| `master_precision.csv`, `proxy_oracle_precision_full.csv` | Precision as errors accumulate, across sample sizes |
| `tp_effect.csv`, `tp_dip.csv`, `tp_dip.xlsx` | Effect of the true-positive count on precision drop |
| `cascade_threshold_sweep.csv`, `full_sweep_cascade.csv` | Small → medium → max model cascade sweeps |
| `variable_target.csv` | Cascade behaviour under varying targets |

### Samples and predictions
| File | Contents |
|---|---|
| `imdb_sample.csv` | IMDb reviews with true labels |
| `preds_google_gemma_4_E2B_it.csv` | Gemma predictions with confidence scores |

## Data/LLM Labeling/
Models: Llama 3.2 3B, Gemma 4 E2B, Qwen 2.5 7B and Mistral 7B v0.3 (not every model is run on every dataset).

| Location | Contents |
|---|---|
| `BoolQ/` | Predictions on BoolQ |
| `imdb dataset/` | IMDb sample and predictions |
| `Steam Reviews/temperature test/` | Effect of temperature and labelling variants |
| `Steam Reviews/top-k test/` | Effect of the top-k window on confidence extraction |
| `Steam Reviews/LLM_Labeling_Temp_Check.xlsx` | Summary of the temperature tests |
| `Working Labeling/` | True/False logit summaries (BoolQ, IMDb, Steam Reviews, Titanic) and raw logit dumps (`.json`) |
| `LLM_Labeling_Comparison.xlsx` | Confidence-bucket comparison across models |

## Dummy working models/
Open these HTML files in a web browser.

| File | Contents |
|---|---|
| `supg_it_explorer.html` | SUPG-IT two-threshold explorer |
| `supg_it_explorer_sampling.html` | SUPG-IT explorer with importance sampling |
| `cascade_explorer.html` | Three-model cascade threshold explorer |
| `cascade_explorer_old.html` | Earlier version of the cascade explorer |

## PPT/
`SustainStream_07092026.pptx`: slides from the project meetings (literature survey, experiments and the TRFE method).

## Reference Papers/
Papers cited in this work, stored in `Reference Papers/Research Papers/`.

### Routing
- [Dynamic Model Routing and Cascading (survey)](Reference%20Papers/Research%20Papers/Dynamic%20Model%20Routing%20and%20Cascading%20for.pdf)
- [EmbedLLM](Reference%20Papers/Research%20Papers/EMBEDLLM%20LEARNING%20COMPACT%20REPRESENTATIONS%20OF%20LARGE%20LANGUAGE%20MODELS.pdf)
- [ICL-Router](Reference%20Papers/Research%20Papers/ICL-Router%20In-Context%20Learned%20Model%20Representations%20for%20LLM%20Routing.pdf)
- [RouteLLM](Reference%20Papers/Research%20Papers/ROUTELLM%20LEARNING%20TO%20ROUTE%20LLMS%20WITH.pdf)
- [Routing to the Expert (Zooter)](Reference%20Papers/Research%20Papers/Routing%20to%20the%20Expert%20Efficient%20Reward-guided%20Ensemble%20of%20Large.pdf)
- [Router-R1](Reference%20Papers/Research%20Papers/Router-R1%20Teaching%20LLMs%20Multi-Round%20Routing%20and.pdf)
- [Route-and-Reason (R2-Reasoner)](Reference%20Papers/Research%20Papers/ROUTE-AND-REASON%20SCALING%20LARGE%20LANGUAGE.pdf)
- [Models Under SCOPE](Reference%20Papers/Research%20Papers/Models%20Under%20SCOPE%20Scalable%20and%20Controllable%20Routing%20via%20Pre-hoc%20Reasoning.pdf)
- [MetaLLM](Reference%20Papers/Research%20Papers/MetaLLM%20A%20High-performant%20and%20Cost-efficient%20Dynamic.pdf)
- [GreenServ](Reference%20Papers/Research%20Papers/GreenServ%20Energy-Efficient%20Context-Aware%20Dynamic%20Routing%20for.pdf)
- [CP-Router](Reference%20Papers/Research%20Papers/CP-Router%20An%20Uncertainty-Aware%20Router%20Between%20LLM%20and%20LRM.pdf)

### Cascading and decision guarantees
- [FrugalGPT](Reference%20Papers/Research%20Papers/FrugalGPT%20How%20to%20Use%20Large%20Language%20Models.pdf)
- [A Unified Approach to Routing and Cascading](Reference%20Papers/Research%20Papers/A%20Unified%20Approach%20to%20Routing%20and%20Cascading%20for%20LLMs.pdf)
- [BARGAIN: Cut Costs, Not Accuracy](Reference%20Papers/Research%20Papers/Cut%20Costs%2C%20Not%20Accuracy.pdf)
- [SUPG: Approximate Selection with Guarantees using Proxies](Reference%20Papers/Research%20Papers/Approximate%20Selection%20with%20Guarantees%20using%20Proxies.pdf)
- [SUPG-IT: Streaming Model Cascades for Semantic SQL](Reference%20Papers/Research%20Papers/Streaming%20Model%20Cascades%20for%20Semantic%20SQL.pdf)

### Benchmarks and datasets
- [RouterBench](Reference%20Papers/Research%20Papers/ROUTERBENCH%20A%20Benchmark%20for%20Multi-LLM%20Routing%20System.pdf)
- [RouterEval](Reference%20Papers/Research%20Papers/RouterEval%20A%20Comprehensive%20Benchmark%20for%20Routing%20LLMs.pdf)
- [MMLU](Reference%20Papers/Research%20Papers/MEASURING%20MASSIVE%20MULTITASK.pdf)
- [GSM8K: Training Verifiers to Solve Math Word Problems](Reference%20Papers/Research%20Papers/Training%20Verifiers%20to%20Solve%20Math%20Word%20Problems.pdf)
- [ARC-AGI-3](Reference%20Papers/Research%20Papers/ARC-AGI-3%20A%20New%20Challenge%20for%20Frontier%20Agentic%20Intelligence.pdf)

### Background
- [Attention Is All You Need](Reference%20Papers/Research%20Papers/Attention%20Is%20All%20You%20Need.pdf)
- [Energy Considerations of LLM Inference](Reference%20Papers/Research%20Papers/Energy%20Considerations%20of%20Large%20Language%20Model%20Inference%20and%20Efficiency.pdf)

## Authors
Dr. Vinu E V, Dr. Amir Ahmed, Melvin Infant A
