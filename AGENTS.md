# AGENTS.md

## Project Overview

ClientFlow is a modern CRM web application for a small business.  
The app helps manage customers, documents, appointments, follow-ups, notes, and reports.

The project is also intended as a real-world portfolio project, so code quality, structure, and maintainability are important.

## Tech Stack

- Next.js with App Router
- TypeScript
- React
- Tailwind CSS
- shadcn/ui
- Supabase for database and authentication
- Cloudinary for image/document storage

## Development Guidelines

- Use TypeScript everywhere.
- Prefer clean, readable, and maintainable code.
- Build reusable components.
- Keep business logic separate from UI when possible.
- Use clear names for files, functions, variables, and components.
- Avoid large components.
- Split features into small modules.
- Add comments only when they clarify non-obvious logic.
- Keep UI consistent and professional.
- Prefer server components unless client-side interactivity is required.

## Project Structure

Use this structure as the project grows:

```text
app/
components/
features/
lib/
services/
types/
hooks/
utils/