# Mortgage Underwriting Agents

I'm Shubhra, an enterprise architect. In this project a group of agents reviews a loan application the way an underwriting team would. Python does the arithmetic, so the LLM never calculates a ratio. Personal details are masked before the agents see them, and a critic checks the work before a decision is written.

```mermaid
flowchart TD
  A[Initialize:<br/>mask personal details] --> S{Supervisor}
  S <--> C[Credit]
  S <--> I[Income]
  S <--> T[Assets]
  S <--> L[Collateral]
  S --> K[Critic]
  K --> D[Decision]
```

It is a learning project, not a lending tool.

## Run it

1. Open `mortgage-underwriting-agents.ipynb` in Google Colab.
2. Add your own key and base URL to Colab Secrets as `OPENAI_API_KEY` and `OPENAI_API_BASE`.
3. In your Google Drive, create `Colab Notebooks/GL Project3/` and put `underwriting_policies.pdf` and `mortgage_test_cases.json` in it.
4. Run the cells from the top. After each of the three test cases, a form lets a person record their own decision.

## Files

| File | What it is |
|---|---|
| `mortgage-underwriting-agents.ipynb` | The notebook, with the outputs from my own run |
| `mortgage_test_cases.json` | Three course test cases. The borrowers, contact details and SSNs are made up |
| `underwriting_policies.pdf` | Course lending policies used for RAG |

## Author

Shubhra Jain, enterprise architect. [LinkedIn](https://www.linkedin.com/in/shubhra-jain-ea/)

## Credit

This was a graded project in the Agentic AI programme run by Johns Hopkins University with Great Learning. The notebook includes their starter code and the data files are theirs. My work is the completed exercises, the added code and the write-up. It is shared here to show my skills, not for commercial use.
