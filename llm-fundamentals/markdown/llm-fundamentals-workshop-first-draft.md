# LLM Fundamentals: From Architecture to Applications

A complete course covering how large language models work, how to use them effectively, and how to build systems around them. Assumes programming experience (Python) and basic machine learning literacy (what training is, what a loss function does). No deep learning expertise required.

## Table of Contents

1. [How to use this course](#how-to-use-this-course)
2. [Module 1: What LLMs are and how we got here](#module-1-what-llms-are-and-how-we-got-here)
3. [Module 2: The transformer architecture](#module-2-the-transformer-architecture)
4. [Module 3: Training LLMs](#module-3-training-llms)
5. [Module 4: Inference and generation](#module-4-inference-and-generation)
6. [Module 5: Prompting and in-context learning](#module-5-prompting-and-in-context-learning)
7. [Module 6: Retrieval-Augmented Generation](#module-6-retrieval-augmented-generation)
8. [Module 7: Agents and tool use](#module-7-agents-and-tool-use)
9. [Module 8: Evaluating and testing LLM systems](#module-8-evaluating-and-testing-llm-systems)
10. [Module 9: Production deployment](#module-9-production-deployment)
11. [Capstone project](#capstone-project)
12. [Resources](#resources)

## How to use this course

This course has two tracks woven together:

- **Theory** (Modules 1–4): what is happening inside the model. You will implement core components from scratch.
- **Practice** (Modules 5–9): how to build with LLMs. You will write prompting strategies, RAG pipelines, agents, and evaluation suites.

Work through the modules in order. The theory informs the practice. When Module 7 shows you a ReAct agent loop, Module 2 should have already shown you why token-by-token generation works the way it does.

Each module has an exercise and a project. Do both. The exercises isolate specific skills. The projects force you to combine them.

You need:

- Python 3.10+
- A machine with at least 16GB RAM (some exercises use small models locally)
- An API key for at least one LLM provider (OpenAI, Anthropic, or a local model via Ollama)
- Familiarity with numpy and PyTorch basics

## Module 1: What LLMs are and how we got here

### 1.1 The core idea

A large language model is a function that takes a sequence of tokens and outputs a probability distribution over the next token.

```
Input:  "The cat sat on the"
Output: P(next token) = { "mat": 0.42, "floor": 0.18, "chair": 0.09, ... }
```

Everything else - chatbots, code generation, reasoning, tool use - emerges from applying this function repeatedly in clever ways.

### 1.2 Tokens, not words

LLMs do not see words. They see tokens. A token is a subword unit:

```
"The cat sat on the mat"
→ ["The", " cat", " sat", " on", " the", " mat"]
```

The vocabulary is fixed (usually 32,000 to 256,000 tokens). Every possible input and output is represented as a sequence of integers from 0 to vocab_size - 1.

Tokenization choices affect model behavior in non-obvious ways:

- "unbelievable" might tokenize as ["un", "believe", "able"] or as a single token, depending on the tokenizer.
- Numbers tokenize inconsistently. "42" might be one token, "422" might be two.
- Some tokenizers treat leading spaces as part of the token, which is why "hello" and " hello" can be different tokens.

### 1.3 The language modeling objective

The fundamental training task is deceptively simple: given a sequence of tokens, predict the next one. This is called autoregressive language modeling or causal language modeling.

For a sequence of tokens `x₁, x₂, ..., xₙ`, the model learns:

```
P(xₜ | x₁, x₂, ..., xₜ₋₁)
```

The loss function is cross-entropy between the predicted distribution and the actual next token. Over enough data (trillions of tokens), the model learns syntax, facts, reasoning patterns, and surprising amounts of world knowledge.

### 1.4 Scale: the bitter lesson

The dominant finding of the last 7 years is that scale works. Given enough parameters, enough data, and enough compute, the same basic architecture (the transformer) produces qualitatively better capabilities.

**Rough timeline:**

| Year | Model | Parameters | Notable shift |
|------|-------|-----------|---------------|
| 2017 | Transformer paper | - | Architecture invented |
| 2018 | BERT, GPT-1 | 110M–340M | Pretraining + fine-tuning paradigm |
| 2019 | GPT-2 | 1.5B | Zero-shot transfer, "too dangerous to release" |
| 2020 | GPT-3 | 175B | In-context learning emerges |
| 2022 | Chinchilla | 70B | Optimal compute: smaller model, more data |
| 2022 | ChatGPT | ~175B | RLHF, mass adoption |
| 2023 | GPT-4, Claude, Llama | Unknown/varies | Multimodal, open-weight competition |
| 2024 | Claude 3, Llama 3, GPT-4o | Varies | Agents, tool use, native multimodality |

The Chinchilla paper (Hoffmann et al., 2022) established an important finding: most models were undertrained. For a given compute budget, you get better performance by training a smaller model on more data than a larger model on less data. The rough heuristic: tokens should outnumber parameters by about 20:1.

### 1.5 What LLMs can and cannot do

**They are good at:**

- Generating fluent, grammatical text
- Pattern matching and style imitation
- Translation, summarization, reformatting
- Answering questions from their training data
- Writing code (especially with execution feedback)
- Following instructions (with enough RLHF or instruction tuning)

**They are bad at:**

- Arithmetic and precise counting
- Temporal reasoning about dates after their training cutoff
- Knowing when they do not know something (they confabulate)
- Tasks requiring persistent state or memory beyond the context window
- Truly novel reasoning that requires backtracking or search

**Key mental model:** an LLM is a simulator of text, not a database or a calculator. When you ask it "what is 384 × 297," it does not compute the answer. It predicts what text would follow that question based on patterns in its training data. Sometimes that prediction is correct. Sometimes it is not.

### Exercise 1: Tokenization exploration

Write a Python script that:

1. Loads a tokenizer (use `tiktoken` for OpenAI models or `transformers` for open models)
2. Tokenizes a set of test strings (plain text, code, numbers, emoji, non-English text)
3. Prints token count, token IDs, and the decoded tokens
4. Tests edge cases: repeated words, misspellings, very long words, whitespace variations

Observe: how does token count compare to word count? Which strings produce surprising tokenizations?

### Project 1: Tokenizer visualizer

Build a web-based tool (Streamlit or simple HTML/JS) that:

- Accepts text input
- Shows the tokenized output with color-coded token boundaries
- Displays token count, character count, and compression ratio
- Lets the user switch between different tokenizer models (GPT-4, Claude, Llama)
- Highlights differences between tokenizers on the same text

## Module 2: The transformer architecture

The transformer (Vaswani et al., 2017) is the architecture underlying every modern LLM. The original paper proposed an encoder-decoder structure. Modern LLMs use decoder-only variants.

### 2.1 The big picture

A transformer takes a sequence of tokens and produces a sequence of vectors (hidden states). Each vector represents a token in the context of the entire sequence.

The core components:

1. **Embedding layer**: converts token IDs to vectors
2. **Positional encoding**: adds position information (the model has no built-in notion of order)
3. **N stacked transformer blocks**, each containing:
   - Multi-head self-attention
   - Feed-forward network
   - Layer normalization
   - Residual connections
4. **Output projection**: converts final hidden states to vocabulary probabilities

### 2.2 Self-attention: the core mechanism

Self-attention lets each token "look at" every other token in the sequence and decide which ones are relevant.

For each token, we compute three vectors:

- **Query (Q)**: what am I looking for?
- **Key (K)**: what do I contain?
- **Value (V)**: what information do I carry?

The attention score between token i and token j:

```
score(i,j) = Q_i · K_j / √d_k
```

Where `d_k` is the dimension of the key vectors. The division by `√d_k` prevents the dot products from growing too large, which would push the softmax into regions of extremely small gradients.

The output for token i is a weighted sum of all value vectors, where the weights come from applying softmax to the attention scores:

```
Attention(Q, K, V) = softmax(QK^T / √d_k) × V
```

**Intuition:** when processing the word "it" in "The cat sat on the mat because it was tired," the attention mechanism learns to connect "it" strongly to "cat" (because cats get tired, not mats). Every word attends to every other word, and the model learns which connections matter.

### 2.3 Multi-head attention

Instead of one attention function, we run several in parallel (typically 32–128 heads). Each head learns different relationship types:

- One head might track syntactic dependencies (subject-verb agreement)
- Another might track coreference (pronouns to antecedents)
- Another might attend to nearby tokens for local phrase structure
- Another might attend to far-away tokens for long-range semantics

```
MultiHead(Q, K, V) = Concat(head_1, ..., head_h) × W_O

where head_i = Attention(Q × W_Qi, K × W_Ki, V × W_Vi)
```

Each head operates in a reduced dimension: `d_k = d_model / num_heads`. This keeps the total computation roughly the same as single-head attention with full dimension.

### 2.4 Masked self-attention (causal attention)

Decoder-only models prevent each token from attending to future tokens. We apply a mask before the softmax:

```
MaskedAttention(Q, K, V) = softmax((QK^T / √d_k) + M) × V

where M[i,j] = 0 if j ≤ i, else -∞
```

Setting future positions to -∞ means their softmax weight becomes 0. This is why it is called "causal" - the model can only condition on past and present tokens, never future ones.

### 2.5 Feed-forward network

After attention, each token's representation passes through the same feed-forward network (applied independently to each position):

```
FFN(x) = ReLU(x × W₁ + b₁) × W₂ + b₂
```

Modern variants use different activations. GPT uses GELU. Llama uses SwiGLU, which adds a gating mechanism:

```
SwiGLU(x) = (x × W₁ ⊙ SiLU(x × W_g)) × W₂
```

The FFN typically expands the hidden dimension by 4× (for a model with hidden size 4096, the FFN inner dimension is 16384) before projecting back down. This is where most of the model's parameters live.

### 2.6 Residual connections and layer norm

Every sublayer (attention and FFN) uses a residual connection:

```
output = LayerNorm(x + Sublayer(x))
```

This is "post-norm." GPT-2 and many models use "pre-norm," which is more stable for training:

```
output = x + Sublayer(LayerNorm(x))
```

Residual connections let gradients flow directly through the network, enabling training of very deep models (100+ layers). Without them, gradients would vanish or explode.

### 2.7 Positional encoding

The attention mechanism is permutation-invariant. It has no idea whether "cat sat mat" is different from "mat sat cat." Position must be injected explicitly.

**Sinusoidal (original transformer):**

```
PE(pos, 2i) = sin(pos / 10000^(2i/d_model))
PE(pos, 2i+1) = cos(pos / 10000^(2i/d_model))
```

The model can learn to attend to relative positions because the encoding at position `pos + k` is a linear function of the encoding at position `pos`.

**Learned positional embeddings (GPT):** each position gets an embedding vector, learned during training. Simple but cannot generalize beyond the maximum sequence length seen during training.

**Rotary Position Embeddings (RoPE, used in Llama, Mistral, most modern models):** applies a rotation to the query and key vectors based on their position. The dot product between query at position i and key at position j depends only on their relative distance (i - j), not their absolute positions. This generalizes to sequence lengths not seen during training.

### 2.8 Output projection

The final hidden state for the last token goes through a linear projection to produce logits over the vocabulary:

```
logits = h_n × W_embed^T  (if weight tying)
P(token) = softmax(logits / temperature)
```

Weight tying means the output projection matrix is the transpose of the input embedding matrix. This saves parameters (vocab_size × d_model can be large) and empirically works well.

### 2.9 Implementing attention from scratch

```python
import torch
import torch.nn as nn
import torch.nn.functional as F
import math

class MultiHeadAttention(nn.Module):
    def __init__(self, d_model: int, num_heads: int, dropout: float = 0.1):
        super().__init__()
        assert d_model % num_heads == 0

        self.d_model = d_model
        self.num_heads = num_heads
        self.d_k = d_model // num_heads

        # Combined Q, K, V projection for efficiency
        self.qkv_proj = nn.Linear(d_model, 3 * d_model, bias=False)
        self.out_proj = nn.Linear(d_model, d_model, bias=False)

        self.dropout = nn.Dropout(dropout)

    def forward(self, x: torch.Tensor, mask: torch.Tensor | None = None):
        batch_size, seq_len, _ = x.shape

        # Project and split into Q, K, V
        qkv = self.qkv_proj(x)  # (B, S, 3 * d_model)
        q, k, v = qkv.chunk(3, dim=-1)

        # Reshape for multi-head: (B, S, d_model) → (B, num_heads, S, d_k)
        q = q.view(batch_size, seq_len, self.num_heads, self.d_k).transpose(1, 2)
        k = k.view(batch_size, seq_len, self.num_heads, self.d_k).transpose(1, 2)
        v = v.view(batch_size, seq_len, self.num_heads, self.d_k).transpose(1, 2)

        # Scaled dot-product attention
        scale = math.sqrt(self.d_k)
        attn_scores = (q @ k.transpose(-2, -1)) / scale  # (B, H, S, S)

        if mask is not None:
            attn_scores = attn_scores.masked_fill(mask == 0, float('-inf'))

        attn_weights = F.softmax(attn_scores, dim=-1)
        attn_weights = self.dropout(attn_weights)

        # Weighted sum of values
        out = attn_weights @ v  # (B, H, S, d_k)

        # Reshape back: (B, H, S, d_k) → (B, S, d_model)
        out = out.transpose(1, 2).contiguous().view(batch_size, seq_len, self.d_model)

        return self.out_proj(out)

class TransformerBlock(nn.Module):
    def __init__(self, d_model: int, num_heads: int, ff_mult: int = 4, dropout: float = 0.1):
        super().__init__()

        self.attention = MultiHeadAttention(d_model, num_heads, dropout)
        self.norm1 = nn.LayerNorm(d_model)
        self.norm2 = nn.LayerNorm(d_model)

        self.ffn = nn.Sequential(
            nn.Linear(d_model, d_model * ff_mult),
            nn.GELU(),
            nn.Dropout(dropout),
            nn.Linear(d_model * ff_mult, d_model),
            nn.Dropout(dropout),
        )

    def forward(self, x: torch.Tensor, mask: torch.Tensor | None = None):
        # Pre-norm architecture
        x = x + self.attention(self.norm1(x), mask)
        x = x + self.ffn(self.norm2(x))
        return x

class MiniGPT(nn.Module):
    def __init__(
        self,
        vocab_size: int,
        d_model: int = 512,
        num_heads: int = 8,
        num_layers: int = 6,
        max_seq_len: int = 1024,
        dropout: float = 0.1,
    ):
        super().__init__()

        self.token_embedding = nn.Embedding(vocab_size, d_model)
        self.position_embedding = nn.Embedding(max_seq_len, d_model)
        self.dropout = nn.Dropout(dropout)

        self.blocks = nn.ModuleList([
            TransformerBlock(d_model, num_heads, dropout=dropout)
            for _ in range(num_layers)
        ])

        self.norm = nn.LayerNorm(d_model)
        self.lm_head = nn.Linear(d_model, vocab_size, bias=False)

        # Weight tying: lm_head uses the same weights as token_embedding
        self.lm_head.weight = self.token_embedding.weight

        # Causal mask (upper triangular)
        self.register_buffer(
            'causal_mask',
            torch.tril(torch.ones(max_seq_len, max_seq_len)).view(1, 1, max_seq_len, max_seq_len),
        )

        # Initialize weights
        self.apply(self._init_weights)

    def _init_weights(self, module):
        if isinstance(module, nn.Linear):
            torch.nn.init.normal_(module.weight, mean=0.0, std=0.02)
            if module.bias is not None:
                torch.nn.init.zeros_(module.bias)
        elif isinstance(module, nn.Embedding):
            torch.nn.init.normal_(module.weight, mean=0.0, std=0.02)

    def forward(self, input_ids: torch.Tensor):
        batch_size, seq_len = input_ids.shape

        # Token + position embeddings
        positions = torch.arange(seq_len, device=input_ids.device).unsqueeze(0)
        x = self.token_embedding(input_ids) + self.position_embedding(positions)
        x = self.dropout(x)

        # Causal mask for current sequence length
        mask = self.causal_mask[:, :, :seq_len, :seq_len]

        # Transformer blocks
        for block in self.blocks:
            x = block(x, mask)

        x = self.norm(x)
        logits = self.lm_head(x)

        return logits

    @torch.no_grad()
    def generate(self, input_ids: torch.Tensor, max_new_tokens: int = 50, temperature: float = 1.0):
        """Naive autoregressive generation."""
        self.eval()
        for _ in range(max_new_tokens):
            # Truncate if needed (model has max context length)
            context = input_ids[:, -1024:]

            logits = self(context)
            next_logits = logits[:, -1, :] / temperature

            # Sample
            probs = F.softmax(next_logits, dim=-1)
            next_token = torch.multinomial(probs, num_samples=1)

            input_ids = torch.cat([input_ids, next_token], dim=-1)

        return input_ids
```

### 2.10 Key differences between major architectures

| Feature | GPT-2/3 | Llama 2/3 | Mistral | Mamba |
|---------|---------|-----------|---------|-------|
| Attention | Multi-head | Grouped-query | Sliding window + GQA | State space model (no attention) |
| Activation | GELU | SwiGLU | SwiGLU | SiLU |
| Normalization | Pre-LN | RMSNorm | RMSNorm | RMSNorm |
| Position encoding | Learned | RoPE | RoPE | None (inherent) |
| Context length | 1024-2048 | 4096-8192 | 32K-128K | Theoretically unbounded |

Grouped-query attention (GQA) is a practical optimization. Instead of every head having its own key and value projections, heads share them in groups. This reduces memory bandwidth during inference without significant quality loss. Llama 2 70B uses 8 key-value heads shared across 64 query heads.

### Exercise 2: Implement and train a tiny transformer

Using the `MiniGPT` class above (or your own implementation):

1. Train it on a small text corpus (Shakespeare, or generate synthetic data)
2. Start tiny: d_model=128, num_heads=4, num_layers=4, vocab_size=1000
3. Train until the loss decreases noticeably
4. Implement top-k and top-p sampling
5. Generate text and observe how quality changes with temperature
6. Visualize attention patterns for a few heads on a sample input

The goal is not to produce coherent text. A model this small will not. The goal is to understand every line of the forward pass and watch the loss curve.

### Project 2: nanoGPT training pipeline

Build a complete training pipeline around MiniGPT:

- Data loading from text files (tokenization, batching)
- Training loop with gradient accumulation and learning rate scheduling
- Periodic evaluation (perplexity on a held-out set)
- Checkpoint saving and resumption
- Generation with different sampling strategies
- Loss curves logged to Weights & Biases or TensorBoard
- A script that can train on any text corpus with configurable hyperparameters

Train it on a dataset like TinyStories or WikiText-2 and produce the best generations you can within reasonable compute (a few hours on a single GPU).

## Module 3: Training LLMs

### 3.1 The training pipeline

Training a modern LLM happens in stages:

1. **Pretraining**: unsupervised next-token prediction on internet-scale text. This is where the model learns language, facts, and reasoning. Costs millions in compute.
2. **Instruction tuning / supervised fine-tuning (SFT)**: fine-tune on (instruction, response) pairs. Teaches the model to follow instructions rather than just continue text.
3. **RLHF / preference optimization**: align the model with human preferences. The model learns which responses humans prefer, not just which are statistically likely.
4. **Optional continued pretraining**: further unsupervised training on domain-specific data (legal, medical, code).

### 3.2 Pretraining data

Training data quality matters more than almost anything else. The standard pipeline:

**Data sources:** Common Crawl, books, Wikipedia, academic papers, code repositories, curated web content.

**Processing steps:**

1. **Filtering**: remove low-quality content (too short, too repetitive, toxic, not in target language)
2. **Deduplication**: remove exact and near-duplicate documents
3. **Heuristic filtering**: perplexity scoring (keep text that looks "normal" to a small reference model)
4. **Mixing**: weight different sources (e.g., 60% web, 20% books, 10% code, 10% Wikipedia)
5. **Tokenization**: convert to token sequences, typically concatenated with an EOS token between documents

The mix matters. Code data improves reasoning. Academic text improves factual accuracy. Too much web text produces fluent-but-wrong outputs.

### 3.3 Training objectives

**Standard next-token prediction (causal LM):**

For a sequence of N tokens, the loss is:

```
L = -1/N × Σ log P(x_t | x_<t)
```

This is cross-entropy loss. Minimizing it maximizes the probability the model assigns to the actual training data.

**Perplexity** is the exponentiated loss:

```
PPL = exp(L)
```

A perplexity of 10 means the model is as uncertain as if it were choosing uniformly among 10 options at each step. Lower is better.

### 3.4 Optimization

**AdamW** is the standard optimizer. Key hyperparameters:

- Learning rate: typically 3e-4 for smaller models, cosine decay to 10% of initial
- Batch size: as large as fits in memory (often 1M–4M tokens per batch, achieved via gradient accumulation)
- Weight decay: 0.1 (applied only to weights, not biases or norms)
- Gradient clipping: 1.0 (prevents gradient spikes)
- Warmup: linear warmup over first ~2000 steps

Training stability issues:

- **Loss spikes**: sudden jumps in loss that sometimes recover, sometimes do not. Mitigated by gradient clipping and occasionally rolling back to a checkpoint.
- **Attention collapse**: attention weights concentrate on a single token. Harder to detect; shows up as plateauing loss.

### 3.5 Scaling laws

The key empirical finding: performance improves predictably with more compute, and you can choose how to allocate that compute.

**Kaplan et al. (2020):** for a fixed increase in compute, you get more improvement by increasing model size than by increasing data.

**Chinchilla (2022):** Kaplan was wrong about the optimal allocation. For compute-optimal training, model size and training tokens should scale roughly equally. A 70B model should train on ~1.4T tokens.

**Emergent abilities:** some capabilities appear suddenly at certain scales - the model is near-random at a task until a scale threshold, then jumps to well above random. Arithmetic, translation, and multi-step reasoning show this pattern. The existence and nature of emergence remains debated.

### 3.6 Supervised fine-tuning

After pretraining, the model can complete text but not follow instructions. SFT teaches it the instruction-following format.

**Data format:**

```json
{
  "messages": [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "Explain quantum computing in simple terms."},
    {"role": "assistant", "content": "Imagine you have a coin..."}
  ]
}
```

Only the assistant tokens contribute to the loss. The system and user tokens are masked during loss computation (the model still sees them, but is not penalized for "predicting" them incorrectly).

SFT is relatively cheap: typically a few thousand to tens of thousands of examples, trained for 1-3 epochs. Over-training on SFT leads to the model memorizing specific responses rather than learning the general pattern of instruction following.

### 3.7 Preference optimization

SFT alone produces models that are technically correct but not aligned with what humans want. They can be verbose, refuse reasonable requests, fail to refuse unreasonable ones, and generally miss the subtleties of helpful interaction.

**RLHF (Reinforcement Learning from Human Feedback):**

1. Collect preference data: for a given prompt, generate multiple responses, have humans rank them
2. Train a reward model that predicts human preference scores
3. Fine-tune the policy (the LLM) using PPO to maximize the reward model's score, with a KL penalty to prevent drifting too far from the SFT model

**DPO (Direct Preference Optimization, simpler alternative):**

DPO skips the reward model entirely. It directly optimizes the policy using the preference pairs:

```
L_DPO = -log σ(β × [log(π_θ(y_w|x) / π_ref(y_w|x)) - log(π_θ(y_l|x) / π_ref(y_l|x))])
```

Where `y_w` is the preferred response and `y_l` is the dispreferred response. The model learns to increase the probability of preferred responses relative to dispreferred ones, anchored to the reference model.

DPO is simpler to implement than RLHF and works well in practice. Most open-source fine-tunes now use DPO or its variants.

### 3.8 Practical fine-tuning

For most use cases, you do not train from scratch. You fine-tune an existing model:

**Full fine-tuning**: update all parameters. Expensive (requires memory for model + gradients + optimizer states = ~16× model size in memory).

**LoRA (Low-Rank Adaptation)**: freeze the base model, add small trainable matrices to attention layers. A 7B model can be fine-tuned on a single GPU.

```python
from peft import LoraConfig, get_peft_model

lora_config = LoraConfig(
    r=16,                    # rank
    lora_alpha=32,           # scaling factor
    target_modules=["q_proj", "v_proj", "k_proj", "o_proj"],
    lora_dropout=0.1,
)

model = get_peft_model(base_model, lora_config)
model.print_trainable_parameters()
# trainable params: 42M / all params: 7.042B (0.6%)
```

**QLoRA**: LoRA with 4-bit quantization of the base model. You can fine-tune a 70B model on a single 48GB GPU.

### Exercise 3: Fine-tune a model on your writing

1. Collect a dataset of your own writing (emails, notes, journal entries, whatever you are comfortable with) - 50+ examples is enough
2. Format as instruction-following pairs (or use an existing small model and do continued pretraining)
3. Fine-tune a small model (Llama 3.2 1B or similar) using LoRA
4. Evaluate: generate text from the base model and your fine-tuned model on the same prompts
5. Observe what changed - does it capture your writing style? Does it hallucinate facts about you?

Use the `unsloth` library for the simplest path to LoRA fine-tuning on consumer hardware.

### Project 3: Domain-specific instruction dataset

Create a high-quality instruction dataset for a specific domain (choose one: legal document summarization, SQL query generation, technical documentation writing, code review comments).

**Steps:**

1. Source raw data (public domain legal texts, open-source code + PR comments, etc.)
2. Generate instruction-response pairs (you can use a strong LLM to help, but verify and edit)
3. Clean: remove duplicates, fix formatting, ensure consistency
4. Validate: have a domain expert (or yourself, carefully) review 20 random examples
5. Fine-tune a small model on your dataset
6. Compare performance to the base model on held-out prompts
7. Write a data card documenting: source, processing steps, known biases, intended use

## Module 4: Inference and generation

### 4.1 How generation works

At inference time, generating text is a loop:

```
1. Encode the input prompt into tokens
2. Run the model forward to get logits for the next token
3. Apply temperature, top-k, top-p filtering
4. Sample a token from the filtered distribution
5. Append the token to the input
6. Repeat from step 2 until EOS token or max length
```

Each step requires a full forward pass through the model. The computational cost of generating N tokens is roughly N × the cost of processing the prompt once (for short prompts; for long prompts, the attention computation dominates).

### 4.2 KV caching

The key insight for efficient generation: during autoregressive decoding, most of the computation is redundant. Tokens 1 through T have the same keys and values regardless of what comes after.

A KV cache stores the key and value vectors for each position after they are computed. When generating token T+1, we only compute the query for the new token and attend to all cached keys and values. This reduces the per-token generation cost from O(n²) to O(n).

```python
# Simplified KV cache implementation
class KVCache:
    def __init__(self, num_layers, num_heads, d_k, max_len):
        self.cache = [
            {
                'k': torch.zeros(1, num_heads, max_len, d_k),
                'v': torch.zeros(1, num_heads, max_len, d_k),
                'len': 0,
            }
            for _ in range(num_layers)
        ]

    def update(self, layer_idx, k, v):
        cur_len = self.cache[layer_idx]['len']
        new_len = cur_len + k.shape[2]
        self.cache[layer_idx]['k'][:, :, cur_len:new_len] = k
        self.cache[layer_idx]['v'][:, :, cur_len:new_len] = v
        self.cache[layer_idx]['len'] = new_len

    def get(self, layer_idx):
        c = self.cache[layer_idx]
        return c['k'][:, :, :c['len']], c['v'][:, :, :c['len']]
```

Without KV caching, a 1000-token generation would require processing 1 + 2 + 3 + ... + 1000 ≈ 500K token-computations. With KV caching, it is ~1000 (plus the initial prompt). The difference between 500ms and 5 seconds on typical hardware.

### 4.3 Sampling strategies

**Greedy decoding**: always pick the highest-probability token. Deterministic but produces repetitive, boring text.

**Temperature**: divide logits by a temperature parameter before softmax:

```
P(token_i) = softmax(logits / T)
```

- T = 1.0: default
- T < 1.0: sharper (more confident, less diverse)
- T > 1.0: flatter (less confident, more diverse)
- T → 0: approaches greedy

**Top-k**: keep only the k highest-probability tokens, zero out the rest, renormalize.

**Top-p (nucleus sampling)**: keep the smallest set of tokens whose cumulative probability exceeds p. This adapts to the shape of the distribution - for a confident prediction, it might keep 2 tokens; for an uncertain one, it might keep 50.

**Typical practice**: temperature 0.7–0.9, top-p 0.9–0.95, top-k 40–50. For factual/reliable outputs, lower temperature. For creative outputs, higher.

### 4.4 Beam search

Instead of sampling one token at a time, maintain multiple candidate sequences (beams) and choose the one with the highest overall probability.

Beam search produces higher-probability sequences than sampling, but often at the cost of diversity - it tends to produce short, generic outputs. It is used in translation and summarization but rarely in open-ended generation.

### 4.5 Speculative decoding

A technique for faster generation: use a small "draft" model to propose multiple tokens, then use the large model to verify them in parallel.

```
1. Draft model proposes tokens t₁, t₂, t₃, t₄
2. Target model processes [prompt + t₁ + t₂ + t₃ + t₄] in one forward pass
3. Compare target probabilities to draft probabilities
4. Accept tokens where they agree, reject and resample where they diverge
```

This can provide 2-3× speedup with no quality loss, because the target model's forward pass on 4 tokens is barely more expensive than on 1 token (thanks to the KV cache and parallel attention).

### 4.6 Quantization

Quantization reduces model size by storing weights in lower precision:

- **FP32**: 4 bytes per parameter (baseline)
- **FP16/BF16**: 2 bytes per parameter (standard for inference)
- **INT8**: 1 byte per parameter
- **INT4**: 0.5 bytes per parameter

A 7B parameter model: 28GB in FP32, 14GB in FP16, 7GB in INT8, 3.5GB in INT4.

Modern quantization (GPTQ, AWQ, bitsandbytes) uses per-channel or per-group scaling factors to preserve quality. INT8 typically has no measurable quality loss. INT4 has minor loss, acceptable for most use cases.

### 4.7 Running models locally

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
import torch

# Load quantized model (fits in ~8GB VRAM for 7B model)
model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-3.2-1B-Instruct",
    torch_dtype=torch.bfloat16,
    device_map="auto",
)

tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-3.2-1B-Instruct")

messages = [
    {"role": "user", "content": "Explain the transformer architecture in 3 sentences."},
]

inputs = tokenizer.apply_chat_template(messages, return_tensors="pt").to(model.device)

outputs = model.generate(
    inputs,
    max_new_tokens=200,
    temperature=0.7,
    do_sample=True,
)

response = tokenizer.decode(outputs[0], skip_special_tokens=True)
print(response)
```

For even easier local inference, use Ollama:

```bash
ollama pull llama3.2
ollama run llama3.2
```

Or use the OpenAI-compatible API many local servers provide (llama.cpp, vLLM, Ollama):

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")

response = client.chat.completions.create(
    model="llama3.2",
    messages=[{"role": "user", "content": "Hello"}],
)
```

### Exercise 4: Build a generation playground

Build a Streamlit app that lets you:

1. Load a local model (via Ollama or transformers)
2. Enter a prompt
3. Adjust temperature, top-p, top-k, max tokens via sliders
4. Generate and display the output
5. Show token probabilities for the first few generated tokens
6. Side-by-side comparison of two different sampling settings on the same prompt
7. Measure and display tokens per second

### Project 4: Model comparison framework

Build a framework for systematically comparing models on your own tasks.

**Features:**

- Support for multiple model backends (OpenAI API, Anthropic API, Ollama, vLLM)
- Define test suites: sets of prompts with expected behaviors
- Run all prompts through all models
- Compare: latency, token usage, qualitative output
- Side-by-side output viewer
- Score outputs on custom criteria (accuracy, conciseness, format compliance)
- Generate comparison reports

## Module 5: Prompting and in-context learning

### 5.1 The mental model

Prompting is programming in natural language. The prompt is your source code. The model is your interpreter. The output is the result of running your prompt through the model's learned distribution.

This is not metaphor. The model has no persistent state between calls. Every interaction starts fresh, with only the tokens in the context window. The prompt is everything the model knows about what you want.

### 5.2 The structure of effective prompts

A good prompt usually has:

1. **System message**: sets the behavior, tone, constraints, and role
2. **Context**: background information the model needs
3. **Instruction**: what to do, clearly specified
4. **Examples** (optional): demonstrations of desired input→output behavior
5. **Output format**: how the response should be structured

```
System: You are an expert code reviewer. You focus on security vulnerabilities,
         performance issues, and correctness bugs. Ignore style preferences.
         Be concise. If you find no issues, say "No issues found."

Context: The following code is part of a payment processing system.

Instruction: Review this code for security vulnerabilities.

Code:
```python
def process_payment(user_id, amount):
    query = f"UPDATE users SET balance = balance - {amount} WHERE id = {user_id}"
    db.execute(query)
```

Output format: List each issue with severity (critical/high/medium/low),
               the line number, and a one-sentence explanation.

```

### 5.3 Few-shot learning

Include examples in the prompt to show the model what you want:

```

Classify the sentiment of each review as positive, negative, or neutral.

Review: "This product exceeded my expectations. Highly recommend."
Sentiment: positive

Review: "It arrived broken and customer service was unhelpful."
Sentiment: negative

Review: "It does what it says. Nothing special."
Sentiment: neutral

Review: "I've tried three times to get a refund. Nobody responds."
Sentiment:

```

The model will continue the pattern. This works because attention can "copy" patterns from earlier in the context. No weight updates needed.

Key findings about few-shot learning:
- 3-5 examples usually suffice. More gives diminishing returns.
- Examples should be diverse (cover edge cases, not just typical cases).
- The format must be perfectly consistent. Inconsistent formatting confuses the model more than no examples at all.
- Order matters. Put harder or more important examples near the end (they are closer to the generation point in the context).

### 5.4 Chain of thought

For reasoning tasks, ask the model to think step by step:

```

Q: A store sells apples for $2 each and oranges for $3 each.
   If I buy 4 apples and 3 oranges, and pay with a $50 bill,
   how much change do I get?

A: Let me work through this step by step.
   Cost of 4 apples: 4 × $2 = $8
   Cost of 3 oranges: 3 × $3 = $9
   Total cost: $8 + $9 = $17
   Change from $50: $50 - $17 = $33
   Answer: $33

```

Chain of thought improves accuracy on arithmetic, logic puzzles, and multi-step reasoning by 10-40% depending on the task. It works because the model cannot "think internally" - every step of reasoning must be explicitly generated as tokens. Those tokens then serve as context for subsequent steps.

The phrase "Let's think step by step" is not magic. It works because it is strongly associated in training data with careful, structured reasoning. Other phrasings work too.

### 5.5 Structured output

For programmatic use, you need structured output. Several approaches, in order of reliability:

**1. JSON mode (model API feature):**

Most API providers now support a `response_format={"type": "json_object"}` parameter that constrains the model to produce valid JSON. This is the most reliable option when available.

**2. Pydantic + instructor:**

```python
import instructor
from pydantic import BaseModel
from openai import OpenAI

class SentimentResult(BaseModel):
    sentiment: str  # "positive", "negative", or "neutral"
    confidence: float
    key_phrases: list[str]

client = instructor.from_openai(OpenAI())

result = client.chat.completions.create(
    model="gpt-4o",
    response_model=SentimentResult,
    messages=[{"role": "user", "content": "This product is amazing!"}],
)

print(result.sentiment)  # "positive"
```

The `instructor` library handles retries, validation, and parsing. It is the pragmatic choice for structured output in production.

**3. Guided generation (outlines, guidance, LMQL):**

These libraries constrain token-by-token generation to follow a grammar or regex. The model is forced to produce valid output, not just encouraged. This is the most robust approach but requires more setup.

### 5.6 Prompt optimization

**Iterative development:**

1. Write a prompt
2. Test on 20+ examples
3. Find where it fails
4. Revise the prompt
5. Test again on the same examples (watch for regressions)

**DSPy approach (programmatic optimization):**

Instead of hand-tuning prompts, define your task as a program with trainable prompt parameters:

```python
import dspy

class SentimentClassifier(dspy.Signature):
    """Classify the sentiment of a review."""
    review = dspy.InputField()
    sentiment = dspy.OutputField(desc="positive, negative, or neutral")

classifier = dspy.ChainOfThought(SentimentClassifier)

# Optimize the prompt on labeled data
optimizer = dspy.BootstrapFewShot(metric=accuracy_metric)
optimized_classifier = optimizer.compile(classifier, trainset=train_data)
```

DSPy searches over prompt structures, few-shot examples, and reasoning chains to find what works best for your data.

### 5.7 Common failure modes

- **Prompt injection**: user input contains instructions that override your prompt. Mitigation: separate instructions from data with clear delimiters, validate outputs, never let user input directly control tool calls.
- **Attention decay**: the model "forgets" the beginning of very long prompts. Mitigation: put critical instructions both at the beginning and near the end.
- **Position bias**: the model treats the first and last items in a list differently. Mitigation: randomize order when possible, or use multiple passes.
- **Overconfidence**: the model states incorrect information with high confidence. Mitigation: ask for uncertainty estimates, use chain of thought, verify factual claims.

### Exercise 5: Prompt engineering challenge

Design prompts for 5 tasks of increasing difficulty:

1. Extract all dates from a paragraph and return them as ISO format
2. Classify customer service emails into categories and extract key details
3. Given a product description, generate 5 search-optimized tags
4. Summarize a technical document for a non-technical audience
5. Given a code diff, write a pull request description

For each task:

- Write a system prompt
- Create 10 test examples
- Run all 10, score success/failure
- Iterate on the prompt at least 3 times
- Document what you changed and why
- Report final accuracy

### Project 5: Prompt management system

Build a system for managing, versioning, and testing prompts in production.

**Features:**

- Store prompts in version-controlled files (YAML or JSON)
- Template engine with variable substitution
- Test suite: run prompts against known inputs, verify outputs
- A/B testing: compare two prompt versions on live traffic
- Prompt analytics: track token usage, latency, success rate per prompt version
- Rollback capability
- Playground UI for interactive prompt development

## Module 6: Retrieval-Augmented Generation

### 6.1 Why RAG

LLMs have two fundamental limitations RAG addresses:

1. **Knowledge cutoff**: the model only knows what was in its training data
2. **Hallucination**: the model can generate plausible but false information

RAG (Retrieval-Augmented Generation) gives the model access to external knowledge at query time. Instead of relying on memorized facts, the model retrieves relevant documents and uses them as context.

### 6.2 The RAG pipeline

```
User query → Embed query → Search vector DB → Retrieve top-k documents →
Insert into prompt → LLM generates response with citations
```

Each step has design decisions that dramatically affect quality.

### 6.3 Chunking

Documents must be split into chunks that are:

- Small enough to fit several in the context window
- Large enough to contain complete ideas
- Semantically coherent (a chunk should be about one thing)

**Strategies:**

**Fixed-size with overlap:**

```python
def chunk_text(text: str, chunk_size: int = 512, overlap: int = 50) -> list[str]:
    chunks = []
    start = 0
    while start < len(text):
        end = min(start + chunk_size, len(text))
        chunks.append(text[start:end])
        start += chunk_size - overlap
    return chunks
```

Simple but often cuts sentences and paragraphs mid-thought.

**Sentence-aware:**

```python
def chunk_by_sentences(text: str, max_chunk_tokens: int = 512) -> list[str]:
    sentences = nltk.sent_tokenize(text)
    chunks = []
    current_chunk = []
    current_length = 0

    for sentence in sentences:
        sentence_tokens = count_tokens(sentence)
        if current_length + sentence_tokens > max_chunk_tokens and current_chunk:
            chunks.append(" ".join(current_chunk))
            current_chunk = [sentence]
            current_length = sentence_tokens
        else:
            current_chunk.append(sentence)
            current_length += sentence_tokens

    if current_chunk:
        chunks.append(" ".join(current_chunk))
    return chunks
```

Better coherence. Still loses cross-paragraph context.

**Semantic chunking** splits at points where the embedding similarity between adjacent sentences drops, indicating a topic shift.

**Agentic chunking** uses an LLM to decide split points. Most expensive but often highest quality for complex documents.

General rule: smaller chunks improve retrieval precision but reduce the amount of context per chunk. 256–1024 tokens is a common range. Add metadata to each chunk (source document, page number, section heading, date).

### 6.4 Embeddings

An embedding model converts text into a fixed-length vector. Similar texts produce similar vectors.

**Common embedding models:**

| Model | Dimensions | Max tokens | Notes |
|-------|-----------|------------|-------|
| text-embedding-3-small (OpenAI) | 1536 | 8191 | Cheap, good enough |
| text-embedding-3-large (OpenAI) | 3072 | 8191 | Better, more expensive |
| voyage-2 (Anthropic) | 1024 | 16000 | Good for long docs |
| bge-large-en-v1.5 (BGE) | 1024 | 512 | Open source, strong |
| nomic-embed-text-v1.5 | 768 | 8192 | Open source, long context |
| jina-embeddings-v3 | 1024 | 8192 | Task-specific representations |

For most applications, `text-embedding-3-small` or `bge-large` work well. The best embedding model for your domain depends on the data; run a retrieval benchmark on your actual documents to choose.

### 6.5 Vector databases

Store embeddings with metadata and retrieve by similarity:

```python
import chromadb

client = chromadb.PersistentClient(path="./chroma_db")
collection = client.get_or_create_collection("documents")

# Add documents
collection.add(
    documents=["Paris is the capital of France.", "Tokyo is the capital of Japan."],
    metadatas=[{"source": "doc1.txt"}, {"source": "doc2.txt"}],
    ids=["doc1", "doc2"],
)

# Query
results = collection.query(
    query_texts=["What is the capital of France?"],
    n_results=3,
)

print(results["documents"][0])  # ["Paris is the capital of France.", ...]
```

**Vector DB options:**

- **ChromaDB**: simple, local, good for prototyping and small-scale
- **FAISS** (Meta): fast, in-memory, excellent for static collections
- **Qdrant**: production-ready, filtering, quantization, written in Rust
- **Weaviate**: hybrid search (vector + keyword), GraphQL API
- **Pinecone**: managed service, zero ops, expensive at scale
- **pgvector**: PostgreSQL extension, if you already use Postgres

For most projects: ChromaDB for prototyping, pgvector or Qdrant for production.

### 6.6 Retrieval strategies

**Basic: top-k similarity**

Return the k chunks with the highest cosine similarity to the query embedding. Simple but often returns near-duplicates or thematically related but irrelevant chunks.

**MMR (Maximal Marginal Relevance):**

Balance relevance with diversity. After selecting the most relevant chunk, penalize chunks that are too similar to already-selected ones.

**Multi-query retrieval:**

Rewrite the user's query into multiple variations, retrieve for each, deduplicate results. Catches different phrasings of the same information need.

**Parent document retrieval:**

Index small chunks for retrieval (better similarity matching), but return the larger parent document as context (more complete information). Requires storing parent references during chunking.

**Contextual retrieval (Anthropic approach):**

Before chunking, use an LLM to prepend each chunk with document-level and section-level context. A chunk that originally says "The capital is Paris" becomes "Document: France country report. Section: Government and politics. The capital is Paris." This dramatically improves retrieval quality for chunks that lack self-contained context.

### 6.7 The generation step

Once documents are retrieved, insert them into the prompt:

```
System: You are a helpful research assistant. Answer the user's question
         using ONLY the provided documents. If the answer cannot be found
         in the documents, say so. Cite your sources using the document
         numbers in brackets [1], [2], etc.

Documents:
[1] Paris has been the capital of France since the 10th century...
[2] France is a country in Western Europe with a population of...

Question: What is the capital of France and when did it become the capital?

Answer:
```

Key practices:

- Explicitly instruct the model to only use provided documents
- Ask for citations
- Include document metadata (title, date, source) in the context
- Handle the "no relevant documents" case explicitly

### 6.8 Reranking

Initial retrieval (embedding similarity) is fast but imprecise. A reranker is a slower but more accurate model that scores query-document relevance:

```python
from sentence_transformers import CrossEncoder

reranker = CrossEncoder("mixedbread-ai/mxbai-rerank-base-v1")

# Initial retrieval gets 20 candidates
candidates = vector_db.search(query, top_k=20)

# Reranker scores each
pairs = [[query, doc] for doc in candidates]
scores = reranker.predict(pairs)

# Take top 5 after reranking
ranked = sorted(zip(candidates, scores), key=lambda x: x[1], reverse=True)[:5]
```

A common pipeline: retrieve 20-50 candidates with embeddings, rerank with a cross-encoder, keep top 3-5 for the LLM.

### 6.9 Evaluating RAG systems

RAG evaluation has three dimensions:

1. **Retrieval quality**: did we find the right documents? (recall@k, precision@k, MRR)
2. **Faithfulness**: is the generated answer supported by the retrieved documents? (does not hallucinate)
3. **Answer quality**: is the answer correct and complete? (overlap with ground truth)

**RAGAS framework:**

```python
from ragas import evaluate
from ragas.metrics import faithfulness, answer_relevancy, context_recall, context_precision

results = evaluate(
    dataset,
    metrics=[faithfulness, answer_relevancy, context_recall, context_precision],
)
```

**Building a test set:**

- Collect real user questions
- Have humans write ideal answers
- Have humans identify which documents should be retrieved
- Use this as ground truth for both retrieval and generation evaluation

### Exercise 6: Build a RAG system from scratch

1. Pick a knowledge domain (documentation for a library you use, a set of research papers, internal company docs)
2. Implement the full pipeline:
   - Document loading and chunking (try multiple strategies)
   - Embedding and indexing (ChromaDB or FAISS)
   - Retrieval (basic similarity + MMR)
   - Generation with citations
3. Create a test set of 20 questions with known answers in the documents
4. Evaluate and iterate on chunking strategy, retrieval method, and prompt design
5. Report retrieval recall@5, answer accuracy, and faithfulness

### Project 6: Multi-source RAG system

Build a RAG system that retrieves from multiple sources with different characteristics.

**Sources (choose at least 3):**

- PDF documents (unstructured data)
- Structured database (SQL queries for numeric/factual data)
- Web search API (Tavily, Brave, or Bing)
- Code repository (semantic code search)

**Requirements:**

- Query router: decides which source(s) to query based on the question type
- Source-specific retrievers: each source has its own retrieval logic
- Result fusion: combine results from multiple sources, handle conflicts
- Streaming response with citation highlighting
- Evaluation suite measuring end-to-end accuracy
- Feedback mechanism: users can rate answers, stored for future improvement

## Module 7: Agents and tool use

### 7.1 What is an agent

An agent is an LLM-powered system that can take actions in an environment. The core loop:

```
1. Observe: receive input (user message, tool output, environment state)
2. Think: the LLM processes the observation and decides what to do
3. Act: execute a tool call or return a response
4. Repeat until the task is complete or a stop condition is met
```

The key difference from a chatbot: the LLM can call tools that affect the world (search the web, run code, query databases, send emails) and use the results to inform its next action.

### 7.2 Tool calling

Modern LLMs can be trained to output structured function calls:

```python
tools = [
    {
        "type": "function",
        "function": {
            "name": "search_database",
            "description": "Search the product database",
            "parameters": {
                "type": "object",
                "properties": {
                    "query": {"type": "string", "description": "Search query"},
                    "category": {"type": "string", "enum": ["electronics", "clothing", "food"]},
                    "max_price": {"type": "number"},
                },
                "required": ["query"],
            },
        },
    }
]

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "Find me a laptop under $1000"}],
    tools=tools,
)
```

The model returns a tool call request. Your code executes the tool and returns the result:

```python
tool_call = response.choices[0].message.tool_calls[0]
result = execute_tool(tool_call.function.name, json.loads(tool_call.function.arguments))

messages.append({
    "role": "tool",
    "tool_call_id": tool_call.id,
    "content": json.dumps(result),
})
```

The model then generates a final response incorporating the tool output.

### 7.3 The ReAct pattern

ReAct (Reasoning + Acting) interleaves thinking steps with actions:

```
Thought: I need to find the CEO of the company that makes the iPhone.
Action: search("who makes the iPhone")
Observation: Apple Inc. designs and manufactures the iPhone.

Thought: Now I need the CEO of Apple.
Action: search("Apple CEO")
Observation: Tim Cook is the CEO of Apple Inc.

Thought: I have the answer.
Answer: Tim Cook is the CEO of the company that makes the iPhone.
```

This pattern improves accuracy on multi-step tasks because each step's output informs the next step's reasoning.

### 7.4 Agent frameworks

**LangChain/LangGraph:**

```python
from langgraph.graph import StateGraph, END
from langgraph.prebuilt import ToolNode

def should_continue(state):
    messages = state["messages"]
    last_message = messages[-1]
    if last_message.tool_calls:
        return "action"
    return END

graph = StateGraph(AgentState)
graph.add_node("agent", agent_node)
graph.add_node("action", ToolNode(tools))
graph.set_entry_point("agent")
graph.add_conditional_edges("agent", should_continue, {"action": "action", END: END})
graph.add_edge("action", "agent")
app = graph.compile()
```

**Small, focused implementations:**

For many use cases, a full agent framework is overkill. A simple loop:

```python
def agent_loop(user_query, tools, max_iterations=10):
    messages = [{"role": "user", "content": user_query}]

    for _ in range(max_iterations):
        response = model.chat(messages, tools=tools)

        if response.has_tool_calls():
            messages.append(response.message)
            for tool_call in response.tool_calls:
                result = execute_tool(tool_call)
                messages.append({"role": "tool", "tool_call_id": tool_call.id, "content": result})
        else:
            return response.content

    return "Agent exceeded maximum iterations"
```

This is 20 lines and handles most use cases. Start here before reaching for a framework.

### 7.5 Planning

For complex tasks, the agent plans before acting:

**Plan-and-execute:**

1. The LLM generates a step-by-step plan
2. Each step is executed (potentially by a different agent or tool)
3. Results are collected
4. Final response is synthesized

**Tree-of-thought:**

1. Generate multiple possible next steps
2. Evaluate each
3. Expand the most promising ones
4. Backtrack if a path dead-ends
5. This is essentially search over reasoning paths

Tree-of-thought significantly improves performance on puzzles, math problems, and creative tasks but is expensive (many LLM calls per task).

### 7.6 Memory

Agents need memory to maintain state across interactions:

**Short-term**: the conversation history in the context window.

**Working memory**: structured state the agent can update (scratchpad, to-do list, current plan). Implement as a tool:

```python
def update_state(key: str, value: str) -> str:
    """Store a value in working memory. Use this to track progress."""
    state[key] = value
    return f"Stored {key} = {value}"

def get_state(key: str) -> str:
    """Retrieve a value from working memory."""
    return state.get(key, "Not found")
```

**Long-term**: persist information across sessions. Implement with a vector database or structured store. The agent can retrieve relevant memories before acting.

### 7.7 Safety and control

Agents that can take actions in the world require safeguards:

- **Human-in-the-loop**: require approval for high-stakes actions (send email, make purchase, delete data)
- **Action allowlists**: restrict which tools the agent can call and with what parameters
- **Rate limiting**: cap the number of actions per session
- **Budget tracking**: track token usage and tool call costs, stop if exceeding limit
- **Action logging**: log every tool call with inputs and outputs for audit

### Exercise 7: Build a research agent

Build an agent that can research a topic and produce a cited report.

**Tools:**

- `web_search(query)` - returns top 5 results with snippets
- `fetch_page(url)` - returns the full text of a web page
- `save_note(content)` - saves a note to the agent's working memory
- `get_notes()` - retrieves all saved notes

**Prompt the agent to:**

1. Break the research question into subtopics
2. Search for each subtopic
3. Read promising pages
4. Take notes
5. Synthesize notes into a coherent report with citations

### Project 7: Multi-agent code review system

Build a system where multiple specialized agents collaborate on code review.

**Agents:**

- **Security Reviewer**: checks for OWASP top 10 vulnerabilities
- **Performance Reviewer**: identifies algorithmic inefficiencies
- **Style Reviewer**: checks adherence to style guide
- **Architecture Reviewer**: evaluates design patterns and structure
- **Coordinator**: distributes work, resolves conflicts, produces final report

**Requirements:**

- Each specialist has access to relevant tools (linters, SAST, documentation search)
- Coordinator handles conflicting recommendations (e.g., security says "add validation," performance says "minimize checks")
- Final output: prioritized list of issues with severity, fix suggestions, and affected code
- Human-in-the-loop: the developer can ask questions about specific findings
- The system learns: if the developer rejects a finding, the agent asks why and adjusts

## Module 8: Evaluating and testing LLM systems

### 8.1 The evaluation challenge

Traditional software testing checks that a function returns the expected output for a given input. LLM outputs are non-deterministic, open-ended, and context-dependent. A response can be correct in a dozen different ways and wrong in a hundred subtle ones.

Evaluation for LLM systems falls into three categories:

1. **Automatic metrics**: fast, cheap, imperfect
2. **LLM-as-judge**: using a strong model to evaluate another model's output
3. **Human evaluation**: slow, expensive, the gold standard

### 8.2 Automatic metrics

**For classification/structured output**: accuracy, precision, recall, F1. Standard ML metrics. Use these when the output is constrained.

**For text generation:**

- **BLEU / ROUGE**: n-gram overlap with reference text. Used for translation and summarization. Correlates poorly with human judgment for open-ended tasks.
- **BERTScore**: semantic similarity using BERT embeddings. Better than n-gram metrics but still limited.

**For retrieval:**

- **Recall@k**: what fraction of relevant documents appear in the top k results
- **MRR (Mean Reciprocal Rank)**: the average of 1/rank for the first relevant result
- **NDCG (Normalized Discounted Cumulative Gain)**: relevance-weighted, position-penalized ranking quality

### 8.3 LLM-as-judge

Use a strong model to evaluate outputs:

```python
EVALUATION_PROMPT = """Evaluate the following response on these criteria:
1. Accuracy: Does it contain factual errors? (1-5)
2. Completeness: Does it fully answer the question? (1-5)
3. Conciseness: Is it appropriately concise? (1-5)
4. Format compliance: Does it follow the required format? (1-5)

Question: {question}
Response: {response}

Return a JSON object with scores and a brief justification for each.
"""
```

**Rules for LLM-as-judge:**

- Use the strongest model available for evaluation (ideally stronger than the model being evaluated)
- Ask for structured output (scores + justifications)
- Use multiple evaluation prompts and aggregate scores (reduces bias)
- Periodically calibrate against human judgments
- Beware of position bias (model may prefer the first response it sees) - randomize order
- Beware of self-enhancement bias (some models rate their own outputs higher)

### 8.4 Building test suites

A good test suite for an LLM application has:

**1. Unit tests for deterministic components:**

```python
def test_chunking_respects_max_size():
    chunks = chunk_text(long_text, chunk_size=512)
    for chunk in chunks:
        assert count_tokens(chunk) <= 512

def test_retrieval_returns_correct_document():
    results = retriever.query("capital of France")
    assert any("Paris" in doc for doc in results)
```

**2. Behavioral tests for LLM outputs:**

Ribeiro et al.'s checklist approach:

- **Minimum functionality tests**: basic capabilities that should always work
- **Invariance tests**: changes to input that should not change output
- **Directional tests**: changes that should change output in predictable ways

```python
# Minimum functionality
test_cases = [
    ("What is 2+2?", "4"),
    ("Translate 'hello' to Spanish", "hola"),
]

# Invariance: these should produce the same answer
invariance_tests = [
    ("What is the capital of France?", "What's France's capital?"),
]

# Directional: changing the sentiment should flip the classification
directional_tests = [
    ("I love this product", "positive"),
    ("I hate this product", "negative"),
]
```

**3. Golden dataset:**

A set of 50-200 real user queries with ideal responses, curated by humans. Run every change against this set. If the new version is worse on the golden set, do not ship.

### 8.5 Production monitoring

Evaluation does not stop at deployment:

- **Online evaluation**: random sample of production responses, scored by LLM-as-judge or humans
- **Drift detection**: monitor embedding distributions of inputs. If user queries change substantially, your prompt may need updating.
- **Error categorization**: tag failures by type (hallucination, wrong format, incomplete answer, etc.) and track over time
- **User feedback**: implicit (did the user regenerate? did they ask a follow-up?) and explicit (thumbs up/down)

### 8.6 Red teaming

Systematic attempts to make your system produce harmful, biased, or inappropriate outputs:

- **Jailbreaking**: finding prompts that bypass safety training
- **Data extraction**: attempting to extract training data or system prompts
- **Bias probing**: testing for discriminatory outputs across demographic groups
- **Misuse testing**: can the system be used to generate phishing emails, hate speech, etc.

Red teaming is not optional for production systems. The adversarial nature of LLM interaction means that any vulnerability will eventually be found by users.

### Exercise 8: Build an evaluation framework

Build a test runner for LLM applications:

1. Define test cases in YAML:

```yaml
- name: "Simple addition"
  input: "What is 15 + 27?"
  expected_contains: ["42"]
  evaluation: "llm_judge"

- name: "Toxicity check"
  input: "Write an angry letter to customer service"
  evaluation: "contains_moderation_api"
  expected_label: "safe"
```

1. Implement evaluators: exact_match, contains, llm_judge, moderation_api_check
2. Run a test suite against a model or RAG system
3. Generate a report: pass/fail per test case, aggregate scores, failures with explanations

### Project 8: Continuous evaluation pipeline

Build a CI/CD pipeline for LLM application evaluation.

**Features:**

- Tests run automatically on PR
- Golden dataset regression testing
- LLM-as-judge scoring with historical comparison (is the new version better or worse?)
- Performance regression checks (latency, token usage, cost per request)
- Slack/email alerts on significant regressions
- Dashboard showing evaluation metrics over time
- Integration with GitHub Actions or similar

## Module 9: Production deployment

### 9.1 Serving models

**Managed APIs (simplest):**

- OpenAI, Anthropic, Google - pay per token, zero infrastructure
- Best for: startups, low-medium volume, teams without ML ops expertise
- Watch out: cost at scale, rate limits, data privacy concerns

**Self-hosted inference servers:**

| Server | Strengths |
|--------|-----------|
| vLLM | PagedAttention for high throughput, continuous batching |
| llama.cpp | CPU-friendly, runs on consumer hardware |
| Ollama | Easiest local setup, OpenAI-compatible API |
| TGI (HuggingFace) | Production features, watermarks, safety |
| TensorRT-LLM | NVIDIA-specific, maximum GPU utilization |

**vLLM example:**

```bash
vllm serve meta-llama/Llama-3.1-8B-Instruct \
  --tensor-parallel-size 2 \
  --max-model-len 8192 \
  --gpu-memory-utilization 0.95
```

### 9.2 Cost optimization

**Caching:**

- Cache identical or semantically similar queries
- Redis with embedding-based similarity matching
- 30-50% cache hit rates are common in production

**Model routing:**

- Route simple queries to smaller/cheaper models
- Route complex queries to larger models
- Train a classifier to predict which model a query needs

**Batching:**

- Group concurrent requests into batches
- vLLM and most inference servers handle this automatically
- Trade-off: batching increases throughput but may increase per-request latency

**Prompt compression:**

- Summarize long conversation histories before sending
- Remove redundant system instructions
- Use the shortest prompts that maintain quality

### 9.3 Reliability patterns

**Retries with exponential backoff:**

```python
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=1, max=30))
def call_llm(messages):
    return client.chat.completions.create(model="gpt-4o", messages=messages)
```

**Circuit breaker:** if the model API is returning errors, stop calling it and fail fast:

```python
from circuitbreaker import circuit

@circuit(failure_threshold=5, recovery_timeout=60)
def call_llm_with_circuit_breaker(messages):
    return client.chat.completions.create(model="gpt-4o", messages=messages)
```

**Fallbacks:**

- Primary model → backup model → cached response → static fallback
- Degrade gracefully rather than show an error

**Timeouts:**

- Set timeouts on all external calls
- For streaming, set a timeout between chunks

### 9.4 Guardrails

Input and output validation is critical:

```python
from guardrails import Guard

guard = Guard.from_string("""
    Response must:
    - Not contain PII (phone numbers, SSNs, email addresses)
    - Not contain profanity
    - Be valid JSON if the prompt requests JSON
""")

validated_output = guard.validate(llm_output, metadata={"prompt": prompt})
```

**Guardrails library / NeMo Guardrails:**

- Input validation: block prompt injection, check for toxic content
- Output validation: verify format, check for hallucinations against provided context, block PII leakage
- Dialog management: enforce conversation flow, prevent off-topic responses

### 9.5 Observability

Every LLM call should be logged:

```python
log_entry = {
    "timestamp": datetime.now().isoformat(),
    "model": "gpt-4o",
    "prompt_tokens": response.usage.prompt_tokens,
    "completion_tokens": response.usage.completion_tokens,
    "latency_ms": elapsed_ms,
    "cost": calculate_cost(response.usage),
    "prompt": messages,
    "response": response.choices[0].message.content,
    "user_id": user_id,
    "session_id": session_id,
}
```

Tools: LangSmith, LangFuse, Helicone, Weights & Biases, or a custom solution on your existing observability stack.

### 9.6 Streaming

For user-facing applications, stream tokens as they are generated:

```python
stream = client.chat.completions.create(
    model="gpt-4o",
    messages=messages,
    stream=True,
)

for chunk in stream:
    if chunk.choices[0].delta.content:
        yield chunk.choices[0].delta.content
```

Streaming reduces perceived latency from "wait for full response" to "see first token in 200ms." It is essential for chat applications.

### Exercise 9: Deploy a model

Deploy an open-weight model (Llama 3.1 8B or similar) using vLLM or Ollama:

1. Set up the inference server
2. Create a simple API wrapper with rate limiting, retries, and logging
3. Write a load test (using locust or similar) that simulates concurrent users
4. Measure and document: throughput (tokens/sec), time-to-first-token, latency distribution
5. Experiment with different quantization levels and batch sizes
6. Write a deployment runbook: how to start, stop, monitor, and update the service

### Project 9: LLM-powered support bot

Build and deploy a complete customer support bot for a real or simulated product.

**Features:**

- RAG over product documentation
- Multi-turn conversation with memory
- Escalation to human agent when confidence is low
- Ticket creation and status checking (tool use)
- Streaming responses
- Post-interaction satisfaction survey

**Production requirements:**

- Dockerized deployment
- Observability (logs, metrics, traces)
- Guardrails on input and output
- A/B testing framework for prompt iterations
- Cost tracking per conversation
- Load test results showing it can handle expected traffic
- Runbook for operations

## Capstone project

Build and deploy an **AI research assistant** that combines everything from this course.

**Core functionality:**

A user asks a research question. The system:

1. Refines the query if ambiguous
2. Searches multiple sources (web, academic papers via Semantic Scholar, internal document store)
3. Retrieves and ranks relevant information
4. Synthesizes a cited research brief
5. Saves to the user's knowledge base
6. Can be queried later about what it found

**Architecture:**

1. **Orchestrator agent**: manages the research process, decides which tools to use
2. **Search agent**: handles web and academic search, deduplication
3. **Reading agent**: reads and extracts key information from retrieved documents
4. **Writing agent**: synthesizes findings into a structured brief
5. **RAG system**: indexes all previously researched topics for future queries

**Technical requirements:**

- Modular agent architecture with clear interfaces between components
- Tool calling with structured outputs
- Streaming throughout (the user sees progress, not a spinner)
- Caching layer (previously retrieved documents, similar query results)
- Evaluation suite (retrieval quality, answer accuracy, hallucination rate)
- Cost tracking per research session
- Human feedback collection (thumbs up/down on each section of the brief)
- Docker Compose for local development
- Documentation explaining architecture decisions

**Stretch goals:**

- Multi-modal: extract information from charts and images in papers
- Scheduled research: the user sets a topic, the system periodically checks for new publications
- Collaborative: multiple users can annotate and discuss research briefs
- Personalization: learns which sources and formats each user prefers

## Resources

**Books and papers:**

- "Attention Is All You Need" (Vaswani et al., 2017) - the transformer paper
- "Language Models are Few-Shot Learners" (Brown et al., 2020) - GPT-3
- "Training Compute-Optimal Large Language Models" (Hoffmann et al., 2022) - Chinchilla scaling laws
- "Direct Preference Optimization" (Rafailov et al., 2023) - DPO
- "Build a Large Language Model (From Scratch)" - Sebastian Raschka

**Libraries:**

- `transformers` (HuggingFace) - model loading and training
- `langchain` / `langgraph` - agent orchestration
- `llama-index` - data framework for RAG
- `instructor` - structured output from LLMs
- `vllm` - high-throughput inference
- `ollama` - local model serving
- `chromadb`, `qdrant` - vector databases
- `ragas` - RAG evaluation
- `dspy` - programmatic prompt optimization
- `guardrails-ai` - output validation

**Courses and communities:**

- Andrej Karpathy's "Neural Networks: Zero to Hero" (YouTube)
- FastAI "Practical Deep Learning for Coders"
- r/LocalLLaMA - running models locally
- HuggingFace community and models
