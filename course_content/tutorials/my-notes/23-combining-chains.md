# Notebook 23: Combining Chains

A chain is also a runnable, so chains can be joined:
`grammar_chain | paragraph_generator_chain`. One invoke makes two model
calls.

Small chains are easier to test and reuse than one big prompt. Grammar
goes first, because mistakes in an early step pass to the later steps.

## A mistake I made
I gave the chain a different name from the one used below it. Now I copy
the name from the line that uses it.

## What I noticed
The model kept the word "isolated", but later described energy lost to the
surroundings, which does not fit an isolated system. Good writing can
still contain mistakes.