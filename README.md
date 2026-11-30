# LLM Pipeline Explorer

An interactive, single-file teaching web page that walks through the first two stages of how Large Language Models (LLMs) process text: **Tokenization** and **Sentence Embeddings in 3D**.

Built with plain HTML, CSS, and JavaScript in a single [`index.html`](index.html) file — no `npm`, no frameworks, no TypeScript, no backend, and no API keys.

**Live Demo:** https://llm-pipeline-explorer.netlify.app/

## Features

### Part 1: Tokenizer
- **Build vocabulary:** Lowercases training text, separates punctuation (`.`, `,`, `!`, `?`, `'`), counts token frequencies, sorts most frequent first, and assigns IDs starting at `0 = [UNK]`.
- **Words kept slider:** Trim the vocabulary to the top `N` most frequent words and watch the vocabulary table and tokenized chips update live.
- **Tokenize:** Displays each token as a color-coded chip (word on top, ID below; color determined by ID), splits unknown words into single-letter pieces (`z`, `##e`, `##b`, `##r`, `##a`), and reports character count, token count, and characters per token.

### Part 2: Embeddings in 3D
- **Spelling-based mode:** Hashes character 3-grams into a normalized 64-number vector and reduces it to 3D `(x, y, z)` using plain-JavaScript PCA.
- **Meaning-based mode:** Uses [Transformers.js](https://huggingface.co/docs/transformers.js) from jsDelivr with `Xenova/all-MiniLM-L6-v2` (`feature-extraction`, mean pooling, normalized) with live download progress and automatic fallback to spelling-based mode if not served over HTTP.
- **Interactive 3D Plot & Closest Pairs:** Renders an interactive 3D scatter chart with [Plotly.js](https://plotly.com/javascript/) and lists the top 5 closest sentence pairs by cosine similarity on the full embedding vectors.
- **Try your own word or sentence:** Tokenizes your input, appends it to the sentence list, redraws the 3D chart with your sentence highlighted as a larger orange dot, previews the first 8 numbers of its vector, and shows its 3 closest matches.

## How to Run

1. **Quick start (Tokenizer & Spelling-based mode):**
   Open `index.html` directly in any modern web browser.

2. **Full experience (including Meaning-based mode):**
   Serve the folder over a local HTTP server:
   ```bash
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000` in your browser.
