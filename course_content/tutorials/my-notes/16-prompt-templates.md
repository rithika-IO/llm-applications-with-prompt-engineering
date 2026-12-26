# Notebook 16: Prompt Templates

A prompt template is a reusable prompt with blanks, like a function with
parameters. `template.invoke({...})` fills the blanks. It does not call
the model. `llm.invoke()` or `llm.batch()` does that.

## What I built
A text analyser that finds the sentiment, main topic and a follow-up
question for five statements.

## Mistakes I made
- I used the same name for a list and for one item in the loop, so the
  list was overwritten. Now I use plural for lists and singular for items.
- I copied a template but forgot to rewrite the instruction, so the model
  answered the wrong question without any Python error.
- Putting the repeated code in one `run_task` function fixed both problems.

## What I noticed
I asked for at most three words, but two topics had four. The output still
needs checking in code.