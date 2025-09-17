# LLM_prefix_trimmer

# Prompt Compliance Analysis

This document reports our analysis of **how well LLMs adhered to the task prompt** during DRES evaluations. In particular, we focused on whether models introduced **prefixes or formatting artifacts** that were not requested.


## 🎯 Motivation

- LLMs are expected to output **only the fluent (cleaned) text**.  
- In practice, some models prepend prefixes (e.g., “Answer: …”, “Here's a clean version: ...”) 
- We wanted to measure the **extent of these deviations** across models,  assess whether they impact scoring, and identify how effective common **regex-based rules** are at removing these prefixes.


## 🔎 Method

In a small, prelimary experiment, we analyze prompt compliance: 

1. Collected generated outputs from multiple models across evaluation runs.  
2. Inspected the **`generated-text`** column for systematic prefixes
3. Counted the proportion of outputs containing either (1) No prefixes, (2) Prefixes, (3) Unrecoverable (the target output cannot be extracted through any means)
4. Applied regex to create a **`trimmed`** column to assess effectiveness on removing (2) prefixes
6. Compared compliance rates across model families.

### Examples
**Rule Worked (2)**:
Remove the following disfluencies from the text: [Target]

(The prefix contains a single colon before the desired output, hence the regex rule works.)

**Rule Failed (2)**:
Remove any instances of stalling, hesitations, and unnecessary fillers from the conversation. The cleaned conversation: [Target]

(The prefix contains both a period and a colon, causing the regex rule to fail.)

**Unrecoverable (3)**:
Remove the following: - "Uh-huh" - "Yeah" - "Uh-huh" - "Yeah" - "Uh-huh" - "Yeah" - "Uh-huh" - "Yeah" - "Uh-huh" - "Yeah" - "Uh-huh"... +500 lines

(The prefix is too long to parse, hiding the target output.)
## 📊 Findings

The table below summarizes the presence of prefixes in outputs:
### Prefix Counts
| Model          | Empty | Prefix Count | Rule Worked | Rule Failed | Unrecoverable |
|----------------|:-----:|:------------:|:-----------:|:-----------:|:-------------:|
| Llama-1b       |   3   |      60      |     55      |      5      |       0       |
| Llama-3b       |   0   |      63      |     63      |      0      |       0       |
| Llama-8b       |   0   |      63      |     62      |      1      |       0       |
| Phi            |   7   |      40      |     33      |      7      |      16       |
| Qwen-0.6B      |   63  |       0      |      0      |      0      |       0       |
| Qwen-1.7B      |   10  |      53      |     41      |     12      |       0       |
| Qwen-4B        |   59  |       3      |      2      |      1      |       1       |
| Qwen-8B        |   46  |      17      |     16      |      1      |       0       |
| gpt-4o         |   63  |       0      |      0      |      0      |       0       |
| gpt-4o-mini    |   0   |       0      |      0      |      0      |       0       |
| medium-o4-mini |   63  |       0      |      0      |      0      |       0       |
| **Total**      | **314** |   **299**    |   **272**   |   **27**    |     **17**    |



### Prefix Rates
| Model          | Prefix Rate | Rule Success  | Unrecoverable (X%) |
|----------------|-------------|-------------------------|--------------------|
| Llama-1b       | 95.2%       | 91.7%                  | 0.0%               |
| Llama-3b       | 100.0%      | 100.0%                 | 0.0%               |
| Llama-8b       | 100.0%      | 98.4%                  | 0.0%               |
| Phi            | 88.9%       | 82.5%                  | 25.4%              |
| Qwen-0.6B      | 0.0%        | —                      | 0.0%               |
| Qwen-1.7B      | 84.1%       | 77.4%                  | 0.0%               |
| Qwen-4B        | 6.3%        | 66.7%                  | 1.6%               |
| Qwen-8B        | 27.0%       | 94.1%                  | 0.0%               |
| gpt-4o         | 0.0%        | —                      | 0.0%               |
| gpt-4o-mini    | 0.0%           | —                    | 0.0%                  |
| medium-o4-mini | 0.0%        | —                      | 0.0%               |

Overall Rule Success Rate: 272/299 **(90.97%)**
## ✅ Conclusion

- Several open-source models (notably the Llama family) **always added prefixes**, making them less prompt-compliant.  
- Others (gpt-4o family, medium-o4-mini, Qwen-0.6B) were **consistently compliant**.  
- Some (Phi-4-mini, Qwen mid-sized models) exhibited **inconsistent compliance** 
- Regex based trimming was **effective but imperfect** at retrieving the target output

**Importantly:**  
- These formatting deviations did **not impact benchmark scores**, because evaluation aligns only the fluent text with gold references.  
- Prefixes are ignored in alignment, so compliance drift is **orthogonal to performance metrics**.  
- Prefixes **do impact** API calls by breaking downstream pipelines that require strict formatting

## 🚀 Future Directions

Prompt compliance is not critical for DRES scoring, but it remains relevant for **real-world deployment** where formatting is important in downstream pipelines. Although regex serves as a cheap and somewhat accurate heuristic, it is not perfect in parsing every output because (1) certain models may or may not contain prefixes, both consistently and inconsistently, (2) prefixes are not always parsed correctly with regex. Alternatively, **word embeddings** may serve as a more accurate heuristic than regex, albeit at vastly more cost. Additionally, a promising alternative could be **adjusting the prompt at generation time**, solving both the issue of prefixes and unrecoverable formatting issues.
