# What Happens After You Text Back: The Relationship as an Absorbing Markov Chain, with Exact Probabilities of Marriage, Ghosting and Being Traded Up, and a Correction for Mercury Retrograde

**Jimmy Edgar** · @jimmyedgar · Working paper, 2026

📄 **[Read the paper (PDF)](relationship-markov.pdf)**

> someone wrote a research paper proving that even after you're exclusive you're more likely to get ghosted than married 😭😭😭😭😭

## Abstract

Recent work determined when to text back. We determine what happens next. A relationship is a Markov chain on three transient states (Talking, Situationship, Exclusive) and three absorbing ones (Married, Ghosted, Traded Up). Using the fundamental matrix of Kemeny and Snell we compute every quantity of interest exactly, in fractions. From the first conversation a relationship ends in marriage with probability $4/37\approx10.8%$, in ghosting with probability $26/37\approx70.3%$, and with one party traded up with probability $7/37\approx18.9%$, after an expected $160/37\approx4.3$ months. The median relationship is resolved by month three. Even from Exclusive, ghosting beats marriage, by exactly $1/148$. Mercury retrograde, modelled as a periodic perturbation, raises the ghosting probability by $5.7$ percentage points; it is present at $42.5%$ of ghostings and responsible for $7.5%$ of them.

## Build

The paper is a single LaTeX file. Compile it with [Tectonic](https://tectonic-typesetting.github.io):

```bash
tectonic relationship-markov.tex
```

This is satire. The math is real.
