## A01 - daily_gdd
Implemented `daily_gdd()` in `backend/app/growth.py:37`. The function computes growing degree days: clamps `tmax` to `cap`, clamps `tmin` to `base`, equalizes if `hi < lo`, then returns `max(0, (hi+lo)/2 - base)`. All 7 A01 tests pass. `make check` passes (503 passed).

## A02 - local_daily_temps
Implemented `local_daily_temps()` in `backend/app/growth.py:47`. The function groups `[(timestamp, temp_c)]` readings by local date (Europe/Amsterdam), converting naive datetimes as UTC, then returns `{date: (min_temp, max_temp)}`. A reading at 22:30 UTC on June 1 becomes 00:30 CEST on June 2 in Amsterdam. All A02 tests pass. `make check` passes (510 passed).

## A03 - gdd_series
Implemented `gdd_series()` in `backend/app/growth.py:64`. The function walks days from `start` to `end` (inclusive, oldest first), skipping days not in `temps`, and returns `[(day, daily_gdd(tmin, tmax, base))]` for days that have temperatures. Returns `[]` when `start > end`. All A03 tests pass. `make check` passes (511 passed).

## A04 - progress
Implemented `progress()` in `backend/app/growth.py:86`. Returns `None` when `gdd_needed` is `None` or `<= 0`; otherwise returns `min(1.0, gdd_done / gdd_needed)` rounded to 3 decimals. All A04 tests pass. `make check` passes (512 passed).

## A05 - harvest_eta
Implemented `harvest_eta()` in `backend/app/growth.py:96`. Returns `None` when `gdd_needed` is None/`<= 0`; `today` when already done; `None` when no recent data or rate < 0.1 (too cold); otherwise computes average rate from `recent`, divides remaining GDD by rate, and returns `today + timedelta(days=ceil(remaining/rate))`. All A05 tests pass. `make check` passes (513 passed).

## A06 - sun_fit
Implemented `sun_fit()` in `backend/app/growth.py:119`. The function looks up sun needs from `SUN_NEED` dict (defaulting to "full"=6h), returns `(0.5, "sun hours unknown")` when sun_hours is None, `(1.0, "...")` when sun_hours meets/exceeds need, and `(round(sun_hours/need, 2), "only ...")` otherwise. All 8 A06 tests pass. `make check` passes (514 passed).

## A07 - moisture_fit
Implemented `moisture_fit()` in `backend/app/growth.py:136`. Returns `(0.5, "no soil data")` when any param is None; `(1.0, "...")` when `lo <= avg <= hi`; below lo: `gap = lo - avg`, score `max(0, 1 - gap/20)`; above hi: `gap = avg - hi`, same score formula. All 7 A07 tests pass. `make check` passes (522 passed).

## A08 - score_spot
Implemented `score_spot()` in `backend/app/growth.py:157`. Scores a bed for a crop using weighted combination: sun (40%), moisture (40%), rotation (20%). Calls `sun_fit` and `moisture_fit` for the first two components, checks `rotation_hit` for the third, and returns `round(100 * (0.4 * s + 0.4 * m + 0.2 * r))` with a list of three reason strings. All A08 tests pass. `make check` passes (529 passed).

## A09 - best_spots
Implemented `best_spots()` in `backend/app/growth.py:176`. Sorts candidates by score descending, then name case-insensitive ascending, returns the first *n* ranked entries. All A09 tests pass. `make check` passes (530 passed).

## A10 - tokenize
Implemented `tokenize()` in `backend/app/advisor.py:93`. Tokenizes text: lowercases, extracts words matching `[a-z0-9à-ÿ]+`, filters to length >= 3, removes stopwords. Returns list keeping duplicates. All A10 tests pass. `make check` passes (531 passed).

## A11 - rank_sources
Implemented `rank_sources()` in `backend/app/advisor.py:101`. Tokenizes the question into terms, scores each source by weighted word matches (title×3, tags×2, body×1), drops zero-score sources, sorts by score descending then id ascending, returns top *k*. All A11 tests pass. `make check` passes (532 passed).

## A12 - snippet
Implemented `snippet()` in `backend/app/advisor.py:125`. Given a body of text, a set of search terms, and a width, it finds the first occurrence of any term (case-insensitive), extracts a window of `width` characters starting at `max(0, min_hit - width//4)`, and prepends/appends "…" when the snippet doesn't cover the full body. Returns `body[:width]` when there are no hits or the body fits. All A12 tests pass. `make check` passes (533 passed).

## A13 - validate_source
Implemented `validate_source()` in `backend/app/advisor.py:149`. Validates the source form fields: title (1-200 chars), kind (must be in SOURCE_KINDS), url (empty→None, must start with http/https, ≤500 chars), publisher (empty→None, ≤120 chars), body (1-20000 chars), tags (split/comma, strip, lower, join with ", ", ≤200 chars). Returns (values, errors) tuple with all FORM_FIELDS keys present. All A13 tests pass. `make check` passes (534 passed).

## A14 - whole-feature tests
Ran `pytest backend/tests/judge/test_growth.py backend/tests/judge/test_step_growth.py` (50 passed) and `make check` (all pass). No code changes needed — all A01–A13 implementations already satisfy the acceptance criteria.

