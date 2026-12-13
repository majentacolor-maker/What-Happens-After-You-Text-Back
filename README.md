# Ghosted, Married or Traded Up: The Odds After You Text Back

**Satirical paper with real math: the relationship as a Markov chain, with exact odds of marriage, ghosting and being traded up.**

📄 **[Read the paper (PDF)](relationship-markov.pdf)** · by Jimmy Edgar (@jimmyedgar)

## What is this?

A viral paper worked out how long to wait before texting back. This one picks up where it left off: a relationship moves between stages (talking, situationship, exclusive) until it ends in marriage, ghosting or being traded up, and the paper computes the exact odds.

It is written like a real academic paper, with definitions, theorems, proofs, graphs and real citations. The subject is a joke; the math is not.

## The findings

- From the first conversation: **10.8%** married, **70.3%** ghosted, **18.9%** traded up.
- Even once you’re exclusive, ghosting beats marriage by **exactly 1/148**.
- Only **8 in 27** relationships ever become exclusive.
- Mercury retrograde raises the ghosting odds to **76%**.

> someone wrote a research paper proving that even after you're exclusive you're more likely to get ghosted than married 😭😭😭😭😭

## Abstract

*Full title: What Happens After You Text Back: The Relationship as an Absorbing Markov Chain, with Exact Probabilities of Marriage, Ghosting and Being Traded Up, and a Correction for Mercury Retrograde*

Recent work determined when to text back. We determine what happens next. A relationship is a Markov chain on three transient states (Talking, Situationship, Exclusive) and three absorbing ones (Married, Ghosted, Traded Up). Using the fundamental matrix of Kemeny and Snell we compute every quantity of interest exactly, in fractions. From the first conversation a relationship ends in marriage with probability $4/37\approx10.8\%$, in ghosting with probability $26/37\approx70.3\%$, and with one party traded up with probability $7/37\approx18.9\%$, after an expected $160/37\approx4.3$ months. The median relationship is resolved by month three. Even from Exclusive, ghosting beats marriage, by exactly $1/148$. Mercury retrograde, modelled as a periodic perturbation, raises the ghosting probability by 5.7 percentage points; it is present at 42.5% of ghostings and responsible for 7.5% of them.

## Build it yourself

The paper is a single LaTeX file. Compile it with [Tectonic](https://tectonic-typesetting.github.io):

```bash
tectonic relationship-markov.tex
```

## More papers in the series

- [Why 6′0″ Is the New 5′10″](https://github.com/majentacolor-maker/6ft-is-the-new-5ft10)
- [You Can’t Multiply Her Body Count by Three](https://github.com/majentacolor-maker/body-count-math)
- [Every Situationship Is a Ponzi Scheme](https://github.com/majentacolor-maker/situationship-ponzi-scheme)
- [It’s Mathematically Impossible for Everyone to Marry Up](https://github.com/majentacolor-maker/nobody-can-marry-up)
- [The 37% Dating Rule Becomes the 1% Rule](https://github.com/majentacolor-maker/the-37-percent-dating-rule-is-broken)
- [The Talking Stage Obeys the Laws of Thermodynamics](https://github.com/majentacolor-maker/thermodynamics-of-the-talking-stage)
- [A Situationship Is a Stock Option: Never Commit Early](https://github.com/majentacolor-maker/situationship-is-a-stock-option)
- [Pricing a Prenup with Black–Scholes](https://github.com/majentacolor-maker/pricing-a-prenup)
- [Saying “I’m a Nice Guy” Makes You Less Likely to Be One](https://github.com/majentacolor-maker/saying-im-a-nice-guy)
- [Your Ex’s 1 A.M. “Hey” Is a Poisson Process](https://github.com/majentacolor-maker/your-ex-texts-hey-at-1am)
- [There Is No Good Time to Ask “What Are We”](https://github.com/majentacolor-maker/no-good-time-to-ask-what-are-we)
- [“wyd” Contains Less Than One Bit of Information](https://github.com/majentacolor-maker/wyd-is-less-than-one-bit)
- [“I’m Fine” Is a Mathematically Perfect Cipher](https://github.com/majentacolor-maker/im-fine-is-a-perfect-cipher)
- [Your Group Chat Needs 3f+1 Friends to Decide If He’s a Red Flag](https://github.com/majentacolor-maker/group-chat-red-flag-consensus)
- [What Your Instagram Story View Time Reveals](https://github.com/majentacolor-maker/instagram-story-view-timing)
- [The Optimal Number of Times to Check Your Ex’s Profile Is One](https://github.com/majentacolor-maker/how-often-to-check-your-ex)
- [At Most One Girl Can Be “Not Like Other Girls”](https://github.com/majentacolor-maker/not-like-other-girls)
- [Infinitely Many Gym Selfies Are Worth Exactly Two](https://github.com/majentacolor-maker/gym-mirror-selfie-economics)
- [Your Dating Bio Fits in Two Bytes](https://github.com/majentacolor-maker/dating-bios-fit-in-two-bytes)
- [Astrology Compatibility Only Checks One Bit](https://github.com/majentacolor-maker/astrology-compatibility-is-one-bit)
