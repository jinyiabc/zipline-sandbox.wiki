class MaxGrossExposure(max)
Constraint on the maximum gross exposure for the portfolio.

Requires that the sum of the absolute values of the portfolio weights be less than max.

Parameters:	max (float) – The maximum gross exposure of the portfolio.
Examples

MaxGrossExposure(1.5) constrains the total value of the portfolios longs and shorts to be no more than 1.5x the current portfolio value.
