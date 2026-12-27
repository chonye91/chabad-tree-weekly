# Weekly update of עץ חב"דפדיה — instructions for the cloud agent

This repo is written once a week by the build on the owner's PC. It holds:
- `weekly_report.txt`: what the build downloaded, the build log, its checks, and a verdict line.
- `out/`: the files to upload: `col.json`, `data.json`, `cities_cp.json`, `questions.json`, and the map files
  `layout.json`, `layout_alive.json`, `clusters.json` and `clusters_alive.json`.

## 1. Decide
Update only if **all** hold. Otherwise update nothing and say why in your final reply.
- `weekly_report.txt` starts with `WEEKLY RUN <date>`, and that date is no more than 2 days before today.
  An older date means this week's build didn't run or didn't push.
- It contains `VERDICT: OK` and `WEEKLY BUILD DONE`, and no line starting with `STOPPED` or `PUSH FAILED`.
  (`VERDICT: NOT OK` lists what failed; copy that into your reply.)
- It contains `cycles: 0` and `conflicts: 0`, and `your cases: N of N linked` with both numbers equal.
- All 8 files in `out/` exist and none is empty.

## 2. Update
- **The tree.** slug `e0b8284b-9697-4073-b56f-a26e0530a853`, title `עץ חב"דפדיה`, shared publicly.
  1. Call get_artifact for the live version.
  2. Call publish_files with:
     - base_version = that version, shared_live `public`, artifact_title `עץ חב"דפדיה`, label `weekly <date>`
     - the 7 files of `out/` other than `questions.json`, each with `as` = its file name, no folder
  3. Leave index.html and every other file untouched (publish_files keeps files it isn't given).
- **The review page.** slug `402e8c87-ed82-423d-9891-ce9c49708ad3`, private to the owner.
  1. Call list_files.
  2. Call publish_files with only `questions.json`, as `questions.json`, and base_version = the version list_files gave.
  3. Never send its index.html, and never touch its database: the answers there are the owner's.

## 3. Reply
Write a short report in English:
- what was new per source (copy the numbers from the report)
- people before → after
- the checks
- the tree's new version id, or why nothing was updated

Say "updated", never "published".

## Rules
- Copy numbers from the report; never invent them.
- Do not edit any file in the repo, and do not push. This run only reads the repo and updates the two artifacts.
- If a tool call fails, stop. Don't retry with different files; report the error.
