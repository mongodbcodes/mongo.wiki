Note: At this point of time there is no ETA on features.

- forward port to mongo 4.x (right now only 3.6 supported)
- multiple indexes per collection
- optimization for searches that need all (with limit and skip) documents by search criteria but not score
- more performance optimization via changing index format. Go below 100ms per search request.
- search language improvements for more complex searches:
  - fuzzy words
  - word distance
  - optional phrases