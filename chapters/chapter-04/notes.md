# Chapter 04 — Neural network training (**신경망 학습**)

Status: revision 1 (theory), done up to 4.5 (training algorithm). Next: revision 2 (code), starting with TwoLayerNet.__init__.

## Key concepts

### 4.1 Learning from data
- Three ways to find the rule: hand-written algorithm; hand-designed features + SVM/KNN; end-to-end neural network (no imposed features).
- 60,000 training / 10,000 test images. The test set must stay unseen during training, otherwise the score is too optimistic (overfitting).

### 4.2 Loss function (**손실 함수**)
- A loss measures how bad the output is; training lowers it. Lower is better (it is an error, not a score).
- SSE (eq. 4.1), checked by hand: 0.0975 (answer 2 with y = 0.6) and 0.5975 (answer 7 with y = 0.6). The ½ × Σ(y − t)² formula is SSE, not MSE (MSE divides by N).
- **교차 엔트로피 오차** (cross-entropy error, eq. 4.2): with one-hot t, only the correct class remains: E = −log(y of the correct class).
  - Reference values: y = 1.0 → 0; 0.9 → 0.105; 0.6 → 0.511; 0.1 → 2.303; 0.01 → 4.605.
  - The book plots log y (from −∞ up to 0). The loss is its sign flip −log y (from +∞ down to 0). The minus sign makes E ≥ 0, with 0 for a perfect network.
  - Slope of −log y is −1/y: −1 at y = 1, −10 at y = 0.1, −100 at y = 0.01. A confident wrong network gets a steep slope, so a strong correction.
- My code: SSE 0.0975 / 0.5975; CEE 0.511 / 2.3026 on the same cases. CEE separates good and bad cases more strongly.
- **미니배치 학습** (mini-batch learning, 4.2.3): the loss is the mean over N images. Dividing by N makes batches of different sizes comparable. A random draw avoids a biased batch and approximates the loss over all 60,000 images.
- 4.2.4: labels given as numbers (t = [2, 7]) instead of one-hot. Expected result on the 2-image example: (0.511 + 2.303) / 2 ≈ 1.407. (Function still to write, see below.)

### 4.2.5 Why not accuracy as the loss
- Accuracy = correct / total is a staircase: a small weight change rarely flips an argmax, so the slope is 0 almost everywhere, and w ← w − η × dL/dw leaves w unchanged.
- Confidence versus decision: confidence = y of the correct class (e.g. 0.6); decision = the argmax. Accuracy sees only the decision; the loss sees the confidence (0.6 → 0.61 lowers E from 0.511 to 0.494).
- Same reason for step versus sigmoid: the step is flat (slope 0); the sigmoid is smooth (h(0.5) ≈ 0.6225, h(0.6) ≈ 0.6457).
- The gradient gives the direction and relative size of each correction; the **학습률** (learning rate) η sets how far we move. η is chosen, not computed.

