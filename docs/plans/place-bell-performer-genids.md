# Plan: Place Bell pipeline update (performer genids and extra feed data)

Work order: 2627-W-026 (Place Bell). Requested by Frédéric Julien on 2026-12-17. Target: complete before end of January 2027.

## 1. Goal

1. Stop emitting `PerformingGroup` performers as blank nodes (`_:...`) so they can be reconciled with Artsdata IDs.
2. Check whether the Evenko venue feed (`https://evenko.ca/feeds/venue/place-bell?locale=en`) carries additional data points that should be mapped: ticket price, première partie (opening act), "Presented by" / festival, and artist media (video, Spotify).
3. Assess whether the Artsdata ontology should be extended with MusicBrainz event-artist properties. This is a decision for Frédéric, not part of the default scope.

## 2. Current state (from repo review, commit 7327ecc)

- `ontorefine-config.json` builds one `schema:Event` per row (`event:{_ - id}`). Performers are emitted three times (around lines 270, 552 and 610), each as `schema:performer` with a `row_index` value source. OntoRefine turns those into blank nodes. Example in `outputs/events.ttl`: `_:...82 a schema:PerformingGroup; schema:name "Megadeth"; schema:sameAs <youtube>, <spotify>`.
- Performer rows come from `_ - artists - _ - name`, with `role` (`main_attraction` or `special_guest`) filtering which name is used, and with `youtube_url`, `video_url` and `spotify_id` as the `sameAs` candidates.
- `sample.json` (2 events) has `artists`, `tickets`, `images`, `status` and `url_tickets`. It does **not** contain `presented_by`, `first_part`, `festival` or a ticket price field. The only match for "guest" is the `special_guest` role. The example in the work request ("The Plot in You" presented by "Heavy MTL") is not in the sample, so the extra fields must be checked against the live feed.
- The workflow `.github/workflows/import-place-bell-to-artsdata.yml` runs weekly (Thursdays), uses `ontotext/refine:1.2.1`, commits `outputs/events.ttl` and calls `culturecreates/artsdata-pipeline-action@v4`. `docker-compose.yml` pins `ontotext/refine:1.2.0`, so the two versions differ.

## 3. Proposed approach

### Step A: Confirm the identifier convention (30 min)
- Check with the Artsdata API / minting conventions which IRI form is used for genid-style resources (for example `kg.artsdata.ca/genid/...` or an entity-specific namespace).
- Decide the identity key. Options, in order of preference:
  1. `spotify_id` when present (stable, external).
  2. Normalized name (lowercase, trimmed, punctuation and whitespace collapsed). Use this when no Spotify ID exists. Risk: two different artists with the same name share an IRI. Accept for now and document it.
- Do **not** use `row_index` or random UUIDs: those re-mint on every weekly run and break reconciliation.

### Step B: Change the performer mapping (1-2 h)
- Consolidate the three performer mappings into one `schema:performer` mapping per role source. Use an IRI value type with a GREL/prefix transform that builds the identifier from the key in Step A. Keep the `role` filter.
- Keep `schema:name` and `schema:sameAs` (YouTube, Spotify) on the same IRI so each performer is one node.
- Add `schema:PerformingGroup` as the `rdf:type` on that IRI.
- Edit the JSON through OntoRefine's mapping editor if possible (less error-prone than hand-editing), then export the JSON back to `ontorefine-config.json`.

### Step C: Feed data assessment (done, 2026-12-24)
Checked the live feed (`locale=en`, 52 events) for every field named in the work request:

| Requested field | Found in live feed? | Finding |
|---|---|---|
| Presented by / festival | Presented by: yes (6 events, e.g. "Heavy MTL presents"). Festival: no | Map `presented_by` as a plain string |
| Ticket price | No | Not in the feed (matches "not delivered by evenko"). Drop from scope |
| Première partie (opening act) | No dedicated field | Closest match is the `special_guest` role, which is already mapped. Confirm with Frédéric whether that is sufficient |
| Artist video and Spotify | Yes, already present | `video_url`, `youtube_url` and `spotify_id` on each artist. Already used in the mapping |

Only `presented_by` is new data to map. The example fixture is `sample2.json` (three events: The Plot In You, Treaty Oak Revival, Megadeth).

### Step D: Ontology question (decision required, no code)
- Compare MusicBrainz event-artist relationships with `schema:performer`. Propose `subPropertyOf schema:performer` if it fits.
- Do not change the ontology until Frédéric has approved it (the work request says to consult him first).

### Step E: Test and verify
1. Update `sample.json` with at least one event that has a guest performer and one "Presented by" event (fixture copied from the live feed; do not commit the full feed).
2. Run `run_ontorefine.sh` locally (Docker, `ontotext/refine:1.2.0`) and write the output to a temp file.
3. Acceptance checks on the output:
   - No `_:` subject has `a schema:PerformingGroup`.
   - Each performer IRI is used by every event that lists it (same name gives the same IRI).
   - Re-running the transform produces identical IRIs (idempotent).
   - Events with no performers still produce valid Turtle.
4. Parse the output with an RDF parser (for example rdflib) and check that it loads without errors.
5. Confirm the weekly workflow still runs (`workflow_dispatch` on a branch) and that `artsdata-pipeline-action` accepts the output.

### Step F: Deliver
- Open PR against `main` with this plan, the config change and the test fixture.
- Regenerate `outputs/events.ttl` only through the workflow, not by hand.

## 4. Scope control and check-ins

- The work request says that if work exceeds 2-3 hours, check before continuing. Current estimate: Steps A-C are about 4-6 hours in total. **Check in with the client (CAPACOA / Frédéric) before Step B if this is over the limit.**
- If the costs are significant, a cost-sharing agreement may need to be negotiated with Culture Laval. This is a commercial question and is outside this repo.
- Step D requires Frédéric's approval. Do not block Steps A-C on it.

## 5. Risks and open questions

| Risk / question | Mitigation |
|---|---|
| Same-name performers collide on a name-based IRI | Prefer Spotify ID; document; revisit if collisions appear |
| Performer IRI changes if a name is edited on the feed | Accept; note in the PR; check the Artsdata side for reconciled IDs |
| Extra fields (price, première partie, festival) may not exist in the feed | Step C confirms this before any mapping work |
| Refine versions differ (1.2.0 compose vs 1.2.1 workflow) | Test with the version the workflow uses if possible |
| Ontology change affects other artifacts | Step D is decision-only until approved |

## 6. Deliverables

1. Updated `ontorefine-config.json` (performer genids, consolidated mappings).
2. Updated `sample.json` fixture with guest and "Presented by" examples.
3. Findings on extra feed data (Step C), recorded above.
4. Ontology proposal for Frédéric (Step D), not merged into the mapping.
