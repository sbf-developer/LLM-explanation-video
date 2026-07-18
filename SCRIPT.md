# SCRIPT — llm-architecture-explained

**Voice:** Kokoro (local)
**Voice direction:** Clear, calm, educational — like a good tech explainer.

---

## Line 1 — Hook (Frame 1)

**Time:** 0.0 – 6.0s
**Delivery:** Open with clarity and confidence.

    Large Language Models are AI systems trained on text. Their core job is simple: predict the next token.

## Line 2 — Tokens (Frame 2)

**Time:** 6.0 – 16.0s
**Delivery:** Steady, illustrative pace.

    First, your prompt is split into tokens — small pieces of text, like words or subwords. Each token becomes a vector: a list of numbers the model can compute with.

## Line 3 — Pipeline (Frame 3)

**Time:** 16.0 – 30.0s
**Delivery:** Walk through the diagram step by step.

    Those vectors enter the model. Token embeddings plus positional encoding feed a stack of identical transformer blocks — often dozens or hundreds. The final layer projects to vocabulary logits: a score for every possible next token.

## Line 4 — Block (Frame 4)

**Time:** 30.0 – 44.0s
**Delivery:** Methodical, building layer by layer.

    Each transformer block repeats the same pattern. Layer normalization, then multi-head self-attention — where tokens share information. A residual connection. Then another layer norm, a feed-forward network, and another residual. This block is stacked N times.

## Line 5 — Attention (Frame 5)

**Time:** 44.0 – 56.0s
**Delivery:** Slightly emphatic on Q, K, V.

    Self-attention is the key mechanism. Every token creates a Query, Key, and Value. Attention scores measure how much each token should listen to every other token. Softmax turns scores into weights, and values are combined — letting context flow across the sequence.

## Line 6 — Training vs Inference (Frame 6)

**Time:** 56.0 – 68.0s
**Delivery:** Contrast the two modes clearly.

    Training shows the model billions of tokens and asks it to predict the next one — all positions in parallel. Inference is different: the model generates one token at a time, appends it to the context, and repeats until the answer is complete.

## Line 7 — Summary (Frame 7)

**Time:** 68.0 – 74.0s
**Delivery:** Warm closing beat.

    An LLM is a scaled transformer decoder: tokens in, stacked attention blocks, next-token prediction out. Simple objective — remarkable capability.
