# Local Model Selection

## Select by workload

| Workload | What to evaluate |
|---|---|
| General assistant | Instruction following, factual reliability, language quality |
| Coding | Code quality, tool use, context length, repository understanding |
| Creative planning | Ideation, structured output, prompt quality |
| Agent workflows | Tool calling, multi-step reliability, instruction adherence |
| Multilingual tasks | Performance in the languages actually required |

## Practical selection process

1. Identify the task and minimum acceptable quality.
2. Check model license and usage terms.
3. Check model size, quantization, context length, and hardware recommendations.
4. Test the model on a small representative set of tasks.
5. Compare correctness, latency, tool use, and memory consumption.
6. Keep the model that best meets the actual workload, not simply the largest parameter count.

## Evaluation set

Use the same small set of prompts for each candidate:

- A normal question
- A multi-step reasoning task
- A code modification task
- A structured-output task
- A creative brief
- A tool-use task, if applicable

Record failures as well as successes. A single impressive answer is not a reliable benchmark.
