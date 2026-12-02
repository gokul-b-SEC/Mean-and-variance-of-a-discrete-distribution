# EXP-1-Mean-and-variance-of-a-discrete-distribution
# EXPERIMENT 1: MEAN AND VARIANCE OF A DISCRETE DISTRIBUTION

## Date
21/10/2026

## Aim
To find mean and variance of arrival of objects from the feeder using probability distribution.

## Software Required
- Python
- Visual Components Tool

## Theory

The expectation or mean of a discrete random variable is a weighted average of all possible values of the random variable. The weights are the probabilities associated with the corresponding values.

### Mean

The mean of a discrete random variable is calculated as:

\[
E(X)=\mu=\sum_{i=1}^{n}x_i p_i
\]

Where:
- \(x_i\) = Possible values of the random variable
- \(p_i\) = Probability of each value
- \(n\) = Number of possible values

### Variance

The variance of a random variable shows the variability or scattering of the random variables. It shows the distance of a random variable from its mean.

\[
Var(X)=E(X^2)-[E(X)]^2
\]

Where,

\[
E(X^2)=\sum_{i=1}^{n}x_i^2p_i
\]

### Standard Deviation

\[
SD=\sqrt{Var(X)}
\]

## Procedure

1. Construct frequency distribution for the given data.
2. Find the probability distribution from the frequency distribution.
3. Calculate the mean using:

   \[
   E(X)=\sum x_i p_i
   \]

4. Find the expected value of \(X^2\) using:

   \[
   E(X^2)=\sum x_i^2p_i
   \]

5. Calculate variance using:

   \[
   Var(X)=E(X^2)-[E(X)]^2
   \]

6. Calculate the standard deviation using the square root of variance.

## Python Program

```python
import numpy as np

L = [int(i) for i in input().split()]
N = len(L)
M = max(L)

x = list()
f = list()

for i in range(M + 1):
    c = 0
    for j in range(N):
        if L[j] == i:
            c = c + 1
    f.append(c)
    x.append(i)

sf = np.sum(f)

p = list()
for i in range(M + 1):
    p.append(f[i] / sf)

mean = np.inner(x, p)
EX2 = np.inner(np.square(x), p)

var = EX2 - mean**2
SD = np.sqrt(var)

print("The Mean arrival rate is %.3f" % mean)
print("The Variance of arrival from feeder is %.3f" % var)
print("The Standard deviation of arrival from feeder is %.3f" % SD)
```

## Sample Input

```text
5 0 1 5 2 3 7 5 3 5 5 7 7 2 3 3 5 3 6 1
```

## Output

<img width="702" height="102" alt="image" src="https://github.com/user-attachments/assets/2f8d5472-54d3-4724-a852-610475e62fb4" />


## Result

Thus, the mean and variance of arrivals of objects from the feeder using probability distribution are calculated successfully.

---

**Student Details**

- Name: GOKUL B
- Register Number: 212225230076
- Department: Artificial Intelligence and Data Science
- College: Saveetha Engineering College
