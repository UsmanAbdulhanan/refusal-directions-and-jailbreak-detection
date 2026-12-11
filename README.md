# Refusal Directions and Jailbreak Detection

A mechanistic interpretability project exploring refusal behavior in large language models and its application to jailbreak detection using Llama-3-8B-Instruct.

## Overview

The project consists of two parts:

- **Refusal Direction Replication:** Extraction of refusal directions using difference-in-means, causal intervention through direction ablation and activation addition, and evaluation using refusal scores and KL divergence.
- **RTV Jailbreak Detection:** Construction of refusal fingerprints from residual stream activations and detection of anomalous prompts using Mahalanobis distance.

## Notebooks

| Notebook | Description |
|---|---|
| `refusal_direction.ipynb` | Refusal direction extraction and causal analysis |
| `rtv_detector.ipynb` | RTV-based jailbreak detection and evaluation |

## Getting Started

```bash
pip install torch transformer-lens numpy pandas scikit-learn tqdm
```

Run `refusal_direction.ipynb` before `rtv_detector.ipynb`. The second notebook uses the refusal directions extracted by the first.

## References

- Arditi et al. (2024). [Refusal in Language Models Is Mediated by a Single Direction](https://arxiv.org/abs/2406.11717).
- Derya & Sunar. [Revisiting JBShield](https://arxiv.org/abs/2605.03095).

## Status

Independent research replication for exploring LLM safety and mechanistic interpretability. The current implementation is a proof of concept, with further experimental validation required.
