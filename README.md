# GrokiWiki · Connotation-frames pipeline

Six short notebooks that show, step by step, how to measure gender bias in politicians' articles on Wikipedia and Grokipedia, and whether it appears more in LLM-generated text.

**Open `index.html`** for the flowchart. Every box links to its notebook.

> The notebooks run on **dummy data** (invented politicians) and are meant to show the process, not results.

## Files

```
index.html                 overview page with the clickable flowchart
notebooks/
  01_data_and_llm_flagging.ipynb
  02_gender_and_mentions.ipynb
  03_verbs_and_lexicon_coverage.ipynb
  04_annotation.ipynb
  05_classifier.ipynb
  06_gender_gap_analysis.ipynb
data/                      created by the notebooks (put grokiwiki_pairs.csv here)
```

## Publish the page

1. Create a GitHub repository and upload these files.
2. In `index.html`, set `GITHUB_USER` and `REPO` (top of the `<script>` block).
3. Go to **Settings → Pages**, choose *Deploy from a branch*, branch `main`, folder `/ (root)`.

## Use your own data

Save your dataset as `data/grokiwiki_pairs.csv` with the columns `politician`, `wikipedia_text` and `grokipedia_text`. Then run the notebooks in order. Each one saves a file that the next one reads.

**In Colab**, each notebook gets a fresh machine, so save files to Google Drive. Replace the config cell at the top of every notebook with:

```python
from google.colab import drive
drive.mount("/content/drive")
import os
DATA_DIR = "/content/drive/MyDrive/grokiwiki"
os.makedirs(DATA_DIR, exist_ok=True)
```

## Requirements

Everything installs with `pip` on current Python (incl. Colab). Riveter is **not** needed.

```
pip install pandas spacy sentence-transformers transformers torch scikit-learn statsmodels matplotlib requests
python -m spacy download en_core_web_sm
```
