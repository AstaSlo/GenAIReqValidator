# GenAIReqValidator: data and results

Data and result files for the article "A formal decision model for requirements compliance validation with Graph RAG-based LLMs: an industrial case study". They allow the results of the article to be recomputed: Tables 5, 7 and 8 and the values reported in Sections 4.2 and 5.1 to 5.5 that depend on the requirements, the expert scores and the result files. The files were taken from the validation tool's repository, commit 3e5a12c on 10 May 2026.

## Contents

| Path | Content |
|---|---|
| `data/reqs_full.json` | The 31 requirements (REQ-1 to REQ-31) |
| `expert_scores/expert1_scores.json` | Scores of the first expert, the gold standard ("expert scores" in the article) |
| `expert_scores/expert2_scores.json` | Scores of the second expert. "Intermediate" on semantic compliance is counted as failed in the article |
| `results/results_*.json` | One result file per configuration (34 files) |
| `check_results.py` | Recomputes the results of the article from the files above and compares them with the printed values |

Each expert file gives, for every requirement, the scores for content, semantic and data compliance (Pass, Intermediate, Fail).

Each result file contains:
- `experiment` and `config`: the name and parameters of the configuration;
- `Setup Time (s)`, `Evaluation Time (s)`, `graph_metrics`, `gold_standard`;
- `results`: one record per requirement, criterion and run (31 x 3 x 2 = 186), with the compliance assessment (`Assessment`), the LLM output with its reasons (`Evaluation`), the retrieved context (`Context`), the RAG metrics (`Faithfulness`, `Context Relevance`, `Answer Relevance`, `Retrieval Quality`, `Similarity Score`) and the evaluation time per requirement.

Notes:
- The field `Node Degree` stores E/V for a graph with V nodes and E edges. The article reports the node degree as the mean number of edges incident to a node, 2E/V (Section 3.3), which is twice the stored value.
- Where a configuration reused an existing graph, the stored setup time is close to zero. The article reports setup times only for configurations that built their own graph.
- The context of a record is stored as a list of segments. The article measures its length in characters after joining the segments with a blank line.

## Recomputing the results

```
python check_results.py .
```

The script needs Python 3.9 or later and numpy. It prints one line per value, marked `OK` when the recomputed value equals the value printed in the article and `~` when the value comes from resampling (bootstrap intervals, cross-validated selection) and can differ in the third decimal.

Not covered, because the inputs are not part of this repository: the coverage of the domain documentation and the statistics of the domain documents and the concept dictionary (Sections 4.2 and 5.3), and the annotation of the predicate values behind Fig. 5.

## Result files and configurations of the article

| File (`results_*.json`) | Configuration |
|---|---|
| baseline | B0 (chunk size 1,000, overlap 200, soft limit 800, 14 concepts, top-k 5, search depth 1, tree-of-thoughts) |
| chunk_300 ... chunk_900 | Chunk size 300 to 900 |
| overlap_100, overlap_150 | Overlap 100, 150 |
| nac_600, nac_1000 | Soft limit 600, 1,000 |
| synonyms_expanded | Expanded concept dictionary (26 concepts) |
| rso_true | Single-occurrence entity removal |
| param_value_extraction | Parameter-value extraction |
| depth_2, depth_3, depth_4 | Search depth 2, 3, 4 |
| topk_3, topk_4, topk_6, topk_7 | top-k 3, 4, 6, 7 |
| style_zero_shot, style_few_shot, style_chain_of_thought, style_cot_few_shot | Zero-shot, few-shot, chain-of-thought, CoT few-shot prompting |
| depth3_chunk700, depth3_topk6, depth3_zero_shot, depth3_pvextract | Search depth 3 combined with chunk size 700, top-k 6, zero-shot prompting, parameter-value extraction |
| combined_optimal, combined_optimal_few_shot, combined_optimal_zero_shot | C1 with tree-of-thoughts, few-shot, zero-shot prompting |
| depth3_chunk700_topk6_zero_shot | C2 |

The source code of the validation tool, including the prompts with the decision rules, is available from the authors on reasonable request.

## Licence
[authors: add terms of use for the data]
