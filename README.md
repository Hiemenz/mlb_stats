# mlb_stats

Pulls detailed game data from the MLB Stats API and stores it in a PostgreSQL database for analysis.

- `parse_data.py` fetches games for a date range and parses each into rows: game summaries, line scores, box scores (batting, pitching and fielding per player and per team), and play-by-play. It writes them through `database.py`.
- `parse_helper.py` holds the parsing helpers.
- `database.py` connects to PostgreSQL, over an SSH tunnel if configured, with the connection details read from a `config.yaml` that is not committed.
- `databases/*.sql` are the table definitions (games, players, teams, batting, pitching and fielding performances, play-by-play).
- `example_json/` has sample API responses, and `example_json/stats_api.py` is a small client for the endpoints (schedule, standings, box score, line score, live feed, roster, player, teams, transactions, win probability).

```bash
uv sync
# put the database and SSH settings in config.yaml
uv run python parse_data.py
```

Use [mlb_display](https://github.com/Hiemenz/mlb_display) for the live scoreboard.
