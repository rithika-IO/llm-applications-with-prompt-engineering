# Notebook 12: Hello World with the OpenAI Library

## What a chat completion call does
My code sends a list of messages to a model on NVIDIA's server and gets
a reply object back. Each message has a role and content. The answer text
is in `response.choices[0].message.content`. The API does not remember
earlier calls, so I have to send old messages again.

## My token results
| Prompt | Total | Thinking | Answer |
|---|---|---|---|
| how far is the sun | 655 | 475 | 180 |
| one sentence, kilometres only (run 1) | 902 | not recorded | not recorded |
| one sentence, kilometres only (another run) | 800 | 770 | 30 |

I expected the specific prompt to use fewer tokens. The answer was shorter,
but the total was higher because the model spent more tokens thinking.

## The model gave a wrong answer
It said the Sun is 149,597,870,700 km away. That number is in metres.
The correct distance is about 149.6 million km. Following my instructions
did not make the answer correct, so important facts need checking.

## A mistake I made
I put my real API key inside `os.getenv()`. That function needs the name of
the variable, not the value: `os.getenv("NVIDIA_API_KEY")`. I also skipped
the import cell, which caused a `NameError`. Now I run cells from the top.