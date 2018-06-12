class MaximizeAlpha(alphas)
Objective that maximizes weights.dot(alphas) for an alpha vector.

Ideally, alphas should contain coefficients such that alphas[asset] is proportional to the expected return of asset for the time horizon over which the target portfolio will be held.

In the special case that alphas is an estimate of expected returns for each asset, this objective simply maximizes the expected return of the total portfolio.

Parameters:	alphas (pd.Series[Asset -> float] or dict[Asset -> float]) – Map from assets to alpha coefficients for those assets.
Notes

This objective should almost always be used with a MaxGrossExposure constraint, and should usually be used with a PositionConcentration constraint.

Without a constraint on gross exposure, this objective will raise an error attempting to allocate an unbounded amount of capital to every asset with a nonzero alpha.

Without a constraint on individual position size, this objective will allocate all of its capital in the single asset with the largest expected return.
