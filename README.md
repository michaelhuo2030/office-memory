# office-memory · 时光记忆本

A tiny **private, reversible episodic-memory** demo — hyperdimensional computing (HDC / VSA) running entirely in your browser. Talk for a while (or load a sample work-day); the whole session is compressed into **one fixed-size ~10 KB hypervector** (the raw audio is thrown away). Then ask it three ways:

- **① by time** — "what was I doing at 11:15?" → `unbind` the time-key → the content
- **② by content / mood** — "when did I get angry / mention *architecture*?" → `unbind` the content-key → the times
- **③ by similarity** — "what past moment is this like?" → cosine

▶ **Live demo:** https://michaelhuo2030.github.io/office-memory/

## Why this — and not "yet another recognizer"

Recognition is a place neural nets tie or beat HDC. The one thing HDC does that a net can't do *cleanly* is a **private, mergeable, reversible memory algebra**:

- **private** — the memory is one local vector; the raw recording can be discarded.
- **mergeable** — two people's memories combine by **vector addition** (share a *sum*, not raw data); a net would have to centralize or retrain.
- **reversible / auditable** — `unbind` exactly recovers what was bound to a time or a topic; **deterministic** — the same answer every run.
- **append-forever** — O(1) to add a moment; never retrain, never forget (up to a capacity bound).

That is exactly what a **personal / office** memory wants — and what cloud + nets can't give you without storing and replaying your whole day.

## Run it

Open the **live demo** above, or serve locally (a server is needed so the browser grants the mic):

```bash
python3 -m http.server 8771   # then open http://127.0.0.1:8771/
```

Fastest path: click **"📋 载入示例工作日 / Load sample work-day"** (no mic needed). Or **"▶ 开始记录"** to talk — Chrome's Web Speech transcribes, Web Audio gives a rough tone — or add moments by hand.

## How it works (HDC in ~120 lines of plain JS)

- Each symbol — a time-bucket, a topic (CJK bigram / word), a mood — maps to a fixed random ±1 hypervector.
- A moment = `bind(timeKey, contentBundle)` (elementwise multiply); the **day = the sum** of all moments.
- Query by time = `unbind(M, timeKey)` → content; by content = `unbind(M, topicKey)` → times; by similarity = cosine.
- It's exact superposition algebra up to crosstalk — no training, no gradients, no fractional binding.

## Honest notes (no-vaporware)

- **This is NOT "faster / smarter than a neural net."** Turning speech/text into vectors *is* a neural net's job (HDC operates on those vectors); plain similarity search ≈ a vector DB. HDC's edge here is **compression into one vector + a time-structure you can `unbind` + bit-level determinism + µW on a compute-in-memory chip.**
- **Memory is bounded** (~D/20 items — a theorem): a *silicon hippocampus*, not infinite recall.
- The chip that makes this µW-always-on is a **thesis in progress** → see [`millisecond-era`](https://github.com/michaelhuo2030/millisecond-era) and its [PHILOSOPHY](https://github.com/michaelhuo2030/millisecond-era/blob/main/PHILOSOPHY.md), plus the fast HDC kernel [`hdc-neon`](https://github.com/michaelhuo2030/hdc-neon).

MIT licensed. Built in Shanghai. 合抱之木，生于毫末。
