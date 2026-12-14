# The td2do ledger: one key per piece of work, across checkouts, runtimes and trackers

Status: **proposed, for Adam's approval.** Nothing here is built or deployed, and nothing here changes the relay. It is roadmap item 1.1 of the
Plaza's operating-company draft (`specs/roadmap-operating-company-draft.md`, phase 1, "the tracking spine"); item 1.2 builds the first slice
against section 9 of this spec. It is the "own design against the relay as built" that decision 5 of
[the td2do design](2026-10-29-td2do-design.md) asked for before an issue ledger is built.

Inputs:

- the Plaza office-hours handoff of 2026-11-26, `Handoff-td2DO.md`, taken as the agreed contract (section 1);
- the owner's ruling on the tracker of record, 2026-12-06: Plaza `D-044` (decision review `Q-04`), which adds two requirements: look up
  tickets already linked on other platforms before minting a key, and keep recorded state on the ledger item;
- the owner's addition of 2026-12-13, relayed through the Plaza captain: matching works **both ways** (de-duplication, and splitting a
  distinct defect out of a broad existing ticket instead of absorbing it); **every observation is traceable** to its disposition and the
  evidence for it; a mistaken match is reversible without erasing either finding; a retry of one submission is not a new finding;
- the code and specs at the revisions in section 2, re-read on 2026-12-13. The handoff's revisions were stale; the table says what moved.

## 1. The contract, as agreed

From the handoff. Every later section is held to these, and section 10 lists what is still the owner's to decide.

1. **No umbrella repo.** td2do is the shared tooling home; the Rust CLI stays at the root, and independently usable tools may live in
   subdirectories.
2. **Preserve an observation at once; a retry gets the same result.** Similar wording is a *candidate*, not identity. Adopting the wrong issue
   is as bad as filing twice.
3. **Only the platform mints the canonical, repo-scoped key.** GitHub may create an issue first, including during a relay outage; it is then
   reconciled and linked to a key, and from then on GitHub is the secondary record. Independent offline filings may need explicit
   reconciliation. **A GitHub number is not a lease.**
4. **One lease authority:** the relay's per-repo grants and fenced work claims. No other lease, and no exclusive ownership granted offline.
5. **Link the key** to WIP, checkpoints and attributable references (commits, notes, comments, external issue IDs), wherever the producer runs.
   Private transcripts are not centralised.
6. **Ownership:** the contract, new ledger logic and shared conformance tests live in td2do; review policy in pr-gate; scanner behaviour in
   the CLI; session and recovery state in the Plaza.
7. **Trackers:** only enrolled repos take part. GitHub Issues is required for each; Jira and Linear are optional and may already sync in
   either direction. Preserve Jira branch keys and existing integrations. **No second synchroniser.**

Not decided by the handoff, and not decided here: storage layout, packaging, and whether the transition rules are written in Rust
(section 10).

## 2. What exists today

Re-read at these revisions on 2026-12-13.

| Source | Revision | What it establishes for the ledger |
| --- | --- | --- |
| td2do | `main` `efc9737` (the handoff's revision; unchanged) | Phase 1 only: `list`, `check` (offline rules), `init`. No backend adapter, no filing. The parser already reads `relay:<…>` and `jira:<…>` REFs as *known prefix, no backend* (`src/todo.rs`), as design section 3 reserved them. Design section 5 files once by a **fingerprint** mark. |
| pr-gate relay | `main` `102d60d` (the handoff said `13b3085`; nothing under `pr-lifecycle-relay/src` changed between `ffdd91d`, 2026-10-31, and `102d60d`) | Four Durable Object classes behind Cloudflare Access: `LifecycleObject` per PR or branch (record, lease, and a **per-lifecycle filing ledger**: `fileClaim`/`fileDone`/`fileAdopt` keyed `lifecycleId:findingId:attempt`); `GrantStore` (one object; `read`/`operate` per principal and repo, admins only from `ADMINS`); `RepoIndex` per repo; `WorkBoard` per repo (**work claims**). No object mints a repo-wide id, stores code locations or searches. |
| pr-gate work claims | `src/work.ts`, design `2026-10-31-relay-work-claims-design.md` | A claim is named by a free-form `ref` matching `^[A-Za-z0-9][A-Za-z0-9_.:#/@-]{0,127}$`. Fenced lease: a checkout's own secret (≥32 characters, only its SHA-256 kept), a `token` that rises with each new holder, `LEASE_MS` 2 minutes. A live claim held by another is `423`. Checkpoints record branch, commit and notes path; `resume` returns them with recent steps. Claims untouched for 90 days are deleted; a board holds at most 2000. |
| pr-gate issue #29 Part B | open | The shared store and its filing ledger shipped (the design and code above). The Wave 4 `IssueLedger` (`ROADMAP.md`) waits on this design. |
| Plaza | `dev` `558f68f` (the handoff said `18826f9`) | `bridge/relay_claims.py` claims **a domain**, ref `plaza:<domain_id>`, on the same per-repo `WorkBoard`; it beats, checkpoints each Run (status, branch, commit) and releases as `paused`. `bridge/cloud_owner.py` drives a cloud run; a session, a run attempt and an issue key are three different things. SQLite stays the bridge's record of the session. |
| Deployed relay | read 2026-12-13 through the Cloudflare API with a short-lived read-only token (Workers Scripts Read), revoked afterwards | One Worker, `pr-lifecycle-relay-dev`, one deployment: version `3c8d640f`, uploaded by wrangler on 2026-11-13 11:55 UTC. Bindings: `GRANTS`, `LIFECYCLE`, `REPO_INDEX`, `WORK`, and the three Access/admin vars. Every literal error string in `main`'s `src/*.ts` (46) is in the deployed bundle, so it matches `main`'s relay source. No Worker named `pr-lifecycle-relay` exists: there is no production deploy. The grants in it were not read (that needs an Access credential, not an account token); the relay README says the gate's service token operates on pr-gate, td2do and the Plaza. |

Two consequences shape the design:

- **The relay already has everything the lease needs and nothing the key needs.** A work claim takes any ref, so a ledger key can be a claim
  ref with no relay change; but nothing mints a repo-wide key or remembers an observation beyond a PR's lifetime.
- **Two existing "file once" mechanisms are scoped too narrowly to be identity.** td2do's fingerprint mark is per text (two unrelated TODOs
  with the same words share it), and the lifecycle filing key is per PR. Each is kept, as a *submission marker* (section 4), not as a key.

