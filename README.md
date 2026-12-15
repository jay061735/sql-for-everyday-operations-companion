# SQL for Everyday Operations — companion 1.0.0

48 exercises and eight checkpoint extensions. All records are fictional. Keep these disposable practice files separate from real business files. Initial download is required; no account or payment is needed to run the downloaded files. No continuing internet connection is required for the Python route.

[Try a free exercise: Why a SQL JOIN doubles your totals (SQLite)](examples/sql-join-double-counting-sqlite.md).

## First result
1. Extract the ZIP, then open the companion folder. Keep its contents together.
2. Install Python 3.9 or newer if it is not already available, using python.org/downloads. Installation requires an initial download. Python includes sqlite3; no pip packages are needed. SQLite 3.25 or newer is required for the window lessons. Run `SELECT sqlite_version();` to check.
3. Open a terminal in this companion folder. Run `python run_sql.py --reset`, then `python run_sql.py my_query.sql`. Expect `Ready: 6 customers, 6 equipment rows, 7 rentals.`, followed by `customers_total` and `6`.
4. Windows commonly uses `py` instead of `python`; macOS commonly uses `python3`. These native installation workflows have not been executed in this project. Linux/Python execution is the tested route.
5. Open my_query.sql in a plain-text editor. Replace its query with your attempt, save, then rerun it. One statement per file. Check it is not named my_query.sql.txt. Separate templates are in practice/E01.sql through E48.sql. For example: `python run_sql.py practice/E01.sql`.
6. Read one hint at a time in HINT_1.md and HINT_2.md. The answers folder contains solutions and expected outputs; keep it closed until you have tried the task. Copy one statement at a time from answers/solutions.sql, not the whole file.

## Checkpoints
Each checkpoint starts from the base plus only its own changes. For checkpoint 1 run `python run_sql.py --checkpoint-1`, then edit practice/C01.sql and run `python run_sql.py practice/C01.sql`. Substitute numbers 1–8. Briefs and complete reset scripts are in checkpoints/. Answers are in answers/C01.sql through C08.sql and answers/checkpoint_outputs.json. After any checkpoint run `python run_sql.py --reset` before returning to the main exercises. Reset replaces only the five tables in this folder's harbor.db; it preserves query files.

## Recovery
- Missing Python command: try the platform command above or use the optional browser route below.
- Missing query file: open the terminal in the companion folder, check the path and extension, and save your editor file.
- Missing table: run the base reset, or the correct checkpoint reset.
- Misspelled field: compare DATA_DICTIONARY.md. Use single quotes around text; test missing values with IS NULL.
- Wrong but successful result: confirm base versus checkpoint data, dates, status, units and row identity. The expected base receipt total is 22500 cents.
- Corrupt harbor.db: close the runner, rename harbor.db to harbor_old.db, then reset. Keep the old file and your attempts until recovery succeeds. Do not rename a real business database.
- Missing or damaged package files: re-extract a clean copy of the original ZIP into a new folder, then copy only your attempt files from the old folder. Keep a backup of the downloaded ZIP. This edition does not promise recovery without the initial package.

## Optional browser route
Open https://sqlite.org/fiddle/index.html. Its publisher describes it as unsupported. Copy all of reset.sql (or a complete checkpoint reset) into the editor, leave nothing selected, and Run. Replace it with `SELECT COUNT(*) AS customers_total FROM customers;` and Run; the base gives 6. Save attempts locally: browser state can be lost. After its Reset DB operation, run the complete reset script again. Prior project browser checks were limited; the full corrected edition was tested through Python, not every browser/platform.

## File map
- reset.sql, schema.sql, seed.sql, harbor.db: the original database and rebuild inputs.
- source_records.json, columns.json, csv/: all 33 original records and exact names. Empty email cells in base CSVs mean NULL; use SQL or JSON to distinguish NULL from empty text.
- run_sql.py, my_query.sql, practice/: runner and your editable attempts.
- DATA_DICTIONARY.md, EXERCISE_INDEX.md: definitions and current book navigation.
- checkpoints/: eight briefs and independent complete resets.
- HINT_1.md, HINT_2.md, answers/: progressively more help.
- VERSION.txt, CHANGELOG.md, ERRATA.md, SHA256SUMS.json: edition and integrity records.

## Download and errata
Edition: book001-v1.0.0. Download SQL_for_Everyday_Operations_Companion_v1.0.0.zip from https://github.com/jay061735/sql-for-everyday-operations-companion/releases/tag/book001-v1.0.0 . Choose the named companion ZIP, not the automatic Source code archive.
Report an issue at https://github.com/jay061735/sql-for-everyday-operations-companion/issues with the edition, exercise, synthetic data changes, query and observed result. Never include real business data or personal information.

## Permission
See PERMISSION_NOTICE.md. Educational use, modification and redistribution of original companion code/data is permitted with the notice retained.
