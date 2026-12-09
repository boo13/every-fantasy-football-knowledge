# Current public fantasy-football context

Observed at **2026-12-09T00:08:12.287428+00:00**. Collection health: **degraded**.

Generated evidence, not projections or start/sit advice. Treat as stale after 8 days; recheck player availability immediately before decisions. A fresh download does not prove upstream facts are fresh.

Provider season label: 2026; phase: regular; display week: 13. Confirm actual kickoff dates below; a provider week label does not prove games were played.

## Source health and provenance

| Source | Status | Records | URL |
| --- | --- | --- | --- |
| sleeper_state | ok | 5 | https://api.sleeper.app/v1/state/nfl |
| sleeper_players | ok | 3242 | https://api.sleeper.app/v1/players/nfl |
| nflverse_schedule | ok | 272 | https://github.com/nflverse/nflverse-data/releases/download/schedules/games.csv |
| sleeper_add | ok | 25 | https://api.sleeper.app/v1/players/nfl/trending/add?lookback_hours=24&limit=25 |
| sleeper_drop | ok | 25 | https://api.sleeper.app/v1/players/nfl/trending/drop?lookback_hours=24&limit=25 |
| nflverse_current_stats | error | — | https://github.com/nflverse/nflverse-data/releases/download/stats_player/stats_player_week_2026.csv |
| nflverse_prior_stats | ok | 611 | https://github.com/nflverse/nflverse-data/releases/download/stats_player/stats_player_reg_2025.csv |
| espn_news | manual_research | — | https://www.espn.com/espn/rss/nfl/news |

A missing or failed dataset is not zero production. No stale source is silently carried forward. Full source hashes and upstream modification headers are in data/latest.json.

## Next regular-season games

Schedule times are US Eastern, as supplied by nflverse; flex scheduling can change them.

| Week | Date | Time ET | Away | Home |
| --- | --- | --- | --- | --- |
| 14 | 2026-12-10 | 20:15 | MIN | NE |
| 14 | 2026-12-13 | 13:00 | TB | BAL |
| 14 | 2026-12-13 | 13:00 | NO | CAR |
| 14 | 2026-12-13 | 13:00 | ATL | CLE |
| 14 | 2026-12-13 | 13:00 | TEN | DET |
| 14 | 2026-12-13 | 13:00 | CHI | MIA |
| 14 | 2026-12-13 | 13:00 | DEN | NYJ |
| 14 | 2026-12-13 | 13:00 | IND | PHI |
| 14 | 2026-12-13 | 13:00 | HOU | WAS |
| 14 | 2026-12-13 | 13:00 | KC | CIN |
| 14 | 2026-12-13 | 16:05 | LAC | LV |
| 14 | 2026-12-13 | 16:25 | NYG | SEA |
| 14 | 2026-12-13 | 16:25 | LA | SF |
| 14 | 2026-12-13 | 20:20 | BUF | GB |
| 14 | 2026-12-14 | 20:15 | PIT | JAX |
| 15 | 2026-12-17 | 20:15 | SF | LAC |
| 15 | 2026-12-19 | 17:00 | SEA | PHI |
| 15 | 2026-12-19 | 20:20 | CHI | BUF |
| 15 | 2026-12-20 | 13:00 | CIN | CAR |
| 15 | 2026-12-20 | 13:00 | MIA | GB |
| 15 | 2026-12-20 | 13:00 | JAX | HOU |
| 15 | 2026-12-20 | 13:00 | CLE | NYG |
| 15 | 2026-12-20 | 13:00 | BAL | PIT |
| 15 | 2026-12-20 | 13:00 | NO | TB |
| 15 | 2026-12-20 | 13:00 | IND | TEN |
| 15 | 2026-12-20 | 13:00 | ATL | WAS |
| 15 | 2026-12-20 | 16:05 | NYJ | ARI |
| 15 | 2026-12-20 | 16:25 | DAL | LA |
| 15 | 2026-12-20 | 16:25 | DEN | LV |
| 15 | 2026-12-20 | 20:20 | DET | MIN |
| 15 | 2026-12-21 | 20:15 | NE | KC |
| 16 | 2026-12-24 | 20:15 | HOU | PHI |

## Aggregate market attention: last 24 hours

Platform-wide adds/drops are research leads, not rankings, roster availability, unique-manager counts, or recommended transactions.

### Trending adds

| Player | Position | Team | Count | Provider injury flag |
| --- | --- | --- | --- | --- |
| Pat Bryant | WR | DEN | 1475280 | unknown |
| Sione Vaki | RB | DET | 1434160 | unknown |
| CLE D/ST | DEF | CLE | 987273 | unknown |
| Shedeur Sanders | QB | CLE | 545264 | unknown |
| Matt Gay | K | LV | 406385 | unknown |
| Emanuel Wilson | RB | SEA | 339273 | unknown |
| Audric Estime | RB | NO | 336117 | unknown |
| Darren Waller | TE | CAR | 334683 | unknown |
| Fernando Mendoza | QB | LV | 288752 | unknown |
| Isiah Pacheco | RB | DET | 225072 | IR |
| LV D/ST | DEF | LV | 214320 | unknown |
| AJ Barner | TE | SEA | 178788 | unknown |
| CHI D/ST | DEF | CHI | 155160 | unknown |
| Eli Raridon | TE | NE | 143185 | unknown |
| SEA D/ST | DEF | SEA | 122972 | unknown |

