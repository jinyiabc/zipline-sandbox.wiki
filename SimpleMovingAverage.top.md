Signature: SimpleMovingAverage.top(self, N, mask=sentinel('NotSpecified'), groupby=sentinel('NotSpecified'))
Docstring:
Construct a Filter matching the top N asset values of self each day.

If ``groupby`` is supplied, returns a Filter matching the top N asset
values for each group.

Parameters
----------
N : int
    Number of assets passing the returned filter each day.
mask : zipline.pipeline.Filter, optional
    A Filter representing assets to consider when computing ranks.
    If mask is supplied, top values are computed ignoring any
    asset/date pairs for which `mask` produces a value of False.
groupby : zipline.pipeline.Classifier, optional
    A classifier defining partitions over which to perform ranking.

Returns
-------
filter : zipline.pipeline.filters.Filter
File:      /build/src/qexec_repo/zipline_repo/zipline/pipeline/factors/factor.py
Type:      instancemethod