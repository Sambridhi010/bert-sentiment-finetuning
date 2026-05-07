# BERT Fine Tuning — Sentiment Analysis 🎯

Fine tuning a pretrained BERT model to classify text
as positive or negative sentiment.
No training from scratch — standing on the shoulders
of what Google already built.

## What this project does
Takes bert-base-uncased (109 million parameters) and
fine tunes it on custom sentiment data.
Started knowing nothing about sentiment — 
ended up classifying correctly with 80-90% confidence.

## Results
Before fine tuning:
- Everything predicted POSITIVE ~50% confidence
- Basically random guessing

After fine tuning (20 epochs):
- POSITIVE (88%) — I absolutely love this!      ✅
- NEGATIVE (90%) — This is the worst thing ever ✅
- POSITIVE (83%) — Nepal is a beautiful country ✅
- POSITIVE (75%) — East or west claude.ai is the best ✅

## What I learned

**Fine tuning vs Training from scratch**
Pretraining = BERT reading the internet for months
              on thousands of GPUs (done by Google)
Fine tuning  = me teaching it my specific task
              in hours on one free Colab GPU

**The most important lesson**
Model is only as good as its training data.
"I failed my test" was classified wrong because
"failed" never appeared in training data.
Garbage in = garbage out.

**Loss curve**
Epoch 1  | Loss: 0.8036  ← knows nothing
Epoch 6  | Loss: 0.5152  ↓
Epoch 11 | Loss: 0.4051  ↓
Epoch 16 | Loss: 0.3274  ← learning!

Loss going down = training working ✅
Loss going up   = something wrong  ❌

## Connection to my Nepali project
Fine tuning is exactly how my Nepali AI clone
will be built — take a pretrained model,
fine tune it on Nepali text data,
teach it my personal writing style.

## Built with
- Python
- PyTorch
- Hugging Face Transformers
- Google Colab

## Background
Day 13 of my ML learning journey.
Software engineering student from Nepal
learning ML from scratch — from vectors and
dot products all the way to fine tuning
real 109 million parameter models.

Previous projects:
- neural-network-from-scratch (Day 6)
- MiniGPT-untrained-model (Day 10)
- bert-tokenizer-analysis (Day 12)
