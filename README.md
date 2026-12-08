# NL Sensor Data Query

**Ask sensor data questions in plain English. Get answers with real numbers and charts.**

🔴 **Live:** https://nl-sensor-data-query.vercel.app

No SQL. No dashboards to click through. No account, no API key, no server. You type a question, the site answers it from the readings.

---

## What it does

Type a question like:

- *"Was the cold store ever too warm this week?"*
- *"Which room was hottest in the last 3 days?"*
- *"Show me every warning this week"*
- *"Compare Hall A and the Server Room"*

You get back a plain sentence answer, the exact figures, summary statistics, and a chart. It handles averages, highest / lowest, latest readings, trends, two-stream comparisons, threshold-breach runs, weekday / yesterday / last-3-days ranges, and an all-warnings scan. If a question is ambiguous, it asks you to pick instead of guessing a number.

## The data

A built-in demo dataset: **8 sensor streams, hourly readings from 2–8 December 2026**, across places like Hall A, the Server Room and the Cold Store (temperature, humidity and more). Everything the site answers comes from these readings.

## How it works

1. **You ask** — a question in your own words. No fixed phrasing needed.
2. **The local AI understands** — the question is turned into a 512-number embedding, a numeric fingerprint of its meaning, and matched against 55 canonical questions using cosine similarity. That is how paraphrases work: *"was the cold store ever too warm?"* lands on the same intent as *"did the cold store cross its limit?"*
3. **The engine computes** — once the intent is known, a deterministic answer engine goes into the actual readings and calculates the exact figures: averages, peaks, breach runs, trends.
4. **You see the answer** — a sentence, the stats, and an SVG chart.

**The important part:** the AI only understands the question. It never invents the numbers. Every figure comes from the real data, so nothing is hallucinated. If the model can't load, or its confidence is low, the site falls back to its built-in keyword parser and says so honestly.

## The local AI model

The model is Google's **Universal Sentence Encoder Lite**, running entirely in your browser through **TensorFlow.js** (WebGL / CPU). It downloads once when you press **Load**, caches in the browser, and then every inference runs on your device. Your questions never leave your browser.

| | |
|---|---|
| **Model** | Universal Sentence Encoder Lite (TFHub) |
| **What it does** | Sentence embeddings — meaning as 512 numbers |
| **Matching** | Cosine similarity against 55 canonical questions |
| **Size** | ~27 MB (see `model/`) |
| **Runtime** | TensorFlow.js, on-device, no server or API key |
| **License** | Apache 2.0 |

### The `model/` folder

This repo ships the actual model weights, so the AI is part of the project, not just a CDN dependency:

```
model/
├── model.json            # model topology + weights manifest
├── group1-shard1of7      # weight shards (4 MB each)
├── group1-shard2of7
├── group1-shard3of7
├── group1-shard4of7
├── group1-shard5of7
├── group1-shard6of7
└── group1-shard7of7
```

Source: [Universal Sentence Encoder Lite on TFHub](https://tfhub.dev/tensorflow/tfjs-model/universal-sentence-encoder-lite/1/default/1). The live site currently loads these same weights from TFHub at runtime; the files here are the identical weights, kept in the repo for offline and self-hosted use.

### Try the playground

The page has an embedding playground: type any two sentences and watch the model score how similar they mean, live. It is the fastest way to feel how embeddings work.

## Run it yourself

The whole site is one static file. No build step, no backend.

```bash
# option 1: just open it
open index.html

# option 2: serve it locally
python3 -m http.server 8000
# then open http://localhost:8000
```

## Project structure

```
├── index.html    # the whole site: console, dataset, charts, AI panel
├── model/        # Universal Sentence Encoder Lite weights
└── README.md     # this file
```

## Stack

- TensorFlow.js + Universal Sentence Encoder Lite — on-device AI
- Plain HTML / CSS / JavaScript — no framework, no build
- SVG charts — drawn from the computed figures
- Hosted on Vercel, code on GitHub

---

**Built by Mohammed Omar** — built for the NLP Project 15 brief: *Natural Language-Based Sensor Data Query and Analysis*.
