# FeatureRequestChatbot

A small Streamlit app that lets you upload a CSV file and ask questions about it in plain English. Behind the scenes, a LangChain pandas DataFrame agent powered by OpenAI reads the data, works out the answer, and the app shows it as text, a table, a bar chart, or a line chart.

## How it works

1. You upload a CSV and type a question in the Streamlit page.
2. `agent.py` loads the CSV into a pandas DataFrame and wraps it in a LangChain `create_pandas_dataframe_agent` backed by an OpenAI LLM.
3. Your question is sent to the agent along with instructions to reply in one of four JSON shapes:

   | Response type | JSON shape |
   |---|---|
   | Plain answer | `{"answer": "..."}` |
   | Table | `{"table": {"columns": [...], "data": [[...], ...]}}` |
   | Bar chart | `{"bar": {"columns": [...], "data": [...]}}` |
   | Line chart | `{"line": {"columns": [...], "data": [...]}}` |

4. `interface.py` parses that JSON and renders it with `st.write`, `st.table`, `st.bar_chart`, or `st.line_chart`.

## Project structure

```
.
├── agent.py            # Builds the LangChain agent and sends prompts to it
├── interface.py        # Streamlit UI: upload, query box, response rendering
└── FRBotApp/
    ├── agent.py        # Same as ../agent.py
    └── interface.py    # Same as ../interface.py
```

## Requirements

- Python 3.11 (other 3.x versions will likely work)
- An OpenAI API key

Python packages:

- `streamlit`
- `pandas`
- `langchain` (an older release; the code uses `from langchain import OpenAI` and `langchain.agents.create_pandas_dataframe_agent`, which were moved in later versions)
- `openai`
- `tabulate` (needed by the pandas agent)
- `django-environ` (provides the `environ` import)

## Setup

```bash
git clone https://github.com/dwangnumbers/FeatureRequestChatbot.git
cd FeatureRequestChatbot

python -m venv .venv
source .venv/bin/activate   # on Windows: .venv\Scripts\activate

pip install streamlit pandas "langchain<0.1" openai tabulate django-environ
```

Set your OpenAI API key in the `API_KEY` variable in `agent.py`.

## Running the app

From the repository root (or from inside `FRBotApp/`, since `interface.py` imports `agent` from the same folder):

```bash
streamlit run interface.py
```

Streamlit will open the app in your browser. Then:

1. Upload a CSV file.
2. Type a question, for example:
   - "Which item has the most requests?"
   - "Show a table of the top 5 rows by rating."
   - "Make a bar chart of counts per category."
3. Click **Submit Query**.

## Limitations

- The app expects the model to return valid JSON. If it returns anything else, `json.loads` will raise an error.
- Only two chart types are supported: bar and line.
- The agent is rebuilt from the uploaded file on every query.
