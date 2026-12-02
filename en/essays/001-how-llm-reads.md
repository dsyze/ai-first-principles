> **English** | [简体中文](../../zh/essays/001-how-llm-reads.md) · [Back to Home](../../README.md)

# How Does an LLM Actually "Read" a Sentence? — From Embeddings to Self-Attention

> Companion Essay · Season 1, Episode 01 (`S1-01`)

## Introduction: Two Completely Different "Apples"

Consider an ordinary sentence:

> **"Put the apple in the fridge, then take a photo with the Apple."**

A human brain effortlessly distinguishes the fruit from the smartphone in milliseconds. Yet open the hood of a large language model and you will find zero characters or words—only integer IDs and high-dimensional floating-point tensors.

How do four deterministic mathematical transformations turn raw numbers into nuanced contextual understanding?

---

## Step 1: Tokenization — The Customs Gate into Numbers

Neural networks cannot multiply letters or Chinese characters directly. A tokenizer (such as Byte-Pair Encoding, BPE) slices text into subword building blocks called **Tokens**, mapping each to an integer index in a fixed vocabulary.

This single architectural step explains a famous quirk: why frontier models sometimes miscount the number of `r`s in "strawberry." The network never inspects individual letters—it only sees opaque integer IDs representing pre-packaged token chunks.

---

## Step 2: Word Embeddings — Folding Semantics into High-Dimensional Geometry

Raw token IDs carry arbitrary ordering. An embedding table maps each ID to a dense vector spanning thousands of dimensions. Inside this semantic space, related concepts cluster together and abstract relations align along geometric directions:

$$\vec{v}_{\text{king}} - \vec{v}_{\text{man}} + \vec{v}_{\text{woman}} \approx \vec{v}_{\text{queen}}$$

**The fatal limitation of static embeddings**: both occurrences of "apple" share the exact same token ID and therefore land on the *exact same static coordinate*. Static lookup alone can never disambiguate polysemy.

---

## Step 3: Self-Attention — A Contextual Geometric Vote

The Transformer architecture (Vaswani et al., 2017) solves static ambiguity via **Self-Attention**. Each token projects into three vectors—**Query ($Q$)**, **Key ($K$)**, and **Value ($V$)**—and computes scaled dot-product resonance across every token in the window:

$$\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}\right)V$$

- The first "apple" strongly aligns its Query with the Keys of *"put"* and *"fridge,"* drifting smoothly into the **fruit / food** neighborhood.
- The second "Apple" resonates with *"take"* and *"photo,"* sliding across the manifold into the **electronics / smartphone** cluster.

Stacked across dozens of Multi-Head Attention and feed-forward layers, syntax, coreference, tone, and world associations emerge directly through iterative geometric transformations.

---

## Step 4: Softmax & Autoregressive Next-Token Relay

At the final layer, the contextualized vector projects back onto the entire vocabulary and passes through **Softmax** to produce a conditional probability distribution $P(x_t \mid x_{<t})$. One token is sampled, appended to the input sequence, and the cycle repeats—**autoregressive generation**.

## Summary

An LLM "reads" without a mental dictionary or flashes of subjective insight: **Tokenization → High-Dimensional Embeddings → Contextual Self-Attention → Autoregressive Probability Relay**.

> Next Essay: [Why Does AI Confidently Hallucinate?](002-why-ai-hallucinates.md)
