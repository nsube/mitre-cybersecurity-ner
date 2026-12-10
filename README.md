# Named Entity Recognition on MITRE Cybersecurity Text

Fine-tuning BERT for token classification on cybersecurity text, tagging entities in IoB format.

Solo assignment, University of New Haven.

## Method

- Model: bert-base-cased, fine-tuned for token classification with IoB labels.
- Evaluation: seqeval (entity-level precision, recall, F1).

## Stack

Python, PyTorch, Hugging Face Transformers, seqeval.

## Status

The notebook is being prepared for upload to this repo.

## Files

- `MITRE.ipynb`: the full notebook, from loading the IoB data to the test-set evaluation and a sample prediction.

## Results

Fine-tuned `bert-base-cased` for token classification on MITRE cybersecurity text (2,811 train / 813 validation / 748 test sentences; entity types Indicator, Malware, Organization, System, Vulnerability). On the test set, seqeval micro F1 was 0.61 and macro F1 was 0.60 (915 entities).
