# Reflection Email Coach

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/No13225/reflection-email-coach/blob/main/reflection_email_coach.ipynb)

An LLM agent that turns a message written in Chinese into an English email matched to its recipient, using the **Reflection** pattern: a writer model drafts, a reviewer model scores the draft against a rubric, and the writer revises until the draft passes.

![Gradio UI](assets/gradio-ui.png)

## How it works

```mermaid
flowchart LR
    A([Chinese message<br/>+ recipient + purpose]) --> W[Writer<br/>draft email]
    W --> R[Reviewer<br/>score against rubric]
    R --> D{avg ≥ threshold<br/>and no violations?}
    D -- yes --> O([Return best draft])
    D -- no --> M{max rounds<br/>reached?}
    M -- no --> V[Writer<br/>revise with feedback]
    V --> R
    M -- yes --> O
```

- **Writer** (`temperature=0.8`) drafts the email with a subject line, in a tone that fits the recipient (professor, manager, client, colleague, friend).
- **Reviewer** (`temperature=0.2`) compares the draft against the original message and returns structured JSON:
  - scores (1–10) for *completeness*, *tone*, *grammar & word choice*, *structure*
  - **violations**: points that were omitted or invented. Any violation forces a revision, whatever the score.
  - concrete suggestions, written in Chinese so the user can follow the changes
- The loop stops when the average score reaches the threshold with no violations, or when it hits the round limit. Every round is kept, and the agent returns the best draft rather than the last one, since revisions can make a draft worse.

## Results

The UI shows each round's scores and a chart of how they change.

![Score table](assets/score-table.png)

![Score chart](assets/score-chart.png)

The reflection log shows the reviewer's feedback and the draft for each round.

![Reflection log](assets/reflection-log.png)

The notebook also runs a with/without-reflection comparison on four test cases (professor, client, manager, friend).

## Quick start

1. Open the notebook in Colab with the badge above.
2. Add a [Groq](https://console.groq.com) API key as a Colab secret named `Groq`.
3. Run all cells. The last cell launches the Gradio app with a public share link.

## Configuration

| Setting | Default | Where |
|---|---|---|
| Writer / reviewer model | `groq:openai/gpt-oss-120b` | `provider_*`, `model_*` |
| Max reflection rounds | 3 | UI slider |
| Pass threshold (average score) | 8.5 | UI slider |
| Reflection on/off | on | UI checkbox |

The writer and reviewer can use different models; [aisuite](https://github.com/andrewyng/aisuite) handles the provider switch.

## Stack

Python · aisuite · Groq · Gradio · pandas
