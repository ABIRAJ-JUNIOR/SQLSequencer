<img src="icon.png" alt="SQL Sequencer logo" width="50" align="right">



# SQL Sequencer

A Windows desktop app that runs a list of SQL Server scripts **in exactly the order you choose**, one after another, with progress, clear error reporting and a saved execution history.

## Download

**[⬇ Download the latest installer](https://github.com/ABIRAJ-JUNIOR/SQLSequencer/releases/latest)**: open the release and download `SQLSequencer-Setup-<version>.exe`, then run it.

The installer isn't code-signed yet, so Windows SmartScreen may say "Windows protected your PC". Click **More info**, then **Run anyway**.

## Requirements

- Windows 10 or 11 (64-bit)
- [Microsoft ODBC Driver 18 (or 17) for SQL Server](https://learn.microsoft.com/sql/connect/odbc/download-odbc-driver-for-sql-server)
- A SQL Server instance you can connect to (SQL Server, SQL Express or Azure SQL)

## What it does

- **Explorer**: open a folder, browse its tree like VS Code, pick scripts or whole folders, then add them to the run list or run them straight away.
- **Ordered run list**: drag to reorder; the order on screen is the execution order. Choose a From/To range to run part of it.
- **Safe execution**: tests the connection, shows exactly which scripts will run against which server and database, and asks before running. Production targets are flagged.
- **Clear results**: live progress, per-script status, timings and the exact SQL Server error with its line number. Re-run from the failed script in one click.
- **Already-run marks**: see which scripts already ran successfully on the selected database, and whether they've changed since.
- **History**: every run is saved and can be exported.
- **Git aware**: shows the scripts' branch in the status bar; switch branches and pull the latest scripts from inside the app.
- **Built-in editor**: view and fix a script, then run it again.
- **VS Code-style window**: title bar with a command centre (`Ctrl+Shift+P`), activity bar and status bar; light and dark themes.

## Quick start

1. **Connection** page: paste an ODBC connection string and click **Test Connection**, for example
   `Driver={ODBC Driver 18 for SQL Server};Server=localhost\SQLEXPRESS;Database=MyDb;Trusted_Connection=yes;TrustServerCertificate=yes`
2. **Scripts** page: open your scripts folder in the Explorer and pick the scripts to run.
3. Press **▶ Run Selected** (or **F5** on the Run page), check the confirmation, and run.

## Feedback

Found a bug or want a feature? [Open an issue](https://github.com/ABIRAJ-JUNIOR/SQLSequencer/issues).

In the app, **Help → About SQL Sequencer → Copy Version Info** copies the details to paste into the issue.

## Developer

Made by **Abiraj** ([@ABIRAJ-JUNIOR](https://github.com/ABIRAJ-JUNIOR)). © 2026 Abiraj.
