# Retrieval vs generation

A wrong answer has a layer. Name it before changing models.

**Retrieval quality.** Did we fetch the passages that contain the answer? Measure recall@k / MRR / hit rate on a labeled question set. Failures: bad extract (PDF tables lost), chunks that split a fact, embedding mismatch, wrong metadata filter, k too small, dense-only on keyword IDs (use hybrid/BM25).

**Generation quality.** Given the right passages, did the model stay inside them? Measure groundedness, citation accuracy, refusal on empty retrieve. Failures: prompt that allows "be helpful" over "only from context," context overflow (middle passages dropped), stale conversation memory polluting the question, temperature too high for factual tasks.

If retrieval hit rate is low, do not upgrade the LLM. If hit rate is high and answers still invent, fix the prompt, citations, and token budget.

## Ingest and retrieve

- Extract to clean text + metadata (source id, title, date, acl). Garbage in stays garbage after embedding.
- Chunk by structure (headings, sections) first; fall back to token windows. Overlap only enough to keep a sentence that straddles a boundary. Typical starting point: 200–800 tokens, ~10–20% overlap — then measure.
- One embedding model per index. Changing the model = re-embed. Similarity: use what the model was trained with (usually cosine).
- Hybrid (BM25 + dense) when queries have names, ids, or exact phrases. Rerank a small candidate set when p95 allows another hop.
- Context construction: rank, cap tokens, put the strongest chunks where the model attends (follow the model's known bias; do not dump 50 chunks).
- Citations: each claim should map to a chunk id the user can open. If you cannot cite, you should not answer as fact.
- Memory: store user preferences or prior *retrieved* facts, not the model's earlier guesses.
- Eval set: 20–50 real questions with source ids, run on every ingest/prompt change. Track retrieval hit and grounded answer separately. Cost = embed + rerank + generated tokens; p95 includes retrieve.

Empty retrieve → refuse or search-again, do not free-generate.
