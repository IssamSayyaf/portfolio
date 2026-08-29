---
title: Mathematics for ML, a cheatsheet
date: 2026-08-29
tags: [mathematics, machine learning, reference]
excerpt: Linear algebra, calculus, probability, optimisation and information theory — the results that actually get used in machine learning, each with the NumPy that computes it and a note on why it matters. Written for revision, not for a first reading.
draft: false
---

The mathematics that machine learning actually leans on is a fairly small set:
a handful of linear algebra results, the chain rule, a few distributions,
convexity, and entropy. This page collects them with the NumPy that computes
each one, in the order they tend to be needed.

It is written for revision — before an interview, or when a paper assumes you
remember what a Hessian tells you about a critical point.

```{note} Where this comes from
Adapted from [Eya Garci's Mathematics ML cheatsheet](https://eyagarci.github.io/posts/Mathematics-ML-Cheatsheet/),
published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The
section structure and the choice of topics are hers; the prose is rewritten and
the formulas are set properly rather than in plain text.
```

## 1. Linear algebra

Data is a matrix, a model is a linear map, and training is a search over one.
Almost everything else is built on this section.

### Vectors

$$
\|v\|_2 = \sqrt{\sum_i v_i^2}, \qquad
\|v\|_1 = \sum_i |v_i|, \qquad
a \cdot b = \sum_i a_i b_i
$$

```python
import numpy as np

v = np.array([1, 2, 3])

np.linalg.norm(v)           # √14 ≈ 3.742 — L2, Euclidean length
np.linalg.norm(v, ord=1)    # 6          — L1, Manhattan

a = np.array([1, 2, 3])
b = np.array([4, 5, 6])
np.dot(a, b)                # 32

cos_theta = np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))
theta = np.arccos(cos_theta)
```

Three facts worth having automatic:

- **Orthogonality.** $a \cdot b = 0$ means the vectors are perpendicular. In
  ML this is usually a statement about redundancy: orthogonal features carry
  independent information.
- **Normalisation.** $\hat{v} = v / \|v\|$ has unit length and keeps only the
  direction.
- **Projection.** The component of $a$ along $b$ is

$$
\text{proj}_b(a) = \frac{a \cdot b}{\|b\|^2}\, b
$$

That last one is the geometric meaning of a dot product, and it is what a
single neuron computes before its activation.

### Matrices

```python
A = np.array([[1, 2], [3, 4]])
B = np.array([[5, 6], [7, 8]])

A.T                        # transpose
A @ B                      # matrix product
np.linalg.det(A)           # -2
np.linalg.inv(A)           # exists because det ≠ 0
np.trace(A)                # 5, the sum of the diagonal
np.linalg.matrix_rank(A)   # 2, independent rows or columns
```

The identities that keep coming back:

$$
(AB)^{\mathsf{T}} = B^{\mathsf{T}} A^{\mathsf{T}}, \qquad
(AB)^{-1} = B^{-1} A^{-1}, \qquad
IA = A
$$

Both reverse the order — that is the part people get wrong under pressure. A
matrix is invertible exactly when $\det(A) \neq 0$, which is also exactly when
its rank is full.

### Eigenvalues and eigenvectors

$$
A v = \lambda v
$$

An eigenvector is a direction the matrix does not rotate, only scales; the
eigenvalue is the scale factor.

```python
A = np.array([[4, 2], [1, 3]])

eigenvalues, eigenvectors = np.linalg.eig(A)
eigenvalues      # [5., 2.]
eigenvectors     # the columns are the eigenvectors
```

Where they show up: PCA takes the eigenvectors of the covariance matrix as its
components; spectral clustering uses the eigenvalues of a graph Laplacian; and
the stability of a recurrent network is a statement about the eigenvalues of
its recurrence matrix — greater than one in magnitude and activations explode,
less and they vanish.

### Decompositions

**SVD** — every matrix, square or not, factorises as

$$
A = U \Sigma V^{\mathsf{T}}
$$

```python
A = np.array([[1, 2, 3], [4, 5, 6]])
U, S, Vt = np.linalg.svd(A)

A_reconstructed = U @ np.diag(S) @ Vt
```

Truncating $\Sigma$ to its largest $k$ values gives the best rank-$k$
approximation of $A$ in the least-squares sense. That single fact is
dimensionality reduction, image compression and matrix-factorisation
recommenders.

**QR** — $A = QR$ with $Q$ orthogonal and $R$ upper triangular:

