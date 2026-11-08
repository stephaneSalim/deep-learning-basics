# Chapter 02 — Perceptron (**퍼셉트론**)

## Key concepts
- A perceptron takes inputs, multiplies each by a **가중치** (weight), adds them up and outputs 0 or 1 by comparing the sum with a **임계값** (threshold).
- w1 = 0.5, w2 = 0.5, threshold 0.7 gives AND (0 0 0 1). Same weights with threshold 0.4 gives OR (0 1 1 1). Only the threshold changed.
- The threshold can be rewritten as a **편향** (bias): b = −θ. The rule becomes "sum + b > 0 gives 1".
- Weights set the influence and sign of each input. A weight of 0 means the input has no effect.
- XOR is 1 when the inputs differ. One straight line cannot separate its outputs.
- Two layers make XOR: s1 = NAND(x1, x2), s2 = OR(x1, x2), then AND(s1, s2).
- A non-linear transformation between layers is needed. With a linear function, stacking layers gives no benefit.

## Formulas
- np.sum(w*x) + b: `w*x` multiplies element by element, `np.sum` adds them, `+ b` adds the bias.
- Example: x = [1, 1], w = [0.5, 0.5], b = −0.7 gives 0.3, so the output is 1.

## Code pointers
- `chapters/chapter-02/code/chapter02_exercises.ipynb`
- Open (see `questions/questions.md`): NAND weights, shape of the XOR zone with two lines, XOR table check by hand.
