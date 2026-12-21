# CareerCopilot

## What it does
CareerCopilot is a tool for students and job seekers targeting tech roles. It reads job postings, compares each one with your resume, and scores the match from 1 to 5 based on skills, experience and other requirements. It also shows which skills you're missing, so you know which jobs are worth applying to.

## Why I'm building it
Applying for internships, I was spending hours reading job postings on portals instead of improving my skills. I'm building CareerCopilot to cut that time down, and to learn LLMs, RAG, LangChain and LangGraph by building something I actually use.

## Roadmap
- [ ] Phase 0: Setup + first LLM call
- [ ] Phase 1: Classic NLP baseline (TF-IDF match score)
- [ ] Phase 2: Embeddings + semantic search
- [ ] Phase 3: Structured output from job postings
- [ ] Phase 4: RAG over my resume and saved jobs
- [ ] Phase 5: LangChain agent with tools
- [ ] Phase 6: LangGraph workflow with human approval
- [ ] Phase 7: Evaluation
- [ ] Phase 8: Deployed app

## Tech stack
Python 3.14 (more coming as I build)

## Project structure
- `data/jds/`: job postings used for testing
- `data/resume/`: resume files (kept private, not committed)
- `src/`: source code
- `notebooks/`: experiments