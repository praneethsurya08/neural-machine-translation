# Neural Machine Translation

An English-to-French neural machine translation project
built using TensorFlow and Keras.

## Overview

This project explores how deep learning models learn to
translate sentences between languages using sequence-to-sequence
architectures.

The initial implementation uses an LSTM-based Encoder-Decoder
architecture, with future experiments involving Attention
mechanisms and Transformers.

## Objectives

- Understand sequence-to-sequence learning.
- Implement text preprocessing and tokenization.
- Build an LSTM Encoder-Decoder model.
- Improve translation quality.
- Compare different neural translation architectures.
- Evaluate model performance using translation metrics.

## Tech Stack

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Google Colab

## Model Architecture

English Input → Tokenization → Embedding → Encoder LSTM
→ Context Representation → Decoder LSTM → Dense Layer
→ Softmax → French Translation

## Development Roadmap

- [x] Initialize repository
- [ ] Add baseline Seq2Seq notebook
- [ ] Improve text preprocessing
- [ ] Implement unknown word handling
- [ ] Implement padding masking
- [ ] Correct inference logic
- [ ] Implement BLEU and chrF evaluation
- [ ] Visualize training performance
- [ ] Implement Attention mechanism
- [ ] Implement Transformer architecture
- [ ] Compare model performance
- [ ] Build interactive translation interface

## Project Status

Currently under development.

## Author

[Praneeth Surya](https://github.com/praneethsurya08)
