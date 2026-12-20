# Agent session queries

Use these for the personal agent stores. Query both OpenCode and Hermes when both databases exist
on the machine. Schemas are internal and can change; inspect one row first if a query fails.

## Access rules

- OpenCode database: `~/.local/share/opencode/opencode.db` (or `$OPENCODE_DB`).
- Hermes database: `$HERMES_HOME/state.db` (default `~/.hermes/state.db`). Named Hermes profiles
  use their own home, for example `~/.hermes/profiles/<name>/state.db`.
- Always open read-only:
  `sqlite3 "file:$HOME/.local/share/opencode/opencode.db?mode=ro" "SQL…"` or
  `sqlite3 "file:$HOME/.hermes/state.db?mode=ro" "SQL…"`.
- Never write to a session database or copy a multi-GB file unless you need an offline snapshot.
- The window is always the last 24 hours:
  `since_s=$(( $(date +%s) - 86400 )); since_ms=$(( since_s * 1000 ))`
  and `until_ms=$(( $(date +%s) * 1000 ))`. Substitute `:since_ms` / `:since_s` below.
- OpenCode uses epoch milliseconds. Hermes uses epoch seconds.

## OpenCode

- `session_v2` holds session metadata, cost, and token counters.
- `session_message` holds ordered typed messages (`user`, `assistant`, `compaction`, …).
- `session_part` holds `tool`, `reasoning`, and `text` parts.
- Tool parts: `p.type = 'tool'`; `json_extract(p.data, '$.name')` is the tool name;
  `$.state.status` is `completed`, `error`, `running`, or `streaming`; `$.state.input` is the
  arguments; `$.state.content` is the output block array; `$.state.error` is the error payload.
- Output size proxy: `length(json_extract(p.data, '$.state.content'))` in characters;
  `length(p.data)` includes input and metadata.
- Avoid `LIKE '%…%'` across `session_message` on the full database; narrow by session and window
  first.

### Window overview

```sql
SELECT s.id, s.title, s.directory, s.agent,
       json_extract(s.model, '$.id') AS model,
       round(s.cost, 4) AS cost,
       s.tokens_input, s.tokens_output, s.tokens_cache_read, s.tokens_reasoning,
       datetime(s.time_created / 1000, 'unixepoch', 'localtime') AS created,
       datetime(s.time_updated / 1000, 'unixepoch', 'localtime') AS updated
FROM session_v2 s
WHERE s.time_updated >= :since_ms
ORDER BY s.time_updated DESC;
```

### Tool-call totals per session

```sql
SELECT p.session_id,
       count(*) AS calls,
       sum(CASE WHEN json_extract(p.data, '$.state.status') = 'error' THEN 1 ELSE 0 END) AS errors,
       sum(length(p.data)) AS part_bytes,
       sum(coalesce(length(json_extract(p.data, '$.state.content')), 0)) AS output_chars
FROM session_part p
JOIN session_v2 s ON s.id = p.session_id
WHERE p.type = 'tool' AND s.time_updated >= :since_ms
GROUP BY p.session_id
ORDER BY output_chars DESC, part_bytes DESC
LIMIT 30;
```

### Largest tool outputs

```sql
SELECT p.session_id, m.seq, p.ordinal,
       json_extract(p.data, '$.name') AS tool,
       json_extract(p.data, '$.state.status') AS status,
       coalesce(length(json_extract(p.data, '$.state.content')), 0) AS output_chars,
       p.time_updated - p.time_created AS ms,
       substr(json_extract(p.data, '$.state.input'), 1, 120) AS input
FROM session_part p
JOIN session_message m ON m.id = p.message_id
JOIN session_v2 s ON s.id = p.session_id
WHERE p.type = 'tool' AND s.time_updated >= :since_ms
ORDER BY output_chars DESC
LIMIT 30;
```

### Repeated identical calls

```sql
SELECT p.session_id,
       json_extract(p.data, '$.name') AS tool,
       json_extract(p.data, '$.state.input') AS input,
       count(*) AS repeats,
       min(m.seq) AS first_seq
FROM session_part p
JOIN session_message m ON m.id = p.message_id
JOIN session_v2 s ON s.id = p.session_id
WHERE p.type = 'tool' AND s.time_updated >= :since_ms
GROUP BY p.session_id, tool, input
HAVING count(*) > 1
ORDER BY repeats DESC, length(input) DESC
LIMIT 50;
```

### Failed tool calls

