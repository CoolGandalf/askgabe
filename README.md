# AskGabe

A conversational game recommender. Tell it what you like, get smart recommendations back.

> "Something like Hollow Knight but less punishing"
> "A co-op game for two people who liked It Takes Two"
> "I loved the atmosphere of Outer Wilds, what else has that feeling?"

## What is this?

Game discovery is broken. Store algorithms recommend based on purchase history, not taste. Review scores don't tell you if *you'll* like something. AskGabe bridges the gap — it understands vibes, not just genres.

## How it works

```
User query (natural language)
    ↓
LLM interprets intent → extracts reference games, vibes, constraints
    ↓
Vector search on game embeddings (descriptions + tags + review summaries)
    ↓
Top candidates → LLM re-ranks and explains why each fits
    ↓
Results with reasoning
```

## MVP scope

- ~500-1000 well-known games seeded from IGDB with pre-computed embeddings
- Single text input → 5 recommendations with explanations
- No accounts, no library integration — just the core recommendation loop

## Future ideas

- "I've played this" buttons to refine results
- Steam/PSN/Xbox library import
- Platform filtering
- Taste profile that builds over time
- Social features (compare taste with friends, find co-op matches)

## Tech stack

- **Data**: IGDB API for game metadata, Steam review summaries for vibe layer
- **Embeddings**: Vector store (pgvector / FAISS) for similarity search
- **LLM**: Claude for intent interpretation and recommendation explanation
- **Frontend**: TBD — likely Next.js or simple React app
- **Deploy**: Vercel

## Built by

Leigh & brother, for fun.
