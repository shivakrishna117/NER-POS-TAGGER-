# NER and POS Tagging Experiments

A course assignment (Colab notebook exported to `ner_and_pos_.py`) with two tasks:

1. **NER on English (CoNLL-2003).** I load the CoNLL-2003 validation set and tag it with two pre-trained taggers: NLTK's `ne_chunk` and the Stanford NER 3-class CRF model (via NLTK's `StanfordNERTagger`). For the Stanford tagger I map the CoNLL labels to its classes (B-/I-PER to PERSON, LOC to LOCATION, ORG to ORGANIZATION) and compute token-level accuracy against the gold labels. I also find the most common entity.
2. **POS tagging for Telugu (Universal Dependencies).** I load the UD Telugu-MTG treebank (UD v2.9), map its UPOS tags to NLTK's universal tagset, and measure how well NLTK's default tagger does on it.

No model is trained here. Both tasks evaluate existing taggers.

## What I learned

- Token-level accuracy on NER is inflated by the `O` tag, which covers most tokens. Entity-level F1 is the better measure.
- The Stanford 3-class model has no MISC class, so every MISC token counts as an error unless it is mapped to `O`.
- NLTK's default POS tagger is trained on English, so its accuracy on Telugu is low. A tagger trained on the Telugu treebank itself (for example a CRF or a BiLSTM) is the obvious next step.

## Running it

The script is a Colab export and still contains notebook shell commands (`!wget`, `!pip`). Open it in Colab, or turn those lines into normal shell commands first. It needs Java for Stanford NER, plus:

```bash
pip install nltk conllu
```

## Data and tools

- CoNLL-2003 (copy from [davidsbatista/NER-datasets](https://github.com/davidsbatista/NER-datasets))
- [UD Telugu-MTG](https://universaldependencies.org/treebanks/te_mtg/index.html), UD v2.9
- [Stanford NER 4.2.0](https://nlp.stanford.edu/software/CRF-NER.html), [NLTK](https://www.nltk.org/), [conllu](https://pypi.org/project/conllu/)

Check each dataset's and tool's license before reuse.
