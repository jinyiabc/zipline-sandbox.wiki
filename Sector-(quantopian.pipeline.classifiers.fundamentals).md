Init signature: Sector(cls, inputs=sentinel('NotSpecified'), outputs=sentinel('NotSpecified'), window_length=sentinel('NotSpecified'), mask=sentinel('NotSpecified'), dtype=sentinel('NotSpecified'), missing_value=sentinel('NotSpecified'), ndim=sentinel('NotSpecified'), **kwargs)
Docstring:     
Classifier that groups assets by Morningstar Sector Code.

There are 11 possible classifications:

* 101 - Basic Materials
* 102 - Consumer Cyclical
* 103 - Financial Services
* 104 - Real Estate
* 205 - Consumer Defensive
* 206 - Healthcare
* 207 - Utilities
* 308 - Communication Services
* 309 - Energy
* 310 - Industrials
* 311 - Technology

These values are provided as integer constants on the class.

For more information on morningstar classification codes, see:
https://www.quantopian.com/help/fundamentals#industry-sector.
Init docstring:
Noop constructor to play nicely with our caching __new__.  Subclasses
should implement _init instead of this method.

When a class' __new__ returns an instance of that class, Python will
automatically call __init__ on the object, even if a new object wasn't
actually constructed.  Because we memoize instances, we often return an
object that was already initialized from __new__, in which case we
don't want to call __init__ again.

Subclasses that need to initialize new instances should override _init,
which is guaranteed to be called only once.
File:           /build/src/qexec_repo/qexec/algo/fundamentals/pipeline/classifiers.py
Type:           ABCMeta