## P01 - seeds.py: parse_months, sowable
Implemented `parse_months` and `sowable` in `backend/app/seeds.py`.
- `parse_months(text)`: parses month spec strings like "3-5,9" or "11-2" into a set of ints, handling ranges, wrapping, and invalid parts per the 4-step docstring.
- `sowable(crop, month)`: returns whether a month falls within the crop's sow_months.
All 10 P01 judge tests pass; `make check` exits 0 with 95% coverage.

## P02 - seeds.py: expected_harvest, harvest_text
Implemented `expected_harvest` and `harvest_text` in `backend/app/seeds.py`.
- `expected_harvest(sown_on, days_to_harvest)`: returns `sown_on + timedelta(days=days_to_harvest)`, or `None` if unknown.
- `harvest_text(expected, today, status)`: returns status-based text ("harvested"/"failed"/"") or relative readiness ("ready in N days"/"ready tomorrow"/"ready today"/"ready since N days"/"ready since yesterday").
All 10 P02 judge tests pass; `make check` exits 0 with 95% coverage.

## P03 - seeds.py: validate_planting
Implemented `validate_planting` in `backend/app/seeds.py` following the 7 docstring steps.
- Validates crop (strip, empty/length check), variety (strip, None if empty, length check),
  method/status (must be in PLANTING_METHODS/PLANTING_STATUSES), sown_on (date parsing),
  count (int >= 1), object_id (int in allowed set), notes (length check, no strip).
- Returns `(values, errors)` tuple with all FORM_FIELDS + crop_id; keeps raw text for invalid fields.
All 14 P03 judge tests pass; `make check` exits 0 with 93% overall coverage.

## P04 - seeds.py: next_status, timeline
Implemented `next_status` and `timeline` in `backend/app/seeds.py`.
- `next_status(status)`: finds status in PATH ("planned", "sown", "sprouted", "growing", "flowering", "harvesting", "done"), returns the next step or None for "done"/"failed"/unknown.
- `timeline(status)`: returns [(step, state)] for every PATH step; steps before status are "done", current is "current", rest "todo"; for "failed" all are "todo" plus ("failed", "current") at end.
All 2 P04 judge tests pass; `make check` exits 0 with 96% coverage.

## P05 - seeds.py: rotation_warning
Implemented `rotation_warning` in `backend/app/seeds.py` following the 3 docstring steps.
- Returns None when `object_id` or `family` is None.
- Queries Planting joined with Crop where the crop family matches (case-insensitive), the object matches, and sown_on is in [year-3, year), excluding a given planting id.
- Returns the newest matching row or None; formats as `"family grew here in year (crop)"`.
All 7 P05 judge tests pass; `make check` exits 0 with 96% coverage.

## P06 - seeds.py: find_plantings
Implemented `find_plantings` in `backend/app/seeds.py`.
- Filters by show: "active" excludes FINISHED statuses, "done" includes only FINISHED, anything else returns all.
- When year is set, filters sown_on to [year-01-01, year+1-01-01).
- Orders by sown_on desc, id desc; returns a list.
All 1 P06 judge test passes; `make check` exits 0 with 96% coverage.

## P07 - seeds.py: group_by_bed
Implemented `group_by_bed` in `backend/app/seeds.py`.
- Groups plantings by bed name using the `objects` dict (object_id → name).
- Plantings with `object_id` None or not in `objects` go under "Not placed".
- Returns `[(name, plantings)]` sorted case-insensitively, with "Not placed" always last.
All 1 P07 judge test passes; `make check` exits 0 with 96% coverage.

## P08 - seeds.py: planting_json
Implemented `planting_json` in `backend/app/seeds.py`.
- Takes a Planting ORM object and returns a dict with all seed log fields: id, crop, crop_id, variety, object_id, method, status, count, x, y, notes.
- Three date fields (sown_on, expected_harvest, harvested_on) are converted to ISO format strings via `.isoformat()`, or None when absent.
All 1 P08 judge test passes; `make check` exits 0 with 96% coverage.

## P09 - seeds.py: seed_crops
Implemented `seed_crops` in `backend/app/seeds.py`.
- Reads JSON from *path* (default `data/crops.json`), queries existing crop names case-insensitively,
  adds only new crops via `db.add(Crop(**row))`, flushes, and returns the count added.
- Idempotent: re-calling with the same data returns 0.
All 2 P09 judge tests pass; `make check` exits 0 with 96% coverage.

## P10 - seeds.py: apply_form, set_status
Implemented `apply_form` and `set_status` in `backend/app/seeds.py`.
- `apply_form(p, values, days_to_harvest)`: sets crop, crop_id, variety, object_id, method, status, sown_on, count, notes from values dict, then computes expected_harvest via `expected_harvest(p.sown_on, days_to_harvest)`. Leaves harvested_on alone.
- `set_status(p, status, today)`: sets p.status; when status is "done" and harvested_on is None, sets harvested_on to today; for any other status, resets harvested_on to None.
All 2 P10 judge tests pass; `make check` exits 0 with 96% coverage.

## P11 - seeds.py: full judge suite
Ran `TASKS=all uv run pytest tests/judge/test_seeds.py tests/judge/test_step_seeds.py -q` and `make check`.
All 44 judge tests pass (44 passed, 5 skipped), `make check` passes with 547 tests, 97% coverage, and all migration checks green.
No code changes needed — all prior task implementations were already correct and passing.
