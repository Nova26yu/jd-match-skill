# Job Search Outreach Skill

An end-to-end workflow for an AI agent helping one candidate search for jobs
on chat-first hiring platforms: collect the
candidate brief, screen roles against hard filters, read each JD for the need
behind it, write a personalised greeting, send it exactly as checked, log
everything, and report replies.

Born from a real, multi-day job search run by an agent under a candidate's
rules — including the mistakes (template greetings, keyword-only JD reading,
exaggerated claims, duplicate contacts) and the corrections that became the
rules in `SKILL.md`.

## Layout
- `SKILL.md` — the workflow itself (agent skill format with frontmatter).
- `templates/candidate-brief.md` — information to collect from the candidate.
- `templates/send-log.md` — append-only send/reply log.
- `templates/verification-table.md` — batch audit format.
- `examples/greetings.md` — anonymised greeting examples with reasoning.

## Privacy
This package contains no personal data. The candidate brief, send log, and
resume stay in the candidate's private workspace; only the method is shared.
Before publishing your own version, grep it for names, companies you applied
to, salaries, and contact details.

## License
MIT (suggested — confirm before publishing).

Please use responsibly and follow the rules of any service you use.
