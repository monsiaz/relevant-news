# relevant-news

A Python script from 2024 that asks three local models, run through Ollama, whether each article of a news feed about "Orange" concerns the telecom company's business, and writes their answers side by side in a CSV file.

## Input and output

- Input: a JSON list of articles. The script reads `name`, `description` and `url` from each. `examples/orange_sample.json` holds five.
- Output: `resultats_articles.csv` at the repository root, with the columns `name`, `description`, `url`, `mistral_nemo_response`, `llama32_response`, `gemma2_response`. `examples/resultats_articles_sample.csv` shows the rows for the five sample articles.

## Stack and requirements

- Python 3, `tqdm`
- [Ollama](https://ollama.com) installed, with `mistral-nemo:latest`, `llama3.2:latest` and `gemma2:9b` pulled

No API key. The models run on your machine.

## Run

```bash
pip install -r requirements.txt
ollama pull mistral-nemo && ollama pull llama3.2 && ollama pull gemma2:9b
python src/news_relevance_filter.py
```

The input and output paths and the prompt are constants at the top of `src/news_relevance_filter.py`.

## Result

The prompt is in French. It defines a relevant article as one about the company's finances, strategy, partnerships, investments or regulatory sanctions, gives four examples of each kind, and asks for "Oui" or "Non" only. Articles about the town of Orange, the colour or a commercial offer should get "Non".

Answers for the five sample articles (`examples/resultats_articles_sample.csv`, text columns left out):

| Article | mistral-nemo | llama3.2 | gemma2:9b |
|---|---|---|---|
| PHOTOS - À Orange, les viticulteurs brisent des bouteilles de vin [...] | Non | Non. | Non |
| Fibre optique : le Conseil d'État confirme une amende record de 26 millions d'euros pour Orange | Oui | Non. | Oui |
| Orange, la couleur incontournable de l’automne | Non | Non. | Non |
| Orange : OMEA et Mastercard digitalisent les paiements en Afrique | Oui | Non. | Oui |
| Masterclass abonnés Midi Libre : comment éviter les arnaques en ligne | Non | Oui. | Non |

On the full run of 200 articles (result file in the git history, commit `838f3db`), `gemma2:9b` answered "Oui" 148 times, `mistral-nemo` 27 times and `llama3.2` 5 times. The three models gave the same answer for 51 articles.

## Limits

- The repository holds no hand-labelled reference, so these counts show how far the models disagree and say nothing about which one is right.
- Three of the five sample articles are close to the examples written in the prompt, which makes them easy cases.
- The company name and the criteria are hard-coded in the prompt.
- The script stores each model's raw answer ("Non", "Non.", sometimes a sentence). Normalise it before counting.
- Three `ollama run` processes per article, one after the other.

## Licence

MIT, see `LICENSE`.
