class TargetWeights(weights)
Objective that minimizes the distance from an already-computed portfolio.

Parameters:	weights (pd.Series[Asset -> float] or dict[Asset -> float]) – Map from asset to target percentage of holdings.
Notes

A target value of 1.0 indicates that 100% of the portfolio’s current net liquidation value should be held in a long position in the corresponding asset.

A target value of -1.0 indicates that -100% of the portfolio’s current net liquidation value should be held in a short position in the corresponding asset.

Assets with target values of exactly 0.0 are ignored unless an algorithm has an existing position in the given asset.

If an algorithm has an existing position in an asset and no target weight is provided, the target weight is assumed to be zero.
