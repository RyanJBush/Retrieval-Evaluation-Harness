# Observatory support fixture, version 1

A Codex implementation agent authored eight fictional operations notes and
seven questions, then committed them at 890e076 before labeling. A separate
Codex reviewer in the parent task read only those texts and returned binary
judgments before either retriever ran. Both agents are automated; no human ratings.
A positive document must answer the question. All 56 pairs have explicit labels.

Queries q01–q02 use exact codes, q03–q05 paraphrase guidance, and q06–q07 have
no judged answer. For q06 the bus note gives departure and seating rules but no price.
Use the existing CLI defaults: k=1,3,5, one CPU thread, three warmups and twenty
timed searches per query per method. Quality averages exclude unanswered queries.
Report their coverage and actual rankings separately. Latency applies to this run.
