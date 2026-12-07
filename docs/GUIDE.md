# Setup and evaluation guide

This guide describes the hardware, software and evaluation protocols used in the study, at the level needed to set up a
comparable system. Version numbers of the operating system image and of the libraries were not part of the reported
results and are therefore not fixed here.

## 1. Hardware

| Item | Setting in the study |
|---|---|
| Device | NVIDIA Jetson Orin Nano developer kit |
| Memory | 8 GB unified memory shared by CPU and GPU (about 7.44 GB addressable) |
| Power mode | 25 W |
| Network | Not required at run time once models and index are stored on the device |

With the graphical desktop and a code editor running, about 4.8 GB of memory was in use before any model was loaded.
This is the main constraint of the platform.

## 2. Software stack

- Linux for Tegra (JetPack) with CUDA support, as supplied for the Jetson Orin Nano.
- Python 3.10.
- [Ollama](https://ollama.com) as the local runtime for the vision language model (VLM) and the language model (LLM).
- `sentence-transformers` with `all-MiniLM-L6-v2` for query and passage embeddings, run on the CPU.
- `faiss-cpu` for an exact inner product index (`IndexFlatIP`) over normalised embeddings.
- `numpy`, `Pillow` and `opencv-python` for data handling and frame extraction.

## 3. Models

| Role | Model | Ollama tag | Approximate size |
|---|---|---|---|
| VLM | Moondream 1.8B | `moondream:1.8b` | 1.74 GB |
| VLM (headless only) | Qwen2.5-VL 3B | `qwen2.5vl:3b` | 3.2 GB |
| LLM | Qwen2.5-1.5B | `qwen2.5:1.5b` | 0.99 GB |
| Sentence encoder | all-MiniLM-L6-v2 (384 dimensions) | via sentence-transformers | small, CPU |

The models can be obtained with `ollama pull moondream:1.8b`, `ollama pull qwen2.5vl:3b` and
`ollama pull qwen2.5:1.5b`.

## 4. Memory configuration

The 8 GB pool is shared by the operating system, the desktop and all models, so the following settings matter more than
the choice of model:

1. Load one model at a time and release it after use. With Ollama this is done by setting the keep-alive time to zero
   (`OLLAMA_KEEP_ALIVE=0`), so that each model is unloaded after its request.
2. Keep the sentence encoder on the CPU, so that it does not compete with the VLM for GPU memory.
3. Run without the graphical desktop for the lowest latency. On Ubuntu-based images this is done with
   `sudo systemctl set-default multi-user.target` followed by a reboot, and reversed with
   `sudo systemctl set-default graphical.target`.

In the study, Qwen2.5-VL 3B could only be loaded without the desktop, and the mean end-to-end latency fell from 26.4 s
with the desktop to 7.99 s without it.

## 5. Knowledge base and retrieval

| Category | Passages |
|---|---|
| Incident and anomaly descriptions | 135 |
| Standard operating procedures | 27 |
| Summaries of occupational safety regulations (mainly 29 CFR Part 1910) | 11 |
| General safety reference texts | 10 |
| Response playbooks | 5 |
| Total | 188 |

Each passage has a title and a source category. Passages are embedded, normalised and stored in an exact inner product
index, so that the index returns cosine similarity. The retriever keeps passages with a similarity of at least 0.3 and
returns up to five passages by default (three in the retrieval effect experiment). The index occupies about 0.28 MB.

## 6. Processing pipeline

1. Take a frame from a camera or video and resize it to 384 by 384 pixels.
2. Ask the VLM for a description of the scene (and, for output B, for a direct safe or unsafe label).
3. Use the description and the operator question as the retrieval query.
4. Give the description, the question and the retrieved passages to the LLM, which writes an assessment ending with a
   safe or unsafe verdict (output A).

Decision configurations for output B:

- Safety first: label the first three frames of a video in sequence, passing a short summary of each answer to the
  next prompt, and mark the video unsafe if any frame is labelled unsafe.
- Balanced: label each image with three differently worded prompts and take the majority, with ties resolved as unsafe.

## 7. Evaluation protocols

| Protocol | Samples | Unsafe/safe | Source | Output |
|---|---|---|---|---|
| Retrieval quality | 50 queries of five types | - | knowledge base | retrieved passages |
| Knowledge base size | 10 queries, 10 to 188 passages | - | knowledge base | retrieved passages |
| Balanced manifest | 30 images | 15/15 | dataset 1 | direct label (B) |
| Headless manifest | 24 images | 12/12 | dataset 1 | direct label (B) |
| Extended run | 100 images | 65/35 | datasets 1 and 2 | direct label (B) |
| Safety first | 30 videos, three frames each | 23/7 | dataset 1 | combined label (B) |
| Balanced configuration | 30 images, three prompts each | 15/15 | dataset 1 | combined label (B) |
| Retrieval effect | 20 scenes | 10/10 | dataset 2 | verdict (A) |
| Latency, graphical | 15 scenes | - | dataset 2 | end-to-end timing |
| Latency, headless | 10 runs on one image | - | dataset 1 | end-to-end timing |
| Power | four workloads | - | - | power and energy |

Dataset 1 is the video dataset of safe and unsafe behaviours by Önal and Dandıl (2024); dataset 2 is iSafetyBench by
Abdullah, Rawat and Vyas (2025). Fine-grained classes were mapped to safe or unsafe by a fixed rule, and unsafe is the
positive class.

## 8. Metrics

- Classification: accuracy, balanced accuracy (mean of recall and specificity), precision, recall for the unsafe class,
  specificity for the safe class, F1 score and the confusion counts. Constant predictors computed from the class counts
  serve as reference points, and accuracies on small samples are reported with 95% Wilson score intervals. A verdict
  that cannot be parsed as safe or unsafe is counted as unsafe.
- Retrieval: similarity of the highest ranked passage, number of passages among the top five with a similarity of at
  least 0.3, share of the top passages above this threshold at cut-offs of 1, 3, 5 and 10, and retrieval time. No manual
  relevance judgements were made.
- Generated answers: verdict accuracy and the share of answers that mention a standard or regulation (automatic keyword
  check for OSHA, ISO, standard, regulation, 1910 or 1926).
- System: end-to-end latency (mean, median, 95th percentile) with a breakdown by stage, and power, GPU utilisation,
  temperature and energy per query from the platform telemetry.
