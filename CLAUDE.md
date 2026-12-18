# chronicle

Chronicle turns archive search results into a chronological timeline: fetch, filter, sort, cluster, then enrich each cluster with Claude. FastAPI on Cloud Run (`Dockerfile`); `pipeline.py` runs the stages in `modules/`, and `frontend/` is a static page that calls the API.

## Working here

- Python 3.11 (pinned in the `Dockerfile`) with pip: `pip install -r requirements.txt`, then `uvicorn app:app --reload`. A live run needs `ANTHROPIC_API_KEY` and Google Cloud application default credentials with access to the `chronicle-archiving` project, which the search uses. `REDIS_URL` is optional and turns on the result cache.
- Search currently comes from a Vertex AI Search data store (`modules/search.py`), not the archive's API; `_fetch_live` in `modules/fetch.py` is a stub. `fetch_search_results` and `enrich_clusters` accept `fake=True` for canned data from `modules/fake.py`, but `pipeline.py` passes `fake=False`. To work on one stage without paying for search or Claude calls, call that stage's function directly with `fake=True` rather than changing the pipeline.
- `test.py` is a smoke script that calls the deployed service, not a test suite. Don't run it to check a local change.
- `research/` holds past experiments and their reports. Leave them as written; add a new folder for a new experiment.
- The default branch is `master`. Open a PR with the template.

## Things to keep in mind

- A run makes many Claude calls. When you change prompts, clustering or the document limit, say what it does to cost and latency per query.
