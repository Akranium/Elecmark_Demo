# Elecmark_Demo
Public demo questions for AI electrical engineering benchmark Elecmark

A custom, text-only question-answering benchmark for evaluating AI models, with
automatically gradable answers (numeric or multiple choice). This repository holds the
**public demo** (AI-written questions) and the **evaluation script**. The full
benchmark, which has the the human-written questions as well, is hosted as a **gated dataset** on
Hugging Face.

Hugging Face repo: https://huggingface.co/datasets/Akranium/Elecmark

## Repository contents

| File | Description |
|---|---|
| `demo.csv` | Public demo questions with answers (AI-written) |
| `bench.py` | Evaluation script for any OpenAI-compatible endpoint |
| `README.md` | This file |
| `LICENSE` | License of the project (MIT for demo) |

## Leaderboard

Tested models and the leaderboard is shown on the table.

| Model            | Weighted Accuracy | Level 1 | Level 2 | Level 3 | Time          |
|------------------|-------------------|---------|---------|---------|---------------|
| gemini3.8-flash  | 96.97%            | 100.00% | 88.90%  | 100.00% | 8 min 50 sec  |
| gpt6-luna        | 90.15%            | 86.70%  | 77.80%  | 96.30%  | 4 min 50 sec  |
| claude-haiku5.5  | 86.36%            | 100.00% | 83.30%  | 85.20%  | 5 min 40 sec  |
| kimi-k3.1-pro    | 75.00%            | 86.70%  | 88.90%  | 66.70%  | 17 min 20 sec |
| qwen3.8-flash    | 67.42%            | 93.30%  | 83.30%  | 55.60%  | 30 min 50 sec |
| gpt5-nano        | 59.09%            | 73.30%  | 77.80%  | 48.10%  | 44 min 20 sec |
| gpt4o-mini       | 30.30%            | 86.70%  | 50.00%  | 11.10%  | 6 min         |
| llama3.2 (local) | 10.61%            | 33.30%  | 16.70%  | 3.70%   | 1 hr 18 min   |

Local models are run on my laptop, with 16 GB of RAM.

## Scoring

- **Numeric**: correct if `|prediction − answer| / |answer| × 100 ≤ tolerans`.
- **Multiple choice**: correct if the letter matches `dogru_cevap`.
- **Weighting**: questions are weighted by difficulty: `zorluk` 1, 2, 3 → 1, 2, 3 points.
  The headline score is the **weighted accuracy** = earned points / total points, as a percentage.

Requests use temperature 0.

## Running the evaluation

`bench.py` uses [uv](https://docs.astral.sh/uv/), which installs its dependencies
(`openai`, `pandas`) automatically. No virtual environment is needed.

```bash
# local server (Ollama is the default endpoint)
uv run bench.py demo.csv --model qwen2.5:3b

# hosted API
uv run bench.py demo.csv --model [MODEL_NAME] \
    --base-url https://api.openai.com/v1 --api-key $OPENAI_API_KEY
```

Options:

| Option | Default | Description |
|---|---|---|
| `--model` | required | Model name as the endpoint expects it |
| `--base-url` | `http://localhost:11434/v1` | Any OpenAI-compatible endpoint |
| `--api-key` | `none` | API key, if the endpoint needs one |
| `--workers` | `4` | Number of parallel requests |
| `--max-tokens` | `4096` | Max output tokens |

The script prints the weighted accuracy, the unweighted accuracy, accuracy per
difficulty level, format error counts, and the ids of incorrect questions.
Nothing is written to disk.

### Running on the full benchmark

1. Request access to the gated dataset on Hugging Face and download the CSV.
2. Run `bench.py` on it the same way as on `demo.csv`.

## Notes and limitations

- The demo questions are AI-written; the full benchmark mixes human- and AI-written
  questions. Report results separately by `kaynak` when comparing.
- Some hosted reasoning models ignore or restrict the temperature setting, so results
  can vary slightly between runs.
- Question and answer errors are possible. Please open an issue for suspected errors in
  the demo.

## License

The script and the demo CSV (this repo): MIT License

The full benchmark (HF repo): Creative Commons Attribution Non Commercial No Derivatives 4.0 License

## Citation

```bibtex
@misc{olmez2026elecmark,
  title  = {Elecmark},
  author = {Mustafa Emre Ölmez},
  year   = {2026},
  url    = {https://huggingface.co/datasets/Akranium/Elecmark}
}
```
