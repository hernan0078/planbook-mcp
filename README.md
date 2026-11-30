# Planbook MCP

An unofficial, token-efficient MCP server for creating, updating, and extracting lessons in
[Planbook](https://planbook.com) through its web application's API.

Version 2 provides goal-oriented write and read actions. Pass a date, period, and
raw lesson plan to `upsert_lesson`, or use `extract_lesson` and `extract_lessons`
to retrieve saved plans without browser automation.

## Why v2 is leaner

- One normal tool call instead of `get_classes` → `get_lessons` → HTML generation → `save_lesson`.
- Raw pasted lesson text is formatted deterministically inside the server.
- Tool results are compact structured objects, not full Planbook API responses.
- Bulk extraction fetches each selected class's full-year feed once and each required event feed once per date instead of repeating one lesson request per slot.
- Existing lessons are resolved from Planbook's full-year class payload, making retries idempotent.
- Nested event-feed lessons inherit their parent day, so an adjacent-day event can never satisfy the requested date.
- Reads and writes fail closed when Planbook has a different school year active instead of treating the target as an empty lesson.
- Save requests mirror Planbook's first-party date/class/slot contract and omit browser-only identity and linked-edit flags.
- Dates outside a class's normal sequence automatically use Planbook's extra-lesson slot instead of silently no-oping.
- Extra lessons are discovered and verified through Planbook's date-event feed, making retries update the same record.
- Verification compares the complete saved body and formatting structure, rejects visible Markdown, and normalizes Planbook's HTML entities, including directional arrows such as `&darr;`, typographic punctuation such as `&ldquo;` and `&rsquo;`, ellipses such as `&mldr;`, and comparison symbols such as `&ne;`.
- Ambiguous classes produce a short actionable error; `list_classes` is only a fallback.
- Session expiry is retried once after a safe Chrome-cookie refresh.
- Save verification performs short bounded read-back retries to tolerate API propagation without agent retries.

The design aligns with modern schema-constrained tool calling: the model supplies
small validated arguments while deterministic code owns repetitive transformation
and API work.

## Tools

| Tool | Purpose |
| --- | --- |
| `upsert_lesson` | Create or replace one lesson in a single call; supports `dryRun` and the opt-in `cleanupProfile` |
| `extract_lesson` | Export one saved lesson as structured JSON, Markdown, text, or exact saved HTML |
| `extract_lessons` | Bulk export a date range with period/class filters and optional empty slots |
| `get_lesson` | Read one lesson summary by date and period; HTML is optional |
| `list_classes` | Compact date-aware diagnostic list used only when a period is ambiguous |

### One-call example

```json
{
  "date": "2026-05-11",
  "period": 3,
  "lessonPlan": "Lesson Title\nPoetry Assessment and Rhythm Analysis\n\nStandards\nELA.8.R.1.1 - Analyze how text structures contribute to meaning\n\nEssential Question\nHow does rhythm affect meaning?"
}
```

The formatter automatically:

- extracts a `Lesson Title` block when `title` is omitted;
- extracts a leading Markdown H1 as the lesson title and removes Markdown heading, nested bold/italic, code, and escape markers from the saved body;
- renders every remaining Markdown heading level as a bold lesson or subsection heading, including lesson-specific labels such as `Connect`, `Think`, and `Discuss`;
- converts Markdown tables into bordered HTML tables instead of exposing pipe and delimiter syntax;
- removes pasted whitespace entities such as `&#x20;`, `&#32;`, and `&nbsp;`, plus trailing Markdown hard-break backslashes;
- extracts an unlabeled first-line title when the next content is a `Standards` header or a standard-coded bullet, preventing the title from being duplicated in the lesson body;
- extracts an unlabeled first-line title when one useful duration/pages subtitle appears before `Standards`, while preserving that subtitle in the lesson body;
- extracts the lesson title when an `ESOL` or `ELL` course label appears first and a duration/pages subtitle appears after the title, removes the redundant course label, and preserves the useful subtitle;
- strips a leading numbered `ESOL` or `ELL` course identifier before `Standards`, including the course-name portion of pipe-delimited metadata, without removing later ESOL instructional text or strategies;
- decodes pasted numeric character entities such as `&#x44;` before safe HTML escaping;
- removes separators and decorative emoji;
- omits teacher-answer guidance introduced by `Expected:`, `Expected response:`, `Expected understanding:`, or a descriptive label such as `Expected conventional meanings:` or `Expected student interpretations:` (a parenthesized answer such as `(Expected: ...)` is removed whole, parentheses included) while preserving the prompt and recognizable following directions;
- places standards in the lesson body;
- uses Arial at the editor's default size;
- bolds section and timed subsection headers;
- recognizes leading bold minute ranges such as `0-5 min | Bell Ringer`, converts the range to an en dash, and soft-separates the following directions;
- separates directions that continue on the same line after a parenthesized timed subsection, keeping only the subsection label bold;
- soft-separates every timed header for scanability;
- bolds lesson timeline headers with a stated length, including `Lesson Timeline - Exactly 50 Minutes` and `Lesson Timeline - About 50 Minutes`, instead of absorbing them into a preceding Agenda list;
- bolds `ESOL Strategies`, `Materials`, `Agenda`, `Pages / Materials`, `Pages and Materials`, and `Differentiation` (alone or as `Differentiation and ...`, such as `Differentiation and Game Management`) like other major sections;
- bolds `Key Teaching Notes` and `Teacher Emphasis` as major instructional labels;
- bolds `Teacher Review Guide` and `Blooket Review` sections, rendering Blooket detail lines as bullets;
- preserves numbered instructional checkpoints followed by `Model:`, `Quick check:`, or `Contrast:` as bold subsection labels instead of restarting separate ordered lists;
- splits pipe-delimited items into individual bullets inside inferred semantic list sections such as `Agenda`, `Materials`, and `ESOL Strategies`, plus clearly introduced inline field lists such as `four columns: A | B | C`;
- converts clearly introduced inline `(1) ...; (2) ...` groups into ordered lists and standalone `A:` / `B:` choices into lettered lists;
- keeps blank-separated items together when a cue clearly introduces a list and automatically groups parallel labels such as `Definition:`, `Explanation:`, and `Specific example:` as bullets;
- preserves pipes in ordinary narrative text and explicit source bullets;
- ends an inferred `Agenda` list when a plain timed section begins, so timeline headers remain bold and soft-separated even without an intervening `Lesson` heading;
- keeps narrative after explicit bullet or numbered groups as paragraphs instead of extending an inferred list beyond its source markers;
- bolds common lesson labels such as `On the board`, sentence frames, examples, focus questions, recommended prompts, Book/Workbook activity references, and vocabulary/grammar review subsections;
- bolds presentation slide markers, unit-exam labels, and homophonic/homographic/compound pun labels;
- stops implicit-list inference when a new explicit bullet or numbered group begins after plain prompt text, preserving later assessment and strategy groups as separate lists;
- converts semantic and source-marked lists to bullets, preserving explicitly numbered steps;
- changes only time-range hyphens to en dashes while preserving other source punctuation;
- replaces the lesson body instead of retaining Planbook's dummy scaffold.

### Opt-in cleanup profile

Pass `cleanupProfile: "hernan-planbook"` to `upsert_lesson` to apply a
deterministic source cleanup before formatting. Omit it and the formatter
behaves exactly as in v2.1.6. The profile only removes explicitly labeled
material; it never rewrites, summarizes, or replaces instructional content.

| Rule | Removes | Preserves |
| --- | --- | --- |
| Export packaging | `Word Worksheets`, `I created the student materials.`, `Download Student Worksheet` / `Download Teacher Answer Key`, `Answer Key`, and page counts such as `3 printable pages` that follow those lines | The lesson title and body |
| Preamble metadata | `Class:`, `Course:`, and `Textbook:` lines before `Standards`, the first timed section, or another known section | Subtitles such as `90-Minute Lesson \| Book, pp. 20-21`, and any later `Textbook:` line |
| Optional content | Lines that start with `Optional` or contain `(optional)` / `[optional]`; when the line is a section label, its list items and contiguous paragraph | Required work that only mentions `choice`, `extension`, or `additional` |
| Additional materials | A labeled `Additional Materials` section and its list items | Required `Materials` or `Pages / Materials` sections and ordinary narrative uses of `additional` |
| Audio tracks | A labeled `Audio Tracks` / `Audio Files` / `Audio Recordings` section and its list items, parenthetical references such as `(CD 1, Track 3)`, and lines that reference `Track 2.14`, `Audio Track`, `audio file`, or `Play the audio` | `active listening`, video activities, and other listening work |
| Answer scaffolds | `Possible answers:`, `Sample answers:`, `Suggested responses:`, `Model answer:`, `Answer:`, `Answer key:`, and `Look for:` guidance, plus the answer list under a bare label | The prompt before the label and recognizable directions after it |
| Timed-section cues | Bold heading treatment for ordinary cues such as `Grammar Review`, `Reading ...`, and `Focus questions include:` inside a timed section (they render as normal text; colon cues still introduce lists) | Markdown headings, timed headers, major sections, and structural headers such as `Closure` or `Guided Practice` |

When an essential activity depends on an excluded audio track, adapt that
activity before calling the tool; the profile removes the reference but never
invents a substitute. The structured result and dry-run message include a
`cleanup` report with per-rule counts only, never lesson text.

Saved-state verification normalizes valid numeric HTML entities emitted by
Planbook, including IPA symbols such as `ɪ`, without weakening exact text or
formatting comparisons.
It also normalizes Planbook's named ellipsis entities, including `&mldr;` and
`&hellip;`, to the equivalent Unicode `…` character.
Planbook's named not-equal entity `&ne;` is normalized to `≠` during both
saved-state verification and JSON, Markdown, or text extraction.

Agents should pass lesson source to the deterministic formatter instead of
generating HTML. Apply the user's standing semantic cleanup preferences, but do
not manually convert Markdown or formatting syntax; plans copied from ChatGPT,
Markdown documents, or plain text follow the same Planbook formatting contract.

## Extract lessons

For one lesson, use `extract_lesson` with a date, period, and optional class name:

```json
{
  "date": "2026-09-10",
  "period": 2,
  "format": "json"
}
```

For a week or another bounded range, use `extract_lessons`:

```json
{
  "startDate": "2026-09-08",
  "endDate": "2026-09-11",
  "periods": [1, 2, 6, 8],
  "format": "json"
}
```

`json` is the default and returns ordered sections containing paragraph, list,
and table blocks without duplicating the full HTML. `markdown` and `text` return
normalized human-readable content. `html` returns the exact saved Planbook lesson
body. These exports represent Planbook's saved state; normalized formats cannot
reconstruct the byte-for-byte raw text pasted before Planbook formatting.

Bulk ranges are inclusive and limited to 31 calendar days. Weekends and empty
class/date slots are omitted by default. Set `includeWeekends` or `includeEmpty`
to include them. `periods` and `classNames` are optional filters and are combined
when both are supplied. Use narrow filters when lesson bodies are large to keep
MCP responses and downstream model context efficient.

See [Extraction guide](docs/EXTRACTION.md) for schemas, output semantics, and
agent/PPT workflow guidance.

## Install

Requirements:

- macOS
- Node.js 20+
- Python 3
- Google Chrome logged into Planbook

```bash
git clone https://github.com/hernan0078/planbook-mcp.git
cd planbook-mcp
./install.sh
npm run refresh
```

### Fast Codex installation on macOS

The Codex installer builds the server, registers the global `planbook` STDIO MCP,
and installs the bundled `planbook-lesson-entry` skill:

```bash
git clone https://github.com/hernan0078/planbook-mcp.git
cd planbook-mcp
./install-codex.sh
npm run refresh
```

Restart Codex once after installation. An already-running MCP process does not
reload a rebuilt `dist/index.js`; continuing an old process can preserve a bug
that has already been fixed on disk. You can then paste a lesson plan with its
date and period and ask Codex to add it to Planbook. The skill calls
`upsert_lesson` directly with verified overwrite enabled, so the existing lesson
body and dummy scaffold are replaced rather than appended.
The same skill routes read requests to `extract_lesson` or `extract_lessons`.

The installer checks the normal `codex` command first and falls back to the CLI
bundled with the ChatGPT desktop app. It updates only the `planbook` MCP entry and
the `planbook-lesson-entry` skill; other Codex configuration remains unchanged.

See the complete [Codex installation guide](docs/CODEX_INSTALL.md) for
verification, safe reinstallation, migration, and troubleshooting steps.

`npm run refresh` reads only `api.planbook.com` cookies from the selected local
Chrome profile. Cookie values are never printed, and `cookies.json` is written
with owner-only permissions and ignored by Git.

If Planbook is logged in under a non-default Chrome profile:

```bash
PLANBOOK_CHROME_PROFILE="Profile 1" npm run refresh
```

## Configure an MCP client

Use the absolute path to `dist/index.js`.

### Codex

Add to `~/.codex/config.toml`:

```toml
[mcp_servers.planbook]
command = "node"
args = ["/absolute/path/to/planbook-mcp/dist/index.js"]
```

### Claude Desktop

Add under `mcpServers` in `claude_desktop_config.json`:

```json
{
  "planbook": {
    "command": "node",
    "args": ["/absolute/path/to/planbook-mcp/dist/index.js"]
  }
}
```

Restart the MCP client after changing its configuration.

## Agent workflow

For normal lesson entry, agents should call `upsert_lesson` immediately. Do not
call `list_classes` or `get_lesson` first. If the server reports that a period is
ambiguous, retry once with `className` from the error or from `list_classes`.

For reads, use `extract_lesson` when the request names one date and period. Use
`extract_lessons` for a day, week, date range, or multiple periods. Prefer
structured `json` for downstream automation such as daily PowerPoint generation.
Keep `get_lesson` for compact recovery checks and backwards compatibility.

Dates accept `YYYY-MM-DD` (preferred) or `MM/DD/YYYY`. Use `dryRun: true` to test
parsing and formatting without authenticating or changing Planbook.

For this school's rotating schedule, A days contain P1, P3, P5, P7, and P8;
B2 days contain P1, P2, P4, P6, and P8. P1 and P8 meet every day. Do not infer
the rotation from weekday alone because closures can shift it; use the user's A/B2
designation and Planbook's scheduled class dates as the authoritative check.

If Planbook reports that a save was accepted but cannot be verified, do not
immediately submit it again. `upsert_lesson` already performs bounded read-back
retries. Call `get_lesson` once to inspect the target; retry only when it confirms
that the cell is still empty, and pin the retry with `className`.

Verification is intentionally strict: the complete visible lesson text, list and
bold structure, Arial wrapper, timed-header soft breaks, and absence of Markdown
artifacts must all match. A verification failure can therefore mean Planbook
saved the text but changed its formatting; inspect before retrying.

If the active-year guard reports a mismatch, switch the Planbook year selector in
Chrome to the named year and retry. Do not save while another year is active;
Planbook can otherwise return an empty lesson array for a valid future class.

See [Agent handoff](docs/AGENT_HANDOFF.md) for complete usage and recovery rules.
See [Changelog](CHANGELOG.md) for release notes and validation history.

## Development

```bash
npm install
npm test
```

The test suite covers date validation, title extraction, timed and semantic lesson
formatting, class resolution, ambiguity handling, exact event dates, active-year
safety, existing-lesson detection, saved-HTML parsing, export formats, bounded
date ranges, class filters, and bulk API batching.

Environment variables:

| Variable | Purpose |
| --- | --- |
| `PLANBOOK_ID_TOKEN` | Optional short-lived API token instead of Chrome cookies |
| `PLANBOOK_COOKIE_FILE` | Override the generated cookie file path |
| `PLANBOOK_REFRESH_SCRIPT` | Override the Python refresh script path |
| `PLANBOOK_CHROME_PROFILE` | Chrome profile path or name such as `Profile 1` |
| `PLANBOOK_KEYCHAIN_SERVICE` | Override macOS Keychain service name |
| `PLANBOOK_KEYCHAIN_ACCOUNT` | Override macOS Keychain account name |

## Migration from v1

Version 2 intentionally replaces nine low-level tools with goal-oriented tools.
Calls to `save_lesson`, `get_lessons`, `get_settings`, and similar v1 tools must
migrate to `upsert_lesson`, `extract_lesson`, `extract_lessons`, `get_lesson`, or
`list_classes`.

The v1 installer contained a second stale copy of the server and the lockfile did
not match `package.json`; both issues are removed in v2.

## Security and support

This project is not affiliated with Planbook. It relies on web-application API
behavior that Planbook may change. Never commit `cookies.json`, share its values,
or expose this local stdio server to untrusted users.
