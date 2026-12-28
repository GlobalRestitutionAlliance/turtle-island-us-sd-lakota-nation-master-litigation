# RESEARCH PROTOCOL — Thoroughness Doctrine (Cuba Baseline, permanent)

**Binding standard for every session, LLM, agent, and model working in this repository.**
Codified workspace-wide in `CUBA_BASELINE_STANDARD.md` (workspace root) and registered in
`ops-meta-repo-registry/README.md`.

## 1. The Exemplar: Kennedy–Lansky–Onassis Vector Cluster
The reference implementation of deep research is the Cuba repo's Onassis/Lansky/Kennedy
cluster (`latam-us-cu-cuba-master-litigation`):
- `00_Master_Knowledge_Base/Master_Chronological_Vector_Timeline.md` / `.csv` — every event
  placed on the master chronology with year, vector ID, era tag, category, date-range, and
  bidirectional cross-references to every related vector (e.g. vectors 1806–1813: the 1932
  consortium, 1948 strategic relationships, 1950 financial-network nexus, 1957 monopoly
  decrees, 1963 and 1968 assassination-evidence frameworks, family-political correlations).
- `00_Master_Knowledge_Base/Master_Actor_Node_Matrix.yaml` / `_Dashboard.md` — per-entity
  occurrence counts, temporal spans, and match tiers (seed-exact / seed-substring).

## 2. Doctrine (applies to every actor, event, and vector in this repo)
1. **Full-continuum sweep.** Treat the entire historical continuum (200+ years where the
   record supports it) as ONE evidentiary field. Antecedents, event window, aftermath, and
   modern successors are all in scope — never stop at the "obvious" era.
2. **Sequential AND correlating events.** Build the master chronology (year-ordered) AND the
   correlation graph (who/what connects to whom, across eras). Every located event is
   *potential* evidence until affirmatively excluded with reasons — exclusion requires a
   logged rationale, not silence.
3. **Multi-era wiring.** A single actor cluster (criminal, financial, intelligence, political,
   corporate) must be traced across every era it touches, with each placement cross-linked to
   all related vectors in both directions.
4. **Actor-node completeness.** For every entity: every implicated individual, institution,
   agency, corporation, bank, government, intermediary, and successor; roles and interests
   assigned; follow-the-money (origins, flows, instruments, holdings, custody); motive and
   quid-pro-quo; explicit winner/loser/beneficiary analysis.
5. **Source-family diversity.** Corroborate across families: government archives, declassified
   records, judicial dockets, press archives, parliamentary/congressional records, NGO and
   UN documentation, oral-history collections. Single-family claims stay `PENDING` until
   a second family corroborates or a primary artifact is hashed.
6. **Everything hashed.** Every captured artifact gets a SHA-256 sidecar (URL, final URL,
   status, content-type, bytes, captured_at, custodian, headers). No `VERIFIED` without
   local hashed artifact + human sign-off.
7. **Honest gaps.** Missing records are recorded as explicit research leads
   (`PENDING_PRIMARY_SOURCE` / failed-capture worklist), never papered over with invented
   citations, IDs, or amounts.
8. **Timeline regeneration.** After any corpus change, regenerate the chronological timeline
   and actor-node matrix so no node falls out of scope (completeness bias: the traceable
   node set must increase, never decrease).

## 3. Required Artifacts (this repo)
- `00_Master_Knowledge_Base/Master_Chronological_Vector_Timeline.{md,csv}` (Phase D+)
- `00_Master_Knowledge_Base/Master_Actor_Node_Matrix.{yaml,md}` (Phase D+)
- `03_Evidentiary_Exhibits/EVIDENCE_INTAKE_LOG.md` + `Immutable_Ledger/` captures
- `99_Archives_and_Manifests/LEGAL_ACCURACY_REVIEW_CHECKLIST.md` (Phase H gate)
