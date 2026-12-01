# Siamese networks

**Landing page:** https://mortezakiadi.github.io/Siamese-Network/

![Siamese networks](assets/siamese.svg)

One encoder used twice. Training pairs teach it to place similar inputs close together and different inputs far apart, using contrastive loss: d² for positive pairs and max(0, m − d)² for negative pairs. Includes worked examples with margin 1.0 and why Sentence-BERT embeddings beat plain BERT for similarity.

The original hand-drawn sketch is kept in [assets/original-sketch.svg](assets/original-sketch.svg).

Part of the series **Deep learning and transformer architecture, drawn out**: [tokenization](https://mortezakiadi.github.io/attention/tokenization/) · [positional encoding](https://mortezakiadi.github.io/attention/positional-encoding/) · [self-attention](https://mortezakiadi.github.io/attention/) · [transformer block](https://mortezakiadi.github.io/attention/transformer-block/) · [encoder vs decoder](https://mortezakiadi.github.io/attention/encoder-decoder/) · [Siamese networks](https://mortezakiadi.github.io/Siamese-Network/) · [zero-shot classification](https://mortezakiadi.github.io/zero-shot-classification/) · [encoder customization](https://mortezakiadi.github.io/encoder-customization/)
