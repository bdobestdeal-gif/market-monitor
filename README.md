# Market Monitor

Canonical published research archive for the Market Monitor multi-agent market-intelligence system: independent, accurate and contrarian market intelligence, not simply a longer news summary.

## Architecture (Shared Workspace Protocol v1.0)

- **Google Drive** is the central shared working environment for Claude, Gemini and Muse. It holds the latest working material, including research not yet approved for publication.
- **This GitHub repository** (`bdobestdeal-gif/market-monitor`) is the official, version-controlled publication archive. Only validated and approved material is published here; it is not a blind mirror of Drive. A successful upload does not mean the underlying research has been independently verified.
- **ChatGPT** retrieves published material from this repository when the project owner requests analysis or an update. It must not claim to have read unpublished Drive material it has not actually received.
- **Claude and Gemini** are run manually by the project owner; no scheduled tasks are assumed for them.
- **Muse** is responsible for the daily 17:00 UK report, the operational records (event register, Master Pack, scenario model, Master Index, Change Log) and publishing validated material to this archive at 18:00 UK.

Governing document: `00_READ_ME_FIRST/Market_Monitor_Shared_Workspace_Protocol.md`. Research standards: `RESEARCH_RULES.md`. Where each agent saves its work: `00_READ_ME_FIRST/Market_Monitor_Operating_Guide.md`.

## Structure

- `00_READ_ME_FIRST/` — Shared Workspace Protocol and operating guide.
- `01_Daily_Reports/` — complete dated daily reports (`Market_Report_YYYY-MM-DD.md`), preserved with original sources, URLs, timestamps and verification status. Historical reports are never overwritten.
- `02_News_Events/` — structured news-event database (`events.csv`), one record per significant story with a unique Event ID.
- `03_Market_Data/` — market data snapshots and series.
- `04_Research_and_Scenarios/` — Master Pack versions and scenario documents.
- `05_AI_Contributions/` — independent analyst contributions, one folder per analyst (Claude, Gemini, Muse, ChatGPT, DeepSeek, Other_Agents). Each analyst writes only to its own folder; original contributions and attribution are preserved.
- `06_AI_Disagreement_Register/` — material disagreements between analysts.
- `07_Change_Log/` — repository change log.

See `MASTER_INDEX.md` for the current state.

General information and analysis only; not personalised financial advice. No specific trade is recommended.
