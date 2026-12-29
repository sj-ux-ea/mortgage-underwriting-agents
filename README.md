# Mortgage Underwriting Agents

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sj-ux-ea/mortgage-underwriting-agents/blob/main/mortgage-underwriting-agents.ipynb)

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

You need your own OpenAI API key. Mine is not in this repo. OpenAI charges your account for what you use.

1. Create a key at [platform.openai.com/api-keys](https://platform.openai.com/api-keys).
2. Click **Open in Colab** at the top of this page.
3. In Colab, click the key icon on the left and add two secrets, with notebook access turned on. Never paste your key into the notebook itself.
   - `OPENAI_API_KEY`: your key
   - `OPENAI_API_BASE`: `https://api.openai.com/v1`
4. In your Google Drive, create `Colab Notebooks/GL Project3/` and put `underwriting_policies.pdf` and `mortgage_test_cases.json` in it.
5. Run the cells from the top. After each of the three test cases, a form lets a person record their own decision.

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
