# Roadmap

Tick a box once you can explain the topic without notes. Each phase ends with something to build.

## Phase 1: Neural network basics

- [ ] Vectors, matrices and the dot product
- [ ] A single neuron: weights, bias, activation
- [ ] Loss functions: mean squared error, cross-entropy
- [ ] Derivatives, the chain rule and gradient descent
- [ ] Backpropagation by hand on a tiny network
- [ ] **Build:** a scalar autograd engine and a small MLP in plain Python

## Phase 2: Training in practice

- [ ] Tensors, broadcasting and autograd in PyTorch
- [ ] Mini-batches, learning rate, SGD and Adam
- [ ] Overfitting, validation sets and regularization
- [ ] Initialization, vanishing and exploding gradients
- [ ] Normalization and residual connections
- [ ] **Build:** an MNIST digit classifier

## Phase 3: Language modelling

- [ ] Next-token prediction as classification
- [ ] Bigram model: counting, then the same model as a neural network
- [ ] Embeddings
- [ ] Tokenization and byte pair encoding
- [ ] Perplexity and what the loss means
- [ ] **Build:** an MLP character-level model and a BPE tokenizer

## Phase 4: Transformers

- [ ] Why attention: the limits of fixed context and RNNs
- [ ] Queries, keys and values
- [ ] Causal masking and scaled dot-product attention
- [ ] Multi-head attention
- [ ] Positional information: learned, sinusoidal, rotary
- [ ] The full block: attention, MLP, residuals, layer norm
- [ ] **Build:** a small GPT trained on a text file

## Phase 5: Modern LLMs

- [ ] Sampling: temperature, top-k, top-p
- [ ] KV cache and inference cost
- [ ] Pretraining, scaling laws and data
- [ ] Fine-tuning and LoRA
- [ ] Instruction tuning, RLHF and DPO
- [ ] Mixture of experts and quantization
- [ ] Interpretability: looking inside a trained model
- [ ] **Build:** load open GPT-2 weights into your own model and generate text
