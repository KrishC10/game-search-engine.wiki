# Tip-of-the-Tongue Game Finder

Describe a game you half-remember ("a fox in a ruined city, black and white, around 2015") and this search engine finds it among about 80,000 Steam games.

Built with Elasticsearch, FastAPI and Python. See the [README](../README.md) to run it.

## Pages
- [Architecture](Architecture): the four parts and how data flows
- [Index Design](Index-Design): mappings, analyzers and why each field type was chosen
- [Search Ranking](Search-Ranking): field weights, fuzziness, popularity boost, hybrid search
- [Evaluation](Evaluation): how accuracy is measured and the results
- [Running Locally](Running-Locally): setup, full data load, troubleshooting