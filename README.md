# Report-Building Agent

This project will help you build a sophisticated document processing system using LangChain and LangGraph. You'll create an AI assistant that can answer questions, summarize documents, and perform calculations on financial and healthcare documents.

This document assistant uses a multi-agent architecture with LangGraph to handle different types of user requests:

* Q&A Agent: Answers specific questions about document content
* Summarization Agent: Creates summaries and extracts key points from documents
* Calculation Agent: Performs mathematical operations on document data

## Project Structure

```
doc_assistant_project/
├── src/
│   ├── schemas.py        # Pydantic models
│   ├── retrieval.py      # Document retrieval
│   ├── tools.py          # Agent tools
│   ├── prompts.py        # Prompt templates
│   ├── agent.py          # LangGraph workflow
│   └── assistant.py      # Main agent
├── sessions/             # Saved conversation sessions
├── main.py               # Entry point
├── requirements.txt      # Dependencies
└── README.md             # This file
```

## Installation

Try to use Ubuntu for better results.

Install `graphviz` in Ubuntu:

```
sudo apt update
sudo apt install -y graphviz graphviz-dev
```

Install all the Python modules required to run the project:

```
cd starter
python -m pip install -r requirements.txt
```

## Running

CD into the directory `starter`.
And run the Python file `main.py`.

```
cd starter
python main.py
```

## Implementation decisions

We, Udacity and I, used LangGraph to implement the state machine to control the AI agent.
We also used LangChain and Pydantic in order to enforce structured outputs.

## How state and memory works

Here is the state machine implemented in LangGraph:

![starter/images/langgraph.png](starter/images/langgraph.png)

We start and then classify the intent based on the prompt. There are 4 types of action: Questions & Answers, summarization, calculation, and none of them.
None is routed to questions & answers. After processing the corresponding action, the memory is updated in order to keep track of the session messages. Finally, the graph is over. The graph can be run again with another prompt.

## How structured outputs are enforced

LangChain uses Pydantic to enforce structured outputs. Basically, we define schemas with prompt-like descriptions of what the fields should have. The LLM figures out how to fill that structured information based on the prompt. Like this:

![starter/images/example.jpeg](starter/images/example.jpeg)

Here is an example of a schema:

```
class AnswerResponse(BaseModel):
    """Structured response for Q&A tasks - TO BE IMPLEMENTED"""
    question: str = Field(description="The original user question.")
    answer: str = Field(description="The generated answer to the question.")
    sources: List[str] = Field(description="List of source document IDs used.")
    confidence: float = Field(ge=0.0, le=1.0, description="Confidence score between 0 and 1.")
    timestamp: datetime = Field(default_factory=datetime.now)
```

Fields can also have enforced types, default values, and constraints like `greater or equal` (ge) or `lesser or equal` (le).

## Example conversations demonstrating all features

Here are some instructions you can test:

| Instruction | Intent | Assistant's Answer |
|---------|---------|---------|
| How many documents do you have? | qa | There are a total of 5 documents in the system. |
| What's the total amount in invoice INV-001? | calculation | The total amount in invoice INV-001 is $22,000, which includes a subtotal of $20,000 and a tax of $2,000. |
| Summarize all contracts | summarization | ### Contract Summary<br><br>**Document ID:** CON-001  <br>**Title:** Service Agreement  <br>**Date:** January 1, 2024  <br>**Parties Involved:**  <br>- **Provider:** DocDacity Solutions Inc.  <br>- **Client:** Healthcare Partners LLC  <br><br>**Services Provided:**  <br>1. Document Processing Platform Access  <br>2. 24/7 Technical Support  <br>3. Monthly Data Analytics Reports  <br>4. Compliance Monitoring  <br><br>**Financial Details:**  <br>- **Monthly Fee:** $15,000  <br>- **Total Contract Value:** $180,000  <br><br>**Duration:** 12 months  <br><br>**Termination Clause:** Either party may terminate the agreement with 60 days written notice.<br>|
| Calculate the sum of all invoice totals | calculation | The sum of all invoice totals is $305,800. |
| Find documents with amounts over $50,000 | calculation | Here are the documents with amounts over $50,000:<br><br>1. **Document ID:** INV-003<br>   - **Title:** Invoice #12347<br>   - **Type:** Invoice<br>   - **Amount:** $214,500.00<br>   - **Client:** Global Corp<br><br>2. **Document ID:** CON-001<br>   - **Title:** Service Agreement<br>   - **Type:** Contract<br>   - **Amount:** $180,000.00<br>   - **Parties:** DocDacity Solutions Inc. and Healthcare Partners LLC<br><br>3. **Document ID:** INV-002<br>   - **Title:** Invoice #12346<br>   - **Type:** Invoice<br>   - **Amount:** $69,300.00<br>   - **Client:** TechStart Inc.<br> |
| What's the amount of the only insurance claim you have? | qa | The amount of the only insurance claim (Document ID: CLM-001) is $2,450.00. |


## MIT License

Copyright (c) 2025 — Udacity Student Project

Permission is granted to use, copy, modify, and distribute this software for educational and non-commercial purposes, provided that the above copyright notice is included in all copies.

The software is provided “as is”, without warranty of any kind, express or implied, including but not limited to merchantability or fitness for a particular purpose. In no event shall the authors or Udacity be liable for any damages arising from its use.
