# Concrete QC Explorer

**A single-file demo of a simple idea: in ready-mix concrete, cement waste
hides in strength *variability*, not in the average.**

The more scattered a plant's strength results, the higher it must aim its
average to keep every batch above the specified minimum. That safety gap is
paid for in cement, invisibly, in every cubic metre. Tighten the consistency
and the required average drops — cement savings without touching the
specified strength.

**[▶ Open the live demo](https://mohamadiai.github.io/concrete-qc-demo/)** ·
**[Read the real case study](https://mohamadiai.github.io/case-studies/concrete-qc.html)**

## What it does

- Loads a **synthetic** dataset of 150 strength results (or paste your own —
  everything runs in your browser, nothing is uploaded anywhere)
- Computes mean, standard deviation, and coefficient of variation
- Applies the standard required-mean rule for f'c ≤ 35 MPa
  (`max(f'c + 1.34·SD, f'c + 2.33·SD − 3.45)`)
- Shows the potential cement saving from improving batch-to-batch
  consistency, with adjustable target SD and plant-specific cement efficiency

## Why it exists

It's a public, NDA-safe illustration of a methodology I applied in a real
engagement for a ready-mix concrete producer, where analysis of the client's
own production data identified a conservative, contract-safe savings scenario
of about 7.6% of cement. The client's data and specifics stay private; the
mechanism is universal, and this demo shows it.

## What it is not

Engineering advice. Real cement reductions require trial-batch validation,
durability minimums (exposure conditions set a floor on cement content that no
statistic may cross), and staged roll-out under conformity monitoring.

## Tech

One HTML file. No build, no dependencies, no tracking. Works offline —
which is exactly how the real system was built too: client data never leaves
the client's machine.

---

**Alireza Mohamadi** — AI automation builder ·
[Portfolio](https://mohamadiai.github.io) ·
[LinkedIn](https://www.linkedin.com/in/alireza-mohamadi-ai/) ·
the.suiit.guy@gmail.com