## 3. Terms

| Term | Meaning |
| --- | --- |
| **Observation** | One producer saying "I saw this": a TODO the scanner found, a review finding, an issue someone opened by hand, an echo from another tracker. It is stored as given, with who sent it, and never rewritten. |
| **Submission marker** | A stable id the producer makes *before* it sends anything, and repeats on every retry of the same submission. It names one submission, not one defect. |
| **Key** | The canonical, repo-scoped id of one piece of work, minted only by the ledger. Never reused, never derived from a GitHub number. |
| **Reference** | An attributable link from a key to something outside the ledger: a GitHub issue, a Jira or Linear issue, a commit, a branch, a PR, a comment, a notes file, a TODO location, a work-claim checkpoint. |
| **Candidate** | A key whose observations look like a new one (same fingerprint, similar title). Shown to the producer; never acted on alone. |
| **Disposition** | What became of one observation: `pending`, `minted` (it made a key), `attached` (to an existing key), or `split` (moved out of a key to a new one). Each change is appended to the observation's history with its evidence (section 7.4); nothing is overwritten. |
| **Claim** | The relay's existing `WorkBoard` claim, with the key as its `ref`. The only answer to "who is working on it". |

## 4. Observation and the submission marker

### 4.1 The marker

- **Made before the first network call and kept until the submission settles.** The CLI writes a journal entry
  `.git/td2do/pending/<marker>.json` (temporary file, `fsync`, rename) holding the marker, the observation and each step's last known result.
  A crash at any point leaves a journal entry to resume from; nothing is sent that the journal does not name.
