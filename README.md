# Offline workplace safety assistance on an 8 GB edge device

Companion repository for the manuscript

"Feasibility of offline workplace safety assistance with vision language models and document retrieval on an 8 GB edge device"

Cao-Phuc Ha, Vu Minh Anh Nguyen, Trung Nguyen Quoc, Huy Nguyen Xuan, Vinh Truong Hoang

Manuscript submitted to Results in Engineering (Elsevier). Cao-Phuc Ha and Vu Minh Anh Nguyen contributed equally.

This repository gives an overview of the study: the system architecture, the reported results in machine-readable
form, a setup guide and citation details. It does not contain the source code or the raw evaluation records (see
[Availability of further material](#availability-of-further-material)).

## Overview

Workplace safety assistance needs to relate camera images to written procedures, but cloud multimodal services send
site imagery off the premises. The study examines whether a complete assistant can run fully offline on an NVIDIA
Jetson Orin Nano with 8 GB of unified memory. The assistant combines a compact vision language model (VLM), dense
retrieval over 188 local safety passages and a small language model (LLM). Retrieval, visual classification, decision
rules, generated answers, latency and power are evaluated separately, on fixed samples and against constant predictors.

The main findings are:

- The complete workflow ran on the device without network access.
- Moondream 1.8B and Qwen2.5-VL 3B both reached 53.3% accuracy on a balanced set of 30 images, but failed in opposite
  directions (recall for unsafe scenes 13.3% and 100%, specificity 93.3% and 6.7%).
- A high recall decision rule labelled every test video unsafe, so its results equal those of a constant predictor.
- Retrieval raised the share of answers that name a regulation or standard from 60% to 65% on 20 scenes, while the
  verdict accuracy fell from 50% to 45%.
- Disabling the graphical desktop reduced the mean end-to-end latency from 26.4 s to 7.99 s.

The system is therefore feasible as a decision support tool with human review, but its visual decisions are not yet
reliable enough for autonomous use.

## System architecture

![System architecture](figures/Figure_1.png)

A frame from a camera or video is resized to 384 by 384 pixels, and the VLM writes a description of the scene. The
description and the operator question form the query for retrieval from the local knowledge base (all-MiniLM-L6-v2
encoder on the CPU and an exact FAISS index). The LLM receives the description, the question and the retrieved passages,
and writes an assessment that ends with a safe or unsafe verdict (output A). The VLM can also be asked directly for a
label, which one of two decision configurations can combine (output B). Models are served by Ollama and loaded one at a
time.

## Results

All values below are those reported in the manuscript. The same numbers are provided as CSV files in
[`results/`](results).

### Retrieval

![Retrieval against knowledge base size](figures/Figure_2.png)

Retrieval was measured without manual relevance judgements: the measures count passages whose cosine similarity to the
query is at least 0.3. For 50 queries over 188 passages, the highest ranked passage passed this threshold for every
query, 4.9 of the top five passages passed it on average, and retrieval took 45.3 ms per query including query
encoding. The figure shows a separate run with 10 queries in which the knowledge base grew from 10 to 188 passages.

### Visual classification

![Confusion matrices](figures/Figure_3.png)

| Manifest | Model | Accuracy (%) | Balanced accuracy (%) | Recall (%) | Specificity (%) | Time per image (s) |
|---|---|---|---|---|---|---|
| 30 images (15/15) | Moondream 1.8B | 53.3 | 53.3 | 13.3 | 93.3 | 1.31 |
| 30 images (15/15) | Qwen2.5-VL 3B | 53.3 | 53.3 | 100.0 | 6.7 | 56.16 |
| 24 images (12/12), headless | Moondream 1.8B | 54.2 | 54.2 | 16.7 | 91.7 | 1.40 |
| 24 images (12/12), headless | Qwen2.5-VL 3B | 54.2 | 54.2 | 100.0 | 8.3 | 56.11 |
| 100 images (65/35) | Moondream 1.8B | 48.0 | 53.4 | 35.4 | 71.4 | - |

### Decision configurations

![Recall, specificity and balanced accuracy](figures/Figure_4.png)

Each row joins recall and specificity, and the midpoint is the balanced accuracy. The safety first configuration (three
frames, unsafe if any frame is unsafe) labelled all 30 videos unsafe and matches the constant unsafe predictor. The
balanced configuration (three prompts, majority vote) reached 63.3% balanced accuracy on 30 images, with a 95% Wilson
interval of 45.5% to 78.1%.

### Effect of retrieval on the generated answers (20 scenes)

| Variant | Accuracy (%) | F1 | Answers citing a standard (%) | Words per answer | Latency (s) |
|---|---|---|---|---|---|
| VLM only | 50.0 | 0.375 | 5 | 102 | 15.4 |
| VLM and LLM | 50.0 | 0.444 | 60 | 167 | 22.5 |
| VLM, retrieval and LLM | 45.0 | 0.353 | 65 | 177 | 30.9 |

### Latency

![End-to-end latency](figures/Figure_5.png)

In the graphical configuration the mean end-to-end latency was 26.4 s over 15 queries. In the headless configuration it
was 7.99 s over 9 of 10 runs on one image. Memory placement, rather than the choice of model, produced most of the
reduction during development.

## Repository contents

| Path | Content |
|---|---|
| `figures/` | Figures 1 to 5 of the manuscript (PNG at 600 dpi and vector PDF) |
| `results/` | Reported results as CSV files |
| `docs/GUIDE.md` | Hardware and software setup and a description of the evaluation protocols |
| `CITATION.cff` | Citation metadata |

## Setup guide

[`docs/GUIDE.md`](docs/GUIDE.md) describes the hardware, the software stack, the models, the knowledge base and the
evaluation protocols at the level needed to set up a comparable system.

## Data

The study uses two public datasets, which are not redistributed here:

- O. Önal, E. Dandıl, Video dataset for the detection of safe and unsafe behaviours in workplaces, Data in Brief 56
  (2024) 110791, https://doi.org/10.1016/j.dib.2024.110791. Data: https://doi.org/10.17632/xjmtb22pff.1.
- R. Abdullah, Y. S. Rawat, S. Vyas, iSafetyBench: A video-language benchmark for safety in industrial environment,
  ICCV Workshops 2025, pp. 1444-1453, https://doi.org/10.1109/ICCVW69036.2025.00154. Data:
  https://huggingface.co/datasets/raiyaanabdullah/isafety-bench (CC BY-NC-SA 4.0).

## Availability of further material

The source code, evaluation manifests, model outputs, timing logs and knowledge base passages are not included in this
repository. They are available to the editors and reviewers on request during the review process, and to other
researchers on reasonable request to the contact below.

## Citation

If you refer to this work, please cite the manuscript:

```
C.-P. Ha, V. M. A. Nguyen, T. Nguyen Quoc, H. Nguyen Xuan, V. Truong Hoang, Feasibility of offline workplace safety
assistance with vision language models and document retrieval on an 8 GB edge device, manuscript submitted to
Results in Engineering, 2026.
```

Citation metadata is also provided in [`CITATION.cff`](CITATION.cff). This entry will be updated with the journal
reference if the article is published.

## Contact

Cao-Phuc Ha, Department of Artificial Intelligence, FPT University, Ho Chi Minh City, Vietnam

Email: caophucai@gmail.com
