# Journal

One entry per session. Keep each entry short.

## Entry template

### YYYY-MM-DD, chapter X, session N
- Understood:
- Blocked on:
- Question for next session:


### 2026-10-13, chapter 1, session 1
- Understood:
  - `if`, `for`, `def`; the difference between `print` (shows a value) and `return` (gives a value back to the caller).
  - Indentation defines the blocks. I got an IndentationError once.
  - `import numpy as np`; `np.array` is not the same as a Python list (operations apply element by element).
- Blocked on:
  - why my function printed `None`.
- Question for next session:
  - when should I use `return` instead of `print`?

### 2026-10-13, chapter 2, session 1 (revision 1: theory)

- Understood:
  - A perceptron takes inputs, multiplies each by a weight, adds them up, and outputs 0 or 1 by comparing the sum with a threshold.
  - With w1 = 0.5, w2 = 0.5 and threshold theta = 0.7, the output is 0 0 0 1 for (0,1), (1,0), (0,1), (1,1). That is AND: one input at 1 gives a sum of 0.5, which is not enough, and both inputs at 1 give 1.0, which is enough.
  - With the same weights and theta = 0.4, the output is 0 1 1 1. That is OR. Only the threshold changed, and the gate changed with it.
  - The tests in the code are `tmp <= theta` and `tmp > theta`, which is equivalent to a bias b = -theta (to be verified).
- Blocked on:
  - NAND: weights and threshold not found yet.
  - XOR and the limits of a single perceptron: not started.
  - The bias question: is b = -0.7 exactly equivalent to my theta = 0.7? Not checked yet.
- Question for next session:
  - Why can a single threshold change turn AND into OR, and what does that tell us about the role of the weights?


### 2026-10-14, chapter 2, session 2 (revision 1: theory, 2.3.2 to 2.5)

- Understood:
  - The threshold can be rewritten as a bias: b = -theta. The rule becomes "sum + b > 0 gives 1".
  - Weights set the influence and sign of each input. A weight of 0 makes an input have no effect on the output.
  - `np.sum(w*x) + b` is the weighted sum plus bias: `w*x` multiplies element by element, `np.sum` adds them, `+ b` adds the bias. For x = [1, 1], w = [0.5, 0.5], b = -0.7, the result is 0.3, so the output is 1.
  - XOR is 1 when the inputs differ. One straight line cannot separate its outputs.
  - Two hidden gates can make XOR: s1 = NAND(x1, x2), s2 = OR(x1, x2), then AND(s1, s2). Intermediate outputs make the problem separable.
  - A non-linear transformation between layers is needed; with a linear function, stacking layers gives no benefit.
- Blocked on:
  - The shape of the XOR zone with two straight lines (2.4.2): not answered yet.
  - Verifying one row of the XOR table by hand (x1 = 1, x2 = 1): not done yet.
  - Why f(x) = 2x would make the hidden layer useless: answered in chapter 03 session 1 (see below).
  - Code: the line `w = np.array(0.5, 0.5)` must use square brackets; the notebook cell still shows an old output and must be re-run.
- Question for next session:
  - In your own words: why does the hidden layer make XOR possible, when one perceptron could not do it?


### 2026-10-14, chapter 3, session 1 (revision 1: theory, 3.1.3 to 3.2.7)

- Understood:
  - Stacking linear layers gives one multiplication: two layers of 2x on x = 3 give 12 = 3 x 4. The hidden layer adds nothing.
  - Step versus sigmoid: the step function gives no direction for correction (its output does not move for small weight changes); a smooth function gives a slope, so we know which way to correct. Stated in own words: increase the sum to move the output toward 1.
  - ReLU: 2x of -2 gives -4, ReLU(-2) gives 0. Different results, so ReLU is not a multiplication.
  - `np.array([...])` contains only the listed numbers; `np.arange(start, stop, step)` builds a series and excludes stop. Fixed the sigmoid plot by switching to `np.arange`.
  - Raised the risk himself: a ReLU neuron stuck with negative inputs stops learning (dead neuron). Confirmed after explanation.
