# Resume Parser

A Python tool that reads resumes (PDF and DOCX), uses an LLM on Groq to extract structured information, and scores candidates against a job description.

## Features

- Reads resumes from `.pdf` (via `pypdf`) and `.docx` (via `python-docx`)
- Extracts structured data (name, skills, education, experience) as JSON
- Validates the output with Pydantic models
- Scores each candidate and prints a short summary
- Processes every resume in the `resumes/` folder in one run

## Tech Stack

- Python 3.13
- [Groq API](https://console.groq.com) (`openai/gpt-oss-120b`)
- Pydantic, pypdf, python-docx, python-dotenv
- [uv](https://docs.astral.sh/uv/) for dependency management

## Setup

1. **Clone the repo**
   ```bash
   git clone https://github.com/nik123-hue/resume-parser.git
   cd resume-parser
   ```

2. **Install dependencies**
   ```bash
   uv sync
   ```

3. **Add your API key.** Create a `.env` file in the project root:
   ```
   GROQ_API_KEY=your_key_here
   ```
   Get a key at https://console.groq.com/keys. Never commit this file.

4. **Add resumes.** Create a `resumes/` folder and put your `.pdf` or `.docx` files in it.
   ```bash
   mkdir resumes
   ```

## Usage

```bash
uv run resume_parser.py
```

## Project Structure

```
resume-parser/
├── resume_parser.py   # main script
├── pyproject.toml     # dependencies
├── uv.lock
├── .python-version
├── .gitignore
└── resumes/           # your resume files (not committed)
```

## Notes

- `.env` and `resumes/` are listed in `.gitignore` so your API key and personal data stay private.
- Scanned (image-only) PDFs have no selectable text, so `pypdf` can't read them.
- Only `.docx` is supported for Word files, not the old `.doc` format.
- Groq retires models from time to time. If you get a `model_not_found` error, check the [deprecations page](https://console.groq.com/docs/deprecations) and update the model name.

## License

MIT
