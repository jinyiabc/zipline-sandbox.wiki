Signature: prices(assets, start, end, frequency='daily', price_field='price', symbol_reference_date=None, start_offset=0)
Docstring:
Get close price data for assets between start and end.

Parameters
----------
assets : int/str/Asset or iterable of same
    Identifiers for assets to load.
    Integers are interpreted as sids. Strings are interpreted as symbols.
start : str or pd.Timestamp
    Start date of data to load.
end : str or pd.Timestamp
    End date of data to load.
frequency : {'minute', 'daily'}, optional
    Frequency at which to load data. Default is 'daily'.
price_field : {'open', 'high', 'low', 'close', 'price'}, optional
    Price field to load. 'price' produces the same data as 'close', but
    forward-fills over missing data. Default is 'price'.
symbol_reference_date : pd.Timestamp, optional
    Date as of which to resolve strings as tickers.
    Default is the current day.
start_offset : int, optional
    Number of periods before ``start`` to fetch.
    Default is 0. This is most often useful for calculating returns.

Returns
-------
prices : pd.Series or pd.DataFrame
    Pandas object containing prices for the requested asset(s) and dates.

    Data is returned as a :class:`pd.Series` if a single asset is passed.

    Data is returned as a :class:`pd.DataFrame` if multiple assets are passed.
File:      /build/src/qexec_repo/qexec/research/api.py
Type:      function