# Questions and recurring errors

| Date | Chapter | Question or error | Status |
|------|---------|-------------------|--------|
| 2026-10-13 | 1 | When should I use `return` instead of `print`? | open |
| 2026-10-14 | 2 | `np.array(0.5, 0.5)` needs square brackets; re-run the notebook cell | open |
| 2026-10-14 | 2 | Shape of the XOR zone with two straight lines (2.4.2); check the row x1 = 1, x2 = 1 by hand | open |
| 2026-10-14 | 3 | ReLU(ReLU(−3)): not answered | open |
| 2026-10-14 | 3 | In own words: why a non-linear function lets layers create new decision rules | open |
| 2026-10-22 | 3 | In own words: what each letter of A = XW + B means | open |
| 2026-10-27 | 3 | Predict the shape of print(y) for the 3-layer network (answer: (2,)); output not reported | open |
| 2026-10-27 | 3 | In own words: why softmax is needed for training and not for prediction | open |
| 2026-10-28 | 3 | In own words: why train and test accuracy differ and why it matters | resolved (2026-12-13, own words: learned versus memorised) |
| 2026-10-28 | 3 | Chapter 03 self-test (5 questions) not done yet | open |
| 2026-10-28 | 3 | Typo `load_minst` | resolved |
| 2026-10-28 | 3 | Pickle file opened in text mode (must be binary) | resolved |
| 2026-10-28 | 3 | `get_data()` returned training data instead of test data | resolved |
| 2026-11-09 | 4 | `cross_entropy_error(y, t)` with t as numbers: to write and test (expected about 1.407 on 2 images); column index is t | open |
| 2026-11-09 | 4 | `np.log(0)` not tested; what happens if y = 0.0 on the correct class | open |
| 2026-11-09 | 4 | In own words: the minus sign in eq. 4.2 (why E must be >= 0) | open |
| 2026-11-09 | 4 | In own words: gradient (direction and size) versus learning rate (chosen, not computed) | open |
| 2026-11-09 | 4 | Mixed up np.array and np.arange for the list [0, 1, ..., N-1] | open |
| 2026-11-09 | 4 | Why the numerical derivative error is larger at x=10 than at x=5 for h=1e-15 (explained by Claude: float grain) | open |
| 2026-11-09 | 4 | Code bug: lines after `return` never run (indentation) | resolved |
| 2026-11-09 | 4 | h=1e-50 gives 0.0 in numerical_diff (x+h rounds to x); use h=1e-4 | resolved |
| 2026-11-29 | 4 | Recurring (2nd time): calls indented under a function after `return`, never run | open |
| 2026-11-29 | 4 | Notebook shows only the last line of a cell; use print() for several results | open |
| 2026-11-29 | 4 | Why numerical_diff gives 6.00000000000378 and not exactly 6.0 | open |
| 2026-11-29 | 4 | Direction that lowers f at (3, 4): (+6, +8) or (−6, −8)? Gradient at (0, 0) and its meaning | resolved (explained by Claude; own-words restatement pending) |
| 2026-11-29 | 4 | If backprop and numerical gradient disagree, which to suspect first? | resolved (2026-12-18, explained by Claude: backprop first, it is hand-written per layer; numerical is one general formula) |
| 2026-11-29 | 4 | Read the gradient at another point as a step direction: computing ∇f at (−3, −4) is not the same as stepping from (3, 4) | open |
| 2026-11-29 | 4 | In own words: role of η (too large diverges, too small stalls) and why ∂L/∂W has the same shape as W | open |
| 2026-12-12 | 4 | EXERCISE to do at the next session (planned 2026-12-13): class `TwoLayerNet`, `__init__` only (4.5.1), in the chapter 4 notebook. Takes input_size, hidden_size, output_size; stores W1, b1, W2, b2 in `self.params`; small random W (scale 0.01), zero b. Test with (784, 50, 10) and print the four shapes | resolved (2026-12-18, written in the chapter 5 notebook; shapes (784, 50) (50,) (50, 10) (10,)) |
| 2026-12-13 | 4 | Compute a slope from L(w+h) and L(w−h), and read its sign (which way w moves) | open |
| 2026-12-18 | 4 | input_size of a colour image must count the channels: 32 × 32 × 3 = 3072, not 1024 | open |
| 2026-12-18 | 4 | hidden_size is chosen (hyperparameter), not computed from the data; output_size = number of classes (5, not 4) | open |
| 2026-12-18 | 4 | Notebook imports: `__file__` does not exist in Jupyter; go up three levels (os.pardir × 3, as in chapter 3); typo `comment.gradient` | resolved (2026-12-18, fixed in the chapter 5 notebook) |
| 2026-12-18 | 4 | `weight_init_std * / np.random.randn(...)`: two operators in a row, SyntaxError | resolved (2026-12-18, correct in the chapter 5 notebook) |
| 2026-12-18 | 4 | Small-net test of `TwoLayerNet.numerical_gradient` (4, 3, 2): predict and print the four gradient shapes | open (superseded in practice by the 5.7 gradient check) |
| 2026-12-18 | 4/5 | Recurring (3rd and 4th time): code placed after `return` or inside a loop by indentation (test lines inside `loss`; `grads` block inside the `for` of `gradient`) | open |
| 2026-12-18 | 4/5 | Inconsistent names between two lines (`doubt`/`dout`, `lastlayer`/`lastLayer`, `affine1`/`Affine1`, `lerning_rate`/`learningrate`, `train_lost_list`/`train_loss_list`) → NameError, KeyError, AttributeError. Tip: Ctrl + F on the name | open |
| 2026-12-18 | 4 | A method written in another notebook cell is not part of the class (AttributeError); re-run the class cell after every change, then the test cell | open |
| 2026-12-18 | 5 | `from two_layer_net import TwoLayerNet` imported the book's file (ModuleNotFoundError) instead of using the learner's own `TwoLayerNetBP` | resolved |
| 2026-12-18 | 5 | ReLU slope at x = 3 first answered "3" (the value) instead of 1 (the change); backward with dout = 5 answered 10 | resolved (explained by Claude) |
| 2026-12-18 | 5 | In own words: why Sigmoid keeps its output y, Relu a mask, Affine its input x, and AddLayer nothing | open |
| 2026-12-18 | 5 | In own words: why SoftmaxWithLoss needs t in one-hot (y − t) | open |
| 2026-12-18 | 5 | Sigmoid slope y(1 − y), Affine gradients (dX = dY·Wᵀ, dW = Xᵀ·dY, dB = sum axis 0) and SoftmaxWithLoss backward (y − t)/N were explained by Claude, not found: restate without notes | open |
| 2026-12-18 | 5 | 5.7.4 with 10,000 iterations (only 1,000 run) and plot of train_loss_list (expected start near 2.30) | open |
| 2026-12-18 | 5 | Chapter 05 self-test (5 questions) not done yet | open |
| 2026-12-18 | 5 | Korean terms to check on the book page before adding to glossary.md: 계산 그래프, 연쇄법칙, 오차역전파법; also section numbers 5.7.3 / 5.7.4 and whether the book's TwoLayerNet uses ReLU | open |
