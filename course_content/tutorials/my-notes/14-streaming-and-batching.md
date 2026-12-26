# Notebook 14: Streaming and Batching

- `invoke`: one prompt, wait for the full answer.
- `stream`: one prompt, the answer arrives in pieces. Good for chatbots.
- `batch`: a list of prompts, answers come back in the same order.

## A mistake I made
I added two prompts for each question inside the loop. That would make 20
answers for 10 questions, so they would not match. The number of prompts
must equal the number of questions.