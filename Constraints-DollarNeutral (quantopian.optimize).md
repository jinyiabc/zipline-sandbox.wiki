class DollarNeutral(tolerance=0.0001)
Constraint requiring that long and short exposures must be equal-sized.

Requires that the sum of the weights (positive or negative) of all assets in the portfolio fall between +-(tolerance).

Parameters:	tolerance (float, optional) – Allowed magnitude of net market exposure. Default is 0.0001.
