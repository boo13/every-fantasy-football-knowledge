# Current public fantasy-football context

Observed at **2026-12-02T11:50:39.317032+00:00**. Collection health: **degraded**.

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
| 13 | 2026-12-03 | 20:15 | KC | LA |
| 13 | 2026-12-06 | 13:00 | DET | ATL |
| 13 | 2026-12-06 | 13:00 | JAX | CHI |
| 13 | 2026-12-06 | 13:00 | CIN | CLE |
| 13 | 2026-12-06 | 13:00 | GB | NO |
| 13 | 2026-12-06 | 13:00 | SF | NYG |
| 13 | 2026-12-06 | 13:00 | LAC | TB |
| 13 | 2026-12-06 | 13:00 | WAS | TEN |
| 13 | 2026-12-06 | 16:05 | PHI | ARI |
| 13 | 2026-12-06 | 16:05 | MIA | DEN |
| 13 | 2026-12-06 | 16:25 | CAR | MIN |
| 13 | 2026-12-06 | 16:25 | BUF | NE |
| 13 | 2026-12-06 | 20:20 | HOU | PIT |
| 13 | 2026-12-07 | 20:15 | DAL | SEA |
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

## Aggregate market attention: last 24 hours

Platform-wide adds/drops are research leads, not rankings, roster availability, unique-manager counts, or recommended transactions.

### Trending adds

| Player | Position | Team | Count | Provider injury flag |
| --- | --- | --- | --- | --- |
| Sam Roush | TE | CHI | 2407580 | unknown |
| Spencer Rattler | QB | NO | 1140528 | unknown |
| Malachi Fields | WR | NYG | 1109480 | unknown |
| Shedeur Sanders | QB | CLE | 821304 | unknown |
| Joe Milton | QB | PHI | 734636 | unknown |
| Konata Mumpfield | WR | LAR | 461556 | unknown |
| Chimere Dike | WR | TEN | 459837 | unknown |
| Jerry Jeudy | WR | CLE | 447210 | unknown |
| Brandon McManus | K | LAR | 436000 | unknown |
| Sam Darnold | QB | SEA | 405615 | unknown |
| AJ Barner | TE | SEA | 353850 | unknown |
| TB D/ST | DEF | TB | 350070 | unknown |
| Jacory Croskey-Merritt | RB | WAS | 330444 | unknown |
| Kyle Pitts Sr. | TE | ATL | 315273 | unknown |
| Will Shipley | RB | PHI | 283270 | unknown |

### Trending drops

| Player | Position | Team | Count | Provider injury flag |
| --- | --- | --- | --- | --- |
| Deshaun Watson | QB | CLE | 962920 | IR |
| Tyler Shough | QB | NO | 959968 | Out |
| Malik Washington | WR | MIA | 727280 | IR |
| WAS D/ST | DEF | WAS | 546266 | unknown |
| JAX D/ST | DEF | JAX | 512562 | unknown |
| NYG D/ST | DEF | NYG | 446108 | unknown |
| Ryan Flournoy | WR | DAL | 402104 | unknown |
| Xavier Hutchinson | WR | HOU | 348978 | unknown |
| Michael Mayer | TE | LV | 344718 | unknown |
| Darren Waller | TE | CAR | 337977 | unknown |
| CLE D/ST | DEF | CLE | 312914 | unknown |
| Mark Andrews | TE | BAL | 296415 | unknown |
| Jason Sanders | K | NYJ | 278825 | unknown |
| Tyler Higbee | TE | LAR | 259686 | Questionable |
| NE D/ST | DEF | NE | 231945 | unknown |

Null/unknown injury flags do not confirm health; provider team labels can lag transactions.

## Changes since previous observation

Compared with 2026-11-24T23:03:09.600565+00:00. Changes are provider-field changes, not independently confirmed news; null means unknown, not recovered. New/missing records are not interpreted as signings/releases.

| Player | Field | Before | After |
| --- | --- | --- | --- |
| Parker Washington | injury_status | unknown | Questionable |
| Jaleel McLaughlin | team | CLE | LAC |
| Behren Morton | injury_status | Out | unknown |
| LaJohntay Wester | team | BAL | NYG |
| Ke'Shawn Williams | team | CIN | ARI |
| Drew Lock | status | Active | Inactive |
| Drew Lock | injury_status | unknown | IR |
| Audric Estime | injury_status | Out | unknown |
| Antonio Williams | injury_status | unknown | Doubtful |
| Noah Gray | injury_status | Questionable | unknown |
| Colston Loveland | injury_status | unknown | Out |
| Jahan Dotson | injury_status | unknown | Questionable |
| Robert Henry Jr. | injury_status | Out | unknown |
| Jauan Jennings | team | MIN | unknown |
| Malik Washington | status | Active | Inactive |
| Malik Washington | injury_status | unknown | IR |
| Sam Darnold | injury_status | Out | unknown |
| Andy Dalton | injury_status | Out | unknown |
| Jason Brownlee | team | TEN | unknown |
| CJ Williams | injury_status | Out | unknown |
| Kimani Vidal | injury_status | unknown | Doubtful |
| Brenen Thompson | injury_status | Out | Questionable |
| Justin Joly | injury_status | Out | unknown |
| Brandin Cooks | team | unknown | SF |
| Daniel Jones | team | unknown | ATL |
| Tua Tagovailoa | team | ATL | unknown |
| Zach Wilson | injury_status | Out | unknown |
| Sam Ehlinger | injury_status | Out | unknown |
| Cooper Rush | team | TB | unknown |
| Athan Kaliakmanis | injury_status | Out | unknown |
| Jake Ferguson | injury_status | Out | Questionable |
| Demarcus Robinson | injury_status | Out | unknown |
| Isaiah Williams | injury_status | Out | unknown |
| Tee Higgins | injury_status | unknown | Questionable |
| Sam LaPorta | injury_status | Questionable | unknown |
| Cameron Ross | team | unknown | KC |
| Case Keenum | injury_status | Out | unknown |
| Aaron Rodgers | team | PIT | unknown |
| Deebo Samuel Sr. | injury_status | unknown | Questionable |
| Brenton Strange | injury_status | unknown | Questionable |
| Tyler Shough | status | Active | Inactive |
| Tyler Shough | injury_status | unknown | Out |
| Christian Watson | injury_status | unknown | Questionable |
| Carson Beck | injury_status | Out | Questionable |
| Tyler Higbee | injury_status | unknown | Questionable |
| Craig Reynolds | team | WAS | unknown |
| Gregory Desrosiers Jr. | injury_status | Out | unknown |
| Luke McCaffrey | injury_status | unknown | Questionable |
| Treylon Burks | injury_status | unknown | Questionable |
| Chris Bell | injury_status | Questionable | unknown |
| Tyler Badie | status | Inactive | Active |
| Tyler Badie | injury_status | IR | unknown |
| Lil'Jordan Humphrey | injury_status | Out | unknown |
| Woody Marks | injury_status | Out | unknown |
| Haynes King | injury_status | Out | unknown |
| Easton Stick | injury_status | Out | unknown |
| Eli Heidenreich | injury_status | Out | unknown |
| Cole Payton | injury_status | Out | unknown |
| Derrick Henry | injury_status | Questionable | unknown |
| Andrei Iosivas | status | Inactive | Active |

156 field changes total; complete list in data/latest.json. No causal explanation is inferred.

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
