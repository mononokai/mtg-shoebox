# MTG Shoebox

A web app for searching Magic: The Gathering cards, backed by Elasticsearch.
Built as a learning project for C#/.NET.

**Stack:** ASP.NET Core Web API (.NET 9), React + TypeScript (Vite), Elasticsearch

**How it works:** The React front end calls `GET /api/cards?q=<name>`. The API's
search service runs a match query against an Elasticsearch index of cards and
returns the top results as JSON. Card data is loaded by a separate Python tool:
[mtg-elastic-indexer](https://github.com/mononokai/mtg-elastic-indexer).
