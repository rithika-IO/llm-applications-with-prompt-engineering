# Notebook 22: Runnable Functions

`RunnableLambda` wraps a normal Python function so it can join a chain.
I used it to clean reviews before the model saw them.

Chain: clean text | make dictionary | template | llm | parser

## What I tested
I removed the dictionary step and it still worked, because the template
has only one blank. With two or more blanks it needs a dictionary.

## What I noticed
- Cleaning changed "isn't it" to "is not it", so it can damage text.
- A mixed review was called positive because I only allowed two answers.