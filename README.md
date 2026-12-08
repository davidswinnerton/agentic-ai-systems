# Agentic AI Systems Project

## Project Description

This project uses Python, the OpenAI API and a Jupyter notebook, `agentic_system.ipynb`, to build a single AI agent for people looking for data jobs. The agent reads a CV, searches UK job adverts for data roles, and reports which roles the CV suits and which advertised skills it lacks. The model chooses each step through function calling, and four Python tools do the reading, searching and counting. A controller checks each tool call, limits the number of steps, sends back a report containing numbers that no tool result holds, and logs every step. The notebook prepares the adverts, measures the tools' thresholds and chooses the model. It then runs six scenarios three times each, including requests outside the task and a CV with a hidden instruction, and shows a failure case. The design, behaviour and limitations are written up in `module_summary.pdf`.

## Dataset

[Data Science Job Postings & Skills (2024)](https://www.kaggle.com/datasets/asaniczka/data-science-job-postings-and-skills) by asaniczka on Kaggle, under the Open Data Commons Attribution License (ODC-By). The Kaggle page describes it as LinkedIn adverts for data roles, with each advert's skills extracted from its text with AI. The agent uses the 866 UK adverts left after cleaning, first seen between 12 and 17 January 2024.

The zip is stored in this repository unchanged, and the notebook checks it against the checksum in `config.json`, so no separate download is needed.

Two other inputs are kept in the repository. The test CVs in `cvs/` were made up for this project, so that no real person's details are used or published. British spellings come from VarCon (version 2020.12.07) by Kevin Atkinson and Benjamin Titze, stored in `data/varcon/` with its copyright and permission notice.

## Files

- `agentic_system.ipynb`: the notebook, saved with all outputs
- `module_summary.pdf`: the written report
- `architecture.png`: the architecture diagram, also shown in the notebook and the report
- `config.json`: file paths, checksums, thresholds and model settings
- `prompts/system_prompt.txt`: the persona, sent to the model as its system prompt
- `prompts/first_system_prompt.txt`: the persona's first wording, compared in section 6.8
- `cvs/`: the five made up test CVs
- `data/data-science-job-postings-and-skills.zip`: the dataset
- `data/varcon/`: the VarCon spelling list and its notice
- `logs/`: one log file for each agent run in the saved notebook
- `requirements.txt`: the Python packages and versions used, including Jupyter Notebook
- `requirements-cleaned.txt`: only the packages the notebook needs, without Jupyter

## How to Run the Project

You need Python 3.13, Git, an internet connection and an OpenAI API key with access to the four models compared in section 5.8: `gpt-4o-mini`, `gpt-4.1-mini`, `gpt-4o` and `gpt-4.1`.

1. Clone the repository, then change into the new folder:

   ```
   git clone https://github.com/davidswinnerton/agentic-ai-systems.git
   cd agentic-ai-systems
   ```

2. Install the dependencies, which include Jupyter Notebook:

   ```
   pip install -r requirements.txt
   ```

   If Jupyter is already installed, `pip install -r requirements-cleaned.txt` installs only the packages the notebook needs.

3. Set your API key in the same terminal. The notebook reads it from this environment variable, so it is never stored in the project:

   ```
   export OPENAI_API_KEY="your key"
   ```

   A key that works through a proxy, such as the Vocareum keys in the Udacity course, also needs the proxy's address:

   ```
   export OPENAI_BASE_URL="https://openai.vocareum.com/v1"
   ```

4. Start Jupyter from the same terminal, then open `agentic_system.ipynb` from the file list:

   ```
   jupyter notebook
   ```

5. Run the whole notebook with **Kernel > Restart Kernel and Run All Cells**. Each agent run adds a log file to `logs/`. The model's wording and some of its choices vary between runs even at temperature 0 (sections 5.8 and 6.7), so a new run's reports will differ in places from the saved outputs.

`requirements.txt` was created with the command below, in a new virtual environment containing only the packages the notebook imports and Jupyter Notebook. `requirements-cleaned.txt` lists the packages from that file that the notebook's imports need, without Jupyter Notebook:

```
pip freeze > requirements.txt
```
