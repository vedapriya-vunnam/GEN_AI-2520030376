Week 10: BERT vs GPT-2 vs FLAN-T5

This week I compared the three main types of Transformer models by giving them the same tasks. BERT is encoder-only, GPT-2 is decoder-only and FLAN-T5 is encoder-decoder.

What I learned:
- BERT reads the whole sentence in both directions, so it is good at understanding tasks like filling a missing word. It cannot generate text
- GPT-2 predicts the next token again and again, so it is good at continuing a sentence, but it is weaker at following instructions
- FLAN-T5 reads the input with the encoder and writes the output with the decoder, so it works well for instruction tasks like summarizing
- The right model depends on the task, so no single model is best for everything

How I did it:
I loaded bert-base-uncased, gpt2 and google/flan-t5-small using the transformers library. I gave all three the same tasks, which were filling a missing word, continuing a sentence and summarizing a paragraph, and compared their outputs. For example, BERT gave "exam" as its top answer for the missing word. I ran it in Google Colab.

Commands:
- pip install transformers sentencepiece
- Run the cells in the notebook
