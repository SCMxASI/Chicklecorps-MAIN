# Chicklecorps

AI tools for legal documents and legal questions, built with Python and Flask.

### 1. General Legal AI
A chatbot that answers general legal questions.

- Prompt design and query filtering keep answers on topic
- Custom Flask web UI
- Model: `nvidia/nemotron-3-ultra-550b-a55b:free`

**Live:** https://chicklelegalassistai.netlify.app

**Code:** https://github.com/SCMxASI/General-Legal-AI-GROQ


### 2. Chickle: Contract Analyzer
Upload a contract as a PDF and get its key clauses extracted.

- Parses uploaded PDF contracts and extracts key clauses
- Custom Flask web UI
- Model: `nvidia/nemotron-3.5-lightning:free`
- Tested on 8 contracts: key clauses extracted correctly in 6 of 8

**Live:** https://chicklelegalcontractanalyzer.netlify.app

**Code:** https://github.com/SCMxASI/Chickle-Contract_Analyzer-GROQ


## Tech Stack

| Layer | Tools |
|---|---|
| Language | Python |
| Backend | Flask |
| LLM API | OpenRouter |
| Models | NVIDIA Nemotron (see above) |
| Document handling | PDF parsing |
| Frontend / hosting | HTML, CSS, JavaScript on Netlify |

## Run Locally

```bash
git clone <repo-url>
cd <repo-folder>
pip install -r requirements.txt
```

Create a `.env` file:

```
OPENROUTER_API_KEY=your_key_here
```

```bash
python app.py
```

Then open http://localhost:5000.

## Limitations

- Clause extraction was correct on 6 of 8 test contracts, so verify every output against the original document.
- Free-tier models are rate-limited and can change or be removed.
- Works best on text-based PDFs, not scanned images.

## Disclaimer

This project is for educational purposes and gives general information only. It is **not legal advice**. Consult a qualified lawyer for legal decisions.

## Author

**Mohamed Asif** | [GitHub](https://github.com/SCMxASI) | [Portfolio](https://mdasif-portfolio.netlify.app/)