```python
Q, R = np.linalg.qr(A)
```

Used to solve least-squares systems stably, and inside eigenvalue algorithms.

**Cholesky** — for symmetric positive definite $A$, $A = LL^{\mathsf{T}}$:

```python
A = np.array([[4, 2], [2, 3]])
L = np.linalg.cholesky(A)
```

Twice as fast as a general factorisation, and the standard way to sample
correlated Gaussians: draw $z \sim \mathcal{N}(0, I)$ and take $Lz$.

### Covariance and Mahalanobis distance

```python
X = np.random.randn(100, 3)     # 100 samples, 3 features

cov_matrix = np.cov(X.T)        # note the transpose: variables in rows
corr_matrix = np.corrcoef(X.T)


def mahalanobis_distance(x, mean, cov):
    diff = x - mean
    return np.sqrt(diff @ np.linalg.inv(cov) @ diff.T)
```

Mahalanobis distance is Euclidean distance measured in units of the data's own
spread:

$$
d_M(x) = \sqrt{(x - \mu)^{\mathsf{T}} \Sigma^{-1} (x - \mu)}
$$

It is the right distance for anomaly detection on correlated features, where a
point can sit inside the range of every individual feature and still be far
from the distribution.

## 2. Differential calculus

Training is gradient descent, and gradient descent is the chain rule applied
repeatedly.

### Derivatives worth knowing cold

| $f(x)$ | $f'(x)$ |
| --- | --- |
| $x^n$ | $n x^{n-1}$ |
| $e^x$ | $e^x$ |
| $\ln x$ | $1/x$ |
| $\sin x$ | $\cos x$ |
| $\cos x$ | $-\sin x$ |
| $\sigma(x) = \dfrac{1}{1+e^{-x}}$ | $\sigma(x)\,(1 - \sigma(x))$ |

The last line is why the sigmoid was convenient before autodiff: its derivative
costs nothing once you have the value. It is also why it stalls — the maximum
of $\sigma(1-\sigma)$ is $0.25$, so every sigmoid layer shrinks the gradient by
at least a factor of four.

### Rules

$$
(f+g)' = f' + g', \qquad
(fg)' = f'g + fg', \qquad
\left(\frac{f}{g}\right)' = \frac{f'g - fg'}{g^2}, \qquad
(f \circ g)' = f'(g(x))\, g'(x)
$$

The chain rule is backpropagation. For $L = (Wx + b)^2$:

```python
def forward(x, W, b):
    y = W @ x + b
    L = y ** 2
    return L, y


def backward(x, y):
    dL_dy = 2 * y          # ∂L/∂y
    dy_dW = x.T            # ∂y/∂W
    return dL_dy @ dy_dW   # ∂L/∂W, by the chain rule
```

### Gradient

For $f(x_1, \dots, x_n)$,

$$
\nabla f = \left[\frac{\partial f}{\partial x_1}, \dots, \frac{\partial f}{\partial x_n}\right]
$$

```python
# f(x, y) = x²y + y³
def gradient_f(x, y):
    df_dx = 2 * x * y
    df_dy = x**2 + 3 * y**2
    return np.array([df_dx, df_dy])
```

The gradient points along steepest ascent and is perpendicular to the level
set. Descent therefore moves against it:

$$
\theta \leftarrow \theta - \alpha \nabla L(\theta)
$$

### Hessian

$$
H_{ij} = \frac{\partial^2 f}{\partial x_i \, \partial x_j}
$$

At a point where the gradient vanishes, the Hessian decides what kind of point
it is:

- all eigenvalues positive — local minimum,
- all negative — local maximum,
- mixed signs — saddle point.

For $f(x,y) = x^2 + xy + y^2$ the Hessian is constant:

$$
H = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}
$$

with eigenvalues 3 and 1, so the critical point is a minimum. In high
dimensions saddle points vastly outnumber local minima, which is the modern
answer to why gradient descent works as well as it does on non-convex losses.

### Gradient descent, in full

```python
def gradient_descent(grad_f, x0, learning_rate=0.01, iterations=1000):
    x = x0
    history = [x]

    for _ in range(iterations):
        x = x - learning_rate * grad_f(x)
        history.append(x)

    return x, history


grad_f = lambda x: 2 * x            # for f(x) = x²
x_min, history = gradient_descent(grad_f, x0=10.0, learning_rate=0.1)
```

## 3. Probability and statistics

