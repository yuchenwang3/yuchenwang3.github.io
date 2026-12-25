# CUAnything: Turning Programmatic Workflows into Computer-Use Environments

**Yuchen Wang**, Xiaoying Xing, Tianyu Liu, Kunyu Shi · Alibaba Group

[arXiv:2612.02927](https://arxiv.org/abs/2612.02927) · [Project and interactive results](https://yuchenwang3.github.io/projects/cuanything/) · [PDF](https://arxiv.org/pdf/2612.02927v1) · [BibTeX](citation.bib)

What changes when an agent has to complete an API workflow by looking at a screen, clicking, and typing? CUAnything builds a graphical interface over the original task and keeps its grader. Here are the aggregate results from [Tables 2 and 3 of the December 2026 preprint](https://arxiv.org/pdf/2612.02927v1#page=6).

## How often did the GUI agents finish?

| Agent | AutomationBench full | AutomationBench partial | OfficeQA exact |
| :--- | ---: | ---: | ---: |
| Gemini 4 Argon | 65.50% | 91.08% | 78.05% |
| GPT-6.1 Sol | 55.83% | 83.23% | 73.58% |
| GPT-6 Astra | 54.83% | 83.74% | 73.17% |
| Kimi K3 | 40.67% | 59.56% | 66.67% |
| Qwen3.8 Max | 35.50% | 59.77% | 58.54% |
| DeepSeek V4.1 Flash | 9.17% | 29.62% | 60.16% |

On 600 AutomationBench workflows, **full** means every required check passed. **Partial** averages the fraction of checks passed per workflow. **Exact** measures answer accuracy on 246 OfficeQA questions. Each row uses the agent configuration in Table S1.

[Download GUI scores (CSV)](https://yuchenwang3.github.io/projects/cuanything/results.csv)

## How much did the interface matter for DeepSeek V4.1 Flash?

| Same 600 workflows | GUI success | GUI incomplete | Total |
| :--- | ---: | ---: | ---: |
| API success | 47 | 290 | 337 |
| API incomplete | 8 | 255 | 263 |
| **Total** | **55** | **545** | **600** |

The two runs shared the tasks, starting states and graders. The API agent had 50 model turns. The GUI agent had 400 steps and reached that limit on 432 workflows, including 222 of the 290 that only the API agent solved. The available services and agent loops also differed.

[Download paired counts (CSV)](https://yuchenwang3.github.io/projects/cuanything/paired.csv) · [Methods and source tables](https://arxiv.org/pdf/2612.02927v1#page=6)
