# SLM – Sample Notebook

A quick-start guide for running `sample.ipynb` locally.

---

## Prerequisites

- [Python 3.14+](https://www.python.org/downloads/)
- [uv](https://docs.astral.sh/uv/getting-started/installation/) (package manager)
- [VS Code](https://code.visualstudio.com/) with the **Jupyter** extension installed

---

## Installation

1. **Clone or download** this repository and open a terminal in the project folder.

2. **Install dependencies** using `uv`:

   ```powershell
   uv sync
   ```

   This reads `pyproject.toml` and installs all required packages (`openai`, `azure-identity`, `python-dotenv`, `ipykernel`) into a local `.venv`.

3. **Activate the virtual environment** (optional, VS Code handles this automatically):

   ```powershell
   .\.venv\Scripts\activate.ps1
   ```

4. uv add jupyterlab
   jupyter lab

---

## Environment variables

The notebook reads credentials from a `.env` file. Create one in the project root:

```
AZURE_OPENAI_ENDPOINT=https://<your-resource>.openai.azure.com/
AZURE_OPENAI_API_KEY=<your-api-key>
AZURE_OPENAI_DEPLOYMENT_NAME=<your-deployment-name>
AZURE_OPENAI_API_VERSION=<api-version>
```

> **⚠️ Never commit `.env` to version control.**  
> Add it to `.gitignore` to avoid accidentally exposing your API key:
>
> ```
> .env
> ```

---

## Running the notebook

1. Open **`sample.ipynb`** in VS Code.
2. Select the **kernel** that points to the `uv` virtual environment (`.venv`).  
   *(It may take a moment for VS Code to detect it — wait a few seconds after the environment is activated.)*
3. Run the cells with **Run All** or execute them one by one.

---

## Project structure

```
.
├── sample.ipynb       # Main notebook
├── main.py            # Standalone script version
├── pyproject.toml     # Project dependencies (managed by uv)
├── .env               # API credentials — NOT committed to git
└── README.md          # This file
```
