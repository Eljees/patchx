# Contributing

## Session summaries
One file per session: `session_summaries/session-YYYY-MM-DD.json`

~~~
{
  "date": "2026-12-21",
  "head": "d047d57",
  "items": [
    {
      "topics": ["skipped"],
      "tags": ["bug", "fix"],
      "conclusion": "A replace with NEW inside OLD is no longer skipped",
      "detail": "Optional: how it was found, what was tried",
      "refs": ["#9", "bbb680c"]
    }
  ],
  "next": ["Build the index generator"]
}
~~~

- `topics`: short lowercase keys. Reuse an existing one before adding one.
- `tags`: one kind, then one stage, from these lists only.
  - kind: `feat`, `bug`, `docs`, `chore`
  - stage: `idea`, `diagnosis`, `decision`, `mitigation`, `implementation`, `fix`
- `conclusion`: one line that makes sense on its own.
- `detail`: optional. Read only when the conclusion isn't enough.
- `refs`: issue numbers or commit hashes.
- Task status lives in GitHub issues, not here.

## Index
`session_summaries/index.json` maps keys to session dates:

~~~
{
  "topics": {"skipped": ["2026-12-21"]},
  "tags": {"bug": ["2026-12-21"], "fix": ["2026-12-21"]}
}
~~~

It is generated from the summaries, never edited by hand.

At session start, read the index and the latest summary. Open others only by key, and read `conclusion` before `detail`.
