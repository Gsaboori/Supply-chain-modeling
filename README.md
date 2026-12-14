
**A pricing model for a two-level, multi-channel supply chain**, written in GAMS and MATLAB, with
   the paper and appendix notes it comes from.
## Supply-chain pricing model

This part implements the model from:

> Saboori, G., Nasiri, G. R., & Salehi, H. (2023). *Evaluating a Pricing Model in a Two-level
> Supply Chain by Integrating Traditional and Modern Channels under the Return Policy.*
> Industrial Management Journal, 15(1), 92–111. (in Persian)

### The problem

A manufacturer sells one product, over a single period, through three retail channels:

| Index | Channel |
|-------|---------|
| 1 | Traditional retailer (physical store) |
| 2 | E-tailer: Buy-Online-Deliver-to-Home (BODH) |
| 3 | Omni-channel retailer (OCR): Buy-Online-Pickup-in-Store (BOPS) and Order-in-Store-Deliver-to-Home |

Demand in each channel depends on:

- the channel's own price and the price gaps between channels (customers switch channels),
- the delivery lead time of the online channels,
- the refund price offered under the e-tailer's return policy,
- a normally distributed random factor.

The model chooses the three sale prices (`p1`, `p2`, `p3`), the order quantities (`q1`–`q3`),
the delivery lead times (`l2`, `l3`) and the refund price (`r`) to **maximize the total profit of
the supply chain**. Profit accounts for production, shortage, holding, return, delivery-time and
channel-integration costs. It is subject to:

- `r ≤ p2 ≤ p1`: the refund cannot exceed the online price, and the online price cannot exceed
  the store price,
- `p3 ≤ p1`: the omni-channel price cannot exceed the store price,
- all decision variables are non-negative.

### Files

| File | Contents |
|------|----------|
| [`GAMS.md`](GAMS.md) | GAMS code for the full non-linear model (NLP), solved directly for total profit. |
| [`MATLAB.md`](MATLAB.md) | MATLAB code that solves **KKT case 5** (λ1 = λ2 = 0, λ3 > 0, so `p1 = p3`) by minimizing the squared residuals of the optimality conditions with particle swarm optimization. |
| [`Evaluating a Pricing Model in a Two-level Supply Chain by.pdf`](<Evaluating a Pricing Model in a Two-level Supply Chain by.pdf>) | The paper (22 pages). |
| [`Modelling for certain type.pdf`](<Modelling for certain type.pdf>) | Notation table, demand and return functions, and the deterministic form of the model. |
| [`case 5.pdf`](<case 5.pdf>) | The Lagrangian, the KKT conditions and the derivation of case 5, which the MATLAB script solves. |

The GAMS and MATLAB code are stored as `.md` files. To run them, copy the code into a `.gms` or
`.m` file.

### Running the GAMS model

Requirements: GAMS with an NLP solver (for example CONOPT).

1. Save the contents of `GAMS.md` as `model.gms`. Leave out the `*****GAMS*****` header line.
2. Run `gams model.gms`.
3. The optimal prices, quantities, refund price and lead times are printed by the final
   `display` statement and appear in the `.lst` file.

### Running the MATLAB script

Requirements:

- MATLAB with the **Symbolic Math Toolbox** (`syms`, `int`, `poly2sym`) and the
  **Global Optimization Toolbox** (`particleswarm`)
- a `sym2str` function on the MATLAB path. It is no longer part of MATLAB; versions are
  available on MATLAB File Exchange.

Steps:

1. Save the contents of `MATLAB.md` as `case5.m`.
2. Run `case5` in MATLAB.
3. The script prints the solution vector `[p1 p2 p3 r]` and the residual error, and prints
   `This case is infeasible.` when the residual is above `1e-2`. The full results, including
   prices, refund price, quantities, delivery times, total revenue and the multiplier λ3, are
   stored in the `Results` struct.

Because particle swarm optimization is stochastic, results can differ slightly between runs.

### Parameter values

The two scripts do not use identical numerical examples. For instance, the GAMS model uses a
separate price sensitivity for each channel and a demand standard deviation of 3, while the
MATLAB script uses one price sensitivity of 0.75 and a standard deviation of 10. Check the
parameter block at the top of each file before you compare their results.

---

## Author

Ghazaleh Saboori, MSc in Industrial Engineering, Alzahra University, Tehran, Iran.
