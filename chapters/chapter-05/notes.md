# Chapter 05 — Backpropagation (**오차역전파법**, term to check on the book page)

Status (2026-12-19): revision 1 (theory) done for 5.1 to 5.7; revision 2 (code) done for all layers,
TwoLayerNetBP, gradient check and a short training run. Not done: 10,000-iteration run + loss curve,
revision 3 (extension), 5-question self-test.

Personal notes, written from the session; not copied from the book. Numbers marked "measured" come
from the learner's own notebook.

## Why this chapter (bridge from chapter 4)

- Numerical gradient: 2 forward passes per parameter. TwoLayerNet (784, 50, 10) has 39,760 parameters,
  so about 79,520 forward passes for ONE update. Too slow.
- Backpropagation: 1 forward pass + 1 backward pass gives all 39,760 slopes at once.
- The numerical gradient is not thrown away: it becomes the reference to check backprop (gradient check).

## Starting point: the untrained network (chapter 4 code, measured)

- TwoLayerNet(784, 50, 10): W1 (784, 50), b1 (50,), W2 (50, 10), b2 (10,).
- predict on x (100, 784) → y (100, 10): one row per image, one column per digit; each row sums to 1.
- y ≈ 0.1 for every class. Why: weights × 0.01 are tiny, so the 10 scores are almost equal (≈ 0);
  softmax of 10 equal scores: exp(0) = 1 each, sum 10, each yₖ = 1/10.
- Loss ≈ 2.30 (measured 2.3012, 2.3072, 2.3043) = −log(0.1) = 2.303: the loss of a random guesser
  over 10 classes. Training must bring it below 2.30; a very different start value signals a bug.
- Accuracy ≈ 0.1 (measured 0.06 on 100 random images; normal spread around 0.1 with so few images).

## Key concepts

### Derivative of a product (found by the learner with a table)

- y = x × w, x = 3 fixed: w = 2, 3, 4 → y = 6, 9, 12. y rises by 3 = x each time. So ∂y/∂w = x.
- w = 2 fixed: x = 3, 4, 5 → y rises by 2 = w each time. So ∂y/∂x = w.
- Rule: in a multiplication, the slope along one input is THE OTHER input.

### 5.1 Computational graph (**계산 그래프**, term to check)

- A drawing of the calculation: nodes = operations, arrows = values.
- Apple example: 2 apples at 100, tax 1.1.

```
100 ──→ [ × ] ──→ 200 ──→ [ × ] ──→ 220
          ↑                 ↑
          2                1.1
```

- Left to right = forward pass (like predict).

### 5.2 Chain rule (**연쇄법칙**, term to check)

- Two steps in a row, x = 3, w = 2:

```
x = 3 ──→ [ × ] ──→ y = 6 ──→ [ × ] ──→ L = 24
            ↑                   ↑
          w = 2                 4
```

- Table found by the learner: w = 2 → L = 24; w = 3 → y = 9 → L = 36. L rises by 12 = 3 × 4.
- L does not see w directly; it goes through y. So the effects multiply.
- Backward pass, right to left, start from 1:
  - out of "× 4": 1 × 4 = 4 = ∂L/∂y
  - out of "x × w", w side: 4 × x = 4 × 3 = 12 = ∂L/∂w
  - out of "x × w", x side: 4 × w = 4 × 2 = 8 = ∂L/∂x (done alone by the learner)
- Each node takes what arrives from the right (dout), multiplies by its OWN local slope, passes it left.
  No node needs to know the whole network: that is why it is fast.

### 5.3 Add and multiply nodes

| Node | Forward | Backward (dout = what arrives from the right) |
|---|---|---|
| add | z = x + y | x gets dout × 1, y gets dout × 1 (passes unchanged) |
| multiply | z = x × y | x gets dout × y, y gets dout × x (swap) |

- Add example: z = x + y, x = 3, y = 5. x + 1 → z + 1; y + 1 → z + 1. If 10 arrives, both get 10.

### 5.4 Simple layers in code (MulLayer, AddLayer)

- Each node becomes a class with `forward` and `backward`.
- MulLayer must KEEP x and y in `self` during forward, because backward needs "the other input" but
  only receives dout. AddLayer keeps nothing (slope always 1).
- Apple test (measured): forward 220.00000000000003 (float precision, like 6.00000000000378 in ch. 4);
  backward dapple = 2.2, dapple_num = 110, dtax = 200.
  - Tax node (kept 200 and 1.1), dout = 1: toward 200 → 1 × 1.1 = 1.1; toward tax → 1 × 200 = 200.
  - Apple node (kept 100 and 2), dout = 1.1: toward price → 1.1 × 2 = 2.2; toward count → 1.1 × 100 = 110.
  - In words: price +1 → pay 2.2 more; one more apple → pay 110 more; tax +1 → pay 200 more.
