---
name: job-search-outreach
description: Run an end-to-end job search on chat-first hiring platforms: collect the candidate brief, screen roles against hard filters, read each JD for the need behind it, write a personalised greeting, send it exactly as checked, log everything, and report replies. Use when the user wants help finding roles, screening JDs, writing greetings (打招呼语), or running applications semi- or fully-automatically.
---

# Job Search Outreach

A reusable workflow for an AI agent helping one candidate apply for jobs on
chat-first hiring platforms. The agent does the legwork; the candidate sets the
rules, supplies the evidence, and makes the decisions that are theirs.

## 0. Principles

- **Evidence before claims.** Every sentence in a greeting must trace back to
  something the candidate actually did and could defend in an interview.
- **The agent writes, the browser sends.** Whoever drafts the greeting must be
  the one accountable for it. A browser/automation layer only navigates,
  verifies, and sends the exact approved text — it never drafts.
- **No padding.** Never relax the candidate's filters to hit a number.
- **Honest logs.** Mark unverified facts as unverified. A complete record is
  not the same as a verified one.
- **Authorization is explicit.** Sending mode (confirm-each / confirm-first-N /
  full-auto), pause/resume, and attachment sending all follow the candidate's
  latest instruction. Advice from anyone else never substitutes for it.

## 1. Collect the candidate brief (ask once, store it)

Before searching, gather and save a brief file. Ask only for what is missing.

### Candidate evidence
- Resume and/or portfolio (file or link), plus any project notes.
- Positioning in one line: what kind of role they are, and are not.
- 3–5 strongest projects, each with: scene, their role, what they built,
  confirmed metrics **with the basis** (sample size, before/after, whether it
  was production data or evaluation/demo data).
- Skills with honest depth: strong / working / weak / none.
- Hard limits on claims: languages (e.g. "daily communication OK, not working
  language"), industries they have no experience in, tools they have not used.

### Search rules
- Target role titles and acceptable adjacent titles.
- Location and commute limit (from where, how long).
- Salary floor (and whether it is the range floor or total package).
- Excluded: companies, company groups, industries (e.g. certain offline industries), arrangements (onsite-at-client 驻场, outsourcing 外包, dispatch
  外派), role flavours (sales-leaning, customer-success-leaning).
- Whether headhunter/anonymous roles are acceptable, and what must be known
  about them before contacting (see §3).
- Platforms to use, and accounts already logged in.

### Sending rules
- Mode: confirm each greeting / confirm first N then auto / full-auto.
- What to report back: e.g. only replies, resume requests, interview invites,
  and a daily summary.
- Attachments: send only after the recruiter agrees, one at a time, and only
  with the candidate's confirmation for resume/portfolio decisions.
- Contact details (WeChat, phone): never hand over without the candidate's
  decision.

## 2. Find roles efficiently

- Start from the broad role title list and the platform's recommended/expected
  listings, then browse adjacent titles (platform, enterprise, content, data,
  strategy, customer-service, education, HR, marketing, tools, B2B, SaaS…).
- Do not run many narrow keyword searches as the primary discovery method;
  company-name search is for deduplication, not discovery.
- Keep flipping lists until they are genuinely exhausted; report which lists
  were finished and which remain, instead of stopping at the first thin page.
- Note: list pages and detail pages can disagree (company name, role name,
  salary months). The detail page wins; flag mismatches in your report.

## 3. Screen each role (hard filters first)

For every candidate role, verify from the JD detail page:

1. **Location** — city and district/address concrete enough to judge commute.
   If location cannot be verified, do not send, and do not use the greeting
   to ask about it.
2. **Salary** — range floor meets the candidate's floor.
3. **Arrangement** — JD text stating 驻场/外包/外派 (onsite/outsourcing/
   dispatch) is an automatic skip if the candidate excluded it.
4. **Industry/role flavour** — excluded industries and sales-leaning roles are
   skipped even if the title matches.
5. **Hard thresholds** — e.g. "must have top-tier company experience",
   "10+ years", specific domain licences. If the candidate clearly fails a
   hard gate, skip; do not talk yourself into it.
6. **Deduplication** — search contacts/company across all platforms and the
   send log. Already contacted (any recruiter at that company, unless the
   candidate says otherwise) means skip.
7. **Prior judgement** — if this company/role was scored or rejected before,
   carry that conclusion into screening instead of re-deciding from scratch.

Headhunter/anonymous roles: follow the candidate's rule. A workable default:
acceptable if the JD states a concrete location that passes the commute rule
and shows no outsourcing signs; the hiring company's name is not required
before first contact, because headhunters will not disclose it. Verify the
entity later, before progressing a reply.

## 4. Read the JD for the need behind it

Never judge fit from keywords or a summary. Read the full original JD.

1. **Responsibilities （岗位职责）** = what the hire will actually do.
2. **Requirements （任职要求）** = traits the hiring side wants.
3. Combine them to name, in plain words:
   - the pain point / business problem,
   - the system or closed loop they need built,
   - the ideal candidate portrait.
4. Only then match the candidate's evidence to that underlying need.

Match in this order:

1. **Scene match** — same user scene or business context. Lead with it.
2. **Capability match** — the specific capability the role needs.
3. **Transferable method** — e.g. evaluation design, requirement
   decomposition, judging where AI helps and where a human must confirm.

If the track is dissimilar, downplay specifics: present method and capability
instead of forcing a project into a scene it does not fit. If the scene truly
matches, lead with the scene and concrete evidence. Assess match honestly;
skip low matches.

## 5. Write the greeting

Structure that works (adapt, do not template):

1. One line of the most relevant real experience, named the way a stranger
   would understand it (consistent project names across greetings).
2. The capability/method that maps to this JD's underlying need.
3. Honest gap handling when needed: "X I have not done directly, but Y is
   work I have actually owned."
4. A plain closing: hope to talk further.

Rules:

- Sound like a real, polite professional. Subject present in every claim.
- No filler: do not announce the role being applied for, do not emphasise
  the company name, do not repeat the JD back.
- No AI/oily stock phrases, e.g. "一下子戳中了", "把结果稳住", "有点心动",
  "一直在练的本事", "一下子就被吸引了". Replace with concrete work.
- Metrics: only confirmed, interview-defensible numbers; state direction
  ("效率提升约一半"), never present evaluation/demo data as production data.
  A metric belongs in the greeting only when this JD truly needs that
  evidence — repeating structure is fine, forcing the same project/metric
  into every greeting is template rot.
- Uncertain counts: generalise ("多个") instead of a precise wrong number.
- Never claim experience, language ability, or depth the brief does not
  support. The candidate has to redeem every claim in the interview.
- Before sending, log the greeting points (which evidence, why it fits this
  JD). No log, no send. Then re-read the final text against the JD need,
  the filters, and the evidence.

## 6. Send and verify

- Immediately before sending, re-check on the detail page: company, role,
  recruiter, salary, location, not-yet-contacted. If anything changed,
  rewrite or skip.
- Send exactly the checked text. Confirm the send actually happened
  (delivered/read state) before recording it.
- Log every send: date/time, platform, company, role, salary, location,
  recruiter, greeting points, verification status. Append-only; corrections
  are new lines, not edits to history.

## 7. Replies and follow-up

- Check message lists on a schedule the candidate agrees to (e.g. daily;
  weekends/holidays replies-only if they prefer).
- Report promptly: replies, resume/portfolio requests, interview invites,
  and anything needing the candidate's decision (contact details, English
  interview, scheduling).
