# Retrieval-Augmented Question Answering over the ICC Cricket Rulebook

A small pilot study of retrieval-augmented generation (RAG) on a single technical document: the ICC Men's Standard ODI Playing Conditions (effective December 2023).

Three-student team project, Natural Language Processing course (DSCI 6004), University of New Haven, Fall 2025. Team: Ronik Karki, Kalam Uddin, Nischal Subedi. Course instructor: Prof. Khaled Sayed.

Preprint: Subedi, N., Karki, R., & Uddin, K. (2026). Comparing Accuracy and Faithfulness in Retrieval-Augmented Question Answering over a Technical Rulebook: A Pilot Study. Zenodo. https://doi.org/10.5281/zenodo.25062667

## What we built

The rulebook PDF is split into overlapping chunks (1,200 tokens, 100-token overlap), embedded with all-MiniLM, and stored in ChromaDB. For each question the top 3 chunks are retrieved by cosine similarity and passed to the model with a prompt that tells it to answer only from the context, keep the answer brief, and name the law it used. Three local models were run through the same pipeline in Ollama, with no fine-tuning:

- Llama 3.2
- Phi-3
- Mistral 7B

## Evaluation

14 questions, with gold answers written by hand from the rulebook. Each answer was scored two ways, both automatically, using all-MiniLM-L6-v2 embedding similarity:

- **Accuracy**: similarity between the model's answer and the gold answer.
- **Faithfulness**: similarity between the model's answer and the three retrieved chunks. Hallucination level was banded from the faithfulness score (above 0.70 low, 0.50–0.70 medium, below 0.50 high).

We also checked by hand whether each answer had picked the correct law.

| Model | Median accuracy (similarity) | Most accurate answers | Most faithful answers |
|---|---|---|---|
| Mistral 7B | ~0.77 | 10 of 14 | 5 of 14 |
| Llama 3.2 | ~0.73 | 2 of 14 | 3 of 14 |
| Phi-3 | ~0.69 | 2 of 14 | 6 of 14 |

The most accurate model was not the most faithful one. With 14 questions that gap is a pilot observation, not a finding.

## The limit we are working on

Both scores are automatic. No person rated the answers, so the faithfulness score itself has never been validated against human judgement. The validation/ folder holds the pack for that check: a rating form for all 42 answers, blinded, with instructions. Until it is done, the faithfulness numbers should be read with care.

## How to run

Open `Cricketrulebook.ipynb` and run the cells in order. It installs its dependencies, pulls the Ollama models, builds the index and runs the evaluation.

## Files

- `Cricketrulebook.ipynb` — the full pipeline and evaluation notebook.
- `RAG_for_Cricket_Rules_Report.pdf` — the project report: method, results and limitations.
- `Mens_Standard_ODI_Playing_Conditions-Effective_December_2023.pdf` — the ICC rulebook, the document under study.
- `Demo_Presentation.pdf` — the project demo presentation.
- `validation/` — the human-rating pack for validating the automatic faithfulness score.

Original team repository: https://github.com/dRoTDM/ragforcricketrules
