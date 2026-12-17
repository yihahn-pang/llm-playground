# AI Playground: LLM Web Apps with Groq and LLaMA

Built playful LLM web apps (Groq, LLaMA, Streamlit), including an AI task planner and a sentiment-based vibe checker.

**Tech:** Python · Streamlit · Groq API · LLaMA · Pandas

## Overview

A collection of lightweight, interactive web apps that show practical and playful uses of large language models. Each app is designed to be intuitive, even for users with little technical background.

## Key Features

**1. Sticky Note AI:** an AI-assisted task wall.
- Create tasks with names, descriptions and priority levels.
- AI-generated planning breakdowns using Groq and LLaMA.
- Checkable task points with strikethrough, sorting by priority, and editing.
- Tasks saved to `misc/sticky_note_ai_tasks.json`.

**2. Vibe Checker AI:** analyzes the vibe of a sentence.
- Classifies any sentence as **Positive** or **Negative**.
- Returns a matching response from a curated CSV dataset, with background music.

## Repository Structure

```
├─ main.py           # Entry point for the Streamlit app
├─ pages/            # Individual app pages
├─ misc/
│  ├─ sticky_note_ai_tasks.json   # Saved Sticky Note AI tasks
│  ├─ vibe_checker_ai_data.csv    # Vibe Checker AI responses
│  └─ music.mp3                   # Vibe Checker AI background audio
└─ requirements.txt
```

## Getting Started

1. Install dependencies:
   ```bash
   pip install streamlit groq pandas
   ```
2. Replace `"KEY"` in `pages/1_Sticky_Note_AI.py` and `pages/2_Vibe_Checker_AI.py` with your Groq API key, then run:
   ```bash
   streamlit run main.py
   ```

You can also deploy it on [Streamlit Community Cloud](https://share.streamlit.io/).
