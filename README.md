# Gunpla Build Advisor

AI powered web app that helps Gunpla builders design custom color schemes for their model kits.

## High level idea

- Choose a supported kit from a small catalog.
- Describe a style in natural language (for example: "desert military", "cyberpunk", "Pikachu theme").
- Backend uses OpenAI with structured outputs to generate a type safe color palette.
- Frontend applies the palette to semantic SVG line art to preview the build.
- Users can save schemes for later in a personal "garage".

## Tech stack (planned)

- Frontend: Next.js, React, Tailwind CSS
- Backend: FastAPI, Python, Pydantic
- Database: PostgreSQL via Supabase
- AI: OpenAI GPT 4o with structured outputs
- Hosting: Vercel (frontend), Render (backend)

## Status

Day 0 - project structure and documentation setup.
