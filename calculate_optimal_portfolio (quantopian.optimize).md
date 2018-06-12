calculate_optimal_portfolio(objective, constraints, current_portfolio=None)
Calculate optimal portfolio weights given objective and constraints.

Parameters:
objective (Objective) – The objective to be minimized or maximized.
constraints (list[Constraint]) – List of constraints that must be satisfied by the new portfolio.
current_portfolio (pd.Series, optional) –
A Series containing the current portfolio weights, expressed as percentages of the portfolio’s liquidation value.

When called from a trading algorithm, the default value of current_portfolio is the algorithm’s current portfolio.

When called interactively, the default value of current_portfolio is an empty portfolio.

Returns:
optimal_portfolio (pd.Series) – A Series containing portfolio weights that maximize (or minimize) objective without violating any constraints. Weights should be interpreted in the same way as current_portfolio.

Raises:
InfeasibleConstraints – Raised when there is no possible portfolio that satisfies the received constraints.
UnboundedObjective – Raised when the received constraints are not sufficient to put an upper (or lower) bound on the calculated portfolio weights.
Notes

This function is a shorthand for calling run_optimization, checking for an error, and extracting the result’s new_weights attribute.

If an optimization problem is feasible, the following are equivalent:

# Using calculate_optimal_portfolio.
>>> weights = calculate_optimal_portfolio(objective, constraints, portfolio)

# Using run_optimization.
>>> result = run_optimization(objective, constraints, portfolio)
>>> result.raise_for_status()  # Raises if the optimization failed.
>>> weights = result.new_weights
