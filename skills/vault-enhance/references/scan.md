# Read-only vault scan

Use PersonalMCP `notes.*` tools first when available. For whole-vault link and term passes the
tools do not expose, scan the vault directly, read-only.

## Scope

```bash
VAULT="${VAULT:-$HOME/Nextcloud/vault}"
find "$VAULT" -name '*.md' \
  -not -path '*/.obsidian/*' -not -path '*/.trash/*' -not -path '*/.opencode/*' \
  -not -path "$VAULT/00 - Templates/*" \
  -not -path "$VAULT/04 - Archives/*"
```

Include `04 - Archives/` and template files only in the title/alias lookup used to resolve
links. Exclude `00 - Templates/`, `AGENTS.md`, and `INDEX.md` as finding subjects.

## Link lint via PersonalMCP

Call `notes.lint_links` (MCP tool `notes_lint_links`) first for link checking:

- Omit `path` to check the whole vault; pass a vault-relative Markdown file or folder to scope a
  check. It is read-only and runs Lychee inside Nextcloud with `--include-wikilinks` and
  `md,mdx` fallbacks.
- Output: `path`, `ok`, `exit_code`, `total`, `unique`, `successful`, `errors`, `timeouts`, and
  `issues[]` where each issue has `file`, `url`, `message`, `line`, `column`, and `kind`.
- Use `issues` with `kind` link error for broken internal targets and broken external URLs.
  Use `timeouts` / `kind` timeout for `Watchlist`, not as confirmed breakage.
- If the tool returns `not_configured` or `unavailable` (for example local `--notes-dir` mode
  has no Nextcloud LycheeLint API), fall back to local wikilink resolution for internal links
  and record the fallback in the report's `Assumptions` line. Do not manually fetch every URL.

## Link extraction

```bash
# All wikilink targets (strip alias and heading)
rg -o --no-filename '\[\[[^\]|#]+' "$VAULT" -g '*.md' | sed 's/^\[\[//' | sort | uniq -c | sort -rn
```

Resolve a target against full vault-relative paths first, then basenames/titles/aliases. Record
unmatched targets as broken links. Strip fenced code blocks and inline code before counting
mentions, or ignore matches inside them.

## Frontmatter and tags

```bash
rg --no-heading -n '^(title|type|status|created_at|updated_at):' "$VAULT" -g '*.md'
rg -n '^\s+-\s+\S|^tags:\s*\[.*\]' "$VAULT" -g '*.md'
```

For accurate tag counts and section lists, parse frontmatter and headings per note with a small
read-only Python/shell pass instead of line-based regex on everything.

## Term and acronym candidates

- Strip frontmatter, code blocks, inline code, URLs, and existing wikilinks first.
- Titles/aliases normalized lowercase, trimmed, and matched on word boundaries.
- Acronyms: `[A-Z][A-Z0-9]{1,5}` not adjacent to other word characters; require ≥2 distinct notes.
- Recurring terms: bold (`**term**`), inline code terms, and tag names with ≥3 notes.
- Expansions: `Term (Full Words)` and `Term stands for ...`.

## Reading notes

Use `notes.read` or a plain file read for the few candidate notes. Never bulk-load every note
into context. Keep evidence snippets to ≤120 characters and never copy secrets.

## Citation checks

```bash
# Inline reference markers and footnote refs
rg -n -o '\[[A-Z]{1,3}[0-9]+\]|\[\^[^]]+\]' "$VAULT" -g '*.md'

# Source / reference / evidence / citations sections
rg -n '^#{1,6} .*\b(Sources?|References?|Evidence|Citations?)\b' "$VAULT" -g '*.md'

# Candidate locators (URLs, DOI, ISBN); notes.lint_links checks reachability
rg -n 'https?://|\bdoi:|\bISBN\b' "$VAULT" -g '*.md'
```

- Strip frontmatter, fenced code, inline code, URLs, and existing wikilinks before scanning
  markers or claims.
- Per note, collect marker IDs and compare them with definitions in its source section or
  footnote definitions. Report markers with no definition and duplicate definitions as high
  confidence; report definitions unused by any marker as P3 only when the note uses markers.
- Extract candidate statistics/quotes line by line (no bulk loads): flag only concrete unsourced
  percentages, counts, prices, benchmarks, dated facts, or attributed quotes that have no
  adjacent citation/link and no matching source entry. Skip the note's own measurements,
  clearly approximate estimates, plans/opinions, and common knowledge. Quote ≤120 characters.
- For external-source notes (`03 - External Sources/` types), check that the note has a locator
  the template/majority expects: URL, DOI/ISBN, linked note/attachment, or author/publication
  and date. Do not fetch URLs.
- Report every count from the full scan; never sample or extrapolate a statistic.
