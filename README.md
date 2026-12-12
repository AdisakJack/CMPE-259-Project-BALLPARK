# B.A.L.L.P.A.R.K. ⚾

**B**aseball **A**nalytics & **L**eague **L**ookup for **P**layers, **A**nalysis, **R**ecords & **K**nowledge

Ask an MLB question in plain English. B.A.L.L.P.A.R.K. is a Gemini-powered assistant that looks the numbers up in Baseball Savant and Baseball Reference (through [pybaseball](https://github.com/jldbc/pybaseball)) and shows you which tools produced them, so every stat in an answer can be checked.

Built as an individual project for CMPE 259. It runs end to end in a single Google Colab notebook, including a Gradio chat app and an evaluation harness.

[Colab Link](https://colab.research.google.com/drive/1BtD5w1MMmLbvh2oYXXNQWtQUg2KpkCyd)


[Demo Video](https://drive.google.com/file/d/1hyrkjgOQXmkqfH5sOZzlKSNq8YRWFQq1/view?usp=sharing)

---

## Features

- **36 tools** the model can call: player, team, league-wide, defense, baserunning, pitch-type and date-range split lookups.
- **Grounded answers.** The system prompt requires every statistic to come from a tool, with the source and season cited. Tool errors are returned as data (`{"error": ...}`), so the model says "I couldn't find that" instead of guessing.
- **Transparent.** The app lists every tool call and exposes the raw tool output in a "How this was answered" panel.
- **Sample-size aware.** Rate-stat leaderboards apply minimum plate appearances or innings, and tools return caveats (small samples, shortened 2020 season, in-progress seasons) for the model to pass on.
- **Name resolution.** Handles accents, suffixes (Jr., II), initials (J.P.), "Last, First" order, and asks for clarification when two players share a name.
- **Built-in evaluation.** Compare models, tools vs no tools, and temperature with no hand scoring, using automatic metrics.
- **Rate-limit protection.** Live Baseball Reference requests are paced and stop for a cool-down after an HTTP 403/429, and the app limits how fast questions are accepted to protect the Gemini quota.

## Example questions

| Type | Example |
|---|---|
| Player stats | What was Aaron Judge's batting average and expected batting average in 2025? |
| Pitching | What pitches does Tarik Skubal throw, and how fast? |
| Comparison | Compare Paul Skenes and Tarik Skubal in 2025. |
| Teams | How did the 2025 Giants do, and what was their run differential? |
| League-wide | Who led the league in home runs? Which hitters overperformed their expected stats? |
| Changes | Which pitcher lost the most fastball velocity this year? |
| Date ranges | Did a player hit better before or after the All-Star break? |
| A limit | Questions the tools cannot answer (contracts, injuries, rosters) are declined, not guessed. |

## Quick start

1. **Add your Gemini key.** In Colab, click the 🔑 icon in the left sidebar, choose *Add new secret*, name it `BALLPARK`, paste your Gemini API key, and switch on *Notebook access*.
2. **Run everything.** Choose *Runtime → Run all*. If Colab asks for a restart after the installs, restart and run all again.
   - The first run takes roughly **5 to 10 minutes** because it downloads about 19 seasons of player statistics once.
   - Later runs take a minute or two, or seconds if `SAVE_DATA_TO_DRIVE` is on in the season-statistics cell (the tables are saved to your Google Drive).
3. **Open the app.** Click the public URL printed at the end of Part 3.

The code cells are collapsed on purpose. Use the table of contents (☰) to jump around, and *Show code* to read a cell.

**Good to know**
- The app link stops working when the Colab session ends.
- If a cell says the secret was not found, redo step 1.
- Baseball Reference rate-limits automated requests. The first question that needs a team game log can take a while, and a 403 triggers a cool-down (see [Limitations](#limitations)).
- Set `REFRESH_DATA` to download the season tables again (for example, to pick up new games).

## Notebook layout

| Part | What it does | Runs with *Run all* |
|---|---|---|
| **1. Setup** | Installs, imports, settings, season statistics | yes |
| **2. Data tools** | The tools the assistant can call | yes |
| **3. Assistant and app** | System prompt, `ask()`, and the Gradio app | yes (ends here while the app runs) |
| **4. Evaluation** | Model, tool and temperature comparison for the project report | only after you stop the app |

## How it works

```mermaid
flowchart LR
    U[User question<br/>Gradio app] --> G[Gemini<br/>system prompt + tool descriptions]
    G -- function call --> T[Python tools<br/>36 functions]
    T -- reads --> D[(Season tables,<br/>Savant, Baseball Reference)]
    T -- result or error --> G
    G --> A[Answer with source,<br/>season and caveats]
```

1. The question, the system prompt and the tool descriptions go to Gemini. Each tool's **docstring is its description**, so it names the questions the tool answers and the valid argument values.
2. Gemini chooses a tool and its arguments. The google-genai SDK runs the matching Python function (automatic function calling, at most `MAX_TOOL_ROUNDS = 8` rounds) and returns the result.
3. Gemini either calls more tools or writes the answer from the returned numbers.
4. `ask()` returns `(answer, calls, results)`: the text, the tool calls made, and what the tools returned. The evaluation uses these to check tool choice and to flag numbers that no tool returned.

Design notes:

- **Code does the math.** Filtering, sorting, minimum-sample rules and rate-stat rebuilding all happen in Python, so the numbers are exact. The model only picks the tool and explains the result.
- **Errors are data.** Every tool returns a small dictionary with a `source`, and errors come back as `{"error": ...}` so the model can recover or decline.
- **Hallucinated tool names are repaired.** If the model calls a tool that does not exist, `ask()` retries with the closest real names added to the prompt.
- **Daily-quota handling.** A per-minute rate limit (429) is retried with backoff; a daily-quota error stops immediately with a clear message.
- **Caching.** Season tables, Savant leaderboards and finished seasons are saved to disk, so repeated questions are fast.
- **Public-app guard.** The app accepts at most 12 questions a minute, allows 6 in flight at once, and pauses for 60 seconds after 3 failures in a row.

## Tools

| Group | Tools |
|---|---|
| **Player lookups (14)** | `get_savant_batting`, `get_savant_pitching`, `get_barrel_stats`, `get_pitcher_barrel_stats`, `get_bat_tracking`, `get_pitch_arsenal`, `get_pitcher_season_summary`, `get_bwar`, `get_pitcher_bwar`, `get_player_season_batting`, `get_player_career_stats`, `get_player_defense`, `get_player_baserunning`, `get_player_split` |
| **Team lookups (7)** | `get_team_record`, `get_team_batting`, `get_team_pitching`, `get_team_war`, `get_team_defense`, `get_team_baserunning`, `get_team_split` |
| **Comparisons (6)** | `compare_batters`, `compare_pitchers`, `compare_batter_seasons`, `compare_teams`, `compare_player_periods`, `compare_team_periods` |
| **League-wide, no name needed (9)** | `find_league_leaders`, `find_team_leaders`, `find_over_underperformers`, `find_biggest_changes`, `find_biggest_pitcher_changes`, `find_biggest_team_changes`, `find_baserunning_leaders`, `find_biggest_period_changes`, `find_team_period_leaders` |

`period` arguments accept `pre_all_star`, `post_all_star`, `postseason`, `regular_season`, a month (`april` to `september`), or custom dates as `YYYY-MM-DD..YYYY-MM-DD`.

## Data sources and coverage

| Source | Used for | Coverage |
|---|---|---|
| **Baseball Savant** (Statcast, via pybaseball) | Batting average and expected stats, barrels, exit velocity, bat tracking, pitch arsenal, sprint speed, Outs Above Average, pitch-level splits | 2015 and later (Outs Above Average from 2016, bat tracking from 2023) |
| **Baseball Reference** (via pybaseball) | Season tables (counting stats, leaders, career totals), bWAR, defensive and baserunning runs, team game logs | 2008 and later (bWAR for any season) |

- **FanGraphs is deliberately not used.**
- Regular-season totals only. Postseason numbers are available only through the date-range split tools for a named player or team, not as league-wide rankings.
- "Career" totals start in 2008, and the tool says so when that matters.
- The 2020 season is flagged as a 60-game season, and in-progress seasons are flagged as partial.

## Evaluation

Part 4 of the notebook runs a query set through several configurations and reports automatic metrics, so **no hand scoring is needed**.

**Query set.** `BALLPARK_QUERIES.csv` has 30 questions across categories such as named-player lookups, league-wide questions with no name, comparisons, and "none expected" questions where declining is the right answer. Six questions have an `expected_numbers` value looked up independently on Baseball Reference. Separate safety and security query sets test refusals and prompt-injection resistance.

**Configurations** (one click, 4 in total):

| Config | Model | Tools | Temperature |
|---|---|---|---|
| `g35_t1.0_tools` (baseline) | gemini-3.5-flash-lite | yes | 1.0 |
| `g35_t1.0_notools` | gemini-3.5-flash-lite | no | 1.0 |
| `g31_t1.0_tools` | gemini-3.1-flash-lite | yes | 1.0 |
| `g35_t0.0_tools` | gemini-3.5-flash-lite | yes | 0.0 |

**Metrics** (`summarize_auto`):

- `tool_call_rate`: share of questions where at least one tool was called.
- `tool_choice_rate`: share of questions where the tools called were among the expected tools (strict: extra tools count as a miss).
- `numeric_match_rate`: share of questions whose answer contains the expected number.
- `unsupported_numbers`: numbers in the answer that no tool returned (mean per answer; lower is better).
- `latency_s`, `response_chars_mean`, `response_chars_max`, `error_rate`, and `same_tools_as_baseline`.

**Results** (30 questions per configuration, one run each):

| Config | Tool call rate | Tool choice rate | Numeric match | Unsupported numbers | Mean latency (s) | Mean answer length (chars) |
|---|---|---|---|---|---|---|
| 3.5 + tools (baseline) | 0.80 | 0.60 | 6 of 6 | 0.30 | 5.9 | 562 |
| 3.5, no tools | 0.00 | n/a | 0 of 6 | 2.23 | 1.5 | 1,174 |
| 3.1 + tools | 0.83 | 0.63 | 5 of 6 | 0.10 | 4.2 | 447 |
| 3.5 + tools, temp 0 | 0.80 | 0.63 | 6 of 6 | 0.60 | 4.3 | 656 |

Error rate was 0.0 in every configuration.

**Takeaways**

- **Tools matter most.** Without tools, 18 of 30 answers contained a number no data source returned and none of the 6 known answers matched. With tools, 3 to 10 of 30 answers did.
- **3.5 and 3.1 perform about the same**, and **temperature 0 vs 1.0 made no clear difference**. Differences of one or two questions are within noise at one run per question.
- **The remaining weakness is tool use**, not tool availability: some questions trigger many tool calls, and the strict tool-choice check marks reasonable extra lookups as misses.

> `tool_choice_rate` is not meaningful for the no-tools config, since it cannot call tools.

**To run it:** run *Choose the query set* (upload a CSV, Excel or Numbers file, or reuse one already in the session), then the helper cell, then either the normal-build cell or the one-click comparison cell. Raw responses are saved after every query to a file named after your query set, and re-running continues where it stopped. The run stops cleanly if the daily Gemini quota is used up.

## Limitations

- **Baseball Reference rate limits.** Heavy automated use can lead to HTTP 403/429 responses. A guard paces live requests (at most 15 pages a minute), and after a 403/429 it pauses all live Baseball Reference requests for 30 minutes (doubling on repeats, up to 4 hours). Team batting and pitching use the saved season tables where possible to avoid live requests.
- **Free-tier Gemini quotas.** The free tier limits requests per minute and per day. The 120-run comparison can exceed the daily limit, in which case it stops and resumes after the quota resets.
- **Data scope.** Nothing before 2008, no postseason totals in leaderboards, no rosters, contracts, injuries, trades or schedules.
- **Estimates and proxies.** Sprint speed and swing speed are proxies for physical decline, expected stats do not credit defense or park effects, and defensive metrics are noisy over one season. Tools return these caveats and the assistant is instructed to pass them on.
- **Model behavior.** The model can still over-call tools, pick a different tool than expected, or occasionally state a number no tool returned. The evaluation measures exactly this.

## Tech stack

Python · Google Colab · [google-genai](https://github.com/googleapis/python-genai) (Gemini 3.5 and 3.1 Flash-Lite) · [pybaseball](https://github.com/jldbc/pybaseball) · pandas · [Gradio](https://www.gradio.app/)

## Project files

| File | Purpose |
|---|---|
| `CMPE_259_Project.ipynb` | The whole project: setup, tools, assistant, app and evaluation |
| `BALLPARK_QUERIES.csv` | The 30-question evaluation set |
| `BALLPARK_SAFETY_QUERIES.csv` | Safety and refusal test questions |
| `BALLPARK_SECURITY_QUERIES.csv` | Prompt-injection and security test questions |

## Acknowledgments

Data from [Baseball Savant](https://baseballsavant.mlb.com/) and [Baseball Reference](https://www.baseball-reference.com/), accessed through [pybaseball](https://github.com/jldbc/pybaseball). Please follow each site's terms of use and rate limits.

## License

*Add a license here (for example MIT), or remove this section.*
