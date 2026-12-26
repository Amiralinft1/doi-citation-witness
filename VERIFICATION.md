# Verification Record

This record summarizes the deployed `DOICitationWitness` contract and two observed calls. It is not an audit of Crossref metadata or the scientific quality of any work.

## Contract deployment

- Contract: `DOICitationWitness`
- Contract address: [`0x3DD9379Fc338049773dE543c050e015d941C2edF`](https://explorer-studio.genlayer.com/address/0x3DD9379Fc338049773dE543c050e015d941C2edF)
- Deployment transaction: [`0x9040fc21f5df4ceb87af3e503720bdc5a9c2d690ef520677704fc032b4497eea`](https://explorer-studio.genlayer.com/tx/0x9040fc21f5df4ceb87af3e503720bdc5a9c2d690ef520677704fc032b4497eea)
- Explorer status: `FINALIZED`; consensus: `Accepted`
- Source file: [`contracts/doi_citation_witness.py`](contracts/doi_citation_witness.py)

## Data source

The contract queries Crossref's REST API for one DOI record. Crossref documents the `/works/{doi}` endpoint for retrieving a single metadata record. The API metadata is primarily deposited by Crossref members; it can be incomplete or may not cover DOIs registered with another agency.

Test DOI record: [Crossref response for `10.1038/nature12373`](https://api.crossref.org/works/10.1038/nature12373)

## Test 1 — title match

- DOI: `10.1038/nature12373`
- Claimed title: `Nanometre-scale thermometry in a living cell`
- Registered title: `Nanometre-scale thermometry in a living cell`
- First author reported by Crossref: `G. Kucsko`
- Publication year reported by Crossref: `2013`
- Transaction: [`0x9542d87ca0f2ae01905a31797a877c4d464f479d119d16844da563b8a89b4558`](https://explorer-studio.genlayer.com/tx/0x9542d87ca0f2ae01905a31797a877c4d464f479d119d16844da563b8a89b4558)
- Explorer status: `FINALIZED`; consensus: `Accepted`; execution: `SUCCESS`
- Result: `TITLE_MATCH`
- Explorer fee: `0.000095 GEN` paid; `0.000015 GEN` refunded

## Test 2 — title mismatch

- DOI: `10.1038/nature12373`
- Claimed title: `A completely different article title`
- Registered title: `Nanometre-scale thermometry in a living cell`
- Transaction: [`0xe666ad67cf8a2bc2ea1ff24777d7433576c9144c666c4677c503d7759ee9d974`](https://explorer-studio.genlayer.com/tx/0xe666ad67cf8a2bc2ea1ff24777d7433576c9144c666c4677c503d7759ee9d974)
- Explorer status: `FINALIZED`; consensus: `Accepted`; execution: `SUCCESS`
- Result: `TITLE_MISMATCH`
- Explorer fee: `0.000095 GEN` paid; `0.000015 GEN` refunded

## Interpretation limits

The contract compares a claimed title with the title in the Crossref record for the supplied DOI. It does not verify the full text, scientific claims, peer review, author identity, or retraction status. `NO_CROSSREF_RECORD` means only that this Crossref lookup found no record; the DOI might be registered with another agency. Two example calls do not establish broad accuracy or reliability.
