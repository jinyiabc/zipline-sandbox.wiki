order_optimal_portfolio(objective, constraints)
Calculate an optimal portfolio and place orders toward that portfolio.

Parameters:
objective (Objective) – The objective to be minimized/maximized by the new portfolio.
constraints (list[Constraint]) – Constraints that must be respected by the new portfolio.
universe (iterable[Asset]) – DEPRECATED. This parameter is ignored.
Raises:
InfeasibleConstraints – Raised when there is no possible portfolio that satisfies the received constraints.
UnboundedObjective – Raised when the received constraints are not sufficient to put an upper (or lower) bound on the calculated portfolio weights.
Returns:
order_ids (pd.Series[Asset -> str]) – The unique identifiers for the orders that were placed.
