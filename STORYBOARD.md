---
format: 1920x1080
message: "LLMs predict the next token using stacked transformer blocks"
arc: concept-explainer with how-to-process
audience: curious learners
music: calm educational underscore
---

## Frame 1 — Hook

- scene: Hero title — Large Language Models
- duration: 7.637s
- poster: 3s
- transition_in: cut
- status: outline
- type: hook
- blueprint: kinetic-type-beats
- voiceover: Large Language Models are AI systems trained on text. Their core job is simple: predict the next token.
- src: compositions/frames/01-hook.html

Open on the thesis. Hero headline + italic subline animates in.

## Frame 2 — Tokens

- scene: Text splits into token chips, then embedding vectors
- duration: 10.859s
- poster: 5s
- transition_in: crossfade
- status: outline
- type: product_intro
- blueprint: grid-card-assemble
- voiceover: First, your prompt is split into tokens — small pieces of text, like words or subwords. Each token becomes a vector: a list of numbers the model can compute with.
- src: compositions/frames/02-tokens.html

Show "The cat sat" → token chips → numeric vectors assembling.

## Frame 3 — Pipeline

- scene: Horizontal architecture diagram builds left to right
- duration: 16.939s
- poster: 7s
- transition_in: crossfade
- status: outline
- type: feature_showcase
- blueprint: spatial-pan-stations
- voiceover: Those vectors enter the model. Token embeddings plus positional encoding feed a stack of identical transformer blocks — often dozens or hundreds. The final layer projects to vocabulary logits: a score for every possible next token.
- src: compositions/frames/03-pipeline.html

Stations: Embed → Positional → Transformer×N → Output Head → Softmax.

## Frame 4 — Transformer Block

- scene: Vertical stack diagram of one block's internals
- duration: 17.856s
- poster: 7s
- transition_in: crossfade
- status: outline
- type: feature_showcase
- blueprint: grid-card-assemble
- voiceover: Each transformer block repeats the same pattern. Layer normalization, then multi-head self-attention — where tokens share information. A residual connection. Then another layer norm, a feed-forward network, and another residual. This block is stacked N times.
- src: compositions/frames/04-block.html

Layer-by-layer reveal of pre-norm decoder block.

## Frame 5 — Attention

- scene: Q/K/V diagram with attention matrix
- duration: 18.496s
- poster: 6s
- transition_in: crossfade
- status: outline
- type: benefit_highlight
- blueprint: dataviz-countup
- voiceover: Self-attention is the key mechanism. Every token creates a Query, Key, and Value. Attention scores measure how much each token should listen to every other token. Softmax turns scores into weights, and values are combined — letting context flow across the sequence.
- src: compositions/frames/05-attention.html

Three columns Q/K/V + small attention grid visualization.

## Frame 6 — Training vs Inference

- scene: Split comparison — parallel training vs sequential generation
- duration: 16.597s
- poster: 6s
- transition_in: crossfade
- status: outline
- type: benefit_highlight
- blueprint: comparison-split
- voiceover: Training shows the model billions of tokens and asks it to predict the next one — all positions in parallel. Inference is different: the model generates one token at a time, appends it to the context, and repeats until the answer is complete.
- src: compositions/frames/06-train-infer.html

Left: training (parallel arrows). Right: inference (autoregressive loop).

## Frame 7 — Summary

- scene: Closing statement on cream grid
- duration: 11.541s
- poster: 3s
- transition_in: crossfade
- status: outline
- type: branding
- blueprint: titlecard-reveal
- voiceover: An LLM is a scaled transformer decoder: tokens in, stacked attention blocks, next-token prediction out. Simple objective — remarkable capability.
- src: compositions/frames/07-summary.html

Clean closing card with key takeaway.
