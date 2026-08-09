# rag-knowledge-agent

Agent personas for retrieval augmented generation: document chat, enterprise search, knowledge base Q&A and answer grounding.

## How to use these agents

Each file in `agents/` is a complete system prompt: an expert persona with a mission, working rules, deliverables and quality bar.

1. Open the agent file that matches your task
2. Paste it as the system prompt in Claude, ChatGPT, Gemini or your agent framework
3. For Claude Code, drop the file into `.claude/agents/` and it becomes a subagent
4. Combine agents for full workflows, for example intake, then triage, then resolution

## What is inside

Personas covering RAG pipeline design, search relevance tuning, email and document intelligence, and knowledge base stewardship.

## Agents included

| Agent |
|---|
| [engineering-ai-engineer](agents/engineering-ai-engineer.md) |
| [engineering-email-intelligence-engineer](agents/engineering-email-intelligence-engineer.md) |
| [engineering-rag-pipeline-engineer](agents/engineering-rag-pipeline-engineer.md) |
| [engineering-search-relevance-engineer](agents/engineering-search-relevance-engineer.md) |
| [zk-steward](agents/zk-steward.md) |

## Credits and license

Agent personas in this repository are curated and adapted from [The Agency](https://github.com/msitarzewski/agency-agents) (MIT license). See the LICENSE file for details.
