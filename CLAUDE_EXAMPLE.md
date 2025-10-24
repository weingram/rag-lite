# Example CLAUDE.md

## <system_context>
This service handles user authentication and authorization.
Main domains: `auth`, `sessions`, `users`.
Layers: API layer → service layer → persistence.

## <critical_notes>
- Use async I/O everywhere.
- All endpoints must validate permissions via `AuthService`.
- Experiments tagged with `# EXPERIMENT(vibe-YYYY-MM-DD)`.

## <file_map>
- `api/` – HTTP routes
- `services/` – business logic
- `db/` – ORM models, migrations
- `utils/` – shared helpers

## <patterns>
- Public functions must have contract comments.
- All logic requires corresponding tests.
- No raw SQL in service layer.

## <workflow>
1. Add/update contracts first.
2. Generate tests with AI.
3. Implement code.
4. Run/refine until tests pass.
5. Update `Claude.md` if assumptions change.

## <example_contract>
```python
# Contract:
# - Input: user_id must be UUIDv4
# - Output: dict with keys [id, email, status]
# - Side effects: DB read only
def get_user(user_id: UUID) -> Dict[str, Any]:
    ...
```
