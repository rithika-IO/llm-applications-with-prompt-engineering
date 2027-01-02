# Notebook 32: Few-Shot Prompting

Few-shot prompting means showing the model examples as human and ai
messages. It copies the pattern for the next input.

- Use instructions for rules, and examples for a format or style.
- Examples teach the format, not the facts.

## My test: commit messages
I showed one `feat:` and one `fix:` example. The model also wrote `docs:`
correctly, although I never showed it. In a real tool I would list the
allowed types.

## A mistake I made
I forgot to swap the example list, so the output kept the old format.
After changing it, I had to run every cell that depends on it again.