- Explained by Claude, not yet answered by the learner:
  - Step function at x = 0 gives 0 because the test is `x > 0` (strict).
  - Sigmoid at x = 0 gives 0.5.
  - Gradient vanishing with sigmoid (slope at most 0.25) and why ReLU keeps slope 1 for positive inputs.
  - 3.2.6: three stacked c*x layers equal a*x with a = c^3.
- Blocked on:
  - ReLU(ReLU(-3)): not answered; the learner set it aside.
  - Explaining in own words why a non-linear function lets layers create new decision rules.
  - Self-test (5 questions) for chapter 03 not yet done.
- Question for next session:
  - Explain in your own words, without the formula: why does ReLU(ReLU(-3)) differ from a single 2x layer, and what does a non-linear function add between two layers?


### 2026-10-16 to 2026-10-22, chapter 3, session 2 (revision 1: theory, 3.3 to 3.4.2)


- Understood:
  - I learned how to multiply two matrices by hand and in the notebook using `np.dot()`.
  - I also learned the shape compatibility rule: the inner dimensions must match for the multiplication to be possible. The result has the outer dimensions: (2 × 3) × (3 × 2) → (2 × 2).

- Explained by Claude, not yet answered by the learner:
  - Matrix product: one operation computes all the neuron sums of a layer. Example: x = [1, 2] and W with 3 columns give [5, 11, 17]. Shape rule: (1 x 2) times (2 x 3) gives (1 x 3).
  - Notation on book page 3-16 (3.4.2): `w12(1)` is the arrow from input x2 to neuron 1 of the next layer. Layer output is A = XW + B, the matrix sum plus bias. Example with B = [1, 1, 1] gives [6, 12, 18].
- Blocked on:
  - The learner has not yet said in his own words what each letter of A = XW + B means.
  - The NumPy version of the matrix product has not been run yet in PyCharm.
- Environment (PyCharm, Windows): Python 3.14 virtual environment; project at `C:\Users\admin\deep-learning-basics`; code in `chapters/chapter-03/code/`. If `ModuleNotFoundError: No module named 'numpy'` appears, check first that the interpreter is the virtual environment's. Run with right-click on the file, or Shift + F10.
- Question for next session:
  - If an input has 4 values and the layer has 3 neurons, what is the shape of W, and why?

### 2026-10-27, chapter 3, session 3 (revision 1: theory, 3.3.3 to 3.4) : milestone

- Milestone: 3-layer network forward pass (3.4) written by hand, then coded in the notebook.
- Understood:
  - Each input feeds every neuron of the next layer; a matrix product computes a whole layer at once.
  - Forward pass: a = dot(input, W) + b; z = sigmoid(a) for hidden layers; identity function for the output.
  - Shapes through the network: x (2,) -> a1 (3,) -> a2 (2,) -> y (2,). Each step: inputs must match the rows of W.
  - init_network stores all weights and biases in one dictionary; forward reads them by key and returns y.
- Done in the notebook: the code is written; shapes were checked by reading it. The printed output of print(y) is not yet checked.
- Blocked on:
  - Predicting the shape of print(y) before running it (answer: (2,), two numbers).
  - Weights are not learned yet; the values of y have no meaning until chapter 4.
- Question for next session:
  - Why does the same forward function still work if x has shape (100, 2), and what changes in the output shape?

### 2026-10-27, chapter 3, session 4 (revision 1: theory, 3.5.1 to 3.5.4)

- Explained by Claude, not yet answered by the learner:
  - Output layer: identity function for regression (y = a); softmax for classification (probabilities that sum to 1). Example: a = [0.3, 2.9, 4.0] gives about [0.018, 0.245, 0.737].
  - Softmax overflow (3.5.2): exp of large numbers gives inf, then nan. Fix: subtract max(a) before exp; the result does not change.
  - Softmax properties (3.5.3): outputs in (0, 1), sum 1, order kept. For prediction, argmax is enough; softmax matters for training.
  - Number of output neurons (3.5.4): one per class in classification (10 for MNIST digits); one per value to predict in regression.
- Blocked on:
  - The learner has not yet explained in his own words why softmax is needed for training and not for prediction.
  - Overflow fix not yet coded.
- Question for next session:
  - For a 3-class problem, how many output neurons do you need, and what does argmax return for the scores [0.1, 2.0, 0.5]?

