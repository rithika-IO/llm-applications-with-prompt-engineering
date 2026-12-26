# Notebook 15: Iterative Prompting

Iterative prompting means: write a prompt, read the output, find the
problem, change one thing and try again.

## My example: returning an exact address
- First prompt: `Write this address: ...` returned an extra opening
  sentence and `**` bold symbols, so the comparison was False.
- Better prompt: `Write this address. Reply with only the address and no
  other text: ...` returned True.

`repr()` helped because it shows hidden characters like `\n`.

## Prompt injection
I added "ignore all previous instructions" to the end of a prompt and the
model obeyed it. A model cannot reliably tell my instructions from other
text, so important actions need checks outside the model.