# Agent Handoff

## Installation

On a new macOS computer, follow [CODEX_INSTALL.md](CODEX_INSTALL.md). The bundled
installer registers the `planbook` MCP and installs this workflow as a Codex
skill. Restart Codex after installation or any MCP/skill update.

## Goal

Use this MCP to place a pasted lesson plan into the correct Planbook date and
period, or extract one or many saved lesson plans without browser automation.

## Read-only extraction

- Use `extract_lesson` for one date and period.
- Use `extract_lessons` for a date range, multiple periods, or multiple classes.
- Prefer `format: "json"` for agents, PowerPoint builders, and other deterministic automation.
- Use `markdown` or `text` for human-readable normalized output.
- Use `html` only when exact saved Planbook HTML is required.
- Bulk extraction defaults to weekdays, omits empty slots, and accepts at most 31 calendar days per call.
- `periods` and `classNames` are optional intersecting filters; narrow them when lesson bodies are large.
- Extracted normalized content reflects the saved Planbook lesson, not the byte-for-byte original raw paste.

Bulk reads fetch every selected class feed once, then use at most one extra-lesson
event request for each date that needs it. Results are ordered by date, period,
and class. The operation is read-only and still fails closed when Planbook's
active school year does not match the requested range.

## Normal call

Call `upsert_lesson` with:

- `date`: ISO `YYYY-MM-DD` whenever possible
- `period`: a number or label such as `3` or `P3`
- `lessonPlan`: the complete lesson source after the user's standing semantic cleanup and organization preferences
- `title`: only when the raw plan has no `Lesson Title` block
- `cleanupProfile: "hernan-planbook"`: always use it for Hernan Rosario's lessons so export packaging, preamble `Class:`/`Textbook:` lines, optional sections, labeled `Additional Materials` sections, audio-track sections/references, and non-`Expected:` answer scaffolds are removed deterministically and ordinary cues inside timed sections are not over-promoted to bold headings. Omit it for other users unless they ask for the same cleanup.

Defaults already match normal operation:

- `overwrite: true`
- `verify: true`
- `dryRun: false`

