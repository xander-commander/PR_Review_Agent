# PR Review Agent

A staged Python project that gathers GitHub pull-request context and uses a tool-enabled language-model workflow to draft review feedback. It explores API integration, asynchronous execution, shared agent state, and developer-workflow automation.

## What the code does

- Reads pull-request metadata, commit details, changed-file patches, and repository file contents through PyGithub.
- Wraps repository lookups as LlamaIndex tools.
- Provides direct lookup paths for changed-file lists and file contents in `main.py`.
- In `stage3.py`, coordinates a context-gathering agent and a review-drafting agent through shared workflow state.
- Streams agent transitions, tool results, and generated feedback to the terminal.

The current implementation drafts feedback locally. Publishing comments to GitHub is a planned extension; the committed scripts contain repository-reading tools and a tool that saves a draft into workflow state.

## Project structure

| File | Role |
| --- | --- |
| [main.py](main.py) | Context-gathering entry point with direct lookup shortcuts and a ReAct agent. |
| [stage1.py](stage1.py) | Initial target-repository configuration exercise. |
| [stage2.py](stage2.py) | Context-gathering implementation, also represented by `main.py`. |
| [stage3.py](stage3.py) | Two-agent workflow: collect context, hand off, and draft a review. |
| [READ.md](READ.md) | Original project overview and broader project goals. |

```text
Review request
    -> review-drafting agent
    -> context-gathering agent -> GitHub API
    -> shared context and draft state
    -> terminal review output
```

## Run locally

Use Python 3 and a virtual environment:

```sh
git clone https://github.com/xander-commander/PR_Review_Agent.git
cd PR_Review_Agent
python3 -m venv .venv
source .venv/bin/activate
python -m pip install python-dotenv PyGithub llama-index-core llama-index-llms-openai
```

Create a local `.env` file:

```dotenv
OPENAI_API_KEY=your-openai-api-key
GITHUB_TOKEN=your-github-token
```

The scripts also read `OPENAI_MODEL` and `OPENAI_BASE_URL`. The model default in the source is `gpt-4`; set `OPENAI_MODEL` to a model available to your account when needed.

Set `repo_url` near the top of the script you intend to run to a repository you can access. The committed example points to `alexander-morrison/recipes-api`. Repository-reading permissions are sufficient for the implemented GitHub tools; no comment-writing tool is included.

Run either entry point and type a request:

```sh
python main.py
# Example input: List the changed files in PR 1.

python stage3.py
# Example input: Review PR 1 and summarize the changes and test coverage.
```

Replace the example PR number with one in your configured repository. Selected repository content is passed to the configured model provider as context. Keep API keys and tokens in your local environment.

## Implementation notes

- `main.py` and `stage2.py` focus on context retrieval; `stage3.py` contains the review-drafting workflow.
- File-content lookups use the repository's default branch. Changed-file patches come from the requested pull request or commit.
- Dependencies are not pinned in a lockfile. Compatible LlamaIndex package versions are needed for the workflow APIs used by the scripts.
- This repository is a staged prototype, with live behavior dependent on GitHub access and model credentials. No automated test suite is committed.
