Week 8: Attention from scratch

This week I wrote the attention mechanism myself using PyTorch, without any ready-made function. Attention is the main idea inside a Transformer. It lets each token look at the other tokens and decide which ones matter most.

What I learned:
- Each token becomes a Query (what I am looking for), a Key (what I contain) and a Value (the information I give)
- Scaled dot-product attention: multiply Query with Key transpose, divide by the square root of d_k, apply softmax to get attention weights, then multiply the weights with Value
- A causal mask hides future tokens, so a token can only look at the ones before it
- Multi-head attention splits the embedding into several heads, each head does attention separately, and the results are joined back together

How I did it:
In main.py I first wrote the scaled_dot_product_attention function and tested it with random Query, Key and Value. Then I built a MultiHeadAttention class using nn.Module with linear layers for Query, Key, Value and the final output. I tested it with embedding size 8 and 2 heads, and printed the shapes and outputs.

Commands:
- pip install -r requirements.txt
- python main.py
