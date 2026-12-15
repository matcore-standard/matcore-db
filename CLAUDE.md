# CLAUDE.md: standing context for Claude Code sessions in matcore-db

Read this before any change. It summarizes rulings made in the MatCore repository and marks what is still open as
PROPOSED, NOT DECIDED. Where this file and a ruling differ, the ruling holds; tell the human.

## What this repository is
`matcore-db` stores MatCore metadata records and answers questions about them, for people and for agents (through an MCP
server). It is a Python package of its own, licensed Apache-2.0, and depends on the package `matcore`.

A MatCore record is a JSON file describing a computational materials science dataset. The standard, the validator and
the website live in https://github.com/matcore-standard/matcore, usually cloned beside this repository as `../matcore`.
That clone is for reading: a change `matcore-db` needs in `matcore` is proposed to the human, made there by its own
pull request, and released before this repository relies on it.

A record describes a dataset; the dataset's rows live elsewhere and never enter this database. A reader reaches them
through the record's `dataset-location`.

## The rulings, in reading order
All in `../matcore/docs/decisions/`:
1. `0090-matterstack-database-answers.md`, with its five amendments: what this package does. A later amendment replaces
   parts of an earlier item, so read it to the end before building anything.
2. `0089-tools-and-database.md`, items 7 to 11 and the fifth amendment: where the package sits, why not MongoDB or a
   graph database, and why it has its own repository.
3. `0084` (how ids are assigned is undecided) and `0087` (versions, corrections, access), for the rules they state
   about records.

New rulings on what the database does are added to 0090 in the MatCore repository. This repository records only its own
implementation choices, in this file.

## What is decided
**Engines.** SQLite for local repositories and PostgreSQL for larger deployments, behind one interface and passing the
same tests. SQLite comes first. A SQLite index on a server stays on the server's own disk.

**Store.** The record files are the source; the index is derived from them and can be rebuilt from them at any time.
- Files are read and written by URL through fsspec. Backends such as S3 are optional extras, and the core package needs
  nothing specific to one cloud provider.
- A record is written at `<root>/<id>/<dataset-version>/<revision>.json`; this package assigns `<revision>`, from 1.
- Each record is kept whole, `x-` members included.

**Ingest.**
- A record with a validation error is refused. Warnings and notes are stored with the record.
- Ingesting a record identical to a stored revision changes nothing, so a retried job does no harm.
- A different record under a stored `(id, dataset-version)` becomes the next revision only if its provenance has one
  more Metadata update or Admin update event than the stored record, and no more Version update events, and its
  `matcore › creation-date` is later. Otherwise it is refused.
- Every version and every revision is kept. The latest revision is served by default, and each answer says which
  revision it served.
- Over HTTP, ingest is an endpoint that requires `db:ingest`, called by `matcore-db ingest`. MCP has no write tool.

**Names.** A deployment configures name prefixes, e.g. `tag:example.org,2026:matcore/`. An `input › dataset` value made
of such a prefix followed by `<id>/<dataset-version>` names that record, at its latest revision. Any other value is an
address outside the index.

**Search.** A filter names any path into the stored record, with `*` for any entry of a list. It reaches `x-` members and
Properties added by later releases without a re-ingest.
- Operators: equal, not equal, less, greater, at most, at least, contains text, exists; combined by and, or, not.
- A group of conditions can be required to hold within one entry of a list.
- A limit with a unit is compared in SI units, by Annex U's factors. An entry whose unit is of another Kind, or an
  `x-gnu:` expression, is left out, and the answer says how many were.
- HTTP and MCP accept the same filters.

**MCP tools.** Nine, all read-only and each checking `db:read`: `search`, `get_record`, `get_computation`,
`list_versions`, `compare_versions`, `lineage`, `included_quantities`, `facets`, `validate`. Their arguments and answers
are in 0090's fifth amendment, item 1.

**Authentication.** Static tokens and OAuth are both permanent modes. Each yields the same caller record (identity,
mode, permissions), and every operation checks that record.
- Tokens are stored as hashes, each with an expiry, each revocable.
- OAuth validates tokens issued by an external server the deployment configures, through the MCP SDK's support.
- An invalid credential is refused, never tried in the other mode. A missing configuration never opens the server.
- Use within one process and stdio launched locally need no token. HTTP on the local machine does.
- One server serves one organization.

