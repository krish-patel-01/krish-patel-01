# Krishkumar Patel

I build small, self-hosted AI systems — things that run on hardware I own rather than
behind someone else's API. Most of my work sits where language models meet real
constraints: limited RAM, no GPU, rate limits, and the question of what to do when a
model is confidently wrong.

## Selected work

**[legend-mode](https://github.com/krish-patel-01/legend-mode)** — A local model router.
A 350M model classifies every request and a heavier specialist is hot-swapped in via
Ollama only when one is actually needed, then evicted when idle. Runs entirely on CPU.
The model tiers were chosen by measurement, not preference: the small model turned out
to have no ability to tell a right answer from a wrong one, which is why verification
can't be delegated downward.

**[NEO](https://github.com/krish-patel-01/NEO)** — A ReAct agent that reasons in a loop
and calls tools when it needs facts. Web search runs through a self-hosted SearXNG
instance rather than a third-party search API. Ships a CLI and an optional HTTP API.

**[ASR_speech_recognition](https://github.com/krish-patel-01/ASR_speech_recognition)** —
Real-time streaming transcription for Hindi, Gujarati and Marathi, built on NVIDIA NeMo
IndicConformer models. Transcribes live microphone input or a YouTube stream, using
separate buffers for low-latency display and for the saved transcript.

**[AI-Safety_POC](https://github.com/krish-patel-01/AI-Safety_POC)** — Four pretrained
transformer models composed into a chat safety filter, scoring messages for abuse,
crisis signals, escalation and age-appropriateness. A proof of concept, and documented
as one — the limitations section is the honest part.

**[YT_automated_video_upload](https://github.com/krish-patel-01/YT_automated_video_upload)** —
A spreadsheet-driven YouTube uploader. A daemon polls an Excel queue, generates trending
tags, uploads, and writes the result back into the sheet.

## Tools

Python · PyTorch · Transformers · NeMo · FastAPI · Streamlit · Ollama · Docker · uv · ruff

Each repository's README covers the design decisions and the trade-offs behind them,
including the ones that didn't work out.
