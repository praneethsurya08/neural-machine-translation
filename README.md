# Learning LSTM and Seq2Seq with English-to-French Translation

This completed Google Colab exercise uses short English and French sentence pairs to explore how an LSTM encoder reads a sequence and an LSTM decoder generates another sequence one token at a time.

[View the notebook and saved outputs](notebooks/01_lstm_seq2seq.ipynb) · [Open in Google Colab](https://colab.research.google.com/github/praneethsurya08/neural-machine-translation/blob/main/notebooks/01_lstm_seq2seq.ipynb)

## How the model works

1. **Prepare the sentences.** Normalize text, separate punctuation and group translations of the same English sentence in one data split. Build both vocabularies from training data. Map unfamiliar words to `<unk>` and mask padding.
2. **Encode the English sentence.** A 96-dimensional embedding represents each token. An LSTM with 128 units reads the sequence and passes its final hidden and cell states to the decoder.
3. **Train the decoder.** The decoder receives the correct preceding French tokens and learns to predict the next one. This is called teacher forcing.
4. **Generate a translation.** Start with `<sos>`, choose the most probable next token and feed it back into the decoder. Stop at the end marker or the length limit.

### Why shift the French sentence by one token?

For the target *je suis ici .*, each column shows what the decoder sees and what it should predict at that step.

| Step | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Decoder input | `<sos>` | je | suis | ici | . |
| Expected output | je | suis | ici | . | `<eos>` |

## Run the notebook

1. Open the Colab link above. The saved outputs are also available directly on GitHub.
2. Set `QUICK = True` for a short check with up to 2,000 pairs and two epochs. Use `QUICK = False` for the recorded configuration.
3. Run the cells in order. When prompted, upload a UTF-8 tab-separated text file with no header, English in column one and French in column two. The dataset is supplied separately.
4. Inspect the loss curves and generated translations. The last cell downloads `translator.zip` containing the trained Keras model and vocabulary mappings.

The notebook uses Python, TensorFlow/Keras, NumPy, pandas and Matplotlib. The upload and download cells use Google Colab.

## What the recorded run showed

The notebook sampled 20,000 sentence pairs, with 15,984 for training, 2,006 for validation and 2,010 for testing.

| Measurement | Result |
|---|---:|
| Epochs completed | 15 of 20 |
| Best epoch by validation loss | 12 |
| Validation loss at epoch 12 | 3.4704 |
| Validation token accuracy at epoch 12 | 47.87% |
| Exact matches in a sample of 30 test sentences | 0/30 |

Early stopping restored the weights from epoch 12. Training loss continued to fall after that epoch while validation loss rose, a sign of overfitting.

For *I have a piano*, the model generated *j'ai un peu de fil* (“I have some thread”). It learned the opening phrase but changed the meaning. The example illustrates why token accuracy during teacher forcing can differ from translation quality when the decoder relies on its own predictions.

## Author

[Praneeth Surya](https://github.com/praneethsurya08)
