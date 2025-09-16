# 🗣️ NuPIC_Flow with NuPIC

**Fluent** is a toolkit for building natural language processing (NLP) applications using the [NuPIC](https://github.com/numenta/nupic) (Numenta Platform for Intelligent Computing) framework and [CEPT](http://www.cept.at/). It allows you to experiment with temporal memory, semantic patterns, and predictions in a structured linguistic context.

---

## 📦 Installation & Requirements

Before getting started, make sure you have the following dependencies installed:

- [NuPIC](https://github.com/numenta/nupic)
- [pycept](https://github.com/numenta/pycept)

---

## 🚀 Quick Start

Here's a basic usage example to demonstrate how the language model is trained and queried.

```python
from fluent.model import Model
from fluent.term import Term

model = Model()

term1 = Term().createFromString("coyote")
term2 = Term().createFromString("eats")
term3 = Term().createFromString("mouse")

# Training loop
for _ in range(3):
    model.feedTerm(term1)
    model.feedTerm(term2)
    model.feedTerm(term3)
    model.resetSequence()

# Inference
term4 = Term().createFromString("wolf")
model.feedTerm(term4)
prediction = model.feedTerm(term2)

print(prediction.closestString())  # ➜ "mouse"
```

---

## 🔧 Tool: `read.py`

The `read.py` tool performs token-by-token prediction on input text. It’s located in `tools/read.py` and can be used to evaluate or demonstrate the model’s predictions in sequence.

### Example Usage

```bash
./tools/read.py data/childrens_stories.txt --checkpoint=cache/model
```

**Sample Output:**

```
Sequence # | Term # |   Current Term   |  Predicted Term
----------------------------------------------------------
     1     |   1    |       The        |      woods
     1     |   2    |      Ugly        |    duckling
     1     |   3    |    Duckling      |
     2     |   1    |         A        |      duck
     2     |   2    |       duck       |       the
     ...
```

---

## 🎭 Demos

### 🦊 Fox-Eats Demo

Recreate the [Fox Eats demo](http://numenta.org/blog/2013/11/06/2013-fall-hackathon-outcome.html#fox) with:

```bash
./tools/read.py data/associations/foxeat.txt -r
```

**Output Sample:**

```
Sequence # | Term # |   Current Term   |  Predicted Term
----------------------------------------------------------
     1     |   1    |      frog        |
     1     |   2    |      eat         |
     1     |   3    |     flies        |
     2     |   1    |      cow         |
     2     |   2    |      eat         |     flies
     2     |   3    |     grain        |
     ...
```

This demo showcases the model's understanding of basic food-chain and association patterns.

---

## 📚 Data Examples

Use your own datasets or explore included examples like:

- `childrens_stories.txt` – for simple sentence prediction
- `foxeat.txt` – for entity-action-object association modeling

---

## 🤝 Contributing

Pull requests, feature suggestions, and issue reports are welcome. See the GitHub repo for more details and development updates.

---

## 📎 Related Projects

- [NuPIC](https://github.com/numenta/nupic) – Numenta’s core HTM framework
- [pycept](https://github.com/numenta/pycept) – Python bindings for CEPT

---

Would you like to:

- Add markdown badges (like PyPI version, build status)?
- Include visual examples (e.g. a chart of predictions)?
- Generate a simpler or more professional variant for publishing?

Let me know how you'd like to shape the tone or purpose (research, demo, production, etc.), and I can tailor the README accordingly.
