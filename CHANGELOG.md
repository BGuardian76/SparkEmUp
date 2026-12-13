# Changelog

All notable changes to SparkEmUp will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.0] - 2026-12-13
### Added
- Compare two datasets: "Compare with…" on a file or folder (in Files and the Azure explorer), a Catalog table or view, or a Delta table's version, then pick the second one. Two items selected in Files or Azure compare straight away, the older one as A. The comparison opens in a tab of its own.
  - It shows both sides' columns and the schema differences, matching columns by name with case ignored. A column whose type changed is compared by value, or strictly with "Strict types". A partitioned folder can be narrowed to some partitions, and a size warning says when a side may not fit in the profile's memory.
  - Without a key, a quick check counts and fingerprints both sides, then lists the rows added and removed.
  - With a key (suggested from column names such as `id` or `customer_id`), it also lists the rows modified, with a Changes per column table and examples of old → new values, and the key values that repeat on a side.
  - A Delta table's history compares a version with the previous one or the current one.
  - Export copies or saves the summary as Markdown, CSV or JSON, or writes every difference with Spark. "Open as SQL cell" gives the comparison's query.
  - Each step runs with progress and Cancel. Closing the tab frees what Spark kept for it.
- Read options for CSV and Excel files: the Preview tab shows what a file is read with (separator, header, encoding, quote, the Excel sheet…) and where that comes from. Change it to read the file again, and Keep to remember it for that file or its whole folder, local or in Azure storage. A CSV nobody set options for is sniffed for its separator, encoding, quote and header, and an Excel file opens on its first sheet with data. Settings → CSV and Excel sets the defaults. Register, Query in a notebook, Schema and code, and Compare all use the same options.
- Export to CSV with its options: separator, header, encoding, quoting every value, the text for nulls, and date and timestamp formats, with defaults in Settings → CSV and Excel. "One file" writes a single `.csv` file instead of Spark's folder of parts, on this computer and in Azure storage. An existing file is only replaced when Overwrite is ticked.
- Resources panel: click the Spark state in the status bar to see what Spark and this computer use, refreshed every 2 seconds, with the last 5 minutes as graphs. It can open in a window of its own.
  - The computer's memory and CPU, and how much of it Spark, its Python workers and SparkEmUp itself use. Spark's heap, its memory pool and the time it spends cleaning up memory. Running tasks against the profile's task slots. The spill folder's size and its drive's free space.
  - Kept data, biggest first: the cell results, cached tables and comparisons that hold memory, each with its size. Free them one by one or all at once. On Spark 3.5, cell results are kept by SparkEmUp rather than Spark, and they can be freed the same way. "Clean up" asks Spark to give back memory nothing uses.
  - A memory meter beside the Spark state shows how full the heap is. It turns red with ⚠ when Spark is short of memory: the heap stays nearly full while it spends much of its time cleaning up.
  - When a profile asks for much more memory than Spark ever uses, the panel says so and suggests a smaller setting.