```sql
SELECT p.session_id, m.seq, p.ordinal,
       json_extract(p.data, '$.name') AS tool,
       substr(json_extract(p.data, '$.state.input'), 1, 160) AS input,
       substr(json_extract(p.data, '$.state.error'), 1, 240) AS error
FROM session_part p
JOIN session_message m ON m.id = p.message_id
JOIN session_v2 s ON s.id = p.session_id
WHERE p.type = 'tool'
  AND json_extract(p.data, '$.state.status') = 'error'
  AND s.time_updated >= :since_ms
ORDER BY p.time_created DESC
LIMIT 50;
```

### Slow tool calls

```sql
SELECT p.session_id, m.seq, p.ordinal,
       json_extract(p.data, '$.name') AS tool,
       p.time_updated - p.time_created AS ms,
       substr(json_extract(p.data, '$.state.input'), 1, 120) AS input
FROM session_part p
JOIN session_message m ON m.id = p.message_id
JOIN session_v2 s ON s.id = p.session_id
WHERE p.type = 'tool'
  AND json_extract(p.data, '$.state.status') = 'completed'
  AND s.time_updated >= :since_ms
ORDER BY ms DESC
LIMIT 30;
```

### Compactions in the window

```sql
SELECT session_id, seq,
       datetime(time_created / 1000, 'unixepoch', 'localtime') AS at,
       substr(json_extract(data, '$.summary'), 1, 300) AS summary
FROM session_message
WHERE type = 'compaction' AND time_created >= :since_ms
ORDER BY time_created DESC;
```

### Drill-down: one session's tool timeline

```sql
SELECT m.seq, p.ordinal,
       json_extract(p.data, '$.name') AS tool,
       json_extract(p.data, '$.state.status') AS status,
       coalesce(length(json_extract(p.data, '$.state.content')), 0) AS output_chars,
       p.time_updated - p.time_created AS ms,
       substr(json_extract(p.data, '$.state.input'), 1, 200) AS input,
       substr(json_extract(p.data, '$.state.error'), 1, 200) AS error
FROM session_part p
JOIN session_message m ON m.id = p.message_id
WHERE p.session_id = :session_id AND p.type = 'tool'
ORDER BY m.seq, p.ordinal;
```

### Drill-down: user prompts and compaction summaries

```sql
SELECT seq, type,
       datetime(time_created / 1000, 'unixepoch', 'localtime') AS at,
       CASE type
         WHEN 'user' THEN json_extract(data, '$.text')
         WHEN 'compaction' THEN json_extract(data, '$.summary')
       END AS text
FROM session_message
WHERE session_id = :session_id AND type IN ('user', 'compaction')
ORDER BY seq;
```

### Drill-down: search within one session

```sql
SELECT seq, type,
       substr(json_extract(data, '$.text'), 1, 300) AS preview
FROM session_message
WHERE session_id = :session_id AND data LIKE '%correction%'
ORDER BY seq;
```

## Hermes

- `sessions` holds metadata: `id`, `title`, `model`, `cwd`, `profile_name`, `started_at`,
  `last_activity_at`, `input_tokens`, `output_tokens`, `cache_read_tokens`, `reasoning_tokens`,
  `estimated_cost_usd`, `actual_cost_usd`, `tool_call_count`, `message_count`, `parent_session_id`,
  `archived`.
- `messages` holds `session_id`, `role` (`user`, `assistant`, `tool`, …), `content`, `tool_name`,
  `tool_call_id`, `tool_calls` (JSON array on assistant rows), `reasoning`, `timestamp`,
  `finish_reason`, `active`, `compacted`, `_compressed_summary`, `message_uid`.
- `messages.active = 1` is the current generation; archived rows (`active = 0`) and
  `compacted = 1` rows are compression history, not duplicates to delete.
- `messages_fts` / `messages_fts_trigram` are FTS5 indexes over `content`, `tool_name`, and
  `tool_calls`; use them for keyword lookup instead of full-table `LIKE`.
- Hermes has no uniform tool error column; inspect tool result `content` and `finish_reason` when
  checking failures.

### Window overview

```sql
SELECT id, title, model, cwd, profile_name,
       datetime(started_at, 'unixepoch', 'localtime') AS started,
       input_tokens, output_tokens, cache_read_tokens, reasoning_tokens,
       coalesce(actual_cost_usd, estimated_cost_usd) AS cost,
       tool_call_count, message_count
FROM sessions
WHERE coalesce(last_activity_at, started_at) >= :since_s
ORDER BY coalesce(last_activity_at, started_at) DESC;
```

### Tool-call volume per session

