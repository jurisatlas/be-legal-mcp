[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | **Nederlands** | [Français](README.fr.md) | [Deutsch](README.de.md)

# Officieel juridisch onderzoek voor uw AI-assistent — België (`be-legal-mcp`)

Deze gratis, alleen-lezen Model Context Protocol (MCP)-server verbindt uw AI-assistent (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) rechtstreeks met de officiële wetgevingsportalen en rechtspraakdatabanken voor **België** (rechtbanken van eerste aanleg, gerechtshoven / hoven van beroep en hoogste rechtscolleges).

**Gratis & Open Source (MIT) · Alleen-lezen op officiële portalen · Geen API-sleutels · Geen toegang tot persoonlijke bestanden · 1-klik verwijderen**

---

## Eenvoudige installatie (Zonder programmeren, zonder ZIP)

> [!TIP]
> **1-bestand installatieprogramma (Geen ZIP nodig):** Download alleen het bestand hieronder en dubbelklik erop — het haalt alle benodigde bestanden automatisch op de achtergrond van GitHub op en opent de visuele wizard. Optioneel is het volledige ZIP-archief (`<> Code` → `Download ZIP`) ook beschikbaar.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/be-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/be-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - Meerdere landen tegelijk installeren? Gebruik het **[Geünificeerde Multi-Landen Installatieprogramma (jurisatlas/cli)](https://github.com/jurisatlas/cli)** of de **[centrale server (jurisatlas-mcp)](https://github.com/jurisatlas/jurisatlas-mcp)**.

1. **1 bestand downloaden:** Klik op de Windows- (`.bat`) of macOS-link (`.command`) hierboven (of download optioneel het volledige ZIP-bestand).
2. **Dubbelklikken om te starten:** De zelfstandige launcher haalt automatisch alle vereiste bestanden van GitHub op en opent het installatievenster.
3. **AI-apps koppelen:** Controleer de automatisch gedetecteerde AI-apps (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev), klik op **Install to Selected AI Clients** en herstart uw AI-app.

**Let op voor ChatGPT Desktop / Web & Claude Web:** Deze apps werken via een externe HTTPS MCP-URL (`--transport streamable-http`, zie hieronder).

### Verbinden via MCP-link of JSON

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `be-legal-mcp` via `https://github.com/jurisatlas/be-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `be-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>Melding van Windows SmartScreen of macOS Gatekeeper? (Normaal & Veilig)</b></summary>

- **Windows (SmartScreen):** Klik op **Meer informatie** → **Toch uitvoeren**.
- **macOS (Gatekeeper / Sequoia):** Ga naar **Systeeminstellingen → Privacy en beveiliging**, scrol omlaag en klik op **Open toch**.
- *Waarom ziet u dit?* Open-sourcescripts zonder commercieel certificaat tonen standaard deze melding. Alle broncode is volledig openbaar.

</details>

**Veiligheid & 1-klik verwijderen:** Werkt uitsluitend in alleen-lezen modus met openbare overheidsportalen en raakt nooit persoonlijke bestanden aan. Open de wizard opnieuw en klik op **Uninstall / Remove** om alles schoon te verwijderen.

---

## Direct uitproberen: 3 voorbeeldprompts

1. > Controleer de verwijzing `ECLI:BE:CASS:2024:ARR.20240115 or Moniteur Belge` in de officiële registers van België, geef aan of er een officiële registertreffer is, en vat de kern samen.
2. > Zoek relevante wetgeving en rechtspraak in België over een juridische vraag en lever officiële links mee.
3. > Breng de rechterlijke hiërarchie in België in kaart voor een civiel of bestuursrechtelijk geschil en zoek recente uitspraken in hoger beroep.

---

## Rechterlijke hiërarchie & Officiële bronnen

| Instantie | Gedekte gerechten |
|:---|:---|
| **Eerste aanleg (Rechtbanken)** | Tribunaux de première instance / Rechtbanken van eerste aanleg, Tribunaux de l'entreprise / Ondernemingsrechtbanken & Tribunaux du travail / Arbeidsrechtbanken |
| **Hoger beroep (Gerechtshoven / Hoven van beroep)** | 5 Cours d'appel / Hoven van beroep (Bruxelles/Brussel, Liège, Mons, Gent, Antwerpen) & 5 Cours du travail / Arbeidshoven |
| **Hoogste en Grondwettelijke Gerechtshoven** | Cour de cassation / Hof van Cassatie, Cour constitutionnelle / Grondwettelijk Hof & Conseil d'État / Raad van State |

- **Justel / Belgian Official Gazette (ejustice.just.fgov.be):** [https://www.ejustice.just.fgov.be](https://www.ejustice.just.fgov.be) (`ejustice.just.fgov.be`, `etaamb.openjustice.be`, `dekamer.be`)
- **Juportal (juportal.be — First Instance, 5 Courts of Appeal & Court of Cassation):** [https://juportal.be](https://juportal.be) (`juportal.be`, `const-court.be`, `raadvst-consetat.be`)

---

<details>
<summary><b>Technische referentie voor ontwikkelaars (6 MCP-tools, 3 prompts, uvx, handmatige JSON & Streamable HTTP)</b></summary>

### Standardized MCP Tools (6 Tools)

| Tool | Description |
|:---|:---|
| `search_legislation` | Searches enacted statutes, codes, regulations, and official gazettes in Belgium. Returns `source_tier` (`official_registry_api` vs `web_search_fallback`) and structured `warnings`. |
| `search_case_law` | Searches national jurisprudence and judicial archives for Belgium, tagging official API vs web fallback hits. |
| `search_tiered_court_decisions` | Filters case law by judicial instance (`first_instance`, `appellate_regional` — Courts of Appeal (Cours d'appel / Hoven van beroep), `supreme_constitutional`) or a sub-portal key. |
| `list_court_hierarchy` | Returns the complete 3-tier court structure and official sub-portal keys for Belgium. |
| `get_legal_document_markdown` | Fetches full statutory or judgment text (HTML or `.pdf`) and converts it to clean paginated Markdown. |
| `verify_citation` | Verifies legal citations against live sources, returning `VERIFIED_OFFICIAL_RECORD` only for official registry API hits, `UNCONFIRMED_WEB_MATCH` for web fallback hits, or `NOT_FOUND`. |

### Built-in MCP Prompts (3 Native Prompts)

- `verify_citations_in_draft` — Extract and audit every Belgium citation in a legal brief, memo, or contract.
- `research_statute_and_precedent` — Research controlling statutes and multi-tier case law for a legal issue.
- `map_court_hierarchy` — Map the 3-tier court escalation path and locate appellate decisions.

### Run Directly with `uvx` (No Git Required)

```bash
uvx --from https://github.com/jurisatlas/be-legal-mcp/archive/refs/heads/main.zip be-legal-mcp
```

### Remote HTTPS / Streamable HTTP Mode (ChatGPT Desktop / Web & Claude Web)

```bash
uvx --from https://github.com/jurisatlas/be-legal-mcp/archive/refs/heads/main.zip be-legal-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

### Manual JSON Configuration

**Claude Desktop / Cursor / Windsurf / Antigravity / LM Studio (`mcpServers`):**

```json
{
  "mcpServers": {
    "be-legal-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/be-legal-mcp/archive/refs/heads/main.zip",
        "be-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

**VS Code (`Code/User/mcp.json` — uses `"servers"` + `"type": "stdio"`):**

```json
{
  "servers": {
    "be-legal-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/be-legal-mcp/archive/refs/heads/main.zip",
        "be-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

</details>

---

> **Geen juridisch advies:** JurisAtlas is een onderzoekshulpmiddel. Controleer wetgeving en uitspraken altijd bij de officiële publicatiebladen. Alleen `VERIFIED_OFFICIAL_RECORD` komt uit een officiële API; `UNCONFIRMED_WEB_MATCH` vereist handmatige controle. ([MIT License](../LICENSE))
