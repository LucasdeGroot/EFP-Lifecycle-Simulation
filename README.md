# EFP Lifecycle Simulation

What are the welfare costs of replacing dynamic lifecycle investment and consumption decisions with static financial planning rules? This course exercise compares the lifecycle benchmark, a fixed 60% equity share of financial wealth and a fixed working-life savings rate.

## Run the notebooks

Use a Python 3 Jupyter kernel with NumPy and Matplotlib. Open the notebooks from the repository directory and use **Restart Kernel and Run All Cells**.

- [Comparison.ipynb](Comparison.ipynb) is the main entry point. It runs the fixed-savings notebook to load the shared simulation and compares equity allocation, saving, wealth, consumption and welfare. It also checks alternative fixed equity shares.
- [Lifecycle_fixed_savings_rate.ipynb](Lifecycle_fixed_savings_rate.ipynb) runs independently. It derives the investment rule, tests savings rates from 5% to 40%, refines the grid near the optimum and evaluates the selected rate with independent shocks.
- [Lifecycle_code_in_python.ipynb](Lifecycle_code_in_python.ipynb), [Lifecycle_fixed_60_percent.ipynb](Lifecycle_fixed_60_percent.ipynb) and [Lifecycle_borrowing_constraint.ipynb](Lifecycle_borrowing_constraint.ipynb) are the original course implementations. The borrowing-constraint design is outside the revised comparison.

## Model conventions

Each comparison uses 5,000 common shock paths. Seed 42 is used for calibration and seed 43 for validation. Labour income is normalised to one during ages 20 to 64. The fixed-savings policy invests against financial wealth plus the present value of remaining fixed contributions. It uses the continuous-time conditional equity rule with the course model's annual cash-flow timing. The fixed-equity policy retains benchmark consumption without reoptimising it.

Consumption and CRRA welfare cover ages 20 to 79. Financial wealth includes age 80. The annual wealth update can leave terminal surpluses or deficits, which the notebooks report separately from decision-period feasibility. There is no bequest or terminal settlement utility in the course convention.