### 2026-10-28, chapter 3, session 5 (revision 1: 3.6.1 to 3.6.3, chapter closed)

- Understood:
  - MNIST: 60,000 training and 10,000 test images, 28 x 28 grayscale, labels 0 to 9. `flatten=False` gives x_train (60000, 1, 28, 28); `flatten=True` gives (60000, 784). t_train has shape (60000,).
  - `normalize=True` divides the pixels by 255, so values go from 0 to 1.
  - Index i of x and index i of t form one pair: an image and its label.
  - Inference (3.6.2): the trained weights are loaded from sample_weight.pkl. The prediction is argmax of the output; softmax is not needed for argmax.
  - Batch processing (3.6.3): slicing x[i:i+100] gives one batch; argmax with axis=1 gives one prediction per row. Same accuracy as the loop, and faster (2.27 s versus 1.13 s on the 60,000 training images).
  - Training versus test: accuracy on training data (0.9358) can overestimate generalization. On the test set the accuracy is 0.9352, which matches the book.
- Done in the notebook (the learner's own code):
  - Imports from `dataset` and `common` work once sys.path reaches the project root (three levels above `chapters\chapter-03\code`). Files copied to the project: `dataset/`, `common/`, and `sample_weight.pkl` in the code folder.
  - Errors met and fixed: `load_minst` typo; pickle file opened in text mode (must be binary); `get_data()` returned training data at first, corrected to test data.
- Not yet done or not yet reported:
  - The printed output of print(y) from session 3 has not been reported.
  - The learner has not yet explained in his own words why the train/test difference matters.
  - The first result (0.9039) was not reproduced with the current code; the current code gives 0.9352 on test.
- Chapter 03 closed. Five-question self-test (proposed for the start of chapter 04):
  1. Why must a non-linear activation sit between layers?
  2. For x (1 x 2) times W (2 x 3), what is the shape of the result and why?
  3. Why does argmax give the prediction without softmax?
  4. What changes in the forward function when x has shape (100, 784)?
  5. Why measure accuracy on test data rather than training data?
- Question for next session (chapter 04, revision 1):
  - Explain in your own words: why must accuracy be measured on test data, and what would go wrong if we measured it on training data only?

### 2026-10-30 to 2026-11-09, chapter 4, session 1 (revision 1: theory, 4.1 to 4.2.1) — imported from a claude.ai chat

- Source: pasted by the learner from a claude.ai project chat (the share link could not be read). Not checked line by line by Claude Code.
- Understood (as reported by that chat):
  - 4.1: three ways to find the rule: hand-written algorithm; hand-designed features + SVM/KNN; end-to-end neural network (no imposed features).
  - 4.1.2: 60,000 training / 10,000 test images; the test set must stay unseen during training, otherwise the score is too optimistic (overfitting named). The chat says this was explained in the learner's own words; the paste does not show that exchange.
  - 4.2: a loss function (손실 함수) measures how bad the output is; training lowers it.
  - 4.2.1: SSE (오차제곱합, eq. 4.1), checked by hand: 0.0975 (answer 2 with 0.6) and 0.5975 (answer 7 with 0.6).
- Correction: in the chat's first example (E = 0.1025) the formula is ½ × Σ(y − t)², which is SSE, not MSE. MSE divides by N, not by 2. Same idea, different name.
- Not answered yet: the vocabulary question on generalization (범용 능력). Check the exact term on the book page before adding it to glossary.md.
- Blocked on: chapter 3 open points (ReLU(ReLU(−3)), own-words explanation of non-linearity, 5-question self-test, A = XW + B not run in PyCharm).
- Note: that chat said chapters/chapter-03/notes.md does not exist; it exists in this repo. The two workspaces are out of sync.
- Next: 4.2.2 cross entropy error (eq. 4.2), then 4.2.3 mini-batch (eq. 4.3), 4.2.4, 4.2.5 (why not accuracy).
- Question for next session:
  - Why is accuracy a bad loss for training when a small weight change leaves it unchanged?

### 2026-11-09, chapter 4, session 2 (revision 1: theory 4.2.2 to 4.3, with code checks)

- Understood (key points the learner ended up retaining):
  - Why accuracy is a bad loss: accuracy = correct / total is a staircase. A small weight change rarely flips an argmax, so it stays at 93 % almost everywhere: slope 0, and w <- w - eta * dL/dw leaves w unchanged. The loss varies continuously with the weights, so its slope is not 0 and it shows which way to move.
  - Confidence versus decision (learner's own words, correct): confidence = y of the correct class (e.g. 0.6); decision = the argmax. Accuracy sees only the decision; the loss sees the confidence (0.6 -> 0.61 lowers E from 0.511 to 0.494).
  - Cross entropy (eq. 4.2): E = -Σk tk log yk. With one-hot t, every term with tk = 0 vanishes: E = -log(y of the correct class). Reference values: y=1.0 -> 0; 0.9 -> 0.105; 0.6 -> 0.511; 0.1 -> 2.303; 0.01 -> 4.605. Lower E is better (E is an error, not a score).
  - Curve: the book plots log y (rises from -inf to 0 and never goes above 0 for y in (0, 1]). The loss is its sign flip, -log y, which falls from +inf to 0. Slope of -log y is -1/y: -1 at y=1, -10 at y=0.1, -100 at y=0.01. A confident wrong network gets a very steep slope, hence a strong correction signal. The minus sign makes E >= 0 with 0 for a perfect network.
  - The learner's code, checked: SSE gave 0.0975 (right case) and 0.5975 (wrong case); CEE gave 0.511 and 2.3026 on the same cases. CEE separates good and bad more strongly (ratio about 4.5 versus about 6 for SSE, but with larger values). The indentation bug (lines after return never run) was fixed by the learner; he also added the import and printed the result.
  - Mini-batch (4.2.3): E = -(1/N) Σn Σk tnk log ynk is the mean over N images. Dividing by N makes batches of different sizes comparable. A random draw avoids a biased batch (the first 100 images may miss classes, and the same batch each step gives the same signal) and approximates the loss over the 60,000 images.
  - 4.2.4: with labels given as numbers (t = [2, 7]) instead of one-hot, take y[n, t[n]] for each n. Row indices: np.arange(N), with N = y.shape[0]. Column indices: t itself. Expected on the 2-image example: (0.511 + 2.303) / 2 about 1.407. The learner first answered np.array (wrong: np.arange); the column index was explained by Claude.
  - 4.2.5: the step function (0 or 1) and accuracy are flat, so slope 0 and no signal; the sigmoid h(x) = 1 / (1 + exp(-x)) is smooth with a nonzero slope (h(0.5) about 0.6225, h(0.6) about 0.6457). Corrected confusions: the sigmoid does not "rank outputs among predefined answers" (that is softmax); the learning rate eta is chosen, not computed. The gradient gives the direction and relative size of each correction; eta sets how far we move: w <- w - eta * slope.
  - Numerical derivative (4.3): the centred difference (f(x+h) - f(x-h)) / (2h) is more precise than the simple one (f(x+h) - f(x)) / h. Reason: the simple one measures the slope at the midpoint x + h/2; the centred one at exactly x. Example: f = x² at x=3, h=0.1: 6.1 versus 6.0 (true value 6).
  - Experiment with f(x) = 0.01x² + 0.1x (true slopes 0.2 at x=5, 0.3 at x=10): h=1e-4 gives about 0.2 and 0.3; h=1e-10 gives 0.2000000165 and 0.3000000248; h=1e-15 gives 0.1665 and 0.6661 (wrong, noise); h=1e-50 gives 0.0 (x+h rounds to x). Lesson: h must be neither too large nor too small; the book uses 1e-4. The learner first said "beyond 1e-15 we get 0"; corrected: 1e-15 gives wrong values, only 1e-50 gives 0. A float keeps about 16 digits; the larger f(x) is (f(10)=2.0 versus f(5)=0.75), the coarser the grain, so the rounding error is larger at x=10 (explained by Claude).
- Blocked on:
  - cross_entropy_error for t given as numbers: not written; the column index (t) was not found by the learner.
  - np.log(0): not tested; what happens if y = 0.0 on the correct class (log 0 = -inf).
  - Own-words answers still missing: the minus sign in eq. 4.2; gradient versus learning rate in one sentence.
  - Chapter 3 open points still unanswered (ReLU(ReLU(-3)), non-linearity in own words, 5-question self-test, A = XW + B).
  - Terms to check on the book page before adding to glossary.md: the Korean term for the step function and for numerical differentiation (not recorded; do not invent).
  - Stanford CS229 and MIT 6.S191 links (via Class Central) were suggested but not opened by anyone: unverified references.
  - Untitled.ipynb at the project root: not committed, purpose not known.
- Question for next session:
  - Write cross_entropy_error(y, t) for t given as numbers (no one-hot), test it on the 2-image example (expected about 1.407), and say what np.log(0) prints and how you would avoid it. Then continue with 4.3 (partial derivatives).

### 2026-11-29, chapter 4, session 3 (revision 1: theory 4.3.3 to 4.4)

- Understood:
  - Partial derivative (4.3.3): slope of a multi-input function along one input, the others frozen. Coded function_tmp1 (x1 fixed at 4) and function_tmp2 (x0 fixed at 3) for f = x0² + x1² at (3, 4): 6.00000000000378 and 7.999999999999119 (true values 6 and 8).
  - Why numerical differentiation is not used for training: 2 forward passes per weight (about 79,520 for the 39,760-parameter 2-layer net per step). Real frameworks use backpropagation (chapter 5). The numerical gradient serves to check backprop (gradient check) and to understand what a gradient is.
  - Notation ∂f/∂x0: a ratio (change in f) / (change in x0), exactly what the code computes; ∂ means the other inputs stay frozen.
  - Gradient (4.4): vector of all partial derivatives. Wrote numerical_gradient(f, x) and function_2(x) (takes one array, uses x[0] and x[1]) himself: (3,4) -> [6, 8], (0,2) -> [0, 4], (3,0) -> [6, 0]. The gradient points where f rises fastest; -gradient where it falls fastest (explained by Claude).
- Blocked on:
  - Called function_tmp1 instead of function_tmp2: correct value (8) by coincidence. Fixed.
  - numerical_diff not defined in the chapter 4 notebook (cells only see what ran in the same notebook). Fixed.
  - Recurring: calls indented under the function after return, so never run. Same bug as session 2. Fixed.
  - In a notebook only the last line of a cell displays; print() needed for several results.
  - function_2 had to take one array, not two numbers: needed two hints.
- Not answered yet:
  - Why 6.00000000000378 and not exactly 6.0 (hint: float precision and h).
  - Which direction lowers f at (3, 4): (+6, +8) or (-6, -8), and why? What is the gradient at (0, 0), and what does it mean for learning?
  - If backprop and the numerical gradient disagree, which one to suspect first?
  - Still open from session 2: cross_entropy_error with t as numbers, np.log(0).
- Unverified: torch.autograd.gradcheck cited from memory, not checked in the docs. Korean terms 편미분 and 기울기 to check on the book page.
- Question for next session:
  - At (3, 4), which direction lowers f, and why? Then start 4.4.1 gradient descent.

### 2026-11-29, chapter 4, session 4 (revision 1: theory 4.4 to 4.4.2)

- Understood:
  - Why step along −∇f (demonstration recorded in notes.md, 4.4): f = x0² + x1² at (3, 4), f = 25, ∇f = (6, 8). Step 0.1 × ∇f: along + → (3.6, 4.8), f = 36 (up); along − → (2.4, 3.2), f = 16 (down). The learner's test at (−3, −4): ∇f = (−6, −8), a step along it gives f = 36, so up again. The gradient always points uphill, whatever the signs. At (0, 0), ∇f = 0: flat, the minimum.
  - Gradient descent (4.4.1), explained by Claude: x ← x − η∇f. From (3, 4) with η = 0.1: f = 25 → 16 → 10.24 → 6.55; each step multiplies x by 0.8, and the steps shrink on their own near the bottom. η = 10 diverges (x ← −19x); η = 1e-10 barely moves. η is a hyperparameter (chosen, not learned). Limits: local minima, plateaus and saddle points.
  - Gradient for a network (4.4.2), explained by Claude: ∂L/∂W has the same shape as W. Example computed in the venv: x = [0.6, 0.9], t = [0, 0, 1], W 2×3 → L = 0.956; one update with η = 0.1 → L = 0.889. Negative gradient on the correct-class column, so those weights go up; positive on the wrong classes, so those go down. Larger input → larger gradient on its row.
- Blocked on:
  - The direction question at (3, 4): the learner first read his (−3, −4) test as "the same direction lowers f too", then asked for the answer. Claude explained; the learner says he understood but has not restated it in his own words.
  - The learner asked to stop the guiding questions this session: 4.4.1 and 4.4.2 were explained by Claude, not found by the learner.
- Unverified: Korean terms 경사 하강법 and 하이퍼파라미터 (check on the book page).
- Question for next session:
  - In one sentence, without notes: why do we subtract η × gradient rather than add it? Then revision 2: write gradient_descent and the simpleNet gradient yourself (reference Ref/ch04/gradient_method.py and gradient_simplenet.py), or go on to 4.5.

### 2026-12-12 to 2026-12-13, chapter 4, session 5 (revision 1: theory 4.5)

- Understood:
  - Shapes of the two-layer net (answered correctly): W1 (784, 50), b1 (50,), W2 (50, 10), b2 (10,); 39,760 parameters.
  - predict: x (100, 784) -> y (100, 10); sigmoid on the hidden layer, softmax on the output.
  - Accuracy, built step by step: argmax with axis=1 on y and t, compare, then average. [1, 0, 2] vs [1, 2, 2] -> 2/3.
  - Sign of the slope (hill example): positive slope, so w goes down: 0.5 - 0.1 x 1 = 0.4.
  - One epoch = 60,000 / 100 = 600 iterations.
  - Own words, correct: the test shows whether the network learned or only memorised; generalization is applying learned rules to what was never seen.
- Blocked on:
  - What y and t are had to be explained again (network answer versus true label).
  - argmax(axis=1) needed a row-by-row explanation before it was solid.
  - The last step of accuracy (sum and divide, np.mean) was explained by Claude.
  - Computing a slope from two loss values and reading a negative sign were explained by Claude.
  - The TwoLayerNet code is not written.
- Question for next session:
  - Exercise: write TwoLayerNet.__init__ (4.5.1) and print the four shapes for (784, 50, 10).

### 2026-12-13 to 2026-12-18, chapter 4, session 6 (revision 2: code, 4.5.1 TwoLayerNet.__init__)

- Understood:
  - The three sizes: input_size is imposed by the data (MNIST 784; colour 32 × 32 × 3 = 3072), output_size is imposed by the problem (one neuron per class), hidden_size is chosen (a hyperparameter). Recorded in notes.md, 4.5.1.
  - Choosing hidden_size: start from a common value (64, 128, 256), try a few, compare on validation data (not test). hidden_size = 1 squeezes the whole image into one number.
  - Plan for __init__, written in own words and correct: W1 = random (input_size, hidden_size) × 0.01; b1 = zeros (hidden_size,); W2 = random (hidden_size, output_size) × 0.01; b2 = zeros (output_size,).
  - Why W is random and b is zero (explained by Claude): identical weights would make all neurons compute the same thing forever.
  - __init__ code written in the notebook: self.params dict, four keys, np.random.randn and np.zeros.
- Blocked on:
  - Self-test (3072 inputs, 5 classes): first answer 1024 / 3 / 4 (forgot channels, took channels for hidden_size, counted indices 0 to 4 as 4). Second answer: 3072 and 5 correct, hidden_size = 1 (still seen as computed, not chosen).
  - The b plan first said "random"; corrected to zeros after a hint.
  - The __init__ code was not run. Known bugs to fix before running: `__file__` does not exist in Jupyter and '..' goes up one level only (use the chapter 3 version, three levels up); typo `comment.gradient` (common); `* /` is a SyntaxError.
  - No shape test written; shape prediction for (784, 50, 10) not given.
  - predict: plan not started.
- Question for next session:
  - Fix the three bugs, run __init__ and print the four shapes. Then write the predict plan in French, one line per step, with the shape of each step for x (100, 784).

### 2026-12-18 to 2026-12-19, chapter 4 revision 2 + chapter 5, session 1 (revision 1: theory 5.1 to 5.7; revision 2: code)

- Understood:
  - Ch. 4 revision 2: wrote TwoLayerNet (__init__, predict, loss, accuracy, numerical_gradient) in the chapter 5 notebook. Shapes checked: W1 (784, 50), b1 (50,), W2 (50, 10), b2 (10,); predict on x (100, 784) gives (100, 10). Untrained net: y about 0.1 per class (equal scores, softmax gives 1/10), loss 2.30 = −log(0.1), accuracy about 0.1 (0.06 on 100 images).
  - Derivative of a product found by the learner with numbers: y = x × w → ∂y/∂w = x, ∂y/∂x = w.
  - Chain rule (5.2), found with a table: L = 4 × (x × w), x = 3, w = 2 → forward y = 6, L = 24; backward ∂L/∂y = 4, ∂L/∂w = 4 × 3 = 12, ∂L/∂x = 4 × 2 = 8 (x side done alone).
  - Computational graph (5.1): apple example 100 × 2 × 1.1 = 220. Backward = start from 1 at the end, multiply by each node's local slope.
  - Add node passes dout unchanged (1, 1); mul node swaps inputs.
  - Code written and tested: MulLayer (2.2, 110, 200), AddLayer (8; (10, 10)), Relu (mask; [2,0,3,0] / [5,0,5,0]), Sigmoid (keeps y; [0.5, 0.6225] / [0.25, 0.235]), Affine (shapes (4,3) (4,2) (2,3) (3,), db = [4,4,4]), SoftmaxWithLoss (1.0986 = −log(1/3); dx = [0.333, −0.667, 0.333]).
  - Theory (explained by Claude, checked with questions): sigmoid slope y(1−y), max 0.25, saturation; Affine dX = dY·Wᵀ, dW = Xᵀ·dY, dB = sum over axis 0 (found from shapes); SoftmaxWithLoss backward (y − t)/N, y = t gives 0 (no more learning).
  - 5.7: TwoLayerNetBP assembled (OrderedDict, layers reversed for backward). Gradient check on (4, 3, 2): mean differences W1 1.9e-10, b1 4.0e-10, W2 3.6e-10, b2 6.0e-8.
  - Answer to the open question: if backprop and numerical gradient disagree, suspect backprop first (hand-written per layer; numerical is one general formula, already checked).
  - 5.7.4: training with backprop, 1000 iterations, lr 0.1, batch 100: accuracy train/test 0.100/0.091 → 0.904/0.905 after 1 epoch. Train ≈ test: generalization, no overfitting.
  - Full detailed notes in chapters/chapter-05/notes.md.
- Blocked on:
  - Recurring (3rd and 4th time): code after `return` or inside a loop by indentation (test lines inside `loss`; `grads` block inside the `for` in `gradient`).
  - Name inconsistencies causing errors: `doubt`/`dout`, `lastlayer`/`lastLayer`, `affine1`/`Affine1`, `lerning_rate`/`learningrate`, `train_lost_list`/`train_loss_list`.
  - `__file__` does not exist in a notebook; fixed with the chapter 3 path (os.pardir × 3). common/gradient.py copied from Ref/common/.
  - `def loss` in a separate cell (outside the class) → AttributeError; class cell must be re-run after a change.
  - Sigmoid formula, Affine gradients and SoftmaxWithLoss backward were explained by Claude, not found; ReLU slope first answered "3" instead of 1.
  - Many steps needed "step by step" explanations; test lines for grad_num / grad_bp given by Claude.
  - Not done: small-net shape test of TwoLayerNet.numerical_gradient (superseded by the gradient check); 10,000-iteration run and loss curve; chapter 5 self-test.
- Unverified: Korean terms 계산 그래프 (computational graph), 연쇄법칙 (chain rule), 오차역전파법 (backpropagation); section numbers 5.7.3/5.7.4; whether the book uses ReLU or sigmoid in TwoLayerNet; the book's reference gradient-check values.
- Question for next session:
  - Without notes: why does Sigmoid keep its output y, Relu a mask, and Affine its input x? Then run 5.7.4 with 10,000 iterations and plot train_loss_list (starts near 2.30).