**The index of published records** never ingests a record whose `access › right` is `restricted` or which has a
`handling-restriction`. This rule is for that public index alone: an organization's own server holds its restricted
records, which may be all of them.

## Questions a first version must answer
They come from Matterstack, the first intended user, which expects tens of datasets and a few hundred versions a year:
1. Which datasets hold per-atom forces for systems containing Hf and O, and with which functional?
2. What was a given model trained on, followed back to the first calculation?
3. Which dataset version did a given training run use?
4. In which units and shapes are a dataset's quantities stored?
5. Which datasets were produced with a given code and version?
6. Which datasets give results at a given temperature?
7. What changed between two versions of a dataset?

Each becomes a test. The nine whole-record examples in `matcore` (`matcore examples`, `matcore example NAME`) serve as
the first test records; questions 2, 3 and 7 also need small records written for the tests.

## What `matcore` already provides
Reuse these; write no second copy.
- `matcore.validate(record)` returns findings (pointer, severity, rule, message), against the version the record names.
- `matcore.releases`: each release's schema files. `load(version, 'units')` gives Annex U, with each unit's Kind and SI
  factor as exact decimal text.
- `matcore.formula.Parser(formula).parse()` gives the terms of a chemical formula. `Unknown` is a valid formula with no
  terms. A structure described as a population has no formula; its elements are in `structure › population › element`.

Only `validate` and `Finding` are exported as the package's public interface today. Relying on the other two modules
means a test here for each use, or a pull request to `matcore` that makes them public.

## Open: PROPOSED, NOT DECIDED
Each needs the human's decision before the code that depends on it.
1. **The written form of a filter** (0090): the path syntax, and how a group is tied to one list entry. Settled in the
   first search pull request, with a worked filter for each of the seven questions that a search answers.
2. **The test for elements** (0090): an operator, or a path into the elements derived from formulas. "Contains text"
   cannot serve, since H matches the H in Hf.
3. **Ids in file paths.** `matcore › id` is a string with no pattern, so an id may hold a slash (a DOI does) or `..`,
   which could place a file outside its folder. Recommended: refuse an id that is not safe as one folder name, saying
   why. The alternative is to encode it.
4. **Rebuilding under a newer validator.** A stored record may gain an error when `matcore` gains a check.
   Recommended: a rebuild keeps the record and stores the new findings, since refusal applies to ingest only.
5. **The public index's rule as a setting.** Recommended: one configuration flag, so that both kinds of server run the
   same code.
6. **When 0.1.0 goes to PyPI.** Recommended: after pull request 4 below, when a person can use it locally.

## Proposed order of work (PROPOSED, NOT DECIDED)
1. Package and CI; the record store; ingest and rebuild with SQLite; `matcore-db ingest` and `matcore-db rebuild`.
   Needs open points 3 and 4.
2. Search, in Python and on the command line. Needs open points 1 and 2.
3. The other queries: get, versions, compare, lineage, included quantities, facets.
4. The MCP server over stdio, with the nine tools.
5. HTTP: the caller record and permission checks, static tokens, the ingest endpoint.
6. OAuth.
7. PostgreSQL, running the tests SQLite passes.

The index of published records waits for the decision on how ids are assigned (0084).

## Working rules
- Only the human decides. A suggestion, from this file or from a session, is not a decision until the human says so.
  Record each decision before implementing it.
- The human pushes, merges, tags and publishes. Commit only what the human has approved.
- Ask before downloading a file.
- uv owns the environment: dependencies in `pyproject.toml`, pinned in `uv.lock`, every command through `uv run`.
- Write the failing test first. Each rule under "What is decided" gets a test, the authorization checks in both modes.
- Changes to code go through a pull request. Its description lists the changes file by file, the judgment calls and
  the checks run.
- Before using the MCP SDK, fsspec or a SQLite feature, read its current documentation. Check the SQLite version that
  Python carries before relying on a recent feature such as JSONB, which needs 3.45.0.
- Files of other organizations, Matterstack's included, are read and never changed. This repository is public: no
  credentials, no restricted records, no names of reviewers.
- Keep this file current at every step: each decision as it is made, each open question as it is raised, and the state
  of the work, so that a session that ends without warning can be resumed.

## Status
- [done, 2026-12-15] Repository created, with its licence.
- [next] The human decides open points 3 and 4, and the order of work; then pull request 1.
