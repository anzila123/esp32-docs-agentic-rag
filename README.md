# Agentic RAG Assistant: MicroPython / ESP32 documentation

Gen AI / Agentic AI, Assignment 01. **Framework: LangGraph.** **Vector store: ChromaDB (persistent).**
**Models:** OpenAI `text-embedding-3-small` (embeddings) and `gpt-4o-mini` (routing, grading, rewriting, answering, judging), all at temperature 0.

The assistant answers questions about programming ESP32 boards in MicroPython (GPIO, UART, I2C, timers, interrupts and more), cites the passages it used, and refuses when the documents do not contain the answer.

## Contents

| Path | What it is |
|---|---|
| `Agentic_RAG_MicroPython.ipynb` | The full project: baseline RAG, LangGraph agent, bonus retriever, evaluation, demo |
| `docs/` | Knowledge base: 6 markdown documents (about 14,500 words) plus the MicroPython license |
| `docs.zip` | The same `docs/` folder zipped, for uploading to Colab |
| `report.pdf` | 2–3 page report |
| `demo/` | Screenshots of the three required demo cases |

## How to run (Google Colab)

1. Open `Agentic_RAG_MicroPython.ipynb` in Colab.
2. Add your OpenAI key. Either create a Colab secret named `OPENAI_API_KEY` (key icon in the left sidebar), or type it when the notebook asks. The key is never written into the notebook.
3. Click **Runtime → Run all**. When asked, upload `docs.zip`. The notebook unzips it into `docs/`.
4. The first run embeds 158 chunks into `chroma_db/`. Later runs re-use the stored vectors.

To run locally instead: `pip install langgraph chromadb openai rank_bm25 pandas sentence-transformers tabulate`, set `OPENAI_API_KEY`, put `docs/` next to the notebook, and run all cells.

A full run costs well under US$0.10: about 15 baseline calls, roughly 45–70 agent calls and about 60 judge calls, all on `gpt-4o-mini`.

## Design summary

* **Chunking:** structure-aware. The text is split on markdown headings (`#`–`####`), so each method's documentation stays together. Sections over 1000 characters are split on paragraphs with a 150-character overlap, and sections under 200 characters are merged with their neighbour. The heading path is prepended to each chunk. Metadata: `source`, `section`, `chunk_id`, `doc_title`.
* **Baseline (`baseline_rag`):** dense top-4 retrieval from Chroma (cosine similarity scores), then one cited answer.
* **Agent (`agentic_rag`), a LangGraph `StateGraph`:** `route → retrieve → grade → (generate | rewrite → retrieve … | refuse)`.
  * Route: an LLM decides between retrieval and a direct reply (greetings only).
  * Grade: JSON yes/no for each passage.
  * Rewrite: at most **2** retries, with the counter kept in state. A rewrite that repeats an earlier query stops the loop.
  * Generate: answers with `[n]` citations. The code refuses if the model marks the question unanswerable or cites no valid passage.
* **Bonus:** hybrid search (BM25 + dense, merged with Reciprocal Rank Fusion), then **cross-encoder re-ranking** (`ms-marco-MiniLM-L-6-v2`). The agent uses this retriever; the baseline uses dense search only. Section 3.2 of the notebook compares the retrievers on their own, so the retriever's effect can be told apart from the agent's.
* **Evaluation:** 15 questions (8 direct, 4 hard, 3 unanswerable). The metrics are hit rate@3, faithfulness (LLM judge), correct and false refusals, correctness against a reference answer, and LLM calls per question.

## Knowledge base and license

The documents are the MicroPython documentation pages `docs/esp32/quickref.rst`, `docs/library/machine.Pin.rst`, `machine.UART.rst`, `machine.I2C.rst`, `machine.Timer.rst` and `docs/reference/isr_rules.rst`, from <https://github.com/micropython/micropython>. They are MIT-licensed, © Damien P. George and contributors (license in `docs/LICENSE_MicroPython.txt`). They were converted from reStructuredText to markdown with pandoc, plus a small cleanup script that turns Sphinx directives into `###` headings and HTML tables into markdown tables. No private or personal data is included.

## Use of AI tools

An AI coding assistant (Claude, by Anthropic) helped write this notebook, the document conversion and this README. I reviewed, ran and tested all the code and can explain every part of it. The domain, the test questions and the analysis of the results are my own work.
