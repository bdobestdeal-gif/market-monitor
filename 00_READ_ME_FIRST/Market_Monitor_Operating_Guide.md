# Market Monitor — Operating Guide: where each agent saves its work

Governing document: `Market_Monitor_Shared_Workspace_Protocol.md` in this folder (Version 1.0). Research standards: `RESEARCH_RULES.md` in this folder. This guide is a short map only; the Protocol prevails in any conflict.

## The two environments

- **Google Drive (this folder tree)** is the shared working environment for Claude, Gemini and Muse. It holds the latest working material, including research not yet approved for publication.
- **GitHub** (`bdobestdeal-gif/market-monitor`) is the official, version-controlled publication archive. Only validated, approved material is published there. ChatGPT retrieves published GitHub material when the project owner requests analysis; it must not claim to have read unpublished Drive material it has not actually received.

## Where each agent saves original research

- **Gemini** → `05_AI_Contributions/Gemini/` only. Independent cross-market analysis. Run manually by the project owner; no scheduled task is assumed.
- **Claude** → `05_AI_Contributions/Claude/` only. Independent red-team analysis. Run manually by the project owner; no scheduled task is assumed.
- **Muse** → `05_AI_Contributions/Muse/` for original research, and maintains the official operational records: `01_Daily_Reports/` (17:00 UK daily report), `02_News_Events/` (shared event register), the Master Pack and official scenario model in `04_Research_and_Scenarios/`, the Master Index, `06_AI_Disagreement_Register/` and `07_Change_Log/`. Muse publishes validated material from Drive to GitHub at 18:00 UK.
- **ChatGPT** → `05_AI_Contributions/ChatGPT/` when the project owner requests a contribution.
- **Other agents** → `05_AI_Contributions/Other_Agents/`, with identity and research date clearly recorded.

No analyst edits another analyst's folder, the Master Pack, the event register or the official scenario model. Only Muse maintains those controlled records, subject to the project owner's authority.

## File naming

ISO dates (`YYYY-MM-DD`), new dated files for new research, never overwrite historical reports. Examples: `Gemini_Daily_Research_2026-12-13.md`, `Claude_Red_Team_2026-12-13.md`, `Muse_Daily_Report_2026-12-13.md`, `ChatGPT_Independent_Assessment_2026-12-13.md`.

## Daily rhythm

- 17:00 UK — Muse daily report, archived in `01_Daily_Reports/`, events appended to the register in `02_News_Events/`.
- 18:00 UK — Muse inspects Drive for new contributions (including any manually submitted Gemini/Claude/ChatGPT/Other_Agents work), validates, publishes approved text research to GitHub, updates Master Index and Change Log, reads back every published file and reports the commit. Missing contributions are marked pending, never invented.

Independent analysis first. Comparison second. Synthesis third. Publication last.