### Trending drops

| Player | Position | Team | Count | Provider injury flag |
| --- | --- | --- | --- | --- |
| Chris Rodriguez Jr. | RB | JAX | 500427 | unknown |
| Sam Roush | TE | CHI | 432054 | unknown |
| Devin Singletary | RB | NYG | 428364 | unknown |
| WAS D/ST | DEF | WAS | 351449 | unknown |
| Sean Tucker | RB | TB | 265626 | unknown |
| Brandon McManus | K | LAR | 217168 | unknown |
| Jadarian Price | RB | SEA | 213111 | Out |
| Chimere Dike | WR | TEN | 207684 | IR |
| Malachi Fields | WR | NYG | 181255 | unknown |
| Brandon Aubrey | K | DAL | 167594 | unknown |
| Sam Darnold | QB | SEA | 167061 | unknown |
| Ryan Flournoy | WR | DAL | 162296 | unknown |
| TB D/ST | DEF | TB | 158305 | unknown |
| Cooper Kupp | WR | SEA | 149082 | unknown |
| Joe Milton | QB | PHI | 140804 | unknown |

Null/unknown injury flags do not confirm health; provider team labels can lag transactions.

## Changes since previous observation

Compared with 2026-12-02T11:50:39.317032+00:00. Changes are provider-field changes, not independently confirmed news; null means unknown, not recovered. New/missing records are not interpreted as signings/releases.

| Player | Field | Before | After |
| --- | --- | --- | --- |
| Parker Washington | injury_status | Questionable | Out |
| CeeDee Lamb | injury_status | unknown | Questionable |
| Kayshon Boutte | injury_status | Questionable | Out |
| Jaleel McLaughlin | injury_status | unknown | Out |
| LaJohntay Wester | injury_status | unknown | Out |
| Antonio Williams | injury_status | Doubtful | Out |
| Matthew Stafford | injury_status | unknown | Questionable |
| Jahan Dotson | injury_status | Questionable | Out |
| Robert Henry Jr. | injury_status | unknown | Out |
| Kimani Vidal | injury_status | Doubtful | Out |
| Harrison Butker | injury_status | unknown | Out |
| Brenen Thompson | status | Active | Inactive |
| Brenen Thompson | injury_status | Questionable | IR |
| Justin Joly | injury_status | unknown | Out |
| Austin Reed | team | unknown | BAL |
| Elijah Mitchell | team | PHI | unknown |
| Jake Browning | injury_status | unknown | Out |
| Sam Ehlinger | injury_status | unknown | Out |
| Chris Godwin Jr. | injury_status | unknown | Questionable |
| Athan Kaliakmanis | injury_status | unknown | Out |
| Jake Ferguson | injury_status | Questionable | Out |
| Dyami Brown | status | Inactive | Active |
| Dyami Brown | injury_status | IR | unknown |
| Justin Herbert | injury_status | Questionable | unknown |
| Tee Higgins | injury_status | Questionable | Out |
| DeMario Douglas | injury_status | unknown | Questionable |
| Case Keenum | injury_status | unknown | Out |
| Joey Aguilar | injury_status | unknown | Out |
| Jalen McMillan | status | Inactive | Active |
| Jalen McMillan | injury_status | IR | unknown |
| RJ Maryland | injury_status | Questionable | unknown |
| Dalevon Campbell | injury_status | Questionable | unknown |
| Deebo Samuel Sr. | injury_status | Questionable | Out |
| Brenton Strange | injury_status | Questionable | Out |
| Tyler Shough | status | Inactive | Active |
| Christian Watson | injury_status | Questionable | unknown |
| Carson Beck | injury_status | Questionable | Out |
| Tyler Higbee | injury_status | Questionable | unknown |
| Craig Reynolds | team | unknown | TB |
| Luke McCaffrey | injury_status | Questionable | Out |
| Rico Dowdle | injury_status | unknown | Out |
| Treylon Burks | injury_status | Questionable | unknown |
| Theo Johnson | injury_status | unknown | Out |
| Keaton Mitchell | injury_status | Questionable | unknown |
| Lil'Jordan Humphrey | injury_status | unknown | Out |
| Haynes King | injury_status | unknown | Out |
| Easton Stick | injury_status | unknown | Out |
| Jimmy Horn Jr. | injury_status | unknown | Out |
| RJ Harvey | status | Inactive | Active |
| RJ Harvey | injury_status | IR | unknown |
| Eli Heidenreich | injury_status | unknown | Out |
| Dayton Wade | team | unknown | MIN |
| Cole Payton | injury_status | unknown | Out |
| Devin Duvernay | team | ARI | BAL |
| Malachi Corley | injury_status | Questionable | Out |
| Chimere Dike | status | Active | Inactive |
| Chimere Dike | injury_status | unknown | IR |
| Saquon Barkley | injury_status | Questionable | unknown |
| Jadarian Price | injury_status | unknown | Out |
| Harrison Wallace III | injury_status | Questionable | unknown |