### The rules

$$
P(A \cup B) = P(A) + P(B) - P(A \cap B)
$$

$$
P(A \cap B) = P(A \mid B)\, P(B)
$$

$$
P(A \mid B) = \frac{P(B \mid A)\, P(A)}{P(B)}
$$

The third is Bayes' theorem, and it is the whole of probabilistic ML in one
line: posterior $\propto$ likelihood $\times$ prior. $A$ and $B$ are
independent when $P(A \cap B) = P(A)P(B)$.

### Random variables

Discrete, from a PMF:

```python
outcomes = [1, 2, 3, 4, 5, 6]
pmf = [1/6] * 6

E_X = sum(x * p for x, p in zip(outcomes, pmf))                 # 3.5
Var_X = sum((x - E_X)**2 * p for x, p in zip(outcomes, pmf))    # ≈ 2.917
```

Continuous, from a PDF:

```python
from scipy import stats

x = np.linspace(-4, 4, 100)
pdf = stats.norm.pdf(x, loc=0, scale=1)
cdf = stats.norm.cdf(x, loc=0, scale=1)
```

$$
\mathbb{E}[X] = \sum_x x P(x)
\quad\text{or}\quad \int x f(x)\,dx,
\qquad
\text{Var}(X) = \mathbb{E}[X^2] - \mathbb{E}[X]^2
$$

### The normal distribution

$$
X \sim \mathcal{N}(\mu, \sigma^2), \qquad
f(x) = \frac{1}{\sqrt{2\pi\sigma^2}} \exp\!\left(-\frac{(x-\mu)^2}{2\sigma^2}\right)
$$

```python
mu, sigma = 0, 1
X = np.random.normal(mu, sigma, 1000)
```

$\mathbb{E}[X] = \mu$, $\text{Var}(X) = \sigma^2$, and the intervals worth
memorising: about 68% of the mass lies within one standard deviation, 95%
within two, 99.7% within three.

### Descriptive statistics

```python
data = np.random.randn(1000)

np.mean(data)
np.median(data)          # robust to outliers; the mean is not
np.std(data)
np.var(data)
np.percentile(data, [25, 50, 75])
```

Mean and standard deviation describe a symmetric distribution well and a
skewed one badly. When a distribution has a tail — latency, income, energy per
inference — report the median and a high percentile instead.

### Covariance and correlation

$$
\text{Cov}(X,Y) = \mathbb{E}[(X - \mu_X)(Y - \mu_Y)], \qquad
\rho = \frac{\text{Cov}(X,Y)}{\sigma_X \sigma_Y}
$$

Covariance carries units, so its magnitude means nothing on its own —
measuring height in centimetres instead of metres multiplies it by a hundred.
Correlation divides that out and lands in $[-1, 1]$: $1$ is a perfect
increasing linear relationship, $-1$ a perfect decreasing one, $0$ no *linear*
relationship at all. A perfect parabola has correlation zero.

### Hypothesis testing

```python
from scipy import stats

t_stat, p_value = stats.ttest_ind(group_a, group_b)
```

The p-value is the probability of seeing data at least this extreme *if the
null hypothesis were true*. It is not the probability that the null hypothesis
is true, and $p < 0.05$ on a small sample with a large effect size is a weaker
claim than it looks.

### Law of large numbers and the CLT

The sample mean converges to the true mean as $n$ grows. The central limit
theorem says more — the *distribution* of that sample mean becomes normal
whatever the underlying distribution was:

$$
\frac{\sqrt{n}\,(\bar{X} - \mu)}{\sigma} \xrightarrow{\;d\;} \mathcal{N}(0, 1)
$$

In practice $n \geq 30$ is often enough. It is what justifies t-tests and
confidence intervals on data that is not itself normal, and it is the
foundation of every A/B test. The caveats matter: the samples must be
independent and identically distributed, heavy tails need a much larger $n$,
and it says nothing about the median or any other non-linear statistic.

## 4. Optimisation

### Optimality conditions

A critical point has $\nabla f = 0$. Which kind it is depends on the Hessian —
positive definite for a minimum, negative definite for a maximum, indefinite
for a saddle.

### Convexity

$f$ is convex when

$$
f(\lambda x + (1-\lambda) y) \le \lambda f(x) + (1-\lambda) f(y)
\qquad \forall \lambda \in [0,1]
$$

