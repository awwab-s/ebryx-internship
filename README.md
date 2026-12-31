# Ebryx Internship Log

## Date: December 29, 2026

**Revised core NLP concepts**

- **Bag of Words (BoW)**: represents a document as a vector of word counts over a vocabulary. It is limited and ignores grammar like negation so it misses context.
- **N-grams**: a sequence of n adjacent tokens. It can capture more context compared to BoW (1-gram). Bigrams take 2 words at once. ex: "not good", trigrams take 3 at once ex: "not very good", etc. but complexity becomes more.
- **TF-IDF (Term Frequency - Inverse Document Frequency)**: it weighs word or n-gram counts by how often a term appears in a document (TF) relative to how rare it is across the entire dataset (IDF). So it gives less importance to frequent yet insignificant words like "the" across all documents and more importance to words less frequent but distinctive to specific documents.

---
- **Word2vec**: It is a neural architecture that learns word vectors from surrounding context so similar words sit close to each other in vector space. There are 2 ways of achieving this:
  - **CBOW**: Continous bag of words predicts center word from surrounding context words.
  - **Skip-gram**: Predicts surrounding context words from center word.
- **Vector, Word, & Sentence Embeddings**: Vector embedding is the general term for mapping word data into numerical vectors. Word embeddings represent individual words, sentence embeddings represent a phrase into one vector.
- **Vector Databases**: Special databases (pinecone for mongodb, pgvector for postgresql) that index high dimensional embeddings using nearest neighbor algorithms for fast similarity search.

---

## Date: December 30, 2026

**Continued revision of NLP concepts focusing more on transformer architecture and attention.**

- **Query, Key, and Value**: these are 3 projections for each token of a sequence:
  - Query (Q): What information current token is searching for.
  - Key (K): What relevance each token offers to queries.
  - Value (V): The actual semantic payload passed forward once a key matches what the query is looking for.
- **Attention score**: Dot product of a token's query with every token's key Q.K, then scaling and applying softmax to prevent the magnitude from exploding, this produces attention weight percentages called attention score which shows how strongly each token should pay attention to others.
- **Self-Attention & Multi-Head Attention**: Self-attention allows every token in a sequence to attend to every other token in the same sequence. Multi-head attention runs multiple attention heads in parallel so the model can track different syntactic and semantic relationships simultaneously.
- **Cross-Attention**: Connects query from decoder and keys and values from encoder so decoder can focus on relevant parts of input from encoder while generating output.

**Example:**
*"The bank of a river."*
- Query: bank searches for context on what type of bank it is
- Key: river indicates it is related to geography and noun, other words give little relevance to bank
- Value: passes actual meaning (water) along to bank

- So bank token's query matches strongly with river's key, highest attention score, and thus, river's value is added to bank to clarify context that this bank is a river bank and not a money bank.
---

- **Seq2Seq**: Maps an input sequence to an output sequence like translating english sentence to french or summarizing article.
- **Encoder–Decoder**: Encoder reads the entire input seq bidirectionally to build context and decoder generates output one token at a time. Masked self-attention is used to avoid decoder looking ahead and "cheating" its way to get answer, and cross-attention to read the encoder's output which are keys and values against decoder's query.
---

- **BERT (Encoder only)**: It has no decoder but it is bidirectional. It masks 15% of words and predicts missing words with both left and right context. For tasks like text classification, next sentence prediction but bad for text generation.
- **T5 (Encoder decoder seq2seq)**: Adds short prefix to beginning of input sequence to change seq to an NLP task. Used for translation and Q/A.
- **BART (Encoder Decoder)**: It intentionsally corrupts input text, feeds noisy data to encoder and reconstructs data back (denoises) through decoder. Great for text generation.
- **GPT (Decoder Only)**: Predicts next token using masked self-attention to not look ahead. It is unnidirectional left to right. Also good in text generation and coding.


---
## Date: December 31, 2026

**Learned steps of a RAG pipeline**

- **RAG**: Retrieval Augmented Generation connects LLM to external knowledge base to retrieve relevant, private, or uptodate facts at query time. Avoids hallucinations which is LLM inventing its own answers at runtime that seem correct but are not because it only knows data it was pretrained on.
 - **Stage 1 Indexing**:
	1. Split documents into smaller chunks called tokens.
	2. Convert each token into a dense vector using an embedding model.
	3. Save vectors in a vector database.
 - **Stage 2 Retrieval & Generation**:
	1. Tokenize and convert user's prompt into a vector using the same embedding model.
	2. Search vector database for top-k closest chunks based on a similarity algorithm (cosine similarity / ANN).
	3. Augment retrieved chunks into the prompt alongside the user's question.
	4. LLM reads the context and generates a response back to user which is grounded.
   

**Then learned steps of a standard transformer architecture**

  1. Split input text into tokens (words/subwords) and map each to a vocabulary ID.
  2. Convert each token ID into a dense vector representing its basic meaning known as embedding.
  3. Add a positional vector to each embedding so word order is preserved because transformer processes text in parallel.
  4. Every input token creates Q, K, V vectors and attend to all other tokens bidirectionally to learn context (multihead self attention)
  5. Add input vector back (residual connection) so original info isnt lost and normalize values to stabilize training (Add & Norm).
  6. Pass updated vector into a FFN and another Add & Norm (repeated for N encoders).
  7. Convert output words into target embedding and add positional encoding.
  8. Causal masking blocks future tokens to prevent peeking ahead so output tokens attend to only earlier output tokens (masked multihead self attention).
  9. Decoder sends queries to match with encoder's keys and values through cross attention to focus on relevant input words, Add & Norm.
  10.  Process token through FFN, Add & Norm again (repeated for N decoders)
  11.  Linear layer to project decoder output to vocabulary size to give raw scores for each word, softmax to convert logits to probablities, highest probability word chosen

**Next module was learning about Langchain.** 
I started reading “quick-start” docs and am currently following the steps. I downloaded python packages, created tool calling agent agent.py, and created a gemini API key from google AI studio. Due to internet connectivity errors, I was unable to run the file smoothly. I’ll continue the documentation further on Friday.
