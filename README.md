# loglens

Access log analysis for when something is on fire and you need answers from nginx or Apache logs quickly. Reads combined-format and JSON logs, standard library only, Python 3.10+.

I got tired of chaining `awk | sort | uniq -c` during incidents, so this does the usual questions in one go: what's the 5xx rate, which paths are failing, which IPs are behind the errors, when did it start, and how slow were things.

```
$ python -m loglens examples/access.log
Parsed records: 9
Error rate (5xx): 33.3%
Status distribution: {200: 5, 404: 1, 500: 1, 503: 2}
Top 5 error paths: [('/api/checkout', 3)]
Top 5 error source IPs: [('10.0.0.3', 2), ('10.0.0.2', 1)]
...
```

Some flags I use most:

```bash
python -m loglens app.log --timeline --bucket 60       # requests and 5xx per minute
python -m loglens app.log --spikes                     # group bad buckets into windows
python -m loglens app.log --status 5xx --path-prefix /api
python -m loglens app.log --format json --latency      # p50/p95/p99 from duration_ms
python -m loglens app.log --by-path                    # volume, errors, p95 per path
python -m loglens app.log --split-at 2026-10-31T22:00:00Z   # before vs after
python -m loglens app.log --vs examples/access-baseline.log
python -m loglens app.log --report "Checkout 5xx spike"     # markdown incident summary
python -m loglens app.log --max-error-rate 0.05        # exit 1 above 5%, handy in scripts
```

`--json` gives a machine-readable summary, and there's also `--apdex`, `--by-ip`, `--by-hour`, `--agents`, `--referers` and a few more (`python -m loglens --help`).

It also works as a library:

```python
from loglens.parse import parse_lines
from loglens.stats import error_rate, top_paths

records = parse_lines(open("examples/access.log"))
print(error_rate(records), top_paths(records, errors_only=True))
```

A couple of caveats. Malformed lines are skipped, so a weird log format can quietly shrink your sample. A bucket only counts as a spike if it has enough requests, so one failed request at 3am doesn't light up. And IPs and user agents are just strings in a log, not proof of who or what sent them.

Tests: `python -m unittest discover -s tests` (241 tests).
