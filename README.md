# DOICitationWitness

`DOICitationWitness` checks whether a claimed work title matches the metadata Crossref returns for a supplied DOI. It is intended as a lightweight citation-metadata check, not as an assessment of the work itself.

## Deployment

- Contract: `DOICitationWitness`
- Address: [`0x3DD9379Fc338049773dE543c050e015d941C2edF`](https://explorer-studio.genlayer.com/address/0x3DD9379Fc338049773dE543c050e015d941C2edF)
- Deployment receipt: [`0x9040fc21f5df4ceb87af3e503720bdc5a9c2d690ef520677704fc032b4497eea`](https://explorer-studio.genlayer.com/tx/0x9040fc21f5df4ceb87af3e503720bdc5a9c2d690ef520677704fc032b4497eea) — Explorer status `FINALIZED`, consensus `Accepted`
- Contract source: [`contracts/doi_citation_witness.py`](contracts/doi_citation_witness.py)

## How it works

1. A caller submits a DOI and a claimed title.
2. The contract validates the DOI and queries the fixed Crossref REST API endpoint for that DOI.
3. GenLayer's non-deterministic execution extracts the registered DOI, title, first author, and publication year, and classifies whether the claimed title matches the registered title. The normalized extraction is checked using the equivalence principle.
4. The contract stores a structured report and updates its counters and history.

Crossref documents `/works/{doi}` as an endpoint for retrieving one DOI metadata record. Metadata is primarily deposited by Crossref members and may be incomplete; some DOIs are registered with other agencies.

## Result statuses

- `TITLE_MATCH` — the claimed title matches the title in the Crossref record, allowing case, punctuation, and minor formatting differences.
- `TITLE_MISMATCH` — the claimed title clearly differs from the registered title.
- `NO_CROSSREF_RECORD` — Crossref explicitly returned no record for that lookup. This does not prove that the DOI is invalid or absent from other registration agencies.
- `INSUFFICIENT_EVIDENCE` — the returned DOI, title, or title comparison could not be confirmed.
- `SOURCE_UNAVAILABLE` — the Crossref API could not be retrieved or its response could not be extracted.

## Contract interface

Write method:

```text
witness_citation(doi, claimed_title)
```

View methods:

```text
get_state()
get_last_report()
get_history_entry(index)
```

Example:

```text
doi          = 10.1038/nature12373
claimed_title = Nanometre-scale thermometry in a living cell
```

Crossref returns the registered title `Nanometre-scale thermometry in a living cell`, first author `G. Kucsko`, and publication year `2013` for this DOI. [Crossref API record](https://api.crossref.org/works/10.1038/nature12373) · [Crossref REST API documentation](https://www.crossref.org/documentation/retrieve-metadata/rest-api/)

## Recorded tests

- Exact title → `TITLE_MATCH`: [Explorer receipt](https://explorer-studio.genlayer.com/tx/0x9542d87ca0f2ae01905a31797a877c4d464f479d119d16844da563b8a89b4558)
- Different title → `TITLE_MISMATCH`: [Explorer receipt](https://explorer-studio.genlayer.com/tx/0xe666ad67cf8a2bc2ea1ff24777d7433576c9144c666c4677c503d7759ee9d974)

Both receipts show `FINALIZED`, consensus `Accepted`, and execution `SUCCESS`. See [`VERIFICATION.md`](VERIFICATION.md) for the exact queries, returned metadata, fees, and interpretation limits.

## Limitations

A result compares only the claimed title with the Crossref metadata for the supplied DOI. It does not verify the paper's full text, scientific claims, quality, peer review, author identity, or retraction status. Metadata can be incomplete or stale. `NO_CROSSREF_RECORD` means only that this Crossref lookup returned no record; the DOI may be registered elsewhere. Two example calls do not establish broad accuracy or reliability.

## License

This project is licensed under the MIT License. See [`LICENSE`](LICENSE).
