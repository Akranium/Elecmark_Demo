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

## Data format

CSV, UTF-8, one question per row.

| Column | Description |
|---|---|
| `id` | Unique question ID |
| `tur` | Question type: `metin` (text), `gorsel` (image), `video`. All questions here are `metin` |
| `alan` | Field of the question (e.g. `elektrik`, `matematik`) |
| `kategori` | Category within the field |
| `zorluk` | Difficulty: `1` = single step, `2` = multiple steps, `3` = expert |
| `dil` | Language of the question: `tr` or `en` |
| `kaynak` | Author of the question: `insan` (human) or `ai` |
| `soru` | The question text. Multiple-choice options are included in the text |
| `dogru_cevap` | The correct answer |
| `puanlama` | Scoring method: `sayisal` (numeric) or `coktan_secmeli` (multiple choice) |
| `tolerans` | Allowed relative error in percent, for numeric questions only (e.g. `0.5` = 0.5%) |
| `not` | Free-form notes from the author |

## Answer format

Models must end their reply with a single line `FINAL: <answer>`.

- **Multiple choice (`coktan_secmeli`)**: a single uppercase letter: `A`, `B`, `C` or `D`.
- **Numeric (`sayisal`)**: a plain number expressed in **base SI units**, with no unit
  text and a dot as the decimal separator (e.g. 400 mV → `0.4`, 2 kΩ → `2000`).
  Scientific notation (`4.7e-6`) is allowed.
  - **Percentages are given as fractions**: 87.5% → `0.875`.
  - If a question explicitly asks for a non-SI unit (e.g. $), the answer is in that unit.

A reply in the wrong format (units, `%` sign, lowercase letter, etc.) is invalid. The
script gives the model one retry with a format reminder; if the retry is also invalid,
the question is scored as wrong.

## Scoring

- **Numeric**: correct if `|prediction − answer| / |answer| × 100 ≤ tolerans`.
  An empty `tolerans` means exact match. If the answer is `0`, the answer must match exactly.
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
