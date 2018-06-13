from quantopian.pipeline.data import Fundamentals

/# Since the underlying data of Fundamentals.exchange_id
/# is of type string, .latest returns a Classifier
exchange = Fundamentals.exchange_id.latest