# AI context: FastMCP / MCP Python SDK

Reviewed documentation snapshot: 2026-12-04. Read `GUIDE.md`, `MATRICES.md`, `README.md`, and the linked source/evidence before making a claim.

- Classification: Known-bug reproduction and proposed-fix verification.
- Recorded observation: A server rejection did not promptly reach the waiting client.
- Current CI mode: Saved-evidence checks.
- Limits: Обход авторизации не показан. Это не доказательство бесконечного ожидания, общего DoS или исправления в выпущенной версии.
- Catalog source snapshot: `42ea07bb56aad4543e78cc978c38ce02abaf101b`; target revisions are recorded separately in the case.
- Main method and full portfolio state: https://github.com/Keedz1Off/MatrixBound/blob/main/AI_CONTEXT.md
- Graph: green = normal, pink = negative; color is not pass/fail. PLANNED = execution unconfirmed. GRAPH.md contains the picture and legend; source records remain in docs/graph-scenarios.json.

This file is not a live run result. Inspect current HEAD and Actions for a new execution claim. Preserve historical evidence and distinguish local fixes, known bugs, original findings and seeded faults. Refresh the readable matrix view with `python scripts/render_matrix_view.py`; check it using `--check`.