equivalently, when its Hessian is positive semi-definite everywhere. The
payoff is that a convex problem has no local minima that are not global, so
any descent method that converges converges to the answer. Linear and logistic
regression and SVMs are convex; neural networks are not, which is why their
training is a matter of initialisation, schedules and luck in a way that
fitting a logistic regression is not.

### Algorithms

```python
# vanilla gradient descent
theta = theta - lr * grad

# momentum: accumulate a velocity, damp the oscillation
v = beta * v + (1 - beta) * grad
theta = theta - lr * v

# RMSprop: scale each coordinate by its recent gradient magnitude
s = beta * s + (1 - beta) * grad**2
theta = theta - lr * grad / (np.sqrt(s) + eps)

# Adam: both, with bias correction
m = beta1 * m + (1 - beta1) * grad
v = beta2 * v + (1 - beta2) * grad**2
m_hat = m / (1 - beta1**t)
v_hat = v / (1 - beta2**t)
theta = theta - lr * m_hat / (np.sqrt(v_hat) + eps)
```

Adam dominates because it merges the two ideas: momentum smooths the direction,
the per-coordinate scaling fixes the step size for parameters whose gradients
have wildly different magnitudes, and the bias correction stops the first few
steps being tiny because $m$ and $v$ start at zero.

### Constrained optimisation

To minimise $f(x)$ subject to $g(x) = 0$, build the Lagrangian

$$
\mathcal{L}(x, \lambda) = f(x) + \lambda g(x)
$$

and set its gradients to zero. With inequality constraints $h(x) \le 0$ the
conditions become KKT: stationarity $\nabla_x \mathcal{L} = 0$, primal
feasibility, dual feasibility $\lambda \ge 0$, and complementary slackness
$\lambda h(x) = 0$ — a constraint is either active or its multiplier is zero.

The SVM dual is the standard example:

$$
\max_\alpha \; \sum_i \alpha_i - \frac{1}{2}\sum_i\sum_j \alpha_i \alpha_j y_i y_j K(x_i, x_j)
\quad\text{s.t.}\quad 0 \le \alpha_i \le C, \;\; \sum_i \alpha_i y_i = 0
$$

Complementary slackness is what makes it sparse: only the points on the margin
get a non-zero $\alpha$, and those are the support vectors.

### Regularisation

```python
loss_l1 = mse_loss + lam * np.sum(np.abs(weights))       # Lasso
loss_l2 = mse_loss + lam * np.sum(weights ** 2)          # Ridge

loss_elastic = mse_loss + alpha * (
    l1_ratio * np.sum(np.abs(weights)) +
    (1 - l1_ratio) * np.sum(weights ** 2)
)
```

L1 drives weights to exactly zero and therefore selects features; L2 shrinks
everything smoothly and rarely zeroes anything. The geometric reason is the
shape of the constraint region — L1's diamond has corners on the axes, and a
level set of the loss is likely to touch one. Too large a $\lambda$ underfits,
too small overfits, and the value is found by cross-validation, not reasoning.

## 5. Information theory

### Entropy

$$
H(X) = -\sum_x P(x) \log P(x)
$$

```python
def entropy(probs):
    probs = np.array(probs)
    probs = probs[probs > 0]          # 0·log0 = 0, but log(0) is not
    return -np.sum(probs * np.log2(probs))


entropy([0.5, 0.5])                   # 1.0 bit — maximum for two outcomes
entropy([1.0, 0.0])                   # 0.0 bit — certainty
entropy([0.25] * 4)                   # 2.0 bits
```

Entropy is non-negative, maximal for the uniform distribution and zero for a
deterministic one. Read it as the average number of bits needed to encode a
draw.

### Cross-entropy

$$
H(P, Q) = -\sum_x P(x) \log Q(x)
$$

```python
def cross_entropy(y_true, y_pred):
    y_pred = np.clip(y_pred, 1e-15, 1 - 1e-15)     # keep log finite
    return -np.sum(y_true * np.log(y_pred))


y_true = np.array([1, 0, 1, 1])
y_pred = np.array([0.9, 0.1, 0.8, 0.7])

bce = -np.mean(y_true * np.log(y_pred) + (1 - y_true) * np.log(1 - y_pred))
```

The cost of encoding samples from $P$ using a code built for $Q$. It is the
classification loss, and it is minimised exactly when $Q = P$.

### KL divergence

$$
D_{\mathrm{KL}}(P \parallel Q) = \sum_x P(x) \log \frac{P(x)}{Q(x)} = H(P,Q) - H(P)
$$

