# AI Blog Writing Crew (CrewAI + Gemini)

A Google Colab notebook that uses a team of three AI agents built with [CrewAI](https://www.crewai.com/) to turn a blog topic into a complete, polished, publish-ready blog post in markdown.

## How it works

```
Blog topic → Content Strategist → Senior Blog Writer → Editor & Proofreader → Final blog post (markdown)
```

1. **Creative Content Strategist**: expands the topic into a Blog Post Plan with title, target audience, tone, hook, 5-7 key sections and key takeaways, in an SEO-friendly structure.
2. **Senior Blog Writer**: writes the full blog post from the plan, with an introduction hook, subheadings, examples or analogies, and a conclusion with a call-to-action.
3. **Editor & Proofreader**: checks grammar, spelling and punctuation, confirms the post matches the plan, improves flow and tone, and outputs the final polished post.
4. **Crew**: the three agents run in a `Process.sequential` workflow. Each task receives the earlier tasks' output as context. All agents use Gemini (`gemini/gemini-2.5-flash`).

## Example topic

The notebook ships with this topic:

> Why every developer should learn prompt engineering in 2026

## Notebook structure

| Section | What it does |
|---|---|
| Install cells | Install `crewai` and `crewai[google-genai]` |
| Setup Gemini LLM | Load the API key from Colab Secrets and create the `LLM` |
| Agents | Define the strategist, writer and editor agents |
| Tasks | Define `task_plan`, `task_write` and `task_edit` |
| Crew | Assemble the sequential crew |
| Run the Crew | Set `blog_topic` and call `blog_crew.kickoff(...)` |
| View final blog post | Render the result as formatted markdown |

## Requirements

* A Google account to run the notebook in [Google Colab](https://colab.research.google.com/)
* A **Gemini API key** from [Google AI Studio](https://aistudio.google.com/)

## Setup

1. **Open the notebook** `blog_writing_crew.ipynb` in Google Colab.
2. **Add your API key**: in Colab, open `Secrets` (key icon in the left sidebar), add a secret named `GEMINI_API_KEY`, and enable notebook access.
3. **Run the install cells** and then the setup, agent, task and crew cells in order.
4. **Set your topic**: edit the `blog_topic` variable in the "Run the Crew" cell.
5. **Run the crew**: the agents' progress is printed live (`verbose=True`). The final post is printed and then shown rendered in the last cell.

## Running outside Colab

The notebook reads the key with `google.colab.userdata`, which only works in Colab. To run it locally, replace that part with `python-dotenv`:

```python
import os
from dotenv import load_dotenv

load_dotenv()
gemini_api_key = os.environ.get("GEMINI_API_KEY")
```

Then create a `.env` file containing `GEMINI_API_KEY=your_key` (and add `.env` to `.gitignore`), and remove the `google.colab` import.

## Customization

* **Change the topic**: edit `blog_topic`.
* **Change the model**: edit the `model=` string in the `LLM(...)` call.
* **Change tone, length or format**: adjust the task descriptions, for example the "5-7 sections" limit in `task_plan`.
* **Add or remove steps**: add agents and tasks, such as an SEO reviewer, and include them in the `Crew`.
* **Save the post**: write `result.raw` to a `.md` file.

## Notes

* **Gemini overload**: Gemini can return temporary `503 UNAVAILABLE` errors during high demand. If that happens, wait and re-run, or switch to another Gemini model.
* **Never commit API keys**: if you export the notebook to a public repo, make sure no key appears in any cell or output.
* **Single run**: each run produces one post. Re-run the run cell for a new topic.

## License

Feel free to use, modify, and share.
