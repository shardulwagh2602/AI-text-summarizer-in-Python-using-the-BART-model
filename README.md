# AI Text Summarizer

A Python notebook that turns a paragraph into a short summary.

## Model
facebook/bart-large-cnn from Hugging Face. It needs no written prompt, only the input text.

## Features
- Short, medium or long summary
- Returns "No input" for empty text
- Uses only the first 1024 tokens of very long text, with a warning
- Five test examples with an automatic fact check

## How to run
Open the notebook in Google Colab and click Runtime, then Run all.

## Limitations
The fact check only matches words and numbers, so summaries should also be read by a person.
