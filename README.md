# SciDet-Bench: Benchmarking AI-Generated Text Detection in Academic Writing

[![Hugging Face dataset](https://img.shields.io/badge/Hugging%20Face-Dataset-FFD21E?logo=huggingface&logoColor=FFD21E)](https://huggingface.co/datasets/SpeedAI-Lab/SciDet-Bench) [![ModelScope dataset](https://img.shields.io/badge/ModelScope-Dataset-3370FF)](https://www.modelscope.cn/datasets/SpeedAI-Lab/SciDet-Bench) [![arXiv:2612.35160](https://img.shields.io/badge/arXiv-2612.35160-B31B1B?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.35160) [![GitHub repository](https://img.shields.io/badge/GitHub-Repository-181717?logo=github&logoColor=white)](https://github.com/SpeedAI-Lab/SciDet-Bench)

## Overview

**SciDet-Bench** evaluates how reliably detectors identify AI-generated academic writing across four writing tasks and after automated humanization. Eight generators work from the same set of human paragraphs. Six humanizers independently rewrite the resulting AI passages, allowing direct comparisons on shared inputs.

![SciDet-Bench overview](imgs/overview.png)

## Dataset

| Subset | Passages | Description |
| --- | ---: | --- |
| `human` | 1,000 | English paragraphs from 292 pre-2021 arXiv papers across eight disciplines |
| `ai` | 31,997 | Direct Rewrite, Notes, Continuation and Topic generations |
| `ai-attack` | 189,428 | Single-round rewrites of AI generations |

The three configurations contain 222,425 passages in total. Each has one test split.

### Hugging Face

Install `datasets` and load the three subsets by name.

```python
from datasets import load_dataset

for subset in ("human", "ai", "ai-attack"):
    data = load_dataset("SpeedAI-Lab/SciDet-Bench", subset, split="test")
    print(subset, len(data), data.column_names)
```

### ModelScope

Install `modelscope` and `datasets`. Download the dataset from ModelScope, then load each subset from the local snapshot.

```python
from modelscope import snapshot_download
from datasets import load_dataset

source = snapshot_download("SpeedAI-Lab/SciDet-Bench", repo_type="dataset")
for subset in ("human", "ai", "ai-attack"):
    data = load_dataset(source, subset, split="test")
    print(subset, len(data), data.column_names)
```

### Labels and pairing

Human passages have label 0. AI generations and their rewrites have label 1. Use only `text` for detection. Follow `ai_id` from a rewrite to its AI generation, then `human_id` from that generation to the human paragraph.

## Main results

Only three of 27 detectors exceed 50% overall recall at a 5% false-positive budget. RepreGuard has the highest joint recall, detecting all six rewrites for 22.1% of the shared generations.

| Detector | All generations | Common originals | All six rewrites |
| --- | ---: | ---: | ---: |
| LLM-DetectAIve | **72.5** | **73.7** | 5.0 |
| Desklib Academic | 64.0 | 63.9 | 20.8 |
| Desklib General | 50.1 | 50.7 | 7.3 |
| DeBERTa-ConPara | 45.6 | 47.3 | 6.9 |
| RepreGuard | 41.6 | 42.2 | **22.1** |

Recall (%). **All generations** covers all 31,997 AI generations. **Common originals** and **All six rewrites** use the same 29,651 generations with valid outputs from every humanizer.

<details>
<summary>All 27 detectors by writing task</summary>

**Base** denotes recall on the common originals. **All six** denotes joint recall.

**Training-based**

| Detector | Notes | Direct | Continuation | Topic | Overall | Base | All six |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| LLM-DetectAIve | 73.7 | 69.8 | 65.9 | 80.5 | 72.5 | 73.7 | 5.0 |
| Desklib Academic | 35.3 | 36.7 | 93.9 | 90.0 | 64.0 | 63.9 | 20.8 |
| Desklib General | 25.4 | 32.5 | 78.1 | 64.5 | 50.1 | 50.7 | 7.3 |
| DeBERTa-ConPara | 37.6 | 32.3 | 60.1 | 52.4 | 45.6 | 47.3 | 6.9 |
| RepreGuard | 20.2 | 17.4 | 67.6 | 61.1 | 41.6 | 42.2 | 22.1 |
| T5Sentinel | 29.4 | 22.5 | 31.2 | 42.5 | 31.4 | 32.6 | 0.4 |
| MAGE Longformer | 11.4 | 15.8 | 36.0 | 27.6 | 22.7 | 23.2 | 1.0 |
| RADAR | 4.0 | 4.6 | 29.2 | 18.4 | 14.0 | 14.6 | 6.8 |
| PAWN++ | 1.6 | 3.1 | 23.4 | 17.7 | 11.4 | 12.0 | 0.1 |
| MPU | 4.8 | 6.2 | 18.8 | 14.1 | 11.0 | 11.5 | 0.1 |
| BiScope | 2.6 | 4.5 | 9.4 | 10.4 | 6.7 | 7.0 | 0.1 |
| MoSEs (LR) | 1.6 | 2.4 | 6.1 | 6.2 | 4.1 | 4.3 | 0.0 |
| HC3 RoBERTa | 1.4 | 2.4 | 7.0 | 4.4 | 3.8 | 4.0 | 0.0 |
| OpenAI RoBERTa | 1.2 | 1.5 | 5.0 | 2.3 | 2.5 | 2.6 | 0.0 |
| LLMDet | 2.5 | 2.8 | 0.6 | 0.5 | 1.6 | 1.6 | 0.0 |

**Training-free**

| Detector | Notes | Direct | Continuation | Topic | Overall | Base | All six |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| GECScore | 19.5 | 17.6 | 57.6 | 66.5 | 40.3 | 39.3 | 1.3 |
| Revise-Detect | 30.6 | 25.0 | 32.5 | 50.5 | 34.6 | 35.0 | 0.3 |
| Entropy | 7.8 | 5.6 | 35.2 | 21.1 | 17.4 | 16.6 | 5.0 |
| Binoculars | 2.6 | 4.2 | 20.6 | 17.8 | 11.3 | 11.9 | 0.0 |
| Fast-DetectGPT | 2.4 | 3.8 | 21.2 | 17.6 | 11.2 | 11.8 | 0.0 |
| Lastde++ | 1.3 | 2.7 | 20.6 | 16.4 | 10.3 | 10.6 | 0.0 |
| ZipPy | 2.9 | 2.7 | 7.3 | 7.6 | 5.1 | 5.0 | 0.1 |
| Rank | 1.6 | 3.6 | 1.5 | 1.4 | 2.0 | 2.0 | 0.1 |
| DetectLLM-LRR | 1.5 | 3.1 | 0.7 | 0.7 | 1.5 | 1.5 | 0.2 |
| Log-Likelihood | 1.8 | 3.7 | 0.2 | 0.1 | 1.5 | 1.3 | 0.2 |
| Log-Rank | 1.6 | 3.4 | 0.3 | 0.2 | 1.4 | 1.3 | 0.2 |
| PHD | 1.7 | 2.1 | 0.0 | 0.0 | 1.0 | 1.0 | 0.1 |

</details>

## Citation

```bibtex
@misc{cai2026scidetbench,
  title = {{SciDet-Bench}: Benchmarking {AI}-Generated Text Detection in Academic Writing},
  author = {Cai, Zhixin and Feng, Zhangchi and Luo, Yangyifei and Zheng, Yaowei and Gao, Shiqi and Rong, Wenge and Li, Jianxin and Zhang, Richong},
  year = {2026},
  eprint = {2612.35160},
  archivePrefix = {arXiv},
  primaryClass = {cs.CL},
  url = {https://arxiv.org/abs/2612.35160}
}
```
