# AI Teacher Agent

Enter a topic and four AI agents (Professor, Advisor, Librarian, Assistant) generate a
knowledge base, learning roadmap, curated resources, and practice exercises — powered by Groq.

## Setup

```bash
pip install flask python-dotenv markdown groq
```

Add your Groq API key to `.env`:

```
GROQ_API_KEY=gsk_your_key_here
```

Get a free key at [console.groq.com](https://console.groq.com).

## Run

```bash
python main.py
```

Open http://127.0.0.1:5000

## CLI version

```bash
python test.py
```