- **Namespaced by producer** so two producers can never collide:
  - td2do: `td2do:<uuid v4>`, random per submission;
  - pr-gate: `pr-gate:<lifecycleId>:<findingId>:<attempt>`, the lifecycle filing key it already persists before its first POST (#29 option A);
  - Plaza or any other producer: `<producer>:<its own stable id>`.
- **Fits a work-claim ref and a GitHub comment**: at most 128 characters from the claim-ref alphabet.
- **Written on GitHub** as `<!-- td2do-sub: <marker> -->` in the body of any issue filed for the submission, beside
  `<!-- td2do-key: <key> -->` once a key is known.

The **fingerprint** of design section 4 stays, for candidate matching only (section 7). For a repo on the ledger, step 2 of design section 5
searches for the marker, not the fingerprint, so two unrelated TODOs with the same words never adopt each other's issue. Whether
GitHub-only repos change the same way is Q6.

### 4.2 The observation

```
{ marker, kind: "todo" | "finding" | "manual" | "echo",
  title, body?,                      // body kept bounded; never a transcript
  fingerprint?,                      // design section 4, for candidates
  locator?: { path, line, commit } | { pr, findingId } | ...,
  refs: [{ rel: "same" | "related", reference }]
                                     // "same": this observation IS tracked there (gh#12, a Jira key on its branch)
                                     // "related": it only mentions or touches it (a broad epic, a parent ticket)
}
```

The relay adds `principal` (from the Access JWT), `runtime` (as the producer states it, as for claims) and `at`.

### 4.3 Idempotent retry

| A second request with... | Answer |
| --- | --- |
| the same marker and the same observation | the same `observationId` and the observation's **current** disposition (its key, if any, and how it got there). A retry is the same finding: it never adds an observation, a key or a log entry. If the disposition changed since (section 7.4), the answer says so rather than replaying the first reply. |
| the same marker and a **different** observation | `409`: a marker names one submission. The producer made a bug; it never silently overwrites. |
| the same marker from another principal | `409`. Markers are not secret, but they are not shared either. |

`mint` and `attach` are idempotent in the same way: the same marker minting again gets the same key, and a marker already attached
answers with its key, whichever op is retried. A lost reply on any op is therefore recovered by sending it again with the journal's marker.

**The journal keeps the observation exactly as first sent**, and a replay sends those bytes, never an edited copy. Anything the producer
learns afterwards (above all the GitHub issue it filed while the ledger was silent) goes through `addRef { marker, reference, rel }`, which
appends a reference to the observation, is idempotent per `(marker, reference)`, and is allowed whatever the observation's disposition.
Look-up before minting (section 5) reads the observation's original references and the added ones alike. So a client cannot tell, and
need not, whether an `observe` whose reply it lost was recorded: it replays it, then adds what it learned.

## 5. The canonical key

- **Minted only by the ledger**, inside one atomic step of the per-repo object that also records the marker, so two retries of one marker
  can never produce two keys. Keys are a per-repo sequence: `relay:<n>`, `n` starting at 1, never reused, never reissued after a merge or a
  deletion. Across repos the full form is `relay:<owner>/<repo>:<n>`. The spelling is Q4; `relay:` is recommended because design section 3
  reserved it and the parser already reads it.
- **A key fits the `WorkBoard` ref pattern**, and does not collide with refs the board already holds: `gh#…`, `td2do:…`, `plaza:…`.
- **Look-up before minting (`D-044`).** `mint` first checks every `rel: "same"` reference in the observation against the ledger's reference
  index. If any of them already belongs to a key, `mint` attaches instead and says so (`{ key, minted: false, via: <reference> }`). If
  references point at **two different keys**, it mints nothing and answers `409` with both: that is a merge (section 6.3), which is never
  implicit. A `rel: "related"` reference never drives look-up: an observation that merely cites a broad ticket is not absorbed into it
  (section 7.3); its key gets the citation as a reference instead.
- **A key is not a lease.** Minting or holding a key grants nothing. Neither does a GitHub number: a checkout that filed `gh#12` has no claim
  on `gh#12` or on its key.

## 6. GitHub first, and the outage path

GitHub Issues is required in every enrolled repo, and an issue can exist before its key: filed by a client during an outage, opened by a
person in the web UI, or filed by a client in a repo not yet on the ledger.

### 6.1 Filing when the ledger answers

1. Journal the marker and observation (section 4.1).
2. `observe`. If the answer has a key (an existing reference matched, or the marker was already attached or minted), take it and go to
   step 4.
3. With no key and no candidates, `mint`. With candidates, the producer decides: `attach` to one, or `mint`. The CLI asks a person; an
   agent follows its rule (design section 9); pr-gate's lifecycle mints, because a finding already has its own identity (Q12). Either way
   the observation now has a key.
4. **File only what the key lacks.** If the key already has a primary GitHub issue (section 7.5), file nothing: an attached observation
   reuses that issue, and the TODO's REF names it. An issue the observation itself names stays its reference and is never linked as a
   second primary issue. Otherwise (a newly minted key, or a key a correction left without one) file the GitHub issue, carrying both
   marks, *unless* the observation already names one.
5. Only when step 4 filed an issue or took the one the observation names: `link { key, reference: gh#N, rel: "same", marker, expect }`,
   the issue's identity reference, as the key's primary GitHub record.

Each step is journalled before the next. A crash between 4 and 5 is recovered by the exact-marker search of design section 5 step 2 (which
lists recent labelled issues as well, to cover search-index lag), so the retry links the issue it finds instead of filing again.

### 6.2 Filing when the ledger does not answer

1. Journal as before, with `ledger: "unconfirmed"`.
2. Exact-marker search on GitHub; if nothing, file the issue with the `td2do-sub` mark (no key mark yet). Write `gh#N` into the TODO as today.
3. **Grant nothing.** No claim is taken: claims live only in the relay, which is down. The work may proceed (as in section 8 of pr-gate's
   shared-store design, the round never stalls on the network), but it proceeds unclaimed and the journal says so.
4. **On reconnect**, `td2do sync` (or the next ledger call) replays every pending journal entry in order: the original `observe`
   unchanged (which returns its `rev`), then `addRef { marker, gh#N, rel: "same" }`, then `mint { marker, expect }`, which mints or attaches by look-up; then it adds the `td2do-key`
   mark to the issue body. From then on GitHub is the secondary record.

### 6.3 Independent offline filings

Two clients, each offline, each filing the same defect, make two markers and two GitHub issues. On reconnect they become **two keys**,
because nothing proves they are one. The ledger:

- returns each as a candidate of the other (same fingerprint or close title), so `td2do sync` and `td2do check --online` list them;
- never merges them on its own. `merge { from, into, reason }` is an explicit op by a principal with `operate` on the repo: `from` becomes
  `merged → into`, keeps every reference (its identity references now resolve to `into`), and still resolves (to `into`). Each of its
  observations moves to `into` and gains a history entry `{ disposition: "merged", key: into, from, via: "merge" }`, which raises its `rev`.
  A merge is not undone silently; `unmerge` is admin.
- **never merges a key someone else is working on.** The work board knows nothing of merges (section 8.2), so a merge drains the source
  key's claim first:
  1. the merging client claims `from` on the work board. A live claim held by anyone else answers `423`, and the merge waits until that
     holder releases or its lease lapses; two holders can therefore never be renewing `from` and `into` as one piece of work;
  2. `merge` carries the client's claim `token` and secret for `from`. The ledger object, inside the relay Worker, reads `from`'s claim from
     the board and refuses (`409`) unless it is live and held by the caller's principal with that token;
  3. the client then releases `from`'s claim as `abandoned` with the text `merged into <into>`, adds its last checkpoint to `into` as a
     `claim-checkpoint` reference, and claims `into` if it means to go on working.
  After a merge, every td2do client resolves a key through the ledger before claiming it and claims only the surviving key (Q11). A client
  that skips that step could still claim the merged alias on the unchanged board; Q11's option (b) is what would close that gap in the relay.
- never closes a GitHub issue (design section 5's stance). The duplicate issue gets one comment naming the surviving key and issue.

### 6.4 Issues opened by hand

An issue with no mark is observed by whoever meets it: `td2do sync` lists open issues with the configured label that no key references
and observes each with `kind: "manual"`, its own random marker as for any submission, and the issue as a `rel: "same"` reference. Two
checkouts syncing at once, under different principals, make **two observations and one key**: the first `mint` makes the key and takes the
issue as its identity reference, and the second `mint`'s look-up finds it there and attaches, in the object's single-threaded step. If the
first client stops between `observe` and `mint`, the second still completes the import, and the first's later `mint` attaches too. A TODO already pointing at `gh#N` resolves to that key by reference look-up.

## 7. References, candidates and identity

### 7.1 References

`{ kind, value, rel, principal, runtime, at, marker?, note? }`, with `kind` one of `github-issue`, `jira`, `linear`, `commit`, `branch`, `pr`,
`comment`, `notes`, `todo`, `claim-checkpoint`, `external`. `value` is normalised (`gh:owner/repo#12`, `jira:PLZG-400`, a full commit SHA,
a comment URL). Adding a reference that the key already holds is a no-op answering 200. A reference is never deleted, only `retracted` with a
reason, so a wrong link can be undone without losing that it was made.

`rel` is `same` (an **identity** reference: this key is tracked there) or `related` (a citation). One identity reference value belongs to at
most one key: a second key cannot take `gh:owner/repo#12` as `same` (`409`), though any number may cite it as `related`. This is what makes
look-up before minting (section 5) and echo handling deterministic. A `split` moves an identity reference only with the observation that
brought it; the key left behind may keep it as `related`.

Anything may be referenced from any runtime: a Cloudflare container, the Hetzner VPS, a laptop. A reference is a pointer and an attribution,
never the content: a notes path and commit, not the notes; a comment URL, not the transcript.

### 7.2 Echoes from other trackers

Jira and Linear may already be syncing GitHub issues in either direction. The ledger **never syncs**: it neither creates nor edits Jira or
Linear issues, and never copies fields between trackers. It only records what producers report:

- An echo (a Jira issue made from `gh#12` by the Jira integration, say) is an observation with `kind: "echo"` whose
  `rel: "same"` references are `jira:PLZG-400` and `gh:owner/repo#12`. Look-up finds `gh#12` on a key, so the result is **one more reference on that key**, never a new key.
- A Jira key in a branch name stays where it is; the ledger adds it as a reference when a producer reports the branch.
- Who reads Jira and Linear to find those echoes is Q10.

### 7.3 Candidates versus identity

Two observations are **the same work** only by one of:

1. the same marker (a retry);
2. an identity (`rel: "same"`) reference they share (exact, normalised value);
3. an explicit `attach` or `merge` by a principal, recorded with its author.

A reference the observation marks `related` is never one of these. Everything else is a candidate: the same fingerprint, a close title,
the same file. `observe` returns candidates ranked (shared words, as `td2do find` does), each with its key, title, state and why it matched. **No code path attaches on a candidate.** A false merge costs as much as
a duplicate (contract item 2); the conformance tests (section 9) include an unrelated finding with a near-identical title, and require that
it is not adopted.

**Matching works both ways.** De-duplication folds a second observation of one defect into its key. The inverse matters as much: a broad
ticket ("rate limiting is flaky") can quietly absorb distinct defects that each need their own fix, owner and claim. So:

- an observation is attached to a key only for one of the three reasons above, never because it cites that key's ticket as context;
- `split { key, observations, reason }` (`operate`) moves one or more observations out of a key into a **new** key, minted in the same step.
  The source key keeps a `split → <new key>` entry naming them; each moved observation's history gains a `split` disposition. Identity
  references move as section 7.1 says; nothing else on the source key changes;
- `split` is how a mistaken `attach` is undone, and how a defect found inside a broad ticket is split out later. It never deletes the
  source key, its other observations, or its GitHub issue.

### 7.4 Every observation traceable, every match reversible

Each observation carries an append-only **disposition history**:

```
{ at, principal, runtime,
  disposition: "pending" | "minted" | "attached" | "split" | "detached" | "merged" | "unmerged",
  key?, from?,                                  // from: the key it left, for split, detached, merged and unmerged
  via: "marker" | "reference" | "attach" | "merge" | "unmerge" | "split" | "detach" | "mint",
  evidence: { reference?, candidates?, note? }, // what the decision rested on: the matching reference, the candidates shown
  reason? }
```

- `byMarker` and `get` return it whole, so any observation can be followed from its marker to its current key and the evidence for each step,
  and any key lists every observation that ever pointed at it, including the ones that left.
- **Reversal never erases.** `split` (above), `detach { marker, reason }` (back to `pending`, to be re-dispositioned), and admin `unmerge` each
  append; observations are never deleted by them, and neither finding loses its title, body, locator, references or history. Only admin
  `deleteObservation` removes anything, for data that should never have been sent, and it leaves a tombstone naming who and why.
- **A retry is not a finding.** The same marker is the same observation (section 4.3): it neither adds a history entry nor counts as a second
  sighting. A *new* sighting of the same defect by another producer is a new observation with its own marker, attached by one of the three
  reasons of section 7.3.

### 7.5 After a correction: stale writers and the owed filing

A correction (`attach`, `split`, `detach`, `merge`, `unmerge`) can overtake a writer that read the old binding: a checkout that saw
`M5` on `relay:1` and is about to link its issue there, or a gate that holds a historical `fileDone` naming `relay:1`. So:

- **Every observation has a binding revision**, `rev`: the number of entries in its disposition history. `observe`, `byMarker` and `get`
  return `{ key, rev }` for each observation; a pending observation has `key: null`. `merge` and `unmerge` append one entry
  to each observation they move, so they raise its `rev` too.
- **Every op that changes a binding, or writes on the strength of one, carries `expect: { key, rev }`**: `mint`, `attach`, `detach`, `split`
  (one `expect` per moved observation), and `link` and `note` whenever they name a marker. For a pending observation `expect` is
  `{ key: null, rev }`. `merge` needs none per observation: it is guarded by the claim on `from` (section 6.3), and the entries it
  appends make any writer still holding `from`'s binding fail its own check.
- **Idempotency is checked before the revision.** A same-marker `mint` or `attach` whose effect is already recorded (this marker minted
  a key, or is already attached to that key) answers 200 with the current binding, whatever `expect` says, so a retry after a lost reply
  never gets `409 stale` against its own write. The journal stores each op with the `expect` it first sent and replays it unchanged.
  `addRef` takes no `expect`: it writes to the observation, not to a key, and its references travel with the observation through any
  correction. The ledger compares it with the
  observation's current binding in the same step as the write. On a mismatch it answers **`409 stale`** with the current disposition and
  writes nothing. A delayed mutation is therefore rejected by revision, not by time, and the writer learns where the finding went.
- **Replay needs no `expect`**: a replayed `observe` writes nothing (section 4.3), so it can only report the current binding.
- **The filing a correction leaves owed is a continuation, not a new finding.** After `split`, `relay:3` holds `M5` and no GitHub issue.
  Whoever files it (Q14) runs section 6.1 steps 4 and 5 for the **same marker**, `M5`, under `expect: { key: relay:3, rev }`: the issue
  carries `td2do-sub: M5` and `td2do-key: relay:3`, a lost reply is recovered by the exact search for both marks, and no observation is
  added. A key holds at most one primary GitHub issue: a second `link` of a `same` GitHub issue to a key that has one answers `409` with the
  first, and the extra issue is reported, never closed by the tool.
- **A producer's own records are history.** pr-gate's `fileDone` is terminal and stays what it was (`lifecycle.ts`, `fileDone` and
  `fileAdopt`). The current binding of a finding is the ledger's `byMarker` answer. Before any write that names a key (a PR record, a comment,
  a `link`), a producer reads it and sends its `rev` as `expect`.

## 8. Claims, grants and recorded state

### 8.1 The relay's grants are the only access control

Every ledger op goes through the relay's Worker: an Access JWT, then the caller's preset for the repo from `GrantStore`. `read` reads
(`get`, `byRef`, `byMarker`, `search`, `list`); `operate` writes (`observe`, `addRef`, `mint`, `attach`, `link`, `retract`, `note`, `setState`,
`setTitle`, `merge`, `split`, `detach`); admin (`ADMINS`) only `unmerge` and `deleteObservation`. There is no ledger-specific grant, token or allow-list. Enrolling a repo
is granting principals on it (Q7).

### 8.2 The work claim is the only lease

- **The claim's ref is the key.** `td2do claim relay:7` is a `WorkBoard` `claim { ref: "relay:7", holder, runtime, secret }`, unchanged.
  Fencing, takeover after a lapsed lease, `resume` from the last checkpoint, and release are the board's, as built.
- **The ledger stores no holder.** "Who is working on it" is read from the board at read time; `get` on a key returns the claim summary
  beside the entry when the caller may read both.
- **Offline, nobody holds anything.** A client in fallback may work, but reports itself unclaimed, and on reconnect must `claim` like
  anyone else; a `423` then means another session holds it, and the offline work is handed over as a branch and notes, not merged in.
- **Checkpoints become references.** A claim checkpoint's commit, branch and notes path are added to the key as `claim-checkpoint`
  references by the client that made them, so a reader of the key sees where to resume after the board's 90-day retention has deleted
  the claim.
- **A Plaza domain claim is not a key.** `plaza:<domain_id>` stays the bridge's domain claim. A Run that works on a key adds a reference
  (the branch and commit it pushed), and may claim the key too; the bridge's session and run attempt stay in its SQLite.

### 8.3 Recorded state on the item (`D-044`)

| Field | Kept |
| --- | --- |
| `state` | `open`, `closed`, `merged` (with `into`); changed by `setState` or `merge`, each logged with its principal |
| `title` | from the minting observation; `setTitle` is logged |
| `notes` | short attributed entries (≤ 2 KB each, capped count), for status, decisions and summaries; never transcripts |
| `observations`, `references` | every one, as in sections 4 and 7 |
| `log` | every write: `{ op, principal, runtime, at }` |

The ledger does not mirror GitHub's open/closed state automatically: a producer that sees an issue closed reports it (`setState`), and
`td2do check --online` lists keys whose state disagrees with their GitHub issue. Closing a GitHub issue stays a person's or an agent's act
(design decision 4).

### 8.4 Ops

Proposed for item 1.2. All are `POST` with `{ op, ... }` on one repo-scoped route behind the relay's Worker; the route is Q1.

| Op | Needs | Does |
| --- | --- | --- |
| `observe { marker, observation }` | operate | Records the observation once (section 4.3). Answers `{ observationId, key, rev, candidates }`, `key` null while pending; `key` only when the marker or a reference already resolves. |
| `mint { marker, expect }` | operate | Look-up first (section 5); else a new key. Idempotent per marker. |
| `attach { marker, key, expect }` | operate | Attaches an observation to an existing key; logged as an identity decision. |
| `link { key, reference, marker?, expect? }` / `retract { key, reference, reason }` | operate | Section 7.1; `expect` is required with `marker` (section 7.5). |
| `note { key, text }`, `setState { key, state }`, `setTitle` | operate | Section 8.3. |
| `merge { from, into, reason, token, secret }` | operate | Section 6.3: only by the live holder of `from`'s claim. |
| `addRef { marker, reference, rel }` | operate | Section 4.3: a reference learned after the observation was sent. |
| `split { key, observations, reason, expect }` | operate | Section 7.3: the observations leave `key` for a new key, minted in the same step. |
| `detach { marker, reason, expect }` | operate | Section 7.4: back to `pending`, history kept. |
| `unmerge`, `deleteObservation` | admin | Repairs, logged. |
| `get { key }`, `byRef { reference }`, `byMarker { marker }` | read | One entry (merged keys resolve to their target, and say so). |
| `search { words }`, `list { state? }` | read | For `td2do find` and `list --online`. |

## 9. First acceptance case, as a two-client test

The handoff's first acceptance case, written as one automated test for item 1.2. It runs offline: the relay under Miniflare as
`dev/serve.ts` does (with its stand-in for Access), a fake GitHub server (design section 12), and two clients with separate checkouts,
separate journals and separate principals. Faults are injected by the harness, not by timing.

**Setup.** Repo `acme/widgets`. Principals `client-a` and `client-b`, each granted `operate` on it; an admin. Fake GitHub empty. Ledger empty.
Checkout A has `src/net.rs` with an untracked `// TODO: retry on 429` at line 10. Checkout B is a separate clone of the same commit, with no
journal.

| Step | Action | Must hold afterwards |
| --- | --- | --- |
| 1. Outage, lost replies | A runs `td2do track src/net.rs:10` and journals marker `M1`. The relay **records A's `observe` and the reply is lost**; from then on it answers 503. A falls back: it finds no marked issue and files one; the fake GitHub **creates issue #1 and drops the response** (connection reset). | GitHub holds exactly one issue (#1), carrying `td2do-sub: M1`. A's journal holds `M1` with `ledger: unconfirmed` and no issue number. The ledger holds observation `M1`, `pending`, with no references and no key. No claim exists. |
| 2. Retry while still down | A runs the same command again. | The exact-marker search finds #1 (through the recent-issues listing, as search is stale in the fake). **Still one issue.** The TODO reads `TODO(gh#1): retry on 429`. A holds no claim. |
| 3. Reconnect | The relay comes back. A runs `td2do sync`: it replays `observe` for `M1` unchanged, then `addRef { M1, gh:acme/widgets#1, same }`, then `mint { M1, expect: { null, 1 } }`. The harness drops the ledger's reply to `mint` once, and A's sync retries it unchanged. | `observe` answers the observation recorded in step 1, not `409`; the retried `mint` answers `relay:1`, not `409 stale`. Exactly **one key**, `relay:1`, with references `gh:acme/widgets#1` and the TODO location, and one observation (`M1`, principal `client-a`). Issue #1's body now carries `td2do-key: relay:1`. A second `td2do sync` changes nothing: same key, no new reference, no new log entry, still one issue. |
| 4. Second checkout | B, with no journal, runs `td2do show gh#1` and `td2do find retry 429`. | Both resolve to `relay:1`, showing its observation, its references (issue, TODO location, commit) and that it is unclaimed. B learned this only from the ledger and GitHub, not from A. |
| 5. Two claims at once | A and B each send `claim { ref: "relay:1" }` to the work board at the same instant, with their own secrets. | Exactly one answers 200 with `token: 1`; the other answers **423** naming that holder. `get relay:1` shows one current holder. |
| 6. External echo | A third producer (the harness, as `client-b`) observes `kind: "echo"`, marker `M3`, `refs` `jira:PLZG-900` and `gh:acme/widgets#1`, both `rel: "same"`, as a Jira–GitHub integration would produce. | Still one key: `relay:1` gains the reference `jira:PLZG-900`. No new key, no new GitHub issue, no Jira write by the ledger. |
| 7. Similar title, unrelated | B's review produces a finding "Retry on 429 in the uploader" at `src/upload.rs:40`, marker `M4`, no references. B observes it, then mints. | `observe` lists `relay:1` as a candidate (close title), and **does not attach**. `mint` makes `relay:2`. `relay:1`'s observations and references are unchanged; issue #1 is not retitled, edited or commented on. B files issue #2 for `relay:2`. |
| 8. A distinct defect under the broad ticket | A observes "the 429 retry also swallows 503s" at `src/net.rs:31`, marker `M5`, with `refs: [{ rel: "related", gh:acme/widgets#1 }]`: it cites issue #1 as context. | `observe` lists `relay:1` as a candidate and **does not attach**: a `related` reference is not identity. `M5` is `pending`. |
| 9. A mistaken match, reversed | A person (as `client-a`) wrongly runs `attach { marker: M5, key: relay:1 }`. Then `client-b` runs `split { key: relay:1, observations: [M5], reason: "distinct defect" }`. | After `attach`: `relay:1` lists `M1` and `M5`. After `split`: a new key `relay:3` holds `M5`; `relay:1` holds `M1` and `M3`, still lists `M5` as `split → relay:3`, and keeps all its references; issue #1 is untouched. `byMarker M5` returns its full history: `pending` (with the candidates shown), `attached` to `relay:1` (via `attach`, `client-a`), `split` to `relay:3` (`client-b`, the reason). Neither `M1` nor `M5` lost any field. |
| 10. A retry is not a new finding | A resends its original `observe` for `M5` (a lost reply from step 8, replayed). | The same `observationId`; the answer gives the current disposition, `relay:3`, and says it changed since the first reply. No new observation, key, history entry or GitHub issue. |
| 11. A stale writer, then the owed filing | A, still holding the binding it saw after the `attach` in step 9 and before the `split` (`relay:1`, rev 2), sends `link { key: relay:1, reference: gh:acme/widgets#9, marker: M5, expect: { relay:1, 2 } }`. Then A reads `byMarker M5`, files issue #3 for `relay:3` with both marks, and links it with `expect: { relay:3, 3 }`; the fake GitHub drops that reply once and A retries. | The stale `link` answers **`409 stale`** with `relay:3`, rev 3, and writes nothing: `relay:1` is unchanged. Exactly one new issue, #3, carries `td2do-sub: M5` and `td2do-key: relay:3`; the retry finds it by its marks. `relay:3` has `gh:acme/widgets#3` as its one primary issue. `M5` still has one observation and no new history entry. |

The test also asserts, across the whole run: GitHub ends with exactly three issues, one primary issue per key; the ledger with exactly three keys and four observations (`M1`, `M3`, `M4`, `M5`; none from retries); every
observation's history ends at its current key; every write in the
ledger's log names a principal that holds `operate` on the repo; no ledger op ever returned a holder that the work board did not hold.

Two further conformance cases run beside it, each from an empty ledger:

- **Two principals import one hand-opened issue.** Issue #7 exists on GitHub with no mark. `client-a` and `client-b` each run `td2do sync`
  at once; then, in a second run, `client-a` is stopped between `observe` and `mint` and `client-b` syncs alone. Each run ends with exactly
  one key holding `gh:acme/widgets#7` as its identity reference, one observation per principal that synced, no `409`, and a later `mint`
  from the stopped client attaching to that key.
- **Merging a key someone is working on.** `relay:1` and `relay:2` are duplicates; `client-b` holds a live claim on `relay:2`. `client-a`'s
  claim of `relay:2` answers `423`, and a `merge` without a live claim on `relay:2` answers `409`. After `client-b` releases, `client-a`
  claims `relay:2`, merges it into `relay:1` with that token, and releases it as `abandoned`. Afterwards `get relay:2` resolves to
  `relay:1`, the board shows no live claim on `relay:2`, and `td2do claim relay:2` claims `relay:1`.

Item 1.2 is done when this test and these two cases pass in td2do's CI, against the conformance suite td2do owns (section 11) rather than one implementation's internals.

## 10. Questions for the owner

Each has a recommendation; none is decided here.

| # | Question | Options | Recommendation |
| --- | --- | --- | --- |
| Q1 | **Storage layout.** Where do keys, observations and references live? | (a) A new Durable Object class, one per repo, in the relay Worker, at `POST /v1/<owner>/<repo>/ledger`, behind the same Access and `GrantStore` lookup. (b) New keys inside the existing `WorkBoard` object. (c) A separate Worker reaching the relay's grants by a service binding. (d) D1. | **(a).** One object per repo gives the atomic mint and the unique reference index in one storage step, as `WorkBoard` does for claims, and the grants stay the relay's own. (b) ties keys to the board's 90-day retention and 2000-claim cap. (c) adds a second auth surface. (d) gives up the single-threaded step that makes mint-by-marker exact. It is a relay change, so it lands in pr-gate under R108's deploy confirmation, not here. |
| Q2 | **Packaging.** How does ledger logic written in td2do reach the relay? | (a) A `ledger/` subdirectory in td2do, a small TypeScript package the relay vendors at a pinned commit (as the Plaza vendors `relay_work.py`). (b) A git submodule in pr-gate. (c) An npm package. (d) Written in pr-gate, tested against td2do's conformance suite. | **(a)**, with the conformance suite also vendored and run in pr-gate's CI, so drift fails a build. It keeps "logic in td2do" true without a registry or submodule. |
| Q3 | **Transition rules in Rust?** | (a) TypeScript in the Durable Object, with the rules also stated as language-neutral JSON vectors the Rust CLI's tests replay. (b) Rust compiled to WebAssembly and loaded by the object. (c) Rust in the CLI only, with the object trusting clients. | **(a) for 1.2.** The invariants are held by the object's atomic step, uniqueness and fencing, not by the language (handoff). (b) is possible later if a second enforcing runtime appears; (c) breaks the invariants. |
| Q4 | **Key spelling.** | `relay:<n>` / `relay:<owner>/<repo>:<n>`; a new prefix such as `ld:<n>`. | **`relay:<n>`**: design section 3 reserved it, and the parser already reads it. |
| Q5 | **Who creates the GitHub issue.** | (a) The client, with its own `gh` token, as today. (b) The ledger, through a GitHub App. | **(a) for 1.2.** The ledger holds no GitHub write credential and section 6.2 must work without it anyway. (b) is worth it when a producer has no GitHub token, which the handoff's "without broad tracker credentials" may come to need. |
| Q6 | **Repos not on the ledger.** Should td2do's GitHub-only filing also mark by submission marker instead of fingerprint? | Yes / no. | **Yes.** The fingerprint mark adopts an unrelated TODO with the same words, the defect #29 found in pr-gate. The fingerprint stays for `check`'s duplicate warning and for candidates. |
| Q7 | **Enrolment.** | (a) Grants plus the `sharedStore` entry in `.github/pr-gate.json` (design section 10). (b) A `[ledger]` table in `.td2do.toml`. | **(a)**, one setting for both tools, as section 10 of the design already said. |
| Q8 | **Retention.** | Forever; or 90 days after `closed`. | **Forever** for keys and references (they are small, and a key must never be reissued); bounded note text and a capped log per key. |
| Q9 | **Who may merge two keys.** | `operate`; admin only. | **`operate`**, logged and reversible by admin `unmerge`; admin-only would put every duplicate on Adam. |
| Q10 | **Who looks for echoes in Jira and Linear** before minting (`D-044`). | (a) Producers report what they see (branch keys, integration links on the GitHub issue); the ledger only matches. (b) The ledger queries Jira and Linear itself. | **(a).** (b) gives the relay tracker credentials and drifts toward a second synchroniser. |
| Q11 | **Must a work claim's ref be a live, unmerged key?** | (a) No `WorkBoard` change: clients resolve a key before claiming it, and `merge` drains the source claim (section 6.3). (b) The board asks the ledger before a claim, and refuses a merged alias. | **(a) for 1.2**, because it leaves the board as built. The cost: a client that skips resolution could claim a merged alias. Take (b) if a producer outside td2do's clients claims keys. |
| Q12 | **pr-gate's per-lifecycle filing ledger** once item 1.3 files through the ledger. | Keep it as the marker source; retire it. | **Keep it.** Its key is the finding's marker, and `fileDone`'s result gains the ledger key. Policy stays in pr-gate. |
| Q13 | **Which relay hosts it first.** | The development deploy `pr-lifecycle-relay-dev`; a new production deploy. | **The development deploy**, after Adam confirms (R108); the deployed revision is recorded beside it, since today's deploy is a one-version upload from 2026-11-13. |
| Q14 | **Who owes the filing a correction leaves** (section 7.5), such as the GitHub issue for a key made by `split`. | (a) The principal that made the correction files it in the same session. (b) The marker's producer, on its next sync. (c) Anyone with `operate`, from `list { needs: "github" }`, with the one-primary-issue rule settling races. | **(a), with (c) as the sweep.** The corrector has just read both findings and knows why they differ; (b) can wait forever on a producer that has gone; (c) alone makes every sync a filer. For pr-gate, whether the continuation advances its own filing `attempt` is pr-gate's choice (item 1.3); the ledger marker stays the first one either way. |
| Q15 | **Does `addRef` enforce section 7.1?** `addRef` is unguarded (section 7.5) and its references travel with the observation, so adding `rel: "same"` `gh:owner/repo#12` to an observation attached to `relay:2`, while `relay:1` holds it, gives two keys one identity reference, and every later look-up of it answers a merge `409`. | (a) Yes: in the same step as the write, a `same` reference already held by another key answers `409` naming that key, as `link` does, and nothing is written. (b) No: record it, and let look-up report the conflict later. | **(a).** Identity uniqueness is what makes look-up and echo handling deterministic; (b) lets one write poison every later mint that cites the reference. A pending observation stays unchecked until `mint`, whose look-up already handles two keys. |
| Q16 | **Where does the journal live in a linked worktree?** `.git` is a file there, so section 4.1's `.git/td2do/pending/` must mean one of two git dirs. | (a) Each worktree's own git dir (`git rev-parse --git-dir`). (b) The shared common git dir (`git rev-parse --git-common-dir`). | **(b)**, so `td2do sync` in any worktree replays a submission whose worktree is gone. It needs two things: a per-marker lock file, so two worktrees never replay one entry at once (the exact-marker search alone cannot stop two concurrent GitHub filings); and the entry records its worktree path, so a replay elsewhere finishes the ledger and GitHub steps but rewrites the TODO only in that worktree. |
| Q17 | **How is the `relay:` claim-ref namespace reserved?** `WorkBoard` takes any ref matching `REF` (`work.ts`), so a client can claim `relay:1` before the ledger mints it, and that claim is then indistinguishable from the lease on the new key. Section 5's "does not collide" holds for today's refs; nothing enforces it. | (a) The relay reserves it: `claim` on a `relay:` ref asks the ledger object and refuses one that is not a live, unmerged key. This is Q11 (b), extended to unminted keys. (b) No relay change: td2do clients claim only keys the ledger has resolved (Q11 (a)), and a squatted claim is reported as such. | **(a)**, which reverses Q11's recommendation for 1.2. Section 9 gains a case either way: a claim on `relay:1` taken before any mint, which the minted key must not inherit (refused under (a); reported, not trusted, under (b)). It is a relay change, so it lands in pr-gate under R108. |

## 11. Who owns what

| Repo | Owns |
| --- | --- |
| **td2do** | This contract; the ledger's transition rules (Q2, Q3); the language-neutral conformance suite and the two-client test of section 9; the Rust CLI: scanner, journal, `track`/`add`/`sync`/`show`/`find`/`claim`, the GitHub adapter. |
| **pr-gate** (`codex-pr-review-gate-cc`) | The relay Worker and its deploys: Access, `GrantStore`, `WorkBoard` (unchanged), and hosting the ledger object (Q1). Review policy, and when a lifecycle files a finding (item 1.3). |
| **The CLI** (td2do's root crate) | How TODOs are found, how a TODO's REF is written, and when a person or agent is asked to choose between candidates. |
| **Plaza** | Session and recovery state (SQLite), domain claims `plaza:<domain>`, and adding references from its Runs. It mints nothing and stores no key state. |

**Workstreams.** Item 1.2, the first ledger slice in td2do (the transition rules, the conformance suite and the test of section 9), belongs
to the Plaza captain's crew that wrote this spec (ADA-50). The consumer that carries pr-gate's findings to the board, and the crew
automation around it, belong to a separate workstream (ARTA-32, ADA-51); it uses the ops of section 8.4 and owns none of the ledger's rules.

## 12. Not in this spec

- Any code, relay change, deploy or migration of a service.
- Whether, and where, to extract the Plaza's cloud runner.
- Amending Plaza `D-026`, `D-031` or `D-032`: `D-044` says those change in their own Plaza change once the first acceptance case passes.
- Search beyond shared words, and any UI.
