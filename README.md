# pufuk: diff tool for geographic coordinates

pufuk is a small Python diff tool for geographic coordinates: it reads each point, reports what it finds, and exits with a clear status code.

## Install

```sh
pip install git+https://github.com/gomyx/pufuk
```

No runtime dependencies. Needs Python 3.10 or newer.

## Usage

```sh
python -m pufuk sample.txt
python -m pufuk --json sample.txt > report.jsonl
```

From code:

```python
from main import run

code = run(["--fail-on", "sample.txt"])
raise SystemExit(code)
```

## Options

| Option | Effect |
|---|---|
| `--fail-on warn|error` | choose which severity fails the run |
| `--stdin` | read from standard input |
| `--json` | print findings as one JSON object per line |
| `--max N` | stop after N findings |

## Exit codes

- 0: every point passed
- 2: at least one finding was reported
- 3: the input could not be read

## Why

In practice two things go wrong: ring winding order matters in GeoJSON RFC 7946, and distance on a sphere is not Euclidean; haversine is the usual approximation. pufuk reports both instead of guessing.

## Edge cases it handles

- Polygons that cross the antimeridian need special handling.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Example report

```
pufuk: sample.txt:298: warn - ring winding order matters in GeoJSON RFC 7946
pufuk: sample.txt:105: warn - distance on a sphere is not Euclidean; haversine is the usual approxi
pufuk: sample.txt:360: ok - polygons that cross the antimeridian need special handlin
pufuk: sample.txt:317: warn - WGS84 and web mercator coordinates look alike but are n
pufuk: sample.txt:97: error - GeoJSON puts longitude before latitude,
pufuk: 5 points checked, 1 need attention
```

## FAQ

**Why not use a bigger library?**
If you already depend on one, use it. pufuk is for scripts and CI jobs where one small file is easier to audit.

**Does it change my geographic coordinates?**
Only with `--fix`, and even then it writes a new file next to the input.

**Does it need network access?**
No. It reads local files or standard input and never opens a connection.

**What about very large inputs?**
It streams one point at a time where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Changelog

- 0.1.0: added a baseline file.
- 0.1.0: initial version.

## Output format

Each finding is one line: the tool name, `path:line`, a status (ok, fix, warn, error) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Testing

The tests run every fixture through the same entry point the command line uses, so a passing suite means the CLI behaves the same way. Run them with `python -m pytest`.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. There is no plugin system; one file does one job.

## Notes

Degrees-minutes-seconds strings use several symbol conventions, so pufuk treats that case explicitly. GeoJSON puts longitude before latitude, the reverse of most maps; the report says which rule fired.

## Common mistakes

- Degrees-minutes-seconds strings use several symbol conventions; pufuk flags it as `error`.