```sql
SELECT m.session_id,
       count(*) AS tool_results,
       sum(length(coalesce(m.content, ''))) AS output_chars,
       sum(CASE WHEN m.compacted = 1 THEN 1 ELSE 0 END) AS compacted_results
FROM messages m
JOIN sessions s ON s.id = m.session_id
WHERE m.role = 'tool' AND m.active = 1
  AND coalesce(s.last_activity_at, s.started_at) >= :since_s
GROUP BY m.session_id
ORDER BY output_chars DESC
LIMIT 30;
```

### Largest tool outputs

```sql
SELECT m.session_id, m.id AS message_id, m.tool_name, m.tool_call_id,
       length(coalesce(m.content, '')) AS output_chars,
       substr(coalesce(m.content, ''), 1, 120) AS preview
FROM messages m
JOIN sessions s ON s.id = m.session_id
WHERE m.role = 'tool' AND m.active = 1
  AND coalesce(s.last_activity_at, s.started_at) >= :since_s
ORDER BY output_chars DESC
LIMIT 30;
```

### Repeated identical calls

```sql
SELECT m.session_id,
       json_extract(tc.value, '$.function.name') AS tool,
       json_extract(tc.value, '$.function.arguments') AS args,
       count(*) AS repeats
FROM messages m
JOIN sessions s ON s.id = m.session_id
JOIN json_each(m.tool_calls) tc
WHERE m.tool_calls IS NOT NULL AND m.active = 1
  AND coalesce(s.last_activity_at, s.started_at) >= :since_s
GROUP BY m.session_id, tool, args
HAVING count(*) > 1
ORDER BY repeats DESC, length(args) DESC
LIMIT 50;
```

### Tool calls with errors or failures to inspect

```sql
SELECT m.session_id, m.id AS message_id, m.tool_name, m.tool_call_id,
       m.finish_reason,
       substr(coalesce(m.content, ''), 1, 240) AS preview
FROM messages m
JOIN sessions s ON s.id = m.session_id
WHERE m.role = 'tool' AND m.active = 1
  AND coalesce(s.last_activity_at, s.started_at) >= :since_s
  AND (m.finish_reason LIKE '%error%' OR m.content LIKE '%error%' OR m.content LIKE '%failed%')
ORDER BY m.timestamp DESC
LIMIT 50;
```

### Compression / archived rows in the window

```sql
SELECT m.session_id,
       count(*) AS archived_rows,
       sum(CASE WHEN m.compacted = 1 THEN 1 ELSE 0 END) AS compacted_rows,
       sum(CASE WHEN m._compressed_summary = 1 THEN 1 ELSE 0 END) AS summary_rows
FROM messages m
JOIN sessions s ON s.id = m.session_id
WHERE m.active = 0
  AND coalesce(s.last_activity_at, s.started_at) >= :since_s
GROUP BY m.session_id
ORDER BY archived_rows DESC;
```

### Drill-down: one session's tool timeline

```sql
SELECT m.id AS message_id, m.role, m.tool_name, m.tool_call_id,
       datetime(m.timestamp, 'unixepoch', 'localtime') AS at,
       length(coalesce(m.content, '')) AS content_chars,
       substr(coalesce(m.content, ''), 1, 200) AS preview
FROM messages m
WHERE m.session_id = :session_id AND m.active = 1
  AND (m.role = 'tool' OR m.tool_calls IS NOT NULL)
ORDER BY m.timestamp, m.id;
```

### Drill-down: assistant tool calls with arguments

```sql
SELECT m.id AS message_id, datetime(m.timestamp, 'unixepoch', 'localtime') AS at,
       json_extract(tc.value, '$.function.name') AS tool,
       substr(json_extract(tc.value, '$.function.arguments'), 1, 200) AS args
FROM messages m
JOIN json_each(m.tool_calls) tc
WHERE m.session_id = :session_id AND m.active = 1 AND m.tool_calls IS NOT NULL
ORDER BY m.timestamp, m.id;
```

### Drill-down: user prompts

```sql
SELECT id AS message_id, datetime(timestamp, 'unixepoch', 'localtime') AS at,
       substr(coalesce(content, ''), 1, 300) AS preview
FROM messages
WHERE session_id = :session_id AND role = 'user' AND active = 1
ORDER BY timestamp, id;
```

### Drill-down: keyword search inside one session

```sql
SELECT id AS message_id, role, tool_name,
       substr(coalesce(content, ''), 1, 300) AS preview
FROM messages
WHERE session_id = :session_id AND active = 1
  AND (content LIKE '%correction%' OR tool_calls LIKE '%correction%')
ORDER BY timestamp, id;
```
