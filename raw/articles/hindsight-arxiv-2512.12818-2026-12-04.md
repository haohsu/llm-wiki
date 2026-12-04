---
source_url: https://arxiv.org/abs/2512.12818
ingested: 2026-12-04
capture: abstract-and-metadata
note: 只镜像标题、作者、摘要与引言开头；正文 PDF 未抓取
sha256: 4a04788bd5978a7b4b1ac7351a1e7f6c3e1a0a1587cd60e14178df318b67078b
---
# Hindsight is 20/20: Building Agent Memory that Retains, Recalls, and Reflects

- Published: 2025-12-14
- arXiv: 2512.12818
- Authors: Chris Latimer (Vectorize.io), Nicoló Boschi (Vectorize.io), Andrew Neeser (The Washington Post), Chris Bartholomew (Vectorize.io), Gaurav Srivastava (Virginia Tech), Xuan Wang (Virginia Tech), Naren Ramakrishnan (Virginia Tech)

## Abstract

Agent memory has been touted as a dimension of growth for LLM-based applications, enabling agents that can accumulate experience, adapt across sessions, and move beyond single-shot question answering. The current generation of agent memory systems treats memory as an external layer that extracts salient snippets from conversations, stores them in vector or graph-based stores, and retrieves top-$k$ items into the prompt of an otherwise stateless model. While these systems improve personalization and context carry-over, they still blur the line between evidence and inference, struggle to organize information over long horizons, and offer limited support for agents that must explain their reasoning. We present Hindsight, a memory architecture that treats agent memory as a structured, first-class substrate for reasoning by organizing it into four logical networks that distinguish world facts, agent experiences, synthesized entity summaries, and evolving beliefs. This framework supports three core operations—retain, recall, and reflect—that govern how information is added, accessed, and updated. Under this abstraction, a temporal, entity-aware memory layer incrementally turns conversational streams into a structured, queryable memory bank, while a reflection layer reasons over this bank to produce answers and to update information in a traceable way. On key long-horizon conversational memory benchmarks like LongMemEval and LoCoMo, Hindsight with an open-source 20B model lifts overall accuracy from 39% to 83.6% over a full-context baseline with the same backbone and outperforms full-context GPT-4o. Scaling the backbone further pushes Hindsight to 91.4% on LongMemEval and up to 89.61% on LoCoMo (vs. 75.78% for the strongest prior open system), consistently outperforming existing memory architectures on multi-session and open-domain questions.

## 引言开头（节录）

AI agents are increasingly expected to behave less like stateless question answering systems and more like long-term partners: they are expected to remember past interactions, build up and track knowledge about the world, and maintain stable perspectives over time Packer et al. (2023); Rasmussen et al. (2025). However, the current generation of agent memory systems today are still built around short-context retrieval-augmented generation (RAG) pipelines and generic large language models (LLMs). Such designs treat memory as an external layer that extracts salient snippets from conversations…
