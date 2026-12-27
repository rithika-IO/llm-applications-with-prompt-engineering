# Notebook 21: LCEL and Chains

A chain joins steps with `|`. The output of one step is the input of the
next: `translate_template | llm | parser`.

- Template: turns my values into a prompt, so it must come first.
- llm: sends the prompt and returns a reply object.
- parser: keeps only the text, so I do not need `.content`.

## A mistake I made
I saved the chain with one name and used another, which gave a
`NameError`. I also used the old template by mistake.