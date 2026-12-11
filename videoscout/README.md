# VideoScout

Ask a video a question, get the answer with a timestamp. This compares two ways of doing it, plain RAG and agentic RAG, on the same questions, with real token counts.

Pipeline: Whisper transcribes the video, the transcript is cut into chunks, the chunks go into a Chroma vector database, and GPT-4o mini answers questions from retrieved chunks.

## The two notebooks

- `VideoScout_Stage1_Ask_My_Videos.ipynb` builds the full pipeline on a 2-minute video. Plain RAG first, then the first agent version.
- `VideoScout_Long_Video_Test.ipynb` is the experiment: plain RAG vs agentic RAG on a 12-minute video, three questions, with the distance scores that show why plain RAG misses.

Plain RAG: the code searches the database once and the model answers from what comes back.
Agentic RAG: the agent decides what to search for, judges the results, and searches again if needed, with a step budget.

## How to run

1. Open a notebook in Google Colab.
2. Add your OpenAI API key in Colab under Secrets, named `OPENAI_API_KEY`.
3. Run all cells. The video downloads automatically; transcription takes a few minutes on CPU.

## Source videos

Both videos are from the U.S. Government Accountability Office (GAO) and are in the public domain:

- Stage 1 (2 min): https://www.youtube.com/watch?v=RdOqfwYcCeA
- Long test (12 min): https://www.youtube.com/watch?v=ZwL0Ea-iK2k

Note: answers and token counts vary between runs. A re-run will not reproduce the saved numbers exactly.
