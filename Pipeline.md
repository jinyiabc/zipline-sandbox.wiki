Init signature: Pipeline(self, columns=None, screen=None)
Docstring:     
A Pipeline object represents a collection of named expressions to be
compiled and executed by a PipelineEngine.

A Pipeline has two important attributes: 'columns', a dictionary of named
`Term` instances, and 'screen', a Filter representing criteria for
including an asset in the results of a Pipeline.

To compute a pipeline in the context of a TradingAlgorithm, users must call
``attach_pipeline`` in their ``initialize`` function to register that the
pipeline should be computed each trading day.  The outputs of a pipeline on
a given day can be accessed by calling ``pipeline_output`` in
``handle_data`` or ``before_trading_start``.

Parameters
----------
columns : dict, optional
    Initial columns.
screen : zipline.pipeline.term.Filter, optional
    Initial screen.
File:           /build/src/qexec_repo/zipline_repo/zipline/pipeline/pipeline.py
Type:           type