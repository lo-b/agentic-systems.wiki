# Getting started

Below are all the requirements to run the project and start coding. Apart from the _System_ and _See also_ sections,
**all sections/steps are required**.

### System

Ensure your system is up-to-date and you have the latest GPU drivers ([see the GPU section](./gpu)).

### Software

1. **_uv_** ☀️: a Python package and project manager.
   > ⚠️ **No need to manually install python**, _uv_ will install this for you.
   - [macOS](https://docs.astral.sh/uv/getting-started/installation/#__tabbed_1_1)
   - [Windows](https://docs.astral.sh/uv/getting-started/installation/#__tabbed_1_2)
2. **_docker_** 🐋: to run containerized workloads
   - [macOS](https://docs.docker.com/desktop/setup/install/mac-install/)
   - [Windows](https://docs.docker.com/desktop/setup/install/windows-install/)
3. **_ollama_** 🦙: run local LLM models with ease (using docker)
   - [macOS](https://ollama.com/download/mac)
   - [Windows](https://ollama.com/download/windows)
4. **_Visual studio code (VSCode)_**: text editor
   - [macOS](https://code.visualstudio.com/docs/setup/mac)
   - [windows](https://code.visualstudio.com/docs/setup/windows)

### Pre-requisites

1. **_clone the project_** (e.g. `git clone https://github.com/lo-b/agentic-systems`)
2. Open the repo in VSCode by running `code agentic-systems` or manually open the directory/folder.
3. Install the **_Workspace recommended extensions_**:
   > **_Right click_** > **_Open image in new tab_** to view img in detail

   |using pop-up|filter by recommended|
   |---|---|
   |![vscode-recommended-exts-install-popup](./assets/vscode-recommended-exts-install-popup.png)|![vscode-recommended-exts-filter](./assets/vscode-recommended-exts-filter.png)|

4. Inside the repository/directory, create a new file called `.env` and paste [the sample
   file](https://github.com/lo-b/agentic-systems?tab=readme-ov-file#sample-env-file) contents shown in the README.
5. Open a terminal in (or navigate to) _the directory where you cloned the project_ and run

   ```shell
   uv sync
   ```
   which will download the correct python version and required packages.
   > To open a new terminal in VSCode go to > **_Terminal_** > **_New terminal_**
6. _Restart VSCode_ to ensure the virtual environment (containing python + packages/dependencies) is loaded for correct 'intellisense' (hover over method/function to get documentation, autocompletion, etc.).

### Accounts & API keys

1. **_GitHub_**; [create one here](https://github.com/signup).
2. **_LangSmith_**; [follow the setup here](./langsmith_observability_sign_up).
   > Used for tracing (debugging) LLM calls and required when running LangGraph (+ interactive UI) locally.
3. **_Qdrant_**; [setup a vector store](./qdrant_vector_database_sign_up)
   > Vector similarity search engine; store, search and manage LLM context as a point/embedding in a (specialized
   > vector) DB.

### Post-installation

1. Download (pull) at least the `qwen3:0.6b` (size `522 MB`) model which is a relatively small model that most laptops will be able to run (in reasonable time). Either use the Ollama App or the CLI/terminal:

   ```shell
   ollama pull qwen3:0.6b
   ```
   If you have a more capable dedicated GPU you can also pull the `qwen3:4b` (`2.5 GB`) model. Feel free to [search ollama models](https://ollama.com/search) and bring your own. $^1$ $^2$
    > 🔥 If you do end up bringing your own, please state so whenever you have a question and I'm helping with debugging.
2. Run the health check python script to check if everything works correctly:
   ```shell
   uv run getting_started/healthcheck.py
   ```

> $^1$ : The amount of VRAM (video memory) required depends on the precision with which weights are stored.
> 
> To test whether your laptop is able to run a model, a decent test is to start with a model with `x`-billion parameters where `x` is the amount of VRAM of your GPU.
> 
> Run it (`ollama run <model_name>`) or use the Ollama (UI) app, and ask it a question or say 'hi' and observe if it finishes is reasonable time.

> $^2$: On Apple silicon, e.g. a MacBook with an M4-chip and `48GB` of RAM, VRAM and RAM are shared. I.e. part of the total RAM can be used as VRAM.

### See also

- [Learn X in Y Minutes](https://learnxinyminutes.com/python) for a 'TLDR' of (short intro to) Python, in particular
  the sections about (starting with; search using `Ctrl + f`) `# Dictionaries`, `# Lists`, `4. Functions` and
  `6. Classes`.
