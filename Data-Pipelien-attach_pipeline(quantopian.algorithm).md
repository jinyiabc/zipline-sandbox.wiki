In order to use our data pipeline in our algorithm, the first step is to add a reference to it in our algorithm's initialize function. This is done using the attach_pipeline method, which requires two inputs: a reference to our Pipeline object (which we construct using make_pipeline), and a String name to identify it.

Now, let's add the make_pipeline function we built in Research to our algorithm. Instead of limiting the number of assets like we did for our analysis, our algorithm should consider all assets in the trading universe for which it has a sentiment score. For this we can use the notnull method of our sentiment_score output to create a filter, and get its intersection with the tradable universe using the & operator:

eg.
`# Pipeline definition`
`def make_pipeline():`

    `base_universe = QTradableStocksUS()`

    `sentiment_score = SimpleMovingAverage(`
        `inputs=[stocktwits.bull_minus_bear],`
        `window_length=3,`
    `)`

    `return Pipeline(`
        `columns={`
            `'sentiment_score': sentiment_score,`
        `},`
        `screen=(`
            `base_universe`
            `& sentiment_score.notnull()`
        `)`
    `)`