- Bug met: dx = dout × self.x (should be self.y) gave 20000 20000 200. The error of the tax node was
  propagated to the left: backprop transmits what it receives, mistakes included.
- In forward, the output of one node becomes the input of the next; in backward, what one node returns
  becomes the dout of the previous one.

### 5.5 Activation layers

**ReLU**

- Slope: x = 3 → ReLU 3, x = 4 → ReLU 4, changes by 1 → slope 1. x = −3 → 0, x = −2 → 0 → slope 0.
- Backward: x > 0 → returns dout unchanged; x ≤ 0 → returns 0. ReLU is a switch.
- Keeps a mask (x ≤ 0) from forward; uses `.copy()` so the original x is not modified.
- Test (measured): forward [2, −1, 3, −4] → [2, 0, 3, 0]; backward [5, 5, 5, 5] → [5, 0, 5, 0].
  The zeros are at the same places: off at forward = blocked at backward.
- Check question answered alone: x = [−2, 1, 1, −0.5], dout all 5 → [0, 5, 5, 0].
- Link to chapter 3: a neuron always off never receives a signal, so it never improves (dead neuron).

**Sigmoid**

- Slope = y × (1 − y), with y = the OUTPUT of forward. So Sigmoid keeps y, not x.
- Checked with chapter 4 values: h(0.5) ≈ 0.6225, h(0.6) ≈ 0.6457.
  Measured slope (0.6457 − 0.6225) / 0.1 = 0.232; formula 0.6225 × 0.3775 = 0.235. Close; the gap comes
  from the large step 0.1 (same idea as simple versus centred difference, ch. 4.3).
- Test (measured): forward [0, 0.5] → [0.5, 0.6225]; backward [1, 1] → [0.25, 0.235]; with dout = 4 →
  [1.0, 0.94] (answered alone).
- To remember:
  - max slope 0.25 (at y = 0.5): each sigmoid passes at best a quarter of the signal; with many layers
    the signal fades (comes back in chapter 6). ReLU passes it with slope 1.
  - y close to 0 or 1 (saturated) → slope ≈ 0 → the neuron almost stops learning.

| x | y (forward) | slope (backward) | reading |
|---|---|---|---|
| 0 | 0.5 | 0.25 | middle, steepest |
| 0.5 | 0.6225 | 0.235 | a bit right, lower |
| very large | ≈ 1 | ≈ 0 | saturated |

### 5.6 Affine and Softmax-with-Loss

**Affine** = Y = X·W + B = first line of predict. It is a multiply node (X·W) followed by an add node (+B).

- Gradients found from shapes (each gradient has the shape of its parameter, ch. 4.4.2).
  Example with a batch: X (100, 784), W (784, 50), dY (100, 50).
  - dW must be (784, 50): Xᵀ (784, 100) · dY (100, 50). The 100 images are summed inside the product.
  - dX must be (100, 784): dY (100, 50) · Wᵀ (50, 784).
  - dB must be (50,): sum of dY over axis 0. The same bias served all images, so it receives the sum of
    all their requests. Example: dY = [[1,2,3],[4,5,6]] → dB = [5, 7, 9].
- Affine keeps X (its input) for dW; W is already stored in the layer.
- Backward returns only dX; dW and db stay in the object and are collected later.
- Test (measured), x (4, 2), W (2, 3), dout = ones (4, 3): out (4, 3), dx (4, 2), dW (2, 3), db (3,);
  db = [4, 4, 4] (four rows of 1 summed).

**Softmax-with-Loss** = softmax (ch. 3) + cross-entropy error (ch. 4) in one layer. Last layer.

- Backward: dx = (y − t) / N. N = batch size (the loss is a mean, ch. 4.2.3). t must be one-hot.
- Example: y = [0.1, 0.6, 0.3], t = [0, 1, 0] → y − t = [0.1, −0.4, 0.3].
  Correct class negative → its score goes up (w ← w − η × slope); wrong classes positive → go down.
  Link to ch. 4.4.2: negative gradient on the correct-class column, positive elsewhere.
- Test (measured): x = [[0, 0, 0]], t = [[0, 1, 0]] → y = [1/3, 1/3, 1/3]; loss 1.0986 = −log(1/3)
  (random guess over 3 classes); dx = [0.333, −0.667, 0.333]. Sum = 0: what is taken from the wrong
  classes is given to the right one.
- Better network y = [0.1, 0.8, 0.1] → dx = [0.1, −0.2, 0.1]: weaker correction (answered alone).
- Perfect network y = t → y − t = 0 → no more learning: the minimum (like ∇f = 0 at (0, 0) in ch. 4).

### What each layer keeps (summary)

| Layer | Keeps in self | Local slope |
|---|---|---|
| Mul | x, y | the other input |
| Add | nothing | 1 |
| ReLU | mask (x ≤ 0) | 1 or 0 |
| Sigmoid | output y | y × (1 − y) |
| Affine | input X (W, b are its parameters) | dX = dY·Wᵀ, dW = Xᵀ·dY, dB = Σ dY (axis 0) |
| SoftmaxWithLoss | y, t | (y − t) / N |