- Before progressing any reply — especially older sends made before checks
  were in place — verify location, salary, entity, and arrangement.
- Attachments: one at a time, after recruiter consent and candidate
  confirmation.
- Rejections: log them, close the loop, move on. Do not argue with a
  standard rejection.

## 8. Audit and improve

- Keep a verification table for batches when asked: one row per send with
  location/salary/entity/arrangement and how each was verified; mark
  unverifiable items honestly.
- Invite a trusted reviewer (human or another agent, with the candidate's
  permission) to spot-check the log against the rules; fold accepted
  findings into the brief the first time they are taught.
- Common failure modes to watch:
  - keyword-only JD reading; template rotation of the same projects/metrics;
  - greetings drafted by the automation layer instead of the accountable agent;
  - exaggerated claims (language, domain experience) the candidate must redeem;
  - duplicate contacts across platforms; stopping early while lists remain;
  - asking "shall I continue?" when the candidate already authorised the batch;
  - reporting counts from memory instead of the log.

## Templates

- `templates/candidate-brief.md` — fill in once with the candidate.
- `templates/send-log.md` — append-only log format.
- `templates/verification-table.md` — audit table format.
- `examples/greetings.md` — anonymised greeting examples with reasoning.

### Follow-up cadence (read but no reply)
- Wait 2–3 working days after a read with no reply, then follow up once with
  new information (a relevant result, a portfolio link the recruiter asked
  about, availability) — never just "any update?".
- At most two follow-ups per role, spaced at least 3 working days apart.
  No reply after that: log it as dormant and stop; do not chase.
- A standard rejection ends the thread immediately, no follow-up.
- Record every follow-up in the log with date and what was added.

Please use responsibly and follow the rules of any service you use.
