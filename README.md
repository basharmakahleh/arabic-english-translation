# Arabic–English Code-Switching Translation

Translates sentences that mix Arabic and English into Arabic.

Example:

| Input | Output |
|---|---|
| i went to the market عشان أشتري some fresh vegetables and fruits. | ذهبت إلى السوق لأشتري بعض الخضروات والفواكه الطازجة |

## What the notebook does

1. **Cleaning:** removes URLs, emails, HTML and emojis, normalizes Arabic text, and separates Arabic and English words that are joined together.
2. **Translation pairs:** matches each sentence with an Arabic translation produced by a translation API, then filters out poor pairs.
3. **Training:** trains a sequence-to-sequence model in Keras on 48,000 pairs.
4. **Evaluation:** tests the model on 6,000 pairs it has not seen.

## Results

| Metric | Test set |
|---|---|
| BLEU | 31.58 |
| chrF | 51.95 |
| Word error rate | 46.31% |

The model does well on short, common sentences. On others it drops or repeats words, because it predicts every output word at once instead of one after another.

## Run it

The notebook was written for Google Colab with a GPU.

```bash
pip install -r requirements.txt
```

The first part downloads the original sentences automatically. The training part needs `original_and_translated_330k.csv`, a file with `original` and `translated` columns. It is not included in this repository.

## Data

The original sentences come from [SDAIANCAI/Ar-En-Code-Switching-Textual-Dataset](https://huggingface.co/datasets/SDAIANCAI/Ar-En-Code-Switching-Textual-Dataset) on Hugging Face, published by the National Center for Artificial Intelligence at SDAIA. Check the dataset page for its license before reusing the data.

## Credits

Group project. The model architecture follows a reference notebook provided to the group.
