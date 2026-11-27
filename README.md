## System Architecture

```mermaid
flowchart TD

    A["👤 User"] --> B["💻 Streamlit UI"]
    B --> C["📝 Requirement Input"]

    C --> D["🔍 RAG Retrieval<br/>ChromaDB"]

    D --> E["Fine-Tuned Qwen2.5-Coder<br/>+ PHP LoRA"]

    E --> F["⚙️ PHP Code Generator"]

    F --> G["💾 Save Generated PHP"]

    G --> H["🧪 Automated Testing"]

    H --> I{"Tests Passed?"}

    I -->|YES| J["CTGAN Synthetic Testing"]

    I -->|NO| K["🐛 AI Debug Agent"]

    K --> L["🔧 Generate Corrected PHP"]

    L --> M["💾 Save Corrected PHP"]

    M --> N["🔄 Automatic Retesting"]

    N --> O{"Retest Passed?"}

    O -->|YES| J

    O -->|NO| K

    J --> P{"CTGAN Tests Passed?"}

    P -->|YES| Q["🚀 CODE READY FOR DELIVERY"]

    P -->|NO| K
```

## Quick start

Requirements: Python 3.10+ and PHP 8.x on PATH (`php -v` should work).

**1. Create and activate a virtual environment**

Windows (PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Linux / macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**2. Install dependencies**

```bash
python -m pip install -r requirements.txt
```

**3. Configure the model API**

```powershell
copy streamlit_app\.env.example streamlit_app\.env    # Linux/macOS: cp streamlit_app/.env.example streamlit_app/.env
```

Start the model API first: open `kaggle/php-vibecoder.ipynb` on Kaggle, set
**Accelerator → GPU T4 x2**, add the secret `ngrok_token`, and **Run All**.
The notebook loads `Qwen/Qwen2.5-Coder-7B-Instruct` (change `MODEL_NAME` in the
model-loading cell to use another model).

Set `MODEL_API_URL` in `streamlit_app/.env` to the ngrok URL printed by the notebook.

**4. Run the app**

```bash
streamlit run streamlit_app/app.py
```

Use **Check connection** in the sidebar to confirm the model server is up.
The Chroma DB in `ci_app/chroma_db` rebuilds itself from `knowledge_base/` if it is missing;
without the embedding model, RAG falls back to keyword search.