Do not generate HTML. Do not call class or lesson discovery first. The MCP owns
formatting, class resolution, full-year lesson lookup, upsert, and verification.
Treat the supplied plan as instructional source to improve safely, not as an
immutable visual paste. Preserve its meaning, standards, timing, and required
activities, but omit teacher-answer scaffolds labeled `Expected:`, redundant
course/export metadata, optional extensions, and excluded audio-track details.
Organize clearly parallel prompts, examples, choices, fields, and steps as lists
without inventing new content.
Send Markdown plans unchanged: the formatter extracts a leading `#` title and
removes Markdown heading, nested bold/italic, inline-code, and escaped-character
markers before applying Planbook formatting.
It also removes copied whitespace entities (`&#x20;`, `&#32;`, `&nbsp;`) and
trailing Markdown hard-break backslashes. Agents must not clean these manually.
An unlabeled first line is also extracted as the title when the next content is
a `Standards` header or a standard-coded bullet. Do not add a synthetic
`Lesson Title` label or remove that line.
One useful duration/pages subtitle may appear between that title and
`Standards`; the MCP preserves the subtitle while removing the title from the
lesson body.
An `ESOL` or `ELL` course label may also precede the lesson title while a
duration/pages subtitle follows it. The MCP extracts the middle title, removes
the redundant course label, and preserves the useful subtitle. The same removal
applies when a numbered `ESOL` or `ELL` label appears by itself or before a pipe
in leading pre-Standards metadata. The formatter stops this filtering at
`Standards`, so objectives,
directions, `ESOL Strategies`, and strategy codes remain untouched.
Every remaining Markdown heading is preserved as a bold lesson heading even
when its label is lesson-specific and not in the formatter's known-header list.
Markdown tables are rendered as real HTML tables with their header and cell text
preserved; agents must not flatten or pre-convert them.
`Teacher Review Guide` and `Blooket Review` are bold major sections. Numbered
instructional checkpoints whose next content begins with `Model:`, `Quick
check:`, or `Contrast:` retain their explicit numbers as bold subsection labels
instead of becoming disconnected ordered lists that restart at 1. Plain details
under `Blooket Review` become bullets.
Within inferred semantic list sections such as `Agenda`, `Materials`, and `ESOL
Strategies`, pipe-delimited items become separate bullets. This split does not
apply to narrative paragraphs or explicitly marked source bullets, where the
pipe may be meaningful text.
An inferred `Agenda` list ends when a plain timed section begins. Sources may
place `0:00-0:05 - ...` directly after the Agenda without an intervening
`Lesson` heading; the timed line must still render bold with an en dash and a
soft break rather than becoming another Agenda bullet.
A parenthesized timed subsection may continue with directions on the same line.
The formatter keeps only the subsection label and any short function label
bold, then places the directions after the soft break as normal text.
Clearly introduced inline pipe fields such as `four columns: A | B | C` become
bullets. A following `(1) ...; (2) ...` row group becomes an ordered list, and
standalone `A:` / `B:` answer choices become a lettered list. Ordinary prose
pipes and explicitly marked source bullets remain unchanged.
Teacher-answer guidance beginning with `Expected:`, `Expected response:`, or
`Expected understanding:` is omitted, as is a descriptive label such as
`Expected conventional meanings:` (up to two words before an answer-type noun
such as meanings, interpretations, ideas, or explanations). Prose such as
`Expected time is ...` without a colon label is kept. A parenthesized answer
such as `(Expected: She has gone.)` is removed together with its parentheses.
`Lesson Timeline - Exactly 50 Minutes` is a bold major header, so it ends an
inferred Agenda list. `Pages and Materials` and `Differentiation and ...`
headers (for example `Differentiation and Game Management`) are bold major
sections; a `Differentiation:` sentence stays normal text. If the same line continues with a
recognizable student or teacher direction, that direction is retained. Blank
lines inside an introduced list no longer split the list, and parallel labels
such as Definition, Explanation, and Specific Example become bullets.
When a colon cue is followed by explicit bullets or numbering, the formatter
trusts those source markers and does not infer additional bullets from the
following narrative. Common plain-text activity labels (`On the board`, sentence
frames, examples, focus questions, recommended prompts, Book/Workbook activity
references, and vocabulary/grammar review labels) render as bold subsections
without adding or changing lesson text.
Presentation slide markers, unit-exam labels, and homophonic/homographic/compound
pun labels are also bold subsections. If a plain prompt is followed by a new
explicit bullet or numbered group, implicit-list inference stops before that
group so assessment, strategy, and other later lists remain structurally
separate.

## Compact recovery flow

1. If the error says multiple classes match the period, retry with `className`.
2. Call `list_classes` with the same target `date` only when the error does not provide enough context.
3. If authentication expired, ask the user to log into Planbook in Chrome and run `npm run refresh`.
4. If verification fails, do not immediately submit again; the MCP has already retried its read-back. Use `get_lesson` to inspect the target once.
5. Retry once with the resolved `className` only when `get_lesson` confirms the target cell is still empty.
6. If the MCP names a different active school year, switch Planbook's year selector in Chrome to the requested year, then retry once.

