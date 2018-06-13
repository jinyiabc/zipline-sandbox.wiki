`from quantopian.pipeline.data import Fundamentals`

\# Since the underlying data of Fundamentals.exchange_id<br />
\# is of type string, .latest returns a Classifier<br />
`exchange = Fundamentals.exchange_id.latest`