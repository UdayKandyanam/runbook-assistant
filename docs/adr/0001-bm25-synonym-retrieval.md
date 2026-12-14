# ADR 0001: Retrieval is BM25 over sections, with a hand kept synonym map

Date: 2026-12-13
Status: Accepted

## Context

Runbook Assistant answers an incident question by quoting runbook sections.
The corpus is small, 7 runbooks and 33 sections, all plain Markdown written
by hand. The questions come from engineers in the middle of an incident, and
they rarely use the exact words the runbook uses: they say "pod keeps
restarting" where the runbook says CrashLoopBackOff, "cert expired" where it
says certificate, and "OOMKilled" where it spells out memory and killed.

I needed retrieval that bridges that wording gap without a service to run,
a model to load, or a dependency to install. The answer has to be grounded
in a section I can name, and when nothing matches well enough the tool has
to refuse instead of guessing. That rules out anything that generates text
or ranks by a score I cannot read off.

## Decision

Retrieval is Okapi BM25 over runbook sections, implemented from scratch in
`runbook_assistant/index.py`. The ranking uses k1 1.5 and b 0.75, Robertson
smoothed idf, and a small stopword list. A section is indexed with its
heading counted twice, since headings repeat the key terms of the section.

Before scoring, the question is expanded with a hand kept synonym map in
the same file. There are two kinds of entry. Synonym groups list terms I
treat as the same topic: "restarting" with CrashLoopBackOff, "cert" and
"tls" with certificate, "db" with database, "k8s" with kubernetes, and
eight more groups. One way links cover short forms where a group would be
too loose: "oom", "oomkill", and "oomkilled" point at memory and killed,
and "evicted" points at disk pressure. Plain topic words stay unexpanded,
so "memory" on its own is not rewritten.

Expanded words count less than the words in the question. A group mate
counts a quarter, and a one way link counts a half. Both weights were set
by test, not by guess. At a half, a group mate let the canary runbook
section that mentions CrashLoopBackOff in passing score high enough to
pass the relative floor in `answer.py` and show up as a second excerpt.
At a quarter, a one way link left the OOMKilled question scoring the
canary section first on exact words like "container".

The answer layer sits on top of the ranking. It refuses when the best
score is below 1.5, drops sections scoring under 45 percent of the best
score, and keeps trailing excerpts inside the runbook the best match came
from. Those three rules are separate from the ranking, so each can change
without touching the scorer.

## Consequences

Adding a term to the map is one line in the map plus a test that shows a
question asked in those words now answers from the right runbook. The map
is small enough to read in one place, and every entry has a reason a
reader can check against the runbooks.

The weights are tuned to this corpus. If the corpus grows a lot, or a new
runbook uses the same words for a different topic, the weights and the
answer thresholds need rechecking against the test cases before a release.
The synonym tests are the tripwire: they fail first when a new entry
steers a question to the wrong runbook.

A word with no entry in the map still matches only on its exact form. The
tool does not guess at words it has never seen, which is the same stance
as the refusal: better to say the runbooks do not cover a question than
to answer from a weak match.

## Alternatives considered

An off the shelf BM25 library such as rank-bm25. I passed on it: the
scorer is about 60 lines, it has no dependency, and writing it let me put
the heading weighting and the synonym weights inside the same code the
tests exercise. If the corpus grows to a size where my scorer is the slow
part, a library is the first thing to revisit.

Embeddings and vector search. I passed on it: it needs a model and a
vector store for a 33 section corpus, the scores are harder to explain
than term matches, and a near miss would look confident instead of
refusing. If questions start arriving in wording the synonym map cannot
keep up with, embeddings as a second scorer behind the same thresholds
is the option to try, not a replacement.

An LLM to rewrite the question or re-rank the sections. I passed on it
for the same reasons as embeddings, plus it would make every answer
depend on a model call. The retrieval stays deterministic: the same
question against the same runbooks gives the same answer.
