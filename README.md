# Ion Channel Variant Scorer

Using Carbon-3B to score neurological ion channel mutations from ClinVar.

## Background

I took a neuroscience course through MITES and got kind of obsessed with ion channels — the proteins that control how neurons fire. SCN1A, KCNQ2, CACNA1A — these genes encode the channels that set the electrical rhythm of the brain, and mutations in them cause some of the most severe neurological conditions we know of: Dravet syndrome, neonatal epilepsy, familial hemiplegic migraine.

When HuggingFace released Carbon-3B earlier this year — a 3 billion parameter language model trained on DNA sequences instead of text — I saw an obvious question: can a model that learned what "normal" DNA looks like tell the difference between a mutation that destroys a sodium channel and one that does nothing? That's what this project tries to find out.

I'm an incoming freshman at UCSD double majoring in Electrical Engineering and Cognitive Science, with the goal of working on BCI technology. My view is that the next frontier in both fields is the interface between engineered systems and biological ones — and understanding how genetic variation affects neural excitability sits right at that intersection.

## What It Does

The pipeline has three stages:

**1. Data collection** — pulls known pathogenic and benign single-nucleotide variants for five neurological ion channel genes from ClinVar (NIH's variant database), then fetches the surrounding genomic sequence from NCBI for each one.

**2. Scoring** — for each variant, computes a delta log-likelihood: how much does Carbon-3B's probability score change when you swap the reference base for the mutant? A strongly negative delta means the model finds the mutation unusual compared to the healthy sequence.

**3. Evaluation** — tests whether that delta actually separates pathogenic from benign variants, using AUROC as the metric.

**Genes targeted:** SCN1A, SCN2A, KCNQ2, CACNA1A, KCNT1

## Results

Overall AUROC: **0.703**

Random guessing would score 0.5. Carbon-3B's published benchmarks on general ClinVar data are in the 0.85–0.93 range, so 0.703 on this neurological subset is lower — but these are harder cases. Ion channel genes are tricky because many benign variants still look unusual to a model trained on population-level data, and the functional consequences of mutations depend heavily on where in the protein they land, not just the sequence context.

The result is meaningful but not the whole story, which is the point.

![Results](variant_scorer_results.png)

## Why Carbon-3B

A few reasons. It's the most efficient DNA language model publicly available right now — competitive with models twice its size, runs fast on a single GPU. It uses 6-mer tokenization, which handles DNA better than character-level approaches. And it was specifically benchmarked on ClinVar and BRCA variant effect prediction, so there was a reasonable prior that it would have signal on pathogenic variants.

Also, I saw the release on Twitter and thought it looked interesting. Sometimes that's enough.

## Setup

```bash
git clone https://github.com/yourusername/ion-channel-variant-scorer
cd ion-channel-variant-scorer
pip install transformers accelerate biopython requests pandas scikit-learn matplotlib seaborn torch
```

You'll need:
- An NCBI account with an API key (free at ncbi.nlm.nih.gov/account)
- A GPU with 12GB+ VRAM for local inference, or Google Colab (T4 works fine)

Open `ion_channel_variant_scorer.ipynb` and add your NCBI email and API key to the config cell at the top.

## Repo Structure

```
ion_channel_variant_scorer.ipynb   # full pipeline
variant_scores.csv                 # scored variants (200 total)
variant_scorer_results.png         # ROC curve, score distributions, per-gene boxplots
README.md
```

## Next Steps

A few directions worth exploring:

- Map high-scoring mutations to protein domains — do Carbon-3B's most anomalous calls land in the voltage sensor or ion-conducting pore, where they'd be expected to cause damage?
- Compare scores against AlphaMissense predictions on the same variants
- Test on Variants of Uncertain Significance (VUS) — ClinVar has thousands of unclassified variants that could potentially be triaged this way
- Combine sequence scores with structural features for a better classifier

## References

- [Carbon-3B model](https://huggingface.co/HuggingFaceBio/Carbon-3B) — HuggingFaceBio
- [ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/) — NCBI
- [NCBI E-utilities](https://www.ncbi.nlm.nih.gov/books/NBK25497/) — sequence retrieval API