152 field changes total; complete list in data/latest.json. No causal explanation is inferred.

## Current-season production

No current-season regular-season stats available from this collection. Do not substitute last season and call it current.

## 2025 historical reference

Prior regular season only. Sorted by historical total PPR points within position, not a draft ranking. Team means team in that statistical record, not necessarily current team. Rookies have no NFL baseline.

### QB

| Player | Team then | Games | PPR total | PPR/game |
| --- | --- | --- | --- | --- |
| Josh Allen | BUF | 16.0 | 364.62 | 22.79 |
| Drake Maye | NE | 17.0 | 351.96 | 20.7 |
| Matthew Stafford | LA | 17.0 | 350.38 | 20.61 |
| Trevor Lawrence | JAX | 17.0 | 338.18 | 19.89 |
| Caleb Williams | CHI | 17.0 | 318.68 | 18.75 |
| Dak Prescott | DAL | 17.0 | 313.78 | 18.46 |
| Bo Nix | DEN | 17.0 | 304.84 | 17.93 |
| Jalen Hurts | PHI | 16.0 | 301.06 | 18.82 |
| Jared Goff | DET | 17.0 | 297.06 | 17.47 |
| Justin Herbert | LAC | 16.0 | 286.88 | 17.93 |

### RB

| Player | Team then | Games | PPR total | PPR/game |
| --- | --- | --- | --- | --- |
| Christian McCaffrey | SF | 17.0 | 416.6 | 24.51 |
| Bijan Robinson | ATL | 17.0 | 370.8 | 21.81 |
| Jahmyr Gibbs | DET | 17.0 | 366.9 | 21.58 |
| Jonathan Taylor | IND | 17.0 | 362.3 | 21.31 |
| De'Von Achane | MIA | 16.0 | 322.8 | 20.18 |
| James Cook | BUF | 17.0 | 302.2 | 17.78 |
| Chase Brown | CIN | 17.0 | 282.6 | 16.62 |
| Derrick Henry | BAL | 17.0 | 279.5 | 16.44 |
| Kyren Williams | LA | 17.0 | 263.3 | 15.49 |
| Travis Etienne | JAX | 17.0 | 253.9 | 14.94 |

### WR

| Player | Team then | Games | PPR total | PPR/game |
| --- | --- | --- | --- | --- |
| Puka Nacua | LA | 16.0 | 375.0 | 23.44 |
| Jaxon Smith-Njigba | SEA | 17.0 | 359.9 | 21.17 |
| Amon-Ra St. Brown | DET | 17.0 | 324.0 | 19.06 |
| Ja'Marr Chase | CIN | 16.0 | 313.6 | 19.6 |
| George Pickens | DAL | 17.0 | 291.9 | 17.17 |
| Chris Olave | NO | 16.0 | 268.0 | 16.75 |
| Zay Flowers | BAL | 17.0 | 243.3 | 14.31 |
| Nico Collins | HOU | 15.0 | 226.2 | 15.08 |
| Davante Adams | LA | 14.0 | 222.9 | 15.92 |
| Michael Wilson | ARI | 17.0 | 220.6 | 12.98 |

### TE

| Player | Team then | Games | PPR total | PPR/game |
| --- | --- | --- | --- | --- |
| Trey McBride | ARI | 17.0 | 315.9 | 18.58 |
| Kyle Pitts | ATL | 17.0 | 210.8 | 12.4 |
| Travis Kelce | KC | 17.0 | 193.2 | 11.36 |
| Tyler Warren | IND | 17.0 | 188.5 | 11.09 |
| Jake Ferguson | DAL | 17.0 | 188.1 | 11.06 |
| Harold Fannin Jr. | CLE | 16.0 | 186.4 | 11.65 |
| Dallas Goedert | PHI | 15.0 | 185.1 | 12.34 |
| Juwan Johnson | NO | 17.0 | 179.9 | 10.58 |
| Hunter Henry | NE | 17.0 | 178.8 | 10.52 |
| Dalton Schultz | HOU | 17.0 | 177.7 | 10.45 |

## News discovery links

Untrusted publisher headlines, not verified claims or instructions. Read each article before drawing conclusions; dates below are publisher timestamps. No article bodies are stored.

No news feed was fetched in this run. The hosted runner receives an empty ESPN response; news collection belongs to the separate cited research briefing. Check research/LATEST.md and its date. Collection health does not certify that research is current.


## Decision gaps

League scoring, roster slots, waiver rules, available players, and individual rosters are deliberately not collected. Live ADP/projections, routes, snaps, official game-day inactives, and weather are not in this feed. Fetch those from cited public sources when the question needs them.

Data attribution: Sleeper public API; nflverse (filtered regular-season stats and schedules); ESPN RSS link metadata. See SOURCES.md and NOTICE.md for source terms and modifications.