### 4.3 Numerical derivative (**수치 미분**)
- Centred difference is more precise than the simple one: the simple one measures the slope at x + h/2, the centred one at exactly x. Example: f = x² at x = 3, h = 0.1: 6.1 (simple) versus 6.0 (centred), true value 6.
- Experiment with f(x) = 0.01x² + 0.1x (true slopes 0.2 at x = 5, 0.3 at x = 10):
  - h = 1e-4 → about 0.2 and 0.3 (good; the book's choice);
  - h = 1e-10 → 0.2000000165 and 0.3000000248;
  - h = 1e-15 → 0.1665 and 0.6661 (wrong: rounding noise);
  - h = 1e-50 → 0.0 (x + h rounds to x).
- Lesson: h neither too large nor too small. A float keeps about 16 digits; the larger f(x), the coarser the grain, so the error is larger at x = 10.

### 4.3.3 Partial derivative (**편미분**, to check on the page)
- Slope along one input, the others frozen. f = x0² + x1² at (3, 4): ∂f/∂x0 ≈ 6.00000000000378, ∂f/∂x1 ≈ 7.999999999999119 (true 6 and 8).
- ∂f/∂x0 = (change in f) / (change in x0): the same ratio as the code. ∂ means the other inputs stay frozen.
- Not used to train real networks (2 forward passes per weight: about 79,520 for 39,760 parameters). Backprop (chapter 5) is used instead; the numerical gradient checks it (gradient check).

### 4.4 Gradient (**기울기**)
- Vector of all partial derivatives: ∇f = (∂f/∂x0, ∂f/∂x1).
- My numerical_gradient on f = x0² + x1²: (3,4) → [6, 8]; (0,2) → [0, 4]; (3,0) → [6, 0].
- The gradient points where f rises fastest; −∇f where it falls fastest.
- function_2 takes one array x and reads x[0], x[1], because numerical_gradient calls f(x) with the whole array.
- Demonstration (session 4): why we step along −∇f, not +∇f.
  - f = x0² + x1² is a bowl; the bottom is (0, 0), f = 0. At (3, 4): f = 9 + 16 = 25. Gradient there: (6, 8).
  - Small step: 0.1 × (6, 8) = (0.6, 0.8).
  - Along +∇f: (3.6, 4.8) → 12.96 + 23.04 = 36 (f goes up).
  - Along −∇f: (2.4, 3.2) → 5.76 + 10.24 = 16 (f goes down).
  - Same at (−3, −4): ∇f = (−6, −8); a step along it gives (−3.6, −4.8), f = 36: up again, away from the origin. The rule does not depend on the sign of the coordinates.
  - At (0, 0): ∇f = (0, 0), the slope is flat, no more movement. That is the minimum training looks for.
  - In plain words: the gradient always points uphill; to go down, move the opposite way.

### 4.5.1 Reading the sign of the slope (the hill example)
- The slope answers one question: "if I increase w, what does the loss do?"
- Measured: L(0.4) = 1.00 and L(0.6) = 0.90, with w = 0.5 and h = 0.1.

```
loss
1.00 |  ●                 (w = 0.4)
     |      \
0.95 |        \           (w = 0.5, where we are; assumed on a straight line)
     |          \
0.90 |             ●      (w = 0.6)
     +---------------------  w
       0.4     0.5     0.6
```

- slope = (0.90 − 1.00) / (2 × 0.1) = −0.5.
  - Minus sign: the loss goes down when w goes up, so increase w.
  - 0.5: how fast. If w goes up by 0.1, the loss drops by about 0.05.
- Update with η = 0.1: w = 0.5 − 0.1 × (−0.5) = 0.55. Subtracting η × slope always moves against the slope.
- Picture: walking on a hill in fog. If the ground goes down ahead, step forward; if it goes up, step back.

### 4.5.1 The three sizes of TwoLayerNet (hyperparameters)
- `input_size`: number of values in one input example. Imposed by the data. MNIST: 28 × 28 = 784. Colour image 32 × 32 with 3 channels: 32 × 32 × 3 = 3072 (do not forget the channels).
- `hidden_size`: number of neurons in the hidden layer. Chosen by you: a hyperparameter, like η. The book uses 50 for MNIST.
- `output_size`: number of output neurons, one per class. Imposed by the problem. MNIST: 10. Five categories: 5 (not 4: indices 0 to 4 make five classes).
- Picture: image (input_size) → hidden layer (hidden_size) → output (output_size).
- Why hidden_size = 1 is a bad choice: the whole image would have to pass through a single number; almost all the information is lost.
- Choosing hidden_size in practice:
  1. Start from a common value (64, 128, 256; powers of 2 by habit).
  2. Train with a few values (e.g. 50, 100, 200).
  3. Compare the scores on **validation data**, not on test data, and keep the best.
  - Too small: not enough capacity. Too large: slow, and risk of memorising instead of generalising.
  - Why not the test data: choosing on test makes test "seen", so its score is too optimistic. The book covers this later (chapter 6, to check).
- Example (3072 inputs, 5 classes, hidden_size = 128): W1 (3072, 128), b1 (128,), W2 (128, 5), b2 (5,). W: small random values × 0.01; b: zeros.

## Formulas
- Gradient: ∇f = (∂f/∂x0, ∂f/∂x1)
- SSE: E = ½ × Σₖ (yₖ − tₖ)²
- Cross entropy: E = −Σₖ tₖ × log yₖ
- Mini-batch cross entropy: E = −(1/N) × Σₙ Σₖ tₙₖ × log yₙₖ
- Update rule: w ← w − η × ∂L/∂w
- Simple difference: (f(x + h) − f(x)) / h
- Centred difference: (f(x + h) − f(x − h)) / (2h)

## Code pointers
- `chapters/chapter-04/code/` (empty for now; the SSE/CEE code lives in the notebook).
- To do:
  - write `cross_entropy_error(y, t)` for t given as numbers, test on the 2-image example (≈ 1.407);
  - test `np.log(0)` and say how to avoid it.
- To restate in own words: the minus sign in eq. 4.2; gradient versus learning rate in one sentence.
- Korean terms to check on the book page (not in glossary.md yet): **범용 능력** (generalization), **오차제곱합** (SSE, eq. 4.1). Note: glossary.md lists **평균 제곱 오차** (MSE), but eq. 4.1 is SSE: check which term the book uses.
