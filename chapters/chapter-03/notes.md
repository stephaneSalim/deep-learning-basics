# Chapter 03 — Neural network (**신경망**)

## Key concepts
- Stacking linear layers gives one multiplication: two layers of 2x on x = 3 give 12 = 3 × 4. The hidden layer adds nothing.
- Step versus **시그모이드 함수** (sigmoid): the step gives no direction for correction; a smooth function gives a slope, so we know which way to correct.
- **ReLU**: 2x of −2 gives −4, ReLU(−2) gives 0. So ReLU is not a multiplication. A ReLU neuron stuck with negative inputs stops learning (dead neuron).
- `np.array([...])` holds only the listed numbers; `np.arange(start, stop, step)` builds a series and excludes stop.
- A matrix product computes all the neuron sums of a layer. Shape rule: inner dimensions must match; the result has the outer ones, e.g. (2 × 3) × (3 × 2) → (2 × 2).
- **순전파** (forward pass), 3 layers: a = dot(input, W) + b; z = sigmoid(a) for hidden layers; identity function for the output. Shapes: x (2,) → a1 (3,) → a2 (2,) → y (2,). `init_network` keeps weights and biases in one dictionary.
- MNIST: 60,000 training and 10,000 test images, 28 × 28 grayscale, labels 0 to 9. `flatten=True` gives (60000, 784). `normalize=True` divides the pixels by 255.
- Inference: weights loaded from `sample_weight.pkl`; prediction = argmax of the output (softmax not needed for argmax).
- **배치** (batch): slicing x[i:i+100] gives a batch; argmax with axis=1 gives one prediction per row. Same accuracy, faster.
- Accuracy on the test set is 0.9352 (training data: 0.9358); it matches the book.

## Formulas
- a = X·W + B (matrix product plus bias).

## Code pointers
- `chapters/chapter-03/code/chapter03_exercises.ipynb`; `dataset/`, `common/` imported once `sys.path` reaches the project root.
- To restate in own words (see `questions/questions.md`): identity function and **소프트맥스 함수** (softmax) at the output, why softmax is needed for training and not for prediction, meaning of each letter in A = XW + B, why train/test accuracy differ.