```python
def kl_divergence(p, q):
    p, q = np.array(p), np.array(q)
    return np.sum(p * np.log(p / q))


kl_divergence([0.5, 0.5], [0.8, 0.2])     # ≈ 0.223 nats
```

The extra cost of using $Q$ in place of $P$. It is non-negative, zero only when
the distributions match, and **asymmetric** — $D_{\mathrm{KL}}(P \parallel Q)
\neq D_{\mathrm{KL}}(Q \parallel P)$, so it is not a distance. Which direction
you minimise decides whether the fitted $Q$ covers all of $P$'s mass or
concentrates on one mode. It is the regulariser in a VAE and the objective in
model distillation.

### Mutual information

$$
I(X;Y) = H(X) + H(Y) - H(X,Y)
$$

```python
from sklearn.metrics import mutual_info_score


def mutual_information(x, y, bins=10):
    x_binned = np.digitize(x, np.linspace(x.min(), x.max(), bins))
    y_binned = np.digitize(y, np.linspace(y.min(), y.max(), bins))
    return mutual_info_score(x_binned, y_binned)
```

Zero exactly when $X$ and $Y$ are independent, positive otherwise. Unlike
correlation it catches non-linear dependence, which makes it a better feature
selection criterion — and a more expensive one, since it needs a density
estimate or a binning choice.

## 6. Formulas to have ready

### Classification

With the confusion matrix laid out as

|  | predicted + | predicted − |
| --- | --- | --- |
| **actual +** | TP | FN |
| **actual −** | FP | TN |

```python
accuracy    = (TP + TN) / (TP + TN + FP + FN)
precision   = TP / (TP + FP)      # of what I flagged, how much was right
recall      = TP / (TP + FN)      # of what was there, how much I found
specificity = TN / (TN + FP)

f1     = 2 * (precision * recall) / (precision + recall)
f_beta = (1 + beta**2) * (precision * recall) / (beta**2 * precision + recall)
```

Precision and recall trade against each other and the F1 is their harmonic
mean, which punishes an imbalance far harder than an arithmetic mean would.
Use $F_\beta$ with $\beta > 1$ when missing a positive costs more than a false
alarm — which, for fault detection on a machine, it usually does.

### Regression

```python
y_true = np.array([3, 5, 2, 7])
y_pred = np.array([2.5, 5.5, 1.8, 7.2])

mae  = np.mean(np.abs(y_true - y_pred))
mse  = np.mean((y_true - y_pred) ** 2)
rmse = np.sqrt(mse)

ss_res = np.sum((y_true - y_pred) ** 2)
ss_tot = np.sum((y_true - np.mean(y_true)) ** 2)
r2 = 1 - ss_res / ss_tot

mape = np.mean(np.abs((y_true - y_pred) / y_true)) * 100
```

MSE punishes large errors quadratically and is therefore dominated by
outliers; MAE treats them linearly. $R^2$ is the fraction of variance
explained relative to predicting the mean, so a model worse than the mean
scores negative. MAPE is undefined wherever the target is zero.

### Activations

```python
def sigmoid(x):
    return 1 / (1 + np.exp(-x))              # (0, 1)


def sigmoid_derivative(x):
    s = sigmoid(x)
    return s * (1 - s)                       # max 0.25 — the vanishing gradient


def tanh_derivative(x):
    return 1 - np.tanh(x) ** 2               # (-1, 1), zero-centred


def relu(x):
    return np.maximum(0, x)


def relu_derivative(x):
    return (x > 0).astype(float)             # 1 or 0 — no shrinking


def leaky_relu(x, alpha=0.01):
    return np.where(x > 0, x, alpha * x)     # keeps dead units alive


def softmax(x):
    exp_x = np.exp(x - np.max(x))            # subtract the max: overflow guard
    return exp_x / np.sum(exp_x, axis=-1, keepdims=True)
```

The `x - np.max(x)` in softmax changes nothing mathematically — the shift
cancels in the ratio — and everything numerically, since `np.exp(1000)`
overflows.

### Distances

```python
def euclidean_distance(x, y):
    return np.sqrt(np.sum((x - y) ** 2))


def manhattan_distance(x, y):
    return np.sum(np.abs(x - y))


def minkowski_distance(x, y, p):
    return np.sum(np.abs(x - y) ** p) ** (1 / p)


def cosine_similarity(x, y):
    return np.dot(x, y) / (np.linalg.norm(x) * np.linalg.norm(y))


def cosine_distance(x, y):
    return 1 - cosine_similarity(x, y)


def jaccard_distance(set1, set2):
    return 1 - len(set1 & set2) / len(set1 | set2)
```

