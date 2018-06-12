class PositionConcentration(min_weights, max_weights, default_min_weight=0.0, default_max_weight=0.0, etf_lookthru=None)
Constraint enforcing minimum/maximum position weights.

Parameters:
min_weights (pd.Series[Asset -> float] or dict[Asset -> float]) – Map from asset to minimum position weight for that asset.
max_weights (pd.Series[Asset -> float] or dict[Asset -> float]) – Map from asset to maximum position weight for that asset.
default_min_weight (float, optional) – Value to use as a lower bound for assets not found in min_weights. Default is 0.0.
default_max_weight (float, optional) – Value to use as a lower bound for assets not found in max_weights. Default is 0.0.
etf_lookthru (pd.DataFrame, optional) –
Indexed by constituent assets x ETFs, expresses the weight of each constituent in each ETF.

A DataFrame containing ETF constituents data. Each column of the frame should contain weights (from 0.0 to 1.0) representing the holdings for an ETF. Each row should contain weights for a single stock in each ETF. Columns should sum approximately to 1.0. If supplied, ETF holdings in the current and target portfolio will be decomposed into their constituents before constraints are applied.

Notes

Negative weight values are interpreted as bounds on the magnitude of short positions. A minimum weight of 0.0 constrains an asset to be long-only. A maximum weight of 0.0 constrains an asset to be short-only.

A common special case is to create a PositionConcentration constraint that applies a shared lower/upper bound to all assets. An alternate constructor, PositionConcentration.with_equal_bounds(), provides a simpler API supporting this use-case.
