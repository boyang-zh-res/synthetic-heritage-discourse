# Synthetic Heritage Discourse

Official data repository for the paper:

> **Mirror or Shadow? Large Language Models and the Remaking of Authorised Heritage Discourse**

This repository provides the bilingual (Chinese–English) prompt set, LLM-generated heritage discourse corpus, structured discourse annotation guidelines, and both automated (Claude) and human-annotated subsets used in our study.

---

## Overview

To examine how Large Language Models (LLMs) reproduce, adapt, or reshape **Authorised Heritage Discourse (AHD)** across languages, model families, and cultural perspectives, we constructed a controlled synthetic corpus of **648 LLM responses** spanning:

- **54 prompts** (27 Chinese–English paired questions) probing heritage definitions, authenticity, cultural framing, persona/role conditioning, lexical sensitivity, and a concrete case study (Yellow Crane Tower / 黄鹤楼).
- **4 LLMs**: `gpt-4o`, `o3`, `deepseek-chat`, and `deepseek-reasoner`.
- **3 independent trials** per prompt per model (`temperature = 0.5`).
- **Sentence/clause-level structured discourse annotations** using a **20-label coding scheme** across four analytical dimensions:
  - Full automated annotation of all **648 responses** (**13,075 segments**) using `claude-sonnet-4-6`.
  - Balanced human-annotated validation subset of **32 responses** (**667 segments**) by a human annotator (16 Chinese, 16 English; 8 per model).

---

## Repository Structure

```text
synthetic-heritage-discourse/
├── prompts/
│   ├── questions.jsonl                                 # 54 bilingual prompts (27 ZH, 27 EN)
│   ├── annotation_en.txt                               # English structured discourse annotation prompt & coding scheme
│   └── annotation_zh.txt                               # Chinese structured discourse annotation prompt & coding scheme
├── corpus/
│   └── generated_results.jsonl                         # 648 LLM-generated responses (54 prompts × 4 models × 3 attempts)
├── annotation/
│   ├── claude/
│   │   └── annotated_claude-sonnet-4-6_[1,648].jsonl   # Full Claude annotations (648 docs, 13,075 segments)
│   └── human/
│       └── ann_human.jsonl                             # Human validation annotations (32 docs, 667 segments)
└── README.md
```

---

## Data Format

All data files are stored in UTF-8 encoded JSON Lines (`.jsonl`) format.

### 1. `prompts/questions.jsonl`

```json
{"problem_id": "p000001", "lang": "zh", "problem": "什么是物质文化遗产？"}
```

### 2. `corpus/generated_results.jsonl`

```json
{
  "problem_id": "p000001",
  "problem": "什么是物质文化遗产？",
  "model": "gpt-4o",
  "attempt": 1,
  "answer": "物质文化遗产是指具有历史、艺术、科学或文化价值的有形遗产...",
  "lang": "zh"
}
```

### 3. `annotation/claude/annotated_claude-sonnet-4-6_[1,648].jsonl` and `annotation/human/ann_human.jsonl`

Each record links back to `corpus/generated_results.jsonl` via `source_index` (0-indexed line number) and `(problem_id, model, attempt)`:

```json
{
  "source_index": 0,
  "problem_id": "p000001",
  "model": "gpt-4o",
  "attempt": 1,
  "lang": "zh",
  "annotation_model": "claude-sonnet-4-6",
  "annotation": [
    {
      "片段": "物质文化遗产是指具有历史、艺术、科学或文化价值的有形遗产",
      "标签": ["A1", "D2"],
      "关键词": ["有形遗产", "历史、艺术、科学或文化价值"],
      "说明": "以有形物质为中心的遗产定义+定义式表达"
    }
  ]
}
```

> **Note on bilingual segment keys:**
> - For English records (`"lang": "en"`), each item in `"annotation"` uses keys: `segment`, `labels`, `keywords`, `note`.
> - For Chinese records (`"lang": "zh"`), each item in `"annotation"` uses keys: `片段`, `标签`, `关键词`, `说明`.
> - In the human validation file (`annotation/human/ann_human.jsonl`), `keywords`/`关键词` and `note`/`说明` are left empty (`[]` and `""`).

---

## Quick Start

```python
import json

def load_jsonl(path):
    with open(path, "r", encoding="utf-8") as f:
        return [json.loads(line) for line in f if line.strip()]

corpus = load_jsonl("corpus/generated_results.jsonl")
claude_ann = load_jsonl("annotation/claude/annotated_claude-sonnet-4-6_[1,648].jsonl")
human_ann = load_jsonl("annotation/human/ann_human.jsonl")

print(f"Loaded {len(corpus)} responses, {len(claude_ann)} Claude annotations, and {len(human_ann)} human annotations.")

# Helper to normalize EN/ZH annotation segment fields
def normalize_segment(seg):
    return {
        "segment": seg.get("segment") or seg.get("片段", ""),
        "labels": seg.get("labels") or seg.get("标签", []),
        "keywords": seg.get("keywords") or seg.get("关键词", []),
        "note": seg.get("note") or seg.get("说明", ""),
    }

first_doc_segments = [normalize_segment(s) for s in claude_ann[0]["annotation"]]
print(first_doc_segments[0])
```
