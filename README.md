# gene-expression-parameter-fitting
# Parameter Fitting in a Gene Expression Model using Simulated Annealing

This project implements a parameter estimation routine for a self-activating gene circuit by applying **simulated annealing** to fit parameters of a nonlinear ODE-based gene expression model. The objective is to identify parameters that lead to known steady states of gene expression: **50**, **200**, and **400** units.



---

## 🔬 Model Overview

The model describes the dynamics of gene expression using the equation:

```
dX/dt = g0 + (g1 * X^n)/(X0^n + X^n) - k * X
```

Where:

* `g0` : Basal expression rate (0, 10)
* `g1` : Maximum transcriptional activity (10, 100)
* `X0` : Threshold concentration (1, 1000)
* `n`  : Hill coefficient (1, 6)
* `k`  : Degradation rate (0.1, 1)

The goal is to find parameter values such that `dX/dt` is approximately zero at `X = 50`, `X = 200`, and `X = 400`, indicating steady states.

---

## 💪 Approach

1. Define a cost function as the sum of squared derivatives at the known steady states.
2. Use **simulated annealing** to search parameter space and minimize the cost.
3. Visualize convergence and best-fit model behavior.

---

## 🛠️ Tools Used

* Python 3
* `numpy`
* `matplotlib`
* Custom implementation of simulated annealing

---

## 📁 Files

| File                      | Description                                       |
| ------------------------- | ------------------------------------------------- |
| `parameter_fitting.ipynb` | Main notebook with code, explanation, and results |

---

## 🧰 Output

* Optimal parameters discovered through annealing
* Plot of the cost function across iterations
* Steady-state validation

---

## 👨‍💻 Author

Parth Ingale
[LinkedIn](https://www.linkedin.com/in/parthingale/) 

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