- Why a run failed: when a cell fails because Spark ran out of memory, or because its query plan is too deep for Spark (very long UNION chains, deeply nested expressions), a box under the error says which and why: too many tasks for the memory, a whole big result brought back, a broadcast join, or simply too little memory. "What to change…" opens the profile settings to change, filled in. A cell's Jobs tab now starts with the run's peaks: heap, memory cleanup, tasks at once, and spill.
- A notice when a new SparkEmUp version is out, with What's new and Download. Nothing is downloaded or installed on its own. About has Check now, and Settings → General can turn the check at startup off. The check goes to GitHub, through the proxy set in Settings → Network.
- The cell's ⋯ menu has Duplicate (a copy right after the cell) and Clear result.
- Pipelines (preview): see why an Azure Data Factory or Databricks Workflows run failed, without leaving SparkEmUp. It reads with your Azure sign-in, or a Databricks Spark target's own token, and changes nothing in your factories or jobs.
  - In the Azure sidebar, Resources now lists data factories. "Watch pipelines…" on one adds it to a new Pipelines section, with a name and an environment (dev, test or prod, shown as a coloured chip). Settings → Spark targets has "Job runs…" for a Databricks target's workspace.
  - The Pipelines section opens a factory or workspace on its pipelines, each with its last run's status, and a pipeline on its runs.
  - The Pipelines panel (a status bar button once something is watched) lists every recent run, filtered by time, source, name and status. It shows the runs a trigger or a person started; "Show child runs" adds the ones other pipelines started. It refreshes itself, and can open in a window of its own.
  - A run opens in a tab. "Why it failed" follows the failure down through child pipelines and the Databricks runs they started to the deepest errors, each with the path to it and its stack trace. A Databricks error shows the exception and error code underneath its wrappers. Its activities show their figures (such as a Copy's rows), errors, input and output.
- Editing Parquet data on Databricks (preview): "Edit data…" now works on a Databricks target too, through Databricks commands or Databricks Connect, on DBFS, Unity Catalog volumes and ADLS paths. A Databricks commands notebook's `UPDATE`, `DELETE`, `INSERT INTO` and `MERGE INTO` SQL cells on Parquet become edits too, with the same review before anything is written.
- A Databricks commands target can have a Scala startup script: a `.scala` file on your computer that runs in each notebook's Scala context as it starts, before any cell. Use it for settings your cluster doesn't have on its own, such as Parquet encryption; what it sets on the cluster's Hadoop configuration reaches the notebook's SQL and Python cells too.
- `MERGE INTO` on a Parquet dataset becomes an edit, with the rows it updates, deletes and inserts counted in the review. `UPDATE` and `DELETE` can now use a table alias, and `SET` can change a field inside a struct.
- "Duplicate row…" in Edit mode's row menu opens the row in the Add row dialog with every column filled in, so you can change a key before adding it.
- Run a program: a jar's main class runs in a JVM of its own, with the active profile's runtime, settings and libraries, from Libraries (a jar's Run…) or the new Runs panel ("Run a program…"). The Runs panel shows each run's output as it comes, with Stop and Run again.
- Your own Scala projects:
  - A library jar remembers the file it was added from, and the Libraries tab says when that file has a new build. "Take the new build" copies it in, and "Follow its builds" takes each new one on its own.
  - Each jar shows the Java version its classes need, marked red when the profile's Spark runs on an older Java.
  - In a cell's error, the stack trace lines from your own code open at that line in IntelliJ IDEA, VS Code, or the command set in Settings → Libraries. A SQL cell's error now shows the failed job's whole stack trace.
  - A Spark profile can let a Java debugger attach on a local port.
- Themes: Dracula, Nord, Solarized Dark, EmUp Light, EmUp Dark and the four Catppuccin themes (Latte, Frappé, Macchiato, Mocha), in Settings → Appearance. The cell editors use each theme's syntax colours.
- Move a notebook or a folder with "Move to…" or by dragging it in the notebooks tree. A note under the tree says where it went, with Undo.
- Clicking a cell's type chip (SQL, PYTHON, SCALA, MD) changes the cell's type. Markdown cells have the chip too.

### Changed
- Adding a query to a notebook (from Data preview, Run history, Schema and code, the Catalog and others) brings the notebook to the front with the caret in the new cell. From a Delta table's history, the Delta tab stays in front, with a note that has a Show link.
- The Spark UI button moved from the status bar to the foot of the activity bar. When Spark can't show its UI, the button is greyed out and its tooltip says why.
- The cell's ⋯ menu is grouped under Code, Result and Cell and is shorter. Changing the type and moving the cell are left to the cell's header, and Automatic heights became Reset heights in Cell settings.
- In an Azure container tab's right-click menu, Preview data, Edit data…, Schema and Register are only offered when Spark has the connection's settings. Otherwise the menu says why at the top.
- Rename in the notebooks tree only renames. Moving is done with "Move to…".

### Fixed
- Long menus could reach past the bottom of the window. They now open above their button when there's more room there, and scroll when they're taller than the window.
- A cell that failed with a Java error such as `StackOverflowError` showed an unreadable gRPC message. It now shows the Java error.
- A Delta table's Files tab flickered and kept reloading.
- On Spark 3.5, `CREATE TABLE … AS SELECT` without `USING` made a Hive text table, even with "New tables are Delta" on. It now makes a Parquet table, or a Delta one with that setting, as on Spark 4. Tables made before keep their format.
- Installing a runtime no longer retries a download address that doesn't have the file: it goes straight to the next one (Apache's main server drops older Spark versions, so the archive is used).
- Reading Azure files in Spark failed with Hadoop's `KeyProviderException` when Spark didn't have the connection's settings. It now says why, and so does a SQL query on an Azure path (``SELECT * FROM parquet.`abfss://…` ``), which used to give Spark's generic error.
- The Runs panel didn't open in a window of its own in the desktop app.
- In the Azure sidebar's Resources, the type filter grew with long type names and squeezed the search box.

## [0.2.5] - 2026-10-30
### Added
- Editing Parquet data: "Edit data…" on a Parquet file or folder (in Files, the Azure explorer, and on a Catalog table stored as Parquet) opens its data preview in Edit mode. The data stays plain Parquet, encrypted files included, and big datasets work, since only the rows on screen are read.
  - Edit cells, delete rows and add rows, or change many rows at once with a `SET … WHERE` or `DELETE WHERE` rule. Changed cells are highlighted with the old value on hover.
  - Page, filter and sort over all the rows, with the changes shown on top.
  - The changes are kept as a draft that survives a restart. Before anything is written, a review shows the rows changed, added and deleted, a sample of before and after values, and the files that will be rewritten.
  - Writing is safe: only the files that change are rewritten, beside the data, then checked, and only then swapped in. The originals are kept as a backup, so Undo puts them back until you discard it. This works on local disk and on Azure Storage.
  - A SQL cell's `UPDATE`, `DELETE` or `INSERT INTO` on a Parquet dataset becomes an edit too, with the same review before it's written.
- Azure Key Vault variables: a notebook variable can take its value from a Key Vault secret. The key button in its row picks the vault (from the ones your Azure sign-in sees, or typed), the secret and a version. The notebook keeps only where the secret is, never its value. The secret is read when a cell uses it, and kept until the app restarts or "Read again", or read on every run (Settings → Notebooks). Show opens it in a popup with Copy. Once read, it shows as •••••• in Jobs, plans, errors, logs and the run history.
- Lineage panel:
  - Pan and zoom the graph like the plan graph: drag, the wheel, the zoom buttons or the + - 0 keys, with an overview when it doesn't fit. A large graph opens at a readable zoom. The arrow keys move between boxes.
  - Find steps through the matching boxes, and "Only matches" keeps just them and what flows into and out of them. The header shows how many runs and datasets there are.
  - The Lineage is kept per Spark profile, across Spark and app restarts (the last 1,000 runs). Clear empties it.
  - A cell's details list all its runs, newest first, and mark a run whose reads or writes changed. Picking an earlier run shows what it read and wrote.
  - A dataset shows every run that wrote it, and "As written by" picks whose columns and sources to see.
  - "Go to the cell" opens the notebook at the cell a run came from, and runs are named "notebook › cell" from any window.
  - Edit statements, `INSERT OVERWRITE DIRECTORY` and cells that failed now show in the graph.
- Date and time settings (Settings → Appearance): the zone timestamps show in (Spark's session zone, this computer's, UTC or a named zone), the date order, 24 or 12-hour time and the fractions of a second, with a preview.
- Open tabs: a button at the end of the tab strip lists every open tab, to find one by name (Ctrl+Shift+A). The tabs scroll sideways when they don't fit.
- The docked Jobs, Lineage and Transfers panels can be resized by dragging their top edge, and minimized.
- An Export… button next to Search over a cell's result.
- The startup notebook picker in Spark profiles can be searched.

### Changed
- Running a cell again keeps showing its rows as Result or Chart, whichever you picked last. Before, a cell with a chart always went back to its chart.
- Spark's options for a file or folder show right in its right-click menu, under a Spark heading, in Files and in the Azure explorer, instead of behind a Spark item that opened a second menu.
- Links in the Jobs panel go to the cell a run came from, not just its notebook.

### Fixed
- Timestamps showed in UTC instead of Spark's session zone.
- SparkEmUp could hang for minutes when restarting Spark after it had stopped on its own.
- Dialogs grew wider than the window with long content, such as a long Databricks cluster name.
- The Delta tab's and Settings' sections kept the previous one's scroll position.

## [0.2.2] - 2026-10-28
### Added
- Databricks commands notebooks: a second kind of notebook for Databricks clusters whose access mode refuses Databricks Connect (such as No isolation shared or the legacy modes). Their SQL, Python and Scala cells run on the cluster through Databricks' own notebook API. A target's "Runs cells through" setting picks Databricks Connect or Databricks commands, and a cluster that refuses Connect switches to commands. New ones come from "New Databricks commands notebook" in the notebooks tree, which shows them with an orange icon.
  - Cell refs work across languages, and a Python or Scala cell ending in a DataFrame shows it as a table. Errors point at the line in the cell, and runs can be cancelled.
  - Databricks sends 1,000 rows at most, but results go past that: a higher row limit keeps the rows on the cluster and pages through them, and charts and exports work on the whole result (an export is written by the cluster, to a path it can reach).
  - The Catalog view, SQL completion and Explain work on commands targets.
  - "Convert to…" in the notebook's Runs on menu, or in the notebooks tree, moves a notebook between Spark Connect and Databricks commands. It says first what goes (the results shown, the Python state), and picks a target.
- Markdown cells: notes, headings, lists, tables, task lists and links between code cells. Links to a heading jump to it, and web links open in your browser.
- Notebook outline: a side panel with the Markdown headings and the cells under them. A click scrolls to that cell.
- Find & replace across a notebook's cells (Ctrl+Shift+F), with match case, whole word and regular expressions.
- Charts from results: a Chart tab beside Result draws a bar, line, area, scatter or pie chart, grouped by Spark over the whole result. The chart is kept with the cell.
- Run history: every cell run is kept (the last 5,000), with its code as it ran, its time, rows and outcome. A Run history view in the sidebar searches and filters them, and opens a run's cell or copies its code to a new cell.
- Preview data: "Preview data" on a local or Azure file reads it with Spark into a tab with its columns and rows, to page, search, chart, export or query in a notebook.
- Spark UI inside the app: a Spark UI tab opens from the status bar, and from a stage in the Jobs panel or a cell's Jobs tab.
- Sizing advice from real runs: when a Spark job spills a lot, runs out of memory, returns too big a result or has a skewed stage, the status bar says so. The advice explains why and offers the profile settings to change, ready to save.
- Jobs, Lineage and Azure transfers can each open in a window of their own ("Open in a window ↗" in the panel's header), as Logs does. Links in them open in the main window. The status bar button then opens the window, until the panel goes back to the main window.
- Settings → Spark targets: the remote Spark targets, to add, edit and delete, as "Spark targets…" lists them.
- Settings → Appearance: a theme (System, Light or Dark), a code font and size, and cell editor options (indentation, line numbers, indentation guides, font ligatures).
- Settings → Keyboard: change, remove or add the shortcuts of the cell editors and of the app.
- Cell editors:
  - Run selection or statement (Ctrl+Shift+Enter): the selection, else the SQL statement under the caret, else the line.
  - Format SQL (Alt+Shift+F).
  - Several cursors (Ctrl+click, Alt+drag, Ctrl+D), folding, and find & replace inside a cell.
  - A failed run's error is underlined where it points in the cell, with Spark's message on hover.

### Changed
- Databricks clusters whose access mode doesn't allow Spark Connect are shown but can't be picked for a Databricks Connect target, and a cluster is never started for a connection that would be refused. The cluster list shows each cluster's access mode.
- Searching Azure resources shows that it's searching from the first key typed.
- Earlier SparkEmUp versions can't open notebooks with Markdown cells. They open a Databricks commands notebook as an ordinary one, and saving it there makes it one.

### Fixed
- Paths with spaces or special characters: Azure files whose names have characters such as `&` are read as they are, and a space in your Windows user folder no longer stops Scala cells' Spark tasks from finding the cells' classes.
- abfss works on Windows with Spark 3.5.
- Fewer repeated warnings in the logs.

## [0.2.1] - 2026-10-26
### Added
- Startup steps in Spark profiles: Scala files, Python files and notebooks (all their cells, or only the ones you pick) that run before any notebook does. Scala files and the notebooks' Scala and SQL cells run once each time Spark starts. Python files and Python cells run in each notebook's Python before its first cell, so their imports and helpers are there in every notebook. A step that fails stops the ones after it, and a "Startup failed" button in the status bar shows which step failed, its error and its output. A profile's old Scala startup script carries over as its first step.
- Delta settings in Spark profiles: turn Delta Lake off for a lighter Spark, or make new tables Delta by default, and switch optimized writes, auto compaction, adding new columns on write, deletion vectors and change data feed for new tables, and VACUUM's 7-day check.
- "Size for your data" in Spark profiles: small, medium and large data presets worked out from your computer's cores and memory. Each sets the cores, the driver's memory, the largest result and the shuffle partitions, and says why.
- Settings → Maven & network: Maven repositories with a login (user and password or token), Azure Artifacts feeds with a personal access token, and a proxy (off, the system's, or set by hand). The proxy is used for Maven, runtime downloads, Azure, Databricks, Python cells, and Spark's own Azure and S3 file systems. Passwords are kept in your system's keychain or only for the current run, and Test shows what each repository answered.
- Libraries tab: every library of a profile in one list with a details pane, and an Add library… dialog that searches Maven Central as you type, flags packages built for another Scala version, and offers each package's versions with their dates.
- The Catalog and Delta tabs work on remote Spark targets too, including Databricks with Unity Catalog's catalogs. A target picker in the Catalog header connects only when asked.
- Azure: search resources by name and type across every subscription.
- Notebook tree: a filter box that finds notebooks by name, and searches inside notebooks for text in their cells. A match opens the notebook at that cell with the text selected.
- Add cells anywhere: a "+ cell" button shows between cells and before the first one, and its menu picks the language or sets the notebook's default. Cells can be moved up and down.
- Cells:
  - Tab indents (4 spaces in Python, 2 in Scala and SQL) and Shift+Tab unindents. Escape then Tab still moves the focus on.
  - Word wrap can be turned off per cell from its menu, or with Alt+Z.
  - The code and output heights can be dragged, and are saved with the cell. By default the code grows up to 60% of the window, and outputs scroll after half of it.

### Changed
- Settings: "Spark session" and "Spark profiles" are now one Spark tab. The app-wide settings come first, then the profile editor with sections (runtime, CPU, driver, executors, SQL, catalog, Delta, startup, Advanced). Cores and memory have their own inputs, Java and Spark folders are checked as you type, extra Spark settings are edited as rows, and changes wait for Save or Discard.
- Library management moved from the sidebar to the Libraries tab. The sidebar keeps a short summary of the running profile's libraries.
- Testing a Databricks target whose cluster is stopped asks before starting it, shows what the test is doing, and can be stopped. A server that doesn't answer now fails in seconds instead of a minute.

### Fixed
- A Scala cell that returns a DataFrame made by a library's own Spark session no longer fails with "table or view not found", and SQL cells can query it.
- Azure storage: when your Azure sign-in can list an account's containers but has no data role to read them, SparkEmUp now uses the account key instead, as Storage Explorer does.

## [0.2.0] - 2026-10-23
### Added
- Azure storage: connections to storage accounts with an account key, a SAS token, a service principal or the Azurite emulator. Secrets are kept in your system's keychain, or only for the current run if you prefer. Browse containers and folders, preview files, see their properties, create folders, rename, move and delete, and make SAS links. A transfers queue handles downloads, uploads and copies between accounts.
- Spark can read and write Azure storage: turn on "Use in Spark" on a connection and its credentials go into the session, kept up to date when Spark restarts or the connection changes. Account keys are hidden in the UI and the logs.
- Azure sign-in, with the Azure CLI's login or SparkEmUp's own browser sign-in. Switch tenants, browse subscriptions, resource groups and resources, and add a storage account as a connection from there.
- Remote Spark: each notebook chooses where it runs, either the local Spark or a remote target. A target is a Spark Connect server (with or without TLS and a token) or a Databricks cluster (with a personal access token or the Azure sign-in). A stopped Databricks cluster is started when you connect, and you can see its recent events. SQL and Python cells run on the target. Scala cells, Spark jobs, plans and lineage still need the local Spark.
- Jobs panel: live Spark jobs and their stages. Each cell also gets a Jobs tab that follows its run, and a stage opens to its task list and a task summary that warns about skew.
- Plans: the Plan tab shows a statement's plan as planned (without running it) and each run's final plan with its operator metrics ("As run"), as a folding tree, a graph or Spark's text. Selecting an operator opens its details, the operators it reuses, and for a run its metrics and the Spark stages it ran in.
- Lineage panel: what each cell read and wrote, and which source columns each output column comes from.
- Delta tab for Delta tables: overview, history, schema, files and health, plus optimize, vacuum, restore, delete, clone, table properties, protocol, convert and create.
- Jar check: the Libraries view warns about jars that clash with Spark's own classes or with each other, and about classes your jars need but nothing provides. The class browser names the missing dependencies of a class.
- Browse… buttons next to file and folder paths, using your system's file dialogs.
- Spark 3.5: alongside Spark 4.1, SparkEmUp can download a Spark 3.5 runtime (Java 17, Scala 2.12, with its own Python for Python cells). First start asks which runtimes to download and which one to start with; Settings → Runtimes downloads, removes and picks the default later.
- Spark profiles: named Spark setups (runtime, settings, startup script, jars and Maven packages from a shared jar pool), each with its own catalog. Switch the running profile from the status bar, and pin a notebook to a profile so it asks to switch before it runs.
- Import from Sparking 1.6.5: its saved scripts become notebooks, its setup (settings, startup scripts, jars and Maven packages) becomes a Spark 3.5 profile, and its Azure Storage connections become storage connections, with their secrets kept in your keychain.
- Files: browse local folders, page through large files, and re-encode them. EBCDIC files decode with code page profiles, an identify step and a preview. Record layouts turn fixed-width or delimited lines into typed columns (including COBOL signed numbers), and can be imported from COBOL copybooks, PL/I includes and Sparking 1.6.5's parser classes.
- Scheme viewer: turns a table's, a result's or a layout's schema into Scala case classes, a PySpark StructType, SQL DDL, Python dataclasses, Spark JSON, a SQL Server bcp format file or a MERGE upsert procedure, to copy, save or add to the notebook.
- Logs window: Spark's, the Python workers' and SparkEmUp's own logs in one place, with filters and live log levels. Each cell has a Logs tab with the lines from its last run.
- Signature help and hover in Python and Scala cells, and Scala completion of every name in scope. The Scala interpreter warms up when Spark is ready, so the first completion answers at once.
- Result tables:
  - a right-click menu copies a value, a row, a column or the page, tab-separated, with or without headers;
  - the cell under the pointer is marked with its row and column, and a click keeps the mark there;
  - Search (in the cell's tab bar, or Ctrl+F over the table) finds columns by name and values on the page or in the whole result, with match case, whole value and regular expressions, and can filter the result to the matching rows. Export then writes only those rows;
  - the pager goes to the first or last page, a page number or a row number, and pages are 100, 500 or 1,000 rows;
  - the row numbers stay in view when the table scrolls sideways.

### Changed
- The notebook header and its open panels stay at the top while the cells scroll.
- The Python and Scala variable panels open on their own and can both be open at once.
- The Logs panel at the bottom is replaced by the Logs window.

### Fixed
- On Windows, a user folder with non-ASCII letters (such as `C:\Users\Ramón`) no longer creates a wrongly named data folder.
- When a startup library breaks Spark, the start now fails at once with the error and names the startup libraries, instead of retrying for two minutes.
- Installed builds can open the system's file dialogs.
- Long column names in the catalog no longer squeeze the column type to one letter per line.

## [0.1.0] - 2026-10-18
### Added
- First public release of SparkEmUp, a desktop workbench for Apache Spark that runs on your own computer.
- Runtimes: Java 21 and Spark 4.1.3, with Delta Lake, Avro and Excel support, are downloaded on first start and checked against their checksums. Install them for your user, or once for all users of the computer. SparkEmUp uses nothing from your system's Java, Spark, Hadoop or Python setup.
- Notebooks: SQL, Python and Scala cells in notebooks saved as files in a folder you choose, organised in folders and tabs. Run one cell or all of them, use `${variables}`, and refer to another cell's result by name.
- Results: a grid that pages through large results, the cell's output and its query plan, live progress, cancel, and export to Parquet, CSV, JSON, Delta or Avro.
- SQL editor with completion for tables, columns and functions.
- Python cells share one Spark session with SQL and Scala, keep their variables between runs, and have completion and a list of the variables they defined.
- Scala cells run in a Scala interpreter inside Spark, so they can use the session's jars. A startup script can run when Spark starts, for example to set up a library's keys and functions.
- Python can call Scala and Java code in the session's jars, such as a library's helper objects.
- Catalog: browse databases, tables, views and functions. Register files (Parquet, CSV, JSON, Avro, Excel, Delta, ORC, text) and JDBC tables. Databases and tables are kept between restarts.
- Libraries: add jars and Maven packages that load when Spark starts, or add jars and Python files to the running session. Well-known JDBC drivers are set up automatically. A class browser shows what each jar contains.