Forward prepares, backward uses: without forward, backward would read None.

### 5.7 Assembling TwoLayerNetBP

```
x → [Affine1] → [Relu1] → [Affine2] → [SoftmaxWithLoss] → L
       W1, b1                W2, b2            t
```

- `__init__`: same 4 params; layers in an OrderedDict; Affine built with `self.params['W1']` etc. —
  the SAME arrays (label and box), so updating params updates the layers.
- predict: loop over layers, each output → next input (lastLayer not needed: argmax is enough).
- loss: predict + lastLayer.forward(y, t).
- gradient: 1) forward via loss; 2) dout = 1, lastLayer.backward, then layers reversed; 3) collect
  dW/db from Affine1 and Affine2.
- Shapes in the backward on (4, 3, 2), batch 5: SoftmaxWithLoss → (5, 2); Affine2 → (5, 3) + dW2 (3, 2),
  db2 (2,); Relu1 → (5, 3); Affine1 → (5, 4) + dW1 (4, 3), db1 (3,).

### 5.7.3 Gradient check (section number to check, measured)

- Net (4, 3, 2), x (5, 4), t one-hot (5, 2). Mean |backprop − numerical|:
  - W1 1.90e-10, b1 4.02e-10, W2 3.57e-10, b2 6.00e-08.
- Two completely different methods give the same gradient. A real bug would give about 0.1 or 1.
- Not exactly 0: step h = 1e-4 and float precision (~16 digits), as in ch. 4.3. b2 slightly larger:
  its gradients are bigger (next to y − t), so the rounding error is bigger too.
- If they disagree: suspect backprop first (hand-written layer by layer: transpose, axis=0 sum, mask,
  division by N), not the numerical gradient (one general formula, already checked in ch. 4).

### 5.7.4 Training with backprop (section number to check, measured)

- MNIST, normalize=True, one_hot_label=True (needed by SoftmaxWithLoss).
- TwoLayerNetBP(784, 50, 10), 1,000 iterations, batch 100, learning rate 0.1, 600 iterations per epoch.
- Loop: random mini-batch (np.random.choice) → gradient → params[key] −= lr × grad[key] → record loss;
  every 600 iterations, accuracy on full train and test.
- Results (train / test):
  - i = 0: 0.1002 / 0.0913 (random guess)
  - after 1 epoch: 0.9041 / 0.9053
- Train ≈ test: the network learned rules, did not memorise (generalization, no overfitting).
- Link to ch. 3: 93.5 % there with weights given by the book; here 90 % with weights found by the
  network itself from random, after one epoch.

## Formulas

- Chain rule: ∂L/∂w = ∂L/∂y × ∂y/∂w (example: 4 × 3 = 12)
- Multiply node: z = x × y → ∂z/∂x = y, ∂z/∂y = x
- Add node: z = x + y → ∂z/∂x = 1, ∂z/∂y = 1
- ReLU: slope 1 if x > 0, 0 if x ≤ 0
- Sigmoid: y = 1 / (1 + exp(−x)); slope y × (1 − y)
- Affine: Y = X·W + B; dX = dY·Wᵀ; dW = Xᵀ·dY; dB = Σ dY over the batch (axis 0)
- Softmax-with-Loss: dx = (y − t) / N
- Update (ch. 4): w ← w − η × ∂L/∂w

## Code pointers

- `chapters/chapter-05/code/chapter05_exercises.ipynb` (learner's code):
  - TwoLayerNet (ch. 4 revision 2: __init__, predict, loss, accuracy, numerical_gradient)
  - MulLayer, AddLayer, apple test
  - Relu, Sigmoid, Affine, SoftmaxWithLoss and their tests
  - TwoLayerNetBP (with gradient), gradient check, training loop (5.7.4)
- `common/gradient.py` copied from `Ref/common/` (numerical_gradient that works on matrices).
- Reference (read-only): `Ref/ch05/` (buy_apple.py, layer_naive.py, gradient_check.py,
  train_neuralnet.py, two_layer_net.py).

## Still to do

- 5.7.4 with 10,000 iterations; plot train_loss_list (starts near 2.30) and train/test accuracy.
- Revision 3 (extension), e.g. Sigmoid instead of ReLU in TwoLayerNetBP, or another learning rate.
- 5-question self-test without notes.
- Restate without notes: what each layer keeps and why; sigmoid slope; Affine gradients from shapes;
  (y − t)/N and why t must be one-hot.
- Check on the book page: 계산 그래프, 연쇄법칙, 오차역전파법; section numbers 5.7.3 / 5.7.4; ReLU or
  sigmoid in the book's TwoLayerNet; the book's gradient-check reference values.
