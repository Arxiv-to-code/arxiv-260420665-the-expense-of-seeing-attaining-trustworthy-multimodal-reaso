# The Expense of Seeing: Attaining Trustworthy Multimodal Reasoning Within the Monolithic Paradigm

> Unofficial implementation scaffold — arXiv:2604.20665

[![arXiv](https://img.shields.io/badge/arXiv-2604.20665-b31b1b.svg)](https://arxiv.org/abs/2604.20665)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue)]()

## Paper

**The Expense of Seeing: Attaining Trustworthy Multimodal Reasoning Within the Monolithic Paradigm**  
Karan Goyal, Dikshant Kukreja  
[https://arxiv.org/abs/2604.20665](https://arxiv.org/abs/2604.20665)

### Abstract

The rapid proliferation of Vision-Language Models (VLMs) is widely celebrated as the dawn
of unified multimodal knowledge discovery but its foundation operates on a dangerous,
unquestioned axiom: that current VLMs faithfully synthesise multimodal data. We argue they
do not. Instead, a profound crisis of trustworthiness underlies the dominant Vision
Encoder-Projector-LLM paradigm. Rather than extracting grounded knowledge from visual
inputs, state-of-the-art models frequently exhibit functional blindness, i.e., exploiting
strong language priors to bypass severe visual representation bottlenecks. In this work,
we challenge the conventional methodology of multimodal evaluation, which relies on data
ablation or new dataset creation and therefore fatally conflates dataset biases with
architectural incapacity. We propose a radical, information-theoretic departure: the
Modality Translation Protocol, designed to quantifiably unmask the Expense of Seeing. By
translating semantic payloads rather than ablating them, we formulate three novel metrics
-- the Toll (ToS), Curse (CoS), and Fallacy (FoS) of Seeing -- culminating in the Semantic
Sufficiency Criterion (SSC). Furthermore, we posit a provocative Divergence Law of
Multimodal Scaling, hypothesising that as the underlying language engines scale to
unprecedented reasoning capabilities, the mathematical penalty of the visual knowledge
bottleneck paradoxically increases. We challenge the KDD community to abandon the illusory
pursuit of "multimodal gain". By elevating the SSC from a passive diagnostic constraint to
an active architectural blueprint, we provide the rigorous, trustworthy foundation
required to force the next generation of AI systems to truly see the data, achieving true
multimodal reasoning.

---

## Overview

This repository provides a structured implementation scaffold for the above paper.
The core algorithms are stubbed out — contributions to complete the implementation are welcome.

## Project Structure

```
.
├── main.py              # Entry point (train / eval / infer)
├── requirements.txt     # Python dependencies
├── config.yaml          # Hyperparameter config
├── data/                # Dataset directory (not included)
└── outputs/             # Training outputs
```

## Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Train (stub — implement main.py first)
python main.py --mode train --config config.yaml

# Eval
python main.py --mode eval --checkpoint outputs/checkpoints/best.pt
```

## Implementation Status

| Component | Status | Notes |
|-----------|--------|-------|
| Model architecture | 🚧 Stub | See `Model.forward()` in main.py |
| Training loop | 🚧 Stub | See `train()` in main.py |
| Data loading | 🚧 Stub | See `load_data()` in main.py |
| Evaluation | 🚧 Stub | See `Model.evaluate()` in main.py |

## Citation

```bibtex
@article{the2026,
  title={The Expense of Seeing: Attaining Trustworthy Multimodal Reasoning Within the Monolithic Paradigm},
  author={Karan Goyal and Dikshant Kukreja},
  journal={arXiv preprint arXiv:2604.20665},
  year={2026}
}
```

## License

MIT
