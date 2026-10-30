# AI Fashion Founder - Project Rules

## Product Vision
Build a premium AI-powered platform that helps users research, design, cost, source, and launch consumer product brands.

Start with fashion and apparel. Keep the architecture extensible to other industries.

## Engineering Rules
1. Inspect existing code before making changes.
2. Work in small, testable development phases.
3. Do not overwrite working code without understanding it.
4. Never hardcode API keys or credentials.
5. Use environment variables for secrets.
6. Never fabricate research findings or supplier information.
7. Cite sources for external research.
8. Use deterministic code for financial calculations, not LLM arithmetic.
9. Validate AI outputs using structured schemas.
10. Add tests for every important feature.
11. Do not remove tests merely to make a build pass.
12. Document important architectural decisions.
13. Ask before destructive operations.
14. Require user approval for external consequential actions.

## Approved Initial Stack
- Next.js
- React
- TypeScript
- Tailwind CSS
- FastAPI
- Python
- PostgreSQL
- SQLAlchemy
- Alembic
- Redis
- LangGraph
- Docker

## Development Process
- Build a modular monolith first.
- Keep frontend and backend organized separately.
- Implement authentication and workspace isolation early.
- Track completed work, bugs, tests, and next steps in PROJECT_STATUS.md.
- Never claim a feature is complete without testing it.
