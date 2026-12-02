# langChain_learn

Personal learning notebooks for [LangChain](https://python.langchain.com/docs/how_to/#prompt-templates), based on the official how-to guides.

## Contents

- `Prompt_templates/` - notebooks on few-shot prompting:
  - How to use few shot examples
  - How to use few shot examples in chat models
- `RAG/` - Build a Question Answering application over a Graph Database

## Tech stack

- Python 3.12+
- [Poetry](https://python-poetry.org/) for dependency management
- `langchain-core`, `langchain-openai`, `langchain-chroma`, `python-dotenv`
- `ipykernel` (dev) for running the notebooks

## Project structure

```
.
├── Prompt_templates/   # few-shot prompt notebooks
├── RAG/                # graph database QA notebook
├── .env.example        # example environment variables
├── pyproject.toml
└── poetry.lock
```

## Installation

```bash
git clone https://github.com/JeerasakAnanta/langChain_learn.git
cd langChain_learn
poetry install
cp .env.example .env
```

Edit `.env` and set `OPENAI_API_KEY` to your own OpenAI API key. Never commit this file.

## Usage

Open any notebook in Jupyter or VS Code, select the Poetry virtual environment as the kernel, and run the cells.

> Note: `.env.example` also lists Qdrant and chatbot variables that appear to come from another project. TODO: confirm which variables each notebook needs.

## License

Released under the MIT License. See [LICENSE](LICENSE).
