<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `add_connector` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Project rules
- The app runs fully on-device: all data (catalog, customers, quotes, kWh price) lives in IndexedDB via src/lib/local-db.ts; no server functions or Cloud calls at runtime. Why: owner needs it to work offline on iPhone.
- First launch seeds the catalog from src/data/seed-catalog.json (exported from the old Cloud tables). Why: no network needed to start.
- Offline is a vite-plugin-pwa generateSW worker registered only from src/lib/pwa.ts (refuses dev/preview/iframe). Why: preview safety.
- Quotes are shared as a PDF file through the phone share sheet, never uploaded. Why: no external links.
- Keep catalog additions in `data/catalog` with tests for supplied-price conversions. Why: verify data-only changes.
