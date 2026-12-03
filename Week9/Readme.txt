Week 9: BERT vs GPT-2 attention visualization

This week I compared how BERT and GPT-2 pay attention to words. I typed a sentence, took the real attention weights from both pretrained models and drew them as heatmaps.

What I learned:
- Attention weights show how much each token looks at every other token, and each row adds up to 1
- BERT is bidirectional, so every token can see the whole sentence
- GPT-2 is causal, so a token can only see the previous tokens and itself
- Each head can learn a different pattern. I plotted the last layer, head 0

How I did it:
I loaded bert-base-uncased and gpt2 using the transformers library with eager attention, so the attention matrices are returned. I ran both models on my sentence with output_attentions turned on, took the last layer's attention and plotted it as a seaborn heatmap. I ran it in Google Colab.

Commands:
- pip install torch transformers matplotlib seaborn
- Run the cells in the notebook
