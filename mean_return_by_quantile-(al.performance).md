Signature: al.performance.mean_return_by_quantile(factor_data, by_date=False, by_group=False, demeaned=True, group_adjust=False)
Docstring:
Computes mean returns for factor quantiles across
provided forward returns columns.

Parameters
----------
factor_data : pd.DataFrame - MultiIndex
    A MultiIndex DataFrame indexed by date (level 0) and asset (level 1),
    containing the values for a single alpha factor, forward returns for
    each period, the factor quantile/bin that factor value belongs to, and
    (optionally) the group the asset belongs to.
    - See full explanation in utils.get_clean_factor_and_forward_returns
by_date : bool
    If True, compute quantile bucket returns separately for each date.
by_group : bool
    If True, compute quantile bucket returns separately for each group.
demeaned : bool
    Compute demeaned mean returns (long short portfolio)
group_adjust : bool
    Returns demeaning will occur on the group level.

Returns
-------
mean_ret : pd.DataFrame
    Mean period wise returns by specified factor quantile.
std_error_ret : pd.DataFrame
    Standard error of returns by specified quantile.
File:      /usr/local/lib/python2.7/dist-packages/alphalens/performance.py
Type:      function