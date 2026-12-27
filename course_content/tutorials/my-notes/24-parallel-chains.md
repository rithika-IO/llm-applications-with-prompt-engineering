# Notebook 24: Parallel Chains

Ask: does this task need the other task's result?
- Yes: run them in order with `|`.
- No: they are independent, so use `RunnableParallel`.

Sentiment, topic and follow-up question all need only the statement, so
they are independent. `RunnableParallel` returns a dictionary, and its
keys must match the names the next step expects.

It was not faster here, because `max_concurrency` is 1 to stay within the
free server's request limit.

## A mistake I made
I first thought the three tasks had to wait for each other. I also pasted
code into a Markdown cell, so it did not run.