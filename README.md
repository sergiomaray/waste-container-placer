# Waste Container Placer

This project started at an AI hackathon at the University of Oviedo. The goal is to place waste containers on a grid and minimise the total distance from each home to its nearest container.

## How it works

Python selects empty cells next to roads and sends a shortlist to Gemini. Gemini suggests coordinates. The script checks that the positions are distinct, empty, and next to a road, then adds up the Manhattan distances. The model receives feedback on each proposal for the next attempt, and the script keeps the best valid result.

The project uses Python, LlamaIndex, and the Gemini API. This version uses `gemini-3.5-flash-lite`.

## Getting started

From the repository folder, install the dependencies with Python 3.10 or later.

```bash
python -m pip install -r requirements.txt
```

Copy `.env.example` to `.env` and set `GOOGLE_API_KEY` to your Google AI Studio API key. In PowerShell, use `Copy-Item .env.example .env`.

```bash
python container_placer.py
python container_placer.py 0
python container_placer.py 1
python container_placer.py 2
python container_placer.py 3
python container_placer.py 4
```

The first command runs case `0`. The script makes four attempts by default. Add `--intentos 1` for a quick test. If it finds a valid solution, it saves the map in `salidas/` using the input filename. Running the same case again overwrites its previous output.

## Input maps

Maps `1.txt` to `4.txt` come from the original project. Case `0` is a small synthetic map for a first run.

| Case | File | Grid size | Containers |
| --- | --- | --- | ---: |
| 0 | `0.txt` | 10 × 10 | 2 |
| 1 | `1.txt` | 20 × 21 | 3 |
| 2 | `2.txt` | 29 × 29 | 4 |
| 3 | `3.txt` | 40 × 40 | 5 |
| 4 | `4.txt` | 76 × 75 | 6 |

## Initial results with Gemini

I ran each map once with Gemini 3.5 Flash-Lite, with four attempts per run. The score is the sum of distances, so compare scores within the same case. Total runtime includes map preparation, model calls, and validation.

| Case | Valid proposals | Best score | Total runtime |
| --- | ---: | ---: | ---: |
| 0 | 4/4 | 26 | 8.72 s |
| 1 | 4/4 | 711 | 7.32 s |
| 2 | 4/4 | 1824 | 7.56 s |
| 3 | 4/4 | 4133 | 7.56 s |
| 4 | 4/4 | 21174 | 8.59 s |

Scores and runtimes may vary between runs.

## Project history

This project started in the [original hackathon repository](https://github.com/sergiomaray/ai-hackathon-gemini), which contains the earlier commit history.