Minkowski with $p=1$ is Manhattan and $p=2$ is Euclidean. Cosine ignores
magnitude entirely, which is why it is the default for embeddings, where the
direction carries the meaning and the norm mostly carries frequency.

### Normalisation

```python
X = np.random.randn(100, 5)

X_minmax = (X - X.min(axis=0)) / (X.max(axis=0) - X.min(axis=0))   # [0, 1]
X_std    = (X - X.mean(axis=0)) / X.std(axis=0)                    # μ=0, σ=1
X_l2     = X / np.linalg.norm(X, axis=1, keepdims=True)            # unit rows

median = np.median(X, axis=0)
iqr = np.percentile(X, 75, axis=0) - np.percentile(X, 25, axis=0)
X_robust = (X - median) / iqr                                      # outlier-safe
```

Fit these on the training split only. Computing the mean over the whole dataset
before splitting leaks test information into training, and the leak is small
enough that the score just looks slightly too good.

## 7. Things worth being able to explain

### When to scale features, and when not to

Scale for anything distance-based (k-NN, k-means, SVM), where an unscaled
feature with a large range simply dominates the metric; for gradient descent,
where mismatched scales give an ill-conditioned loss surface and slow
convergence; and before L1 or L2 regularisation, which otherwise penalises
features unequally for no reason other than their units.

Do not bother for tree-based models — a split threshold is invariant to any
monotone rescaling — and think twice when the magnitude itself is the signal.

### The bias-variance tradeoff

$$
\mathbb{E}\!\left[(y - \hat{y})^2\right] = \text{Bias}^2 + \text{Variance} + \sigma^2_{\text{irreducible}}
$$

High bias is a model too simple to represent the pattern: training error and
test error are both high. High variance is a model that has fitted the noise:
training error is low, test error is not. Cross-validation locates the
tradeoff, regularisation moves it, bagging attacks variance, boosting attacks
bias, and more data reduces variance without touching bias.

### Why cross-entropy beats MSE for classification

Two reasons. The gradient of MSE composed with a sigmoid contains the factor
$\sigma'(z)$, which vanishes exactly when the model is confidently wrong — the
case you most need a large update. Cross-entropy's gradient through a sigmoid
reduces to $(\hat{y} - y)$, which is proportional to the error and does not
saturate.

The second reason is that cross-entropy *is* the negative log-likelihood of a
Bernoulli or categorical model, so minimising it is maximum likelihood rather
than an arbitrary choice of penalty.

### Positive definite matrices

$A$ is positive definite when $x^{\mathsf{T}} A x > 0$ for every non-zero $x$.
Equivalently: all eigenvalues are positive, all leading principal minors are
positive, or a Cholesky factorisation exists.

It matters in four places — a positive definite Hessian certifies a local
minimum, covariance matrices are always positive semi-definite, a valid kernel
must be PSD (that is Mercer's condition), and positive definiteness is what
keeps the linear solves inside these algorithms numerically stable.

### Vanishing and exploding gradients

Backpropagation multiplies Jacobians together, so a depth-$L$ network
multiplies $L$ of them. If the typical singular value is below one the product
decays geometrically and the early layers stop learning; above one and it
explodes into `NaN`. The fixes attack the product directly: ReLU-family
activations with derivative 1 on the positive side, residual connections that
add an identity path, careful initialisation to keep the variance constant
across layers, normalisation layers, and gradient clipping as a last resort on
the exploding side.

### Why batch normalisation works

The original explanation — reducing "internal covariate shift" — has not held
up well. The more durable one is that it smooths the loss surface: normalising
the pre-activations bounds how much a weight update can change the layer's
output distribution, which makes the effective gradient better behaved and
allows a larger learning rate. The learned scale and shift parameters mean the
layer can still represent an unnormalised distribution if that is what helps.

### Reading a p-value honestly

$p$ is $P(\text{data at least this extreme} \mid H_0)$. It is not the
probability that $H_0$ is true, not the probability the result will replicate,
and not a measure of effect size. A tiny p-value on a huge sample can
accompany an effect too small to care about, and testing twenty hypotheses at
$\alpha = 0.05$ is expected to produce one significant result from noise
alone.
