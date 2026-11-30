# ABAI-GPT

An educational character-level language-modeling project for Kazakh poetry. The notebook describes a decoder-only Transformer trained on poems by Abai Kunanbayuly and a bidirectional Transformer critic used to distinguish authentic and generated stanzas and rerank samples.

## Project scope

- Deterministic character tokenizer with support for Kazakh Cyrillic.
- Next-character language modeling and a bigram baseline.
- Causal self-attention and multi-head Transformer blocks implemented with PyTorch.
- Approximately 3.2M-parameter decoder-only Abai-GPT model.
- Temperature and top-k autoregressive sampling.
- Bidirectional Transformer discriminator for real/fake stanza classification.
- Candidate generation and critic-based reranking.

## Repository contents

- [`homework2.ipynb`](homework2.ipynb) — the project notebook, including explanations and recorded outputs.
- [`sample.txt.txt`](sample.txt.txt) — Kazakh-language text supplied with the notebook.
- [`requirements.txt`](requirements.txt) — external Python dependencies visible in the notebook.

## Important: incomplete standalone package

The notebook imports project-local modules that were not included with the two supplied files:

```text
config.py
src/bigram.py
src/dataset.py
src/model.py
src/tokenizer.py
src/enhancement/discriminator.py
src/enhancement/rerank.py
```

The notebook can be viewed on GitHub, but it will not run from top to bottom until those modules and the expected corpus file are added. The notebook refers to the corpus as `data/abai.txt`.

## Local setup

Python 3.10 or newer is recommended.

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab
```

Open `homework2.ipynb` after restoring the missing project modules in the structure shown above.

## Notes on reproducibility

The notebook includes random seeds, training and validation loss reporting, sampling at multiple temperatures, classifier metrics, and a description of the real/fake holdout split. Reproducing the recorded results still requires the original source modules, corpus, configuration, and training settings.

## License and text attribution

No software or dataset license has been selected for this repository. Confirm the reuse terms and attribution requirements for both the code and the poetry corpus before redistribution or derivative use.
