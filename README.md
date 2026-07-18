# LLM Architecture — Explainer Video

A ~100 second educational animation explaining how Large Language Models work and their transformer architecture. Built with [HyperFrames](https://hyperframes.heygen.com).

## Watch

`renders/video.mp4` — narrated explainer (1920×1080).

## Topics covered

- Next-token prediction
- Tokenization and embeddings
- Full model pipeline (embed → transformer stack → output head)
- Transformer block internals (attention + FFN)
- Self-attention (Q/K/V)
- Training vs inference

## Develop

```bash
npm install
npx hyperframes preview
npx hyperframes render --quality high --output renders/video.mp4
```

Set `HYPERFRAMES_PYTHON` if using local Kokoro TTS for narration regeneration.