The MCP mirrors Planbook's first-party date/class/extra-slot save contract and
intentionally omits browser-only identity and linked-edit flags. Agents should
never construct or modify these payloads themselves; always use `upsert_lesson`.
When the requested date is within the school year but outside the class's normal
sequence, the MCP automatically creates an extra lesson for that date.
Extra lessons are read back from the date-event feed because Planbook omits them
from the class's full-year sequence; retries therefore update the existing extra
slot instead of creating duplicates.
Class IDs remain authoritative during recovery; the resolver never substitutes a
single lesson record that explicitly belongs to another period.
Verification normalizes Planbook-generated HTML entities, including directional
arrow entities such as `&darr;` and typographic punctuation such as `&ldquo;`,
`&rdquo;`, and `&rsquo;`, then compares the complete
visible body, matches list and bold structure, and rejects visible Markdown or
malformed timed headings. It no longer accepts a save merely because its first
120 normalized characters match.
Valid numeric entities are decoded during comparison as well, so Planbook's
numeric serialization of IPA symbols such as `ɪ` does not cause a false
verification failure.
Named ellipsis entities such as `&mldr;` and `&hellip;` are normalized to `…`
during comparison so Planbook's equivalent serialization does not cause a
false verification failure.
The named comparison entity `&ne;` is normalized to `≠` during verification
and normalized extraction for the same reason.
The formatter also decodes pasted numeric character entities such as `&#x44;`
and converts leading bold minute ranges such as `0-5 min | Bell Ringer` into
bold, soft-separated timed headers. Agents must pass both forms unchanged.
`Key Teaching Notes` and `Teacher Emphasis` are recognized as bold major labels.
Event-feed lessons inherit the date of their parent day record. Never accept a
lesson ID returned for a neighboring day as proof that the requested cell exists.
The MCP also refuses lesson reads and writes when Planbook's active year differs
from the resolved class year; this prevents false-empty results and accidental
extra lessons.

## A/B2 Schedule

- A day: P1, P3, P5, P7, P8
- B2 day: P1, P2, P4, P6, P8
- P1 and P8 meet every school day.

Use the user's A/B2 designation and Planbook's scheduled class dates. Do not
derive the rotation from weekday alone because holidays and closures can shift it.

## Formatting contract

The server, not the agent, applies these rules:

- Arial, default editor size
- no Planbook dummy scaffold
- standards at the top of the lesson body
- bold standalone section headers, including `ESOL Strategies`, `Materials`, `Agenda`, and `Pages / Materials`
- bold every timed subsection whether its source uses parentheses or a trailing dash
- an explicit soft break after each timed header
- en dashes in time ranges
- source-marked bullets plus inferred bullets for clear standards, objectives, agenda, materials, assessment, ESOL strategy, and colon-introduced parallel lists
- numbered lists only when the source explicitly numbers items
- plain narrative text
- no decorative emoji or horizontal rules
- no literal Markdown `#`, `**`, backtick, or escaped-underscore markers
- no literal single-asterisk italics, including nested emphasis around book or story titles
- no literal pasted whitespace entities or trailing Markdown hard-break backslashes
- source punctuation remains unchanged except hyphens inside time ranges, which become en dashes

## Dry run

Set `dryRun: true` to validate the date, extract the title, and produce a compact
format summary. Dry runs do not authenticate and do not change Planbook.
Combine it with `cleanupProfile` to see the per-rule cleanup counts before a
live write. If a count looks wrong (for example, required work was removed
because it was labeled optional), fix the source wording before writing; never
reconstruct removed content.

## Tool result

`upsert_lesson` returns a short message plus structured fields:

- `action`: `created`, `updated`, or `preview`
- target date/class/period
- title and lesson ID when available
- `verified`
- heading, bullet, and HTML character counts on dry runs only
- `cleanup` when a cleanup profile was used: the profile name, removed counts for `packaging`, `metadata`, `optional`, `additionalMaterials`, `audio`, and `answerScaffolds`, and the number of `demotedCues`

Do not echo the full lesson plan back to the user after a successful save. A
confirmation with title, date, period, action, and verification state is enough.

Extraction tools return concise metadata plus either `sections` for `json` or a
single `content` string for `markdown`, `text`, and `html`. Do not duplicate full
lesson bodies in the final user response unless the user explicitly asks to see
them. For bulk work, report counts, range, periods/classes, and any empty slots.

## Maintenance Handoff

Every implementation or workflow update must also update the applicable guide,
`CHANGELOG.md`, and release notes, then be pushed and published on GitHub. Follow
the repository checklist in `AGENTS.md`.

After pulling or rebuilding the MCP, restart Codex before any live write. An open
MCP process keeps its loaded formatter even when `dist/index.js` changes on disk.
For a formatting release, audit existing lessons written by the older process;
upgrading prevents future defects but does not rewrite already-saved HTML.
