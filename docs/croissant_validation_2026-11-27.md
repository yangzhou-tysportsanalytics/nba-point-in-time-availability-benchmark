# CROISSANT VALIDATION REPORT
================================================================================
## VALIDATION RESULTS
--------------------------------------------------------------------------------
Starting validation for file: croissant.json
### JSON Format Validation
✓
The URL returned valid JSON.
### Croissant Schema Validation
✓
The dataset passes Croissant validation.
### Responsible AI Metadata
✓
All required Responsible AI metadata fields are present.
### Records Generation Test (Optional)
✓
Record set 'games' passed validation.
Record set 'status_table' passed validation.
## JSON-LD REFERENCE
================================================================================
```json
{
  "@context": {
    "@language": "en",
    "@vocab": "https://schema.org/",
    "sc": "https://schema.org/",
    "cr": "http://mlcommons.org/croissant/",
    "rai": "http://mlcommons.org/croissant/RAI/",
    "dct": "http://purl.org/dc/terms/",
    "prov": "http://www.w3.org/ns/prov#",
    "citeAs": "cr:citeAs",
    "column": "cr:column",
    "conformsTo": "dct:conformsTo",
    "data": {
      "@id": "cr:data",
      "@type": "@json"
    },
    "dataType": {
      "@id": "cr:dataType",
      "@type": "@vocab"
    },
    "equivalentProperty": "cr:equivalentProperty",
    "examples": {
      "@id": "cr:examples",
      "@type": "@json"
    },
    "extract": "cr:extract",
    "field": "cr:field",
    "fileObject": "cr:fileObject",
    "fileProperty": "cr:fileProperty",
    "fileSet": "cr:fileSet",
    "format": "cr:format",
    "includes": "cr:includes",
    "isLiveDataset": "cr:isLiveDataset",
    "jsonPath": "cr:jsonPath",
    "key": "cr:key",
    "md5": "cr:md5",
    "parentField": "cr:parentField",
    "path": "cr:path",
    "recordSet": "cr:recordSet",
    "references": "cr:references",
    "regex": "cr:regex",
    "repeated": "cr:repeated",
    "replace": "cr:replace",
    "samplingRate": "cr:samplingRate",
    "separator": "cr:separator",
    "source": "cr:source",
    "subField": "cr:subField",
    "transform": "cr:transform",
    "@base": "cr_base_iri/"
  },
  "@type": "sc:Dataset",
  "conformsTo": "http://mlcommons.org/croissant/1.1",
  "name": "PIT-Avail",
  "description": "Point-in-time NBA player availability, 2021-22 to 2025-26: a game-level benchmark with a compliant pregame availability feature (official injury report at a fixed cutoff, timed by the printed report time) and leaky versions (post-game participation, whole-season statistics), plus summary tables. Player-level tables are rebuilt locally from public sources with the repository code; source documents are not redistributed.",
  "license": [
    "https://creativecommons.org/licenses/by/4.0/",
    "https://opensource.org/licenses/MIT"
  ],
  "url": "https://anonymous.4open.science/r/nba-point-in-time-availability-benchmark-B045",
  "version": "1.0.0",
  "datePublished": "2026-09-22",
  "citeAs": "PIT-Avail: a point-in-time NBA player availability benchmark, version 1.0.0. Accompanies \"Who Was Really Out? A Point-in-Time NBA Availability Benchmark, and What It Says About Hindsight\" (under review). https://anonymous.4open.science/r/nba-point-in-time-availability-benchmark-B045",
  "creator": {
    "@type": "sc:Organization",
    "name": "Anonymised for review"
  },
  "keywords": [
    "NBA",
    "injury reports",
    "point-in-time data",
    "information leakage",
    "sports forecasting",
    "benchmark"
  ],
  "rai:dataCollection": "Official NBA injury-report PDFs (league public URL, SHA-256 listed) and a CC0 Kaggle box-score dataset (version 515). The released tables cover the regular seasons 2021-22 through 2025-26; the status table covers 2023-24 through 2025-26.",
  "rai:dataLimitations": "Rosters approximate (box appearances only in the public build); some games missing from the box-score source; no betting lines; leaky columns are post-game or look-ahead by construction and must not be used as pregame features.",
  "rai:personalSensitiveInformation": "Injury reasons published by the league about professional players; no private data added.",
  "rai:dataCollectionType": "Others. Public documents retrieved by an automated collector (the league's own injury-report PDFs) together with a CC0 third-party box-score dataset; the released columns are computations over them. Nothing is synthetic, and no human annotation was commissioned.",
  "rai:dataCollectionRawData": "Official NBA injury-report PDFs, retrieved with their first-retrieval times, and a CC0 Kaggle box-score dataset (version 515) for participation and final margins. The PDFs are not redistributed; the identifier and SHA-256 hash of every file read are released in league/public/sources.csv and league/public/sources_late_window.csv, so a rebuilder can fetch them and verify that they are the same files.",
  "rai:dataCollectionTimeFrame": "2021-10-19/2026-04-12",
  "rai:dataCollectionMissingData": "98 team-games have no report at either cutoff. Games where either team's block is missing at the chosen cutoff carry any_block_missing, so they can be dropped. The public build has 6,146 of the main build's 6,153 games: the box-score source lacks 5 rescheduled 2024-25 games and 2 more have no box score.",
  "rai:dataPreprocessingProtocol": "Report PDFs are parsed into one row per listed player per report, carrying the status and the time printed on the report. A team-game takes the report printed last before its cutoff, six hours before tip-off, or 90 minutes where no six-hour report exists. An absent player is charged his reference minutes, his share of the team's 240 minutes over recent games, times his box-score efficiency per minute before the cutoff; a team-game's feature is the home total minus the away total. The released columns are those differences: F1 reads the report as it stood at the cutoff, F2 to F4 read information that was not available then.",
  "rai:dataUseCases": "Intended for testing whether a forecasting pipeline uses only information available at its decision time. The compliant column F1 and the leaky columns F2 to F4 differ only in what they say about availability, so a model scored on both shows how much of its measured accuracy came from information it would not have had. Not intended for inference about any individual's health, and not for betting advice: the released tables carry no betting lines.",
  "rai:dataBiases": "The public build approximates each roster from box-score appearances with no transaction log, so a player who has left a team stays on its roster until he appears for another team. That raises the leaky F2 feature relative to the main build by about 0.3 to 0.5 \"did not play\" rotation players per team-game, and the share of not-listed players who played reads 58.9% here against 70.6% in the main build. Minutes in the box-score source are whole numbers before 2024-25. Coverage is one league and five seasons, and the accompanying estimates vary across seasons, so a figure estimated on one season need not carry to another.",
  "rai:dataSocialImpact": "The tables hold health-related statuses that the league itself publishes about professional athletes. No private information is added, and the player level, which names individuals, is not distributed. The foreseeable misuses are treating these columns as medical information about an individual, and using the leaky columns as though they had been available before tip-off, which overstates what a forecast can do. Both are stated in the datasheet and in the field-level timing labels.",
  "rai:dataReleaseMaintenancePlan": "Version 1.0.0 of the tables, released with the datasheet, the data dictionary, the source inventories, and the code and tests that rebuild them. ANALYSIS_HISTORY.md records what was planned before each result was known. During blind review the repository is served through an anonymised mirror; a permanent archive with a DOI is deposited on acceptance.",
  "rai:hasSyntheticData": false,
  "prov:wasDerivedFrom": [
    "https://ak-static.cms.nba.com/referee/injury/",
    "https://www.kaggle.com/datasets/eoinamoore/historical-nba-data-and-player-box-scores"
  ],
  "prov:wasGeneratedBy": "Collection. 23,485 official injury-report PDFs were retrieved between August and September 2026 from the league URL above, covering every game day from October 2021 to April 2026: for each day, every file from midnight Eastern to 90 minutes before the last tip-off, hourly and, from 22 December 2025, quarter-hourly. Each file is recorded with its first-retrieval time, and the SHA-256 of each of the 23,472 files behind a parsed row or team block is published in league/public/sources.csv; league/scripts/fetch_sources.py re-fetches them and verifies every hash. Box scores, final margins and scheduled tip-off times come from the pinned Kaggle dataset (version 515, CC0); nothing is fetched from ESPN or stats.nba.com. Geographic scope: all 30 NBA teams, United States and Canada. Preprocessing. PDFs are parsed by a column-position parser into one row per listed player per report; each report is timed by the as-of time printed in its header rather than by its file name. Duplicate rows are removed per report, game, team and player; a team block counts as filed only if a player row is printed; players the parser attributes to the wrong team are detected by a last-known-team rule and dropped. A team-game takes the report printed last at least six hours before scheduled tip-off, or 90 minutes before where no six-hour report exists. The raw PDFs are left unchanged. league/scripts/rebuild.py and its tests reproduce every released table. Annotation and quality control. No labels were commissioned: the statuses are the league's own and the released columns are computations over them. Automated gates check parsing, and two manual checks were run. Two independent review agents read 39 team-games of 2021-22 and 2022-23 from the PDF images: all 39 Out lists and all 172 player statuses agreed. A human audit of 80 team-games found one parser defect on 2026-09-23, where a reason continuing at the top of a page was attached to the wrong row; the parser was fixed and the whole series re-parsed, which left rows and statuses identical, corrected reason text on 22,518 report rows (1.19%), changed reason_class on 14 rows and changed no estimate in the accompanying paper (results/paper2_parse_verify.json).",
  "distribution": [
    {
      "@type": "cr:FileObject",
      "@id": "bench_games_public",
      "name": "bench_games_public",
      "description": "Game-level benchmark, one row per game",
      "contentUrl": "https://anonymous.4open.science/api/repo/nba-point-in-time-availability-benchmark-B045/file/data/bench_games_public.csv",
      "encodingFormat": "text/csv",
      "sha256": "b4577219e55821d10e22bfa4fc1707098a41dbe6255baafc1ea6d182f128d579"
    },
    {
      "@type": "cr:FileObject",
      "@id": "status_table_public",
      "name": "status_table_public",
      "description": "Pregame status versus play, 2023-24 to 2025-26",
      "contentUrl": "https://anonymous.4open.science/api/repo/nba-point-in-time-availability-benchmark-B045/file/data/status_table_public.csv",
      "encodingFormat": "text/csv",
      "sha256": "7cc1323a1b0a0526aeb048e0d2141060fd839a512f53130ca1631e94548c2351"
    }
  ],
  "recordSet": [
    {
      "@type": "cr:RecordSet",
      "@id": "games",
      "name": "games",
      "description": "Benchmark rows; evaluation: rolling origin, each of 2022-23 to 2025-26 as the holdout in turn trained on all earlier seasons and pooled, on the games where both teams filed six hours out, excluding any_block_missing; headline metrics RMSE(F0) - RMSE(F1) and RMSE(F1) - RMSE(F2) on margin",
      "field": [
        {
          "@type": "cr:Field",
          "@id": "games/game_id",
          "name": "game_id",
          "description": "NBA game id",
          "dataType": "sc:Text",
          "source": {
            "fileObject": {
              "@id": "bench_games_public"
            },
            "extract": {
              "column": "game_id"
            }
          }
        },
        {
          "@type": "cr:Field",
          "@id": "games/season_year",
          "name": "season_year",
          "description": "Season, labelled by the year it ends (2026 = 2025-26)",
          "dataType": "sc:Integer",
          "source": {
            "fileObject": {
              "@id": "bench_games_public"
            },
            "extract": {
              "column": "season_year"
            }
          }
        },
        {
          "@type": "cr:Field",
          "@id": "games/game_date_et",
          "name": "game_date_et",
          "description": "Game date, US Eastern (MM/DD/YYYY)",
          "dataType": "sc:Text",
          "source": {
            "fileObject": {
              "@id": "bench_games_public"
            },
            "extract": {
              "column": "game_date_et"
            }
          }
        },
        {
          "@type": "cr:Field",
          "@id": "games/home",
          "name": "home",
          "description": "Home team (NBA abbreviation)",
          "dataType": "sc:Text",
          "source": {
            "fileObject": {
              "@id": "bench_games_public"
            },
            "extract": {
              "column": "home"
            }
          }
        },
        {
          "@type": "cr:Field",
          "@id": "games/away",
          "name": "away",
          "description": "Away team (NBA abbreviation)",
          "dataType": "sc:Text",
          "source": {
            "fileObject": {
              "@id": "bench_games_public"
            },
            "extract": {
              "column": "away"
            }
          }
        },
        {
          "@type": "cr:Field",
          "@id": "games/margin",
          "name": "margin",
          "description": "Target: home points minus away points (final, overtime included)",
          "dataType": "sc:Float",
          "source": {
            "fileObject": {
              "@id": "bench_games_public"
            },
            "extract": {
              "column": "margin"
            }
          }
        },
        {
          "@type": "cr:Field",
          "@id": "games/any_block_missing",
          "name": "any_block_missing",
          "description": "True if either team had no submitted report at the cutoff (excluded from the benchmark)",
          "dataType": "sc:Boolean",
          "source": {
            "fileObject": {
              "@id": "bench_games_public"
            },
            "extract": {
              "column": "any_block_missing"
            }
          }
        },
        {
          "@type": "cr:Field",
          "@id": "games/strength_diff",
          "name": "strength_diff",
          "description": "Pregame control: home minus away average margin over the previous 10 games",
          "dataType": "sc:Float",
          "source": {
            "fileObject": {
              "@id": "bench_games_public"
            },
            "extract": {
              "column": "strength_diff"
            }
          }
        },
        {
          "@type": "cr:Field",
          "@id": "games/rest_diff",
          "name": "rest_diff",
          "description": "Pregame control: home minus away rest days (capped at 3)",
          "dataType": "sc:Float",
          "source": {
            "fileObject": {
              "@id": "bench_games_public"
            },
            "extract": {
              "column": "rest_diff"
            }
          }
        },
        {
          "@type": "cr:Field",
          "@id": "games/n_out_pre_h",
          "name": "n_out_pre_h",
          "description": "Home reference-rotation players reported Out at the cutoff (pregame)",
          "dataType": "sc:Integer",
          "source": {
            "fileObject": {
              "@id": "bench_games_public"
            },
            "extract": {
              "column": "n_out_pre_h"
            }
          }
        },
        {
          "@type": "cr:Field",
          "@id": "games/n_out_pre_a",
          "name": "n_out_pre_a",
          "description": "Away reference-rotation players reported Out at the cutoff (pregame)",
          "dataType": "sc:Integer",
          "source": {
            "fileObject": {
              "@id": "bench_games_public"
            },
            "extract": {
              "column": "n_out_pre_a"
            }
          }
        },
        {
          "@type": "cr:Field",
          "@id": "games/n_out_real_h",
          "name": "n_out_real_h",
          "description": "Home reference-rotation players who did not play (POST-GAME; leakage)",
          "dataType": "sc:Integer",
          "source": {
            "fileObject": {
              "@id": "bench_games_public"
            },
            "extract": {
              "column": "n_out_real_h"
            }
          }
        },
        {
          "@type": "cr:Field",
          "@id": "games/n_out_real_a",
          "name": "n_out_real_a",
          "description": "Away reference-rotation players who did not play (POST-GAME; leakage)",
          "dataType": "sc:Integer",
          "source": {
            "fileObject": {
              "@id": "bench_games_public"
            },
            "extract": {
              "column": "n_out_real_a"
            }
          }
        },
        {
          "@type": "cr:Field",
          "@id": "games/F1_diff",
          "name": "F1_diff",
          "description": "Compliant: absence value of players reported Out at the cutoff, home minus away (efficiency points)",
          "dataType": "sc:Float",
          "source": {
            "fileObject": {
              "@id": "bench_games_public"
            },
            "extract": {
              "column": "F1_diff"
            }
          }
        },
        {
          "@type": "cr:Field",
          "@id": "games/F2_diff",
          "name": "F2_diff",
          "description": "LEAKY (post-game): absence value of players who did not play, home minus away",
          "dataType": "sc:Float",
          "source": {
            "fileObject": {
              "@id": "bench_games_public"
            },
            "extract": {
              "column": "F2_diff"
            }
          }
        },
        {
          "@type": "cr:Field",
          "@id": "games/F3_diff",
          "name": "F3_diff",
          "description": "LEAKY (look-ahead): F1 players valued with whole-season efficiency, home minus away",
          "dataType": "sc:Float",
          "source": {
            "fileObject": {
              "@id": "bench_games_public"
            },
            "extract": {
              "column": "F3_diff"
            }
          }
        },
        {
          "@type": "cr:Field",
          "@id": "games/F4_diff",
          "name": "F4_diff",
          "description": "LEAKY (both): did-not-play players valued with whole-season efficiency, home minus away",
          "dataType": "sc:Float",
          "source": {
            "fileObject": {
              "@id": "bench_games_public"
            },
            "extract": {
              "column": "F4_diff"
            }
          }
        }
      ]
    },
    {
      "@type": "cr:RecordSet",
      "@id": "status_table",
      "name": "status_table",
      "description": "Summary table (public build)",
      "field": [
        {
          "@type": "cr:Field",
          "@id": "status_table/status",
          "name": "status",
          "description": "Pregame status at the cutoff (Out, Doubtful, Questionable, Probable, Available, not_listed)",
          "dataType": "sc:Text",
          "source": {
            "fileObject": {
              "@id": "status_table_public"
            },
            "extract": {
              "column": "status"
            }
          }
        },
        {
          "@type": "cr:Field",
          "@id": "status_table/player_games",
          "name": "player_games",
          "description": "Roster player-games with this status, 2023-24 to 2025-26",
          "dataType": "sc:Integer",
          "source": {
            "fileObject": {
              "@id": "status_table_public"
            },
            "extract": {
              "column": "player_games"
            }
          }
        },
        {
          "@type": "cr:Field",
          "@id": "status_table/played_pct",
          "name": "played_pct",
          "description": "Percent of those player-games in which the player played",
          "dataType": "sc:Float",
          "source": {
            "fileObject": {
              "@id": "status_table_public"
            },
            "extract": {
              "column": "played_pct"
            }
          }
        },
        {
          "@type": "cr:Field",
          "@id": "status_table/share_of_lost_ref_minutes_pct",
          "name": "share_of_lost_ref_minutes_pct",
          "description": "Percent of reference minutes lost to absent rotation players that fall in this status",
          "dataType": "sc:Float",
          "source": {
            "fileObject": {
              "@id": "status_table_public"
            },
            "extract": {
              "column": "share_of_lost_ref_minutes_pct"
            }
          }
        }
      ]
    }
  ]
}